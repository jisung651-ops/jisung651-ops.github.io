---
date: 2027-01-02 00:30:00 +0900
order: 30
part: BGP
title: "30. BGP 수렴과 무중단: 166초를 줄이는 방법들"
description: "링크가 끊긴 뒤 BGP가 알아채기까지 166초가 걸린 로그에서 시작해, 타이머 · BFD · 예비 경로 · Graceful Restart · Graceful Shutdown이 각각 어느 구간을 줄이는지 나눠 봅니다."
tags: [BGP, 수렴, Graceful Restart, BFD, 타이머]
---

[24편]({% post_url 2027-01-02-ibgp-rules %})에서 링크가 끊기고 BGP 세션이 내려가기까지 166초가 걸렸습니다. "BGP는 느리다"는 말의 근거가 되는 숫자입니다. 그런데 이 166초는 대부분 **기다린 시간**입니다. 어디서 기다리는지 알면 줄일 수 있습니다.

<div class="callout" markdown="1">
**이 글에서 알게 되는 것**

- 장애 복구 시간을 네 구간으로 나누는 법
- 타이머를 줄이는 것과 BFD의 차이
- Graceful Restart는 언제 도움이 되고 언제 해가 되나
- 점검할 때 패킷을 안 잃는 순서
</div>

## 1. 시간은 네 구간에서 쓰인다

| 구간 | 하는 일 | 줄이는 방법 |
|---|---|---|
| ① 감지 | 상대가 죽은 것을 앎 | 링크 down 감지, BFD, 짧은 타이머 |
| ② 계산 | 다음 최적 경로를 고름 | Next-Hop Tracking(NHT), 예비 경로를 미리 가짐 |
| ③ 전파 | 피어에게 알림 | 광고 간격(MRAI), 요약 |
| ④ 설치 | 하드웨어 표를 고침 | PIC |

대부분은 ①이 나머지를 합친 것보다 깁니다.

![감지 방법별 시간](/assets/img/bgp/detect-time.svg)

## 2. 감지

### 2-1. 로그로 보는 166초

```text
*Mar  5 03:18:49.220: %LINK-3-UPDOWN: Interface Ethernet0/1, changed state to down
*Mar  5 03:18:49.221: %OSPF-5-ADJCHG: Process 1, Nbr 2.2.2.2 on Ethernet0/1 from FULL to DOWN, Neighbor Down: Interface down or detached
*Mar  5 03:21:35.010: %BGP-3-NOTIFICATION: sent to neighbor 10.1.12.1 4/0 (hold time expired) 0 bytes
*Mar  5 03:21:35.010: %BGP-5-ADJCHANGE: neighbor 10.1.12.1 Down BGP Notification sent
```

OSPF는 0.001초 만에 알았습니다. 끊긴 인터페이스가 자기 것이기 때문입니다. BGP 피어는 두 홉 떨어진 iBGP라 인터페이스와 직접 묶여 있지 않았고, 마지막 KEEPALIVE부터 180초를 다 기다렸습니다.

**바로 옆 eBGP 피어**였다면 달랐습니다. IOS는 직접 연결된 eBGP 피어의 인터페이스가 내려가면 바로 세션을 끊습니다(`fast-external-fallover`, 기본 켜짐).

문제는 링크는 살아 있는데 상대가 죽은 경우입니다. 중간에 스위치가 있거나, 가상 머신 안의 장비라면 늘 이런 상황이 됩니다.

### 2-2. 타이머 줄이기

부산 방화벽은 이렇게 했습니다.

```text
router bgp 65013
 timers bgp 5 15 0
```

KEEPALIVE 5초, Hold 15초입니다. 작은 값으로 맞춰지므로 **한쪽만 바꿔도** 세션 전체에 적용됩니다. 대신 이미 맺은 세션은 다시 맺어야 바뀝니다.

데이터센터 안쪽처럼 가깝고 장비에 여유가 있는 곳은 3/9까지도 씁니다([33편]({% post_url 2027-01-02-bgp-dc-underlay %})). 그보다 더 줄이는 것은 권하지 않습니다. KEEPALIVE는 제어 CPU가 만듭니다. CPU가 잠깐 바빠 세 번을 놓치면 멀쩡한 세션이 끊기고, 경로 재계산으로 CPU가 더 바빠집니다.

### 2-3. BFD

BFD는 "살아 있나"만 묻는 가벼운 프로토콜입니다. 많은 장비가 이것을 라인카드에서 처리해 수백 밀리초 주기도 견딥니다. BGP는 BFD가 알려 주면 바로 세션을 끊습니다. 설정 예시입니다.

```text
interface GigabitEthernet0/0
 bfd interval 300 min_rx 300 multiplier 3
router bgp 65001
 neighbor 192.0.2.1 fall-over bfd
```

300ms × 3이면 약 0.9초입니다. 다만 가상 장비나 일부 모델은 BFD를 CPU로 처리하거나 아예 지원하지 않습니다. 그럴 때는 2-2의 짧은 타이머가 현실적인 답입니다.

| | 짧은 타이머 | BFD |
|---|---|---|
| 현실적인 감지 시간 | 10~15초 | 1초 안팎 |
| 처리하는 곳 | 제어 CPU | 지원하면 라인카드 |
| 상대 지원 | 모든 장비 | 양쪽 모두 필요 |

## 3. 계산과 설치

### 3-1. Next-Hop Tracking(NHT)

예전 BGP는 60초마다 표를 훑으며 next-hop(다음 홉)이 살아 있는지 봤습니다. 요약 출력에 흔적이 남아 있습니다.

```text
BGP activity 1/0 prefixes, 1/0 paths, scan interval 60 secs
```

지금은 next-hop의 경로가 바뀌면 라우팅 테이블이 BGP에 바로 알려 줍니다. 그래서 **iBGP는 세션이 살아 있어도 경로가 먼저 빠집니다.** 출구 라우터가 죽으면 IGP가 그 루프백을 지우고, BGP는 Hold Time을 기다리지 않고 다른 경로로 바꿉니다. [24편]({% post_url 2027-01-02-ibgp-rules %})에서 루프백과 IGP를 강조한 이유가 하나 더 있는 셈입니다.

단, next-hop을 덮는 기본 경로나 큰 요약 경로가 있으면 "아직 갈 수 있다"고 착각합니다.

### 3-2. 예비 경로 미리 준비하기

[27편]({% post_url 2027-01-02-bgp-traffic-engineering %})에서 R4의 표가 한 줄로 줄었습니다. R4의 회선이 끊기면 R2가 다시 광고해 줄 때까지 갈 곳이 없습니다.

| 방법 | 내용 |
|---|---|
| `bgp advertise-best-external` | 내 최적 경로가 iBGP여도, 가진 eBGP 경로 중 가장 좋은 것을 따로 알림 |
| Add-Path | RR이 경로를 여러 개 넘김 |
| 부하분산 | 처음부터 둘 다 씀 |

### 3-3. PIC

경로 50만 개가 같은 next-hop을 쓴다면, 그 next-hop이 죽었을 때 50만 줄을 고쳐야 할까요? PIC(Prefix Independent Convergence)는 줄마다 next-hop을 적지 않고 **공통 포인터**를 가리키게 합니다. 포인터 하나만 바꾸면 전부 바뀝니다. 경로 수와 상관없이 일정한 시간이 걸린다는 뜻에서 붙은 이름입니다.

### 3-4. 실제로 남는 길이 있다는 것

서울 보더 게이트웨이의 경로를 다시 봅니다.

```text
172.17.2.200/32, ubest/mbest: 2/0
    *via 172.19.0.1, [20/0], 21:25:10, bgp-65001, external, tag 65100
    *via 172.19.0.3, [20/0], 1w0d, bgp-65001, external, tag 65100
```

21시간 전 DCI-R1과 부산 사이의 세션이 다시 맺어졌습니다. DCI-R1 쪽 기록도 같습니다.

```text
172.19.0.4      4        65002    1284    1416       75    0    0 21:24:25        3
```

이때 서울은 새 길을 계산할 필요가 없었습니다. 두 길 중 하나를 빼기만 하면 됩니다. **가장 빠른 복구는 이미 쓰고 있는 길로 모으는 것**입니다.

## 4. 전파

| 장치 | 내용 |
|---|---|
| MRAI | 같은 목적지를 연달아 광고하지 않는 간격. RFC 4271 제안은 eBGP 30초, iBGP 5초 |
| 요약 | 안쪽 변화가 밖으로 안 나감 |
| Route damping | 자주 흔들리는 경로를 한동안 안 씀 |

데이터센터 eBGP에서는 MRAI를 0으로 두는 일이 많습니다. FRR은 데이터센터용 기본값이 이미 0입니다.

Damping은 조심합니다. RFC 2439의 옛 기본값은 너무 엄격해서, 한두 번 흔들린 정상 경로까지 길게는 한 시간을 막았습니다. 켠다면 RFC 7196이 제안한 느슨한 값을 씁니다.

## 5. 일부러 안 끊기

### 5-1. Graceful Restart

BGP 프로세스만 다시 시작되고 패킷 전달은 계속되는 장비가 있습니다. 이때 피어가 경로를 바로 지우면 멀쩡한 길을 버리는 셈입니다. Graceful Restart(GR)는 "곧 돌아올 테니 잠시 그대로 써 달라"는 약속입니다.

```text
router bgp 65012
 bgp graceful-restart restart-time 120
 bgp graceful-restart stalepath-time 360
 bgp graceful-restart
```

| 값 | 뜻 |
|---|---|
| restart-time 120 | 세션이 다시 맺어지기까지 기다리는 시간 |
| stalepath-time 360 | 오래된 표시(`S`, Stale)가 붙은 경로를 들고 있는 시간 |

새로 맺으면 경로를 다시 받고, 끝났다는 표시(End-of-RIB)가 오면 안 온 경로를 지웁니다.

상대인 방화벽은 이중화(Active/Standby) 구성이고 `restart-time 15`를 씁니다. 역할이 바뀌는 동안 피어가 경로를 지우지 않게 하려는 것입니다.

**장비가 정말 죽었는데 내 링크는 살아 있으면 GR은 해가 됩니다.** 중간에 스위치가 있거나 제어부만 멈춘 경우입니다. 피어는 죽은 장비로 최대 120초 동안 계속 보냅니다. 직접 연결된 링크가 같이 내려갔다면 next-hop으로 가는 길이 사라지니 GR과 상관없이 바로 빠집니다.

원래 GR(RFC 4724)은 NOTIFICATION을 주고받으며 끊긴 세션에는 적용되지 않습니다. Hold Time 만료도 여기에 들어가서, 이때는 경로를 바로 지웁니다. RFC 8538은 이 경우에도 경로를 들고 있게 넓혔습니다. 양쪽이 모두 지원해야 쓰이고, 쓰는 만큼 위의 위험도 커집니다.

| 상황 | GR |
|---|---|
| 제어부 이중화 장비, 방화벽 이중화 | 켬 |
| 다른 길이 있는 리프-스파인 | 보통 끔. 바로 우회하는 편이 나음 |
| BFD와 함께 | 충돌 주의. BFD가 제어부와 따로 도는지 확인 |

LLGR(RFC 9494)은 이 시간을 훨씬 길게 늘리되, 오래된 경로의 순위를 맨 뒤로 내립니다. 다른 길이 없을 때만 쓰게 하는 것입니다.

### 5-2. Graceful Shutdown: 점검할 때

세션을 그냥 내리면 피어가 다른 길을 찾는 동안 패킷을 잃습니다. 길을 먼저 옮기고 내리면 됩니다.

1. 내보내는 경로에 GRACEFUL_SHUTDOWN community(65535:0)를 붙인다.
2. 받은 쪽은 그 경로의 LOCAL_PREF를 0으로 낮춘다.
3. 피어들이 다른 길로 옮겨 간다. 이때까지 옛길도 살아 있다.
4. 내 트래픽도 빠졌는지 링크 사용량으로 확인한다.
5. 세션을 내리고 작업한다.

받는 쪽 설정 예시입니다. 미리 넣어 둬야 작동합니다.

```text
ip community-list standard GSHUT permit 65535:0
route-map FROM-PEER permit 10
 match community GSHUT
 set local-preference 0
route-map FROM-PEER permit 20
```

상대가 지원하지 않으면 prepend와 LOCAL_PREF로 같은 순서를 손으로 밟습니다. 핵심은 **길을 옮기는 일과 세션을 끊는 일을 나누는 것**입니다.

## 6. 설계 요약

| 구간 | 권하는 조합 |
|---|---|
| 직접 연결된 eBGP | 물리 주소로 맺어 링크 감지 사용 + 가능하면 BFD |
| 중간에 스위치가 있는 eBGP | BFD, 안 되면 타이머 5/15 |
| iBGP | 루프백 + 빠른 IGP + Next-Hop Tracking(NHT). 타이머는 기본값도 됨 |
| 방화벽 이중화 | GR + 짧은 타이머 |
| 모든 구간 | 부하분산으로 예비 길을 미리 사용 |

## 확인 문제

<details markdown="1">
<summary>1. 중간에 L2 스위치가 있는 eBGP 구간에서 상대 장비의 전원이 꺼졌습니다. 기본 설정이면 언제 알게 되나요?</summary>

내 인터페이스는 살아 있으므로 Hold Time이 끝날 때까지 기다립니다. Cisco 기본값이면 최대 180초입니다.
</details>

<details markdown="1">
<summary>2. iBGP 세션은 아직 Established인데 그 피어의 경로가 모두 사라졌습니다. 왜인가요?</summary>

IGP가 next-hop(루프백)으로 가는 경로를 지웠기 때문입니다. BGP는 next-hop에 못 가는 경로를 바로 제외합니다.
</details>

<details markdown="1">
<summary>3. 리프-스파인 구조에서 GR을 RFC 8538 방식까지 켰습니다. 스파인의 링크는 살아 있는데 BGP와 패킷 전달이 함께 멈췄고, 손실이 길어졌습니다. 이유는?</summary>

링크가 살아 있어 next-hop이 그대로라, 리프가 멈춘 스파인의 경로를 restart-time 동안 버리지 않고 계속 썼기 때문입니다. 다른 스파인이 있는 구조라면 끄는 편이 낫습니다.
</details>

## 참고 문서

- [RFC 4271 — BGP-4](https://www.rfc-editor.org/rfc/rfc4271) (9.2.1.1 광고 간격, 10 타이머)
- [RFC 5880 — BFD](https://www.rfc-editor.org/rfc/rfc5880)
- [RFC 4724 — Graceful Restart](https://www.rfc-editor.org/rfc/rfc4724) · [RFC 8538 — Notification Support for BGP GR](https://www.rfc-editor.org/rfc/rfc8538) · [RFC 9494 — Long-Lived Graceful Restart](https://www.rfc-editor.org/rfc/rfc9494)
- [RFC 8326 — Graceful Shutdown](https://www.rfc-editor.org/rfc/rfc8326)
- [RFC 2439 — Route Flap Damping](https://www.rfc-editor.org/rfc/rfc2439) · [RFC 7196 — damping을 쓸 만하게](https://www.rfc-editor.org/rfc/rfc7196)
