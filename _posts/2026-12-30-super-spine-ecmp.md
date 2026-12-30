---
date: 2026-12-30 10:30:00 +0900
title: "Super Spine 으로 Pod 확장하기: OSPF ECMP 와 장애 우회"
description: "스파인 포트가 다 차면 리프를 더 못 붙입니다. 스파인 위에 한 층을 더 얹어 Pod 를 통째로 붙이는 Super Spine 구조, OSPF 비용이 121 로 같아져 두 길을 다 쓰는 원리, 한쪽이 끊겼을 때 2/0 이 1/0 으로 바뀌는 실제 출력"
tags: [Clos, Super Spine, OSPF, ECMP, Anycast RP, Underlay]
---

스파인-리프 구조는 단순합니다. 리프는 모든 스파인에 한 줄씩 붙고, 스파인끼리는 붙지 않습니다. 그런데 이 단순함에는 상한이 있습니다. **리프를 몇 대까지 붙일 수 있는지는 스파인 포트 수가 정합니다.**

[5편]({% post_url 2026-12-30-add-pod-to-legacy-vxlan %})에서 기존 VXLAN Pod 옆에 새 Pod 를 붙였습니다. 이 글은 그 두 Pod 를 위에서 잇는 층, 즉 Super Spine 이야기입니다. 오버레이는 건드리지 않고 언더레이(OSPF)만 봅니다.

<div class="callout" markdown="1">
**이 글에서 알게 되는 것**

- 스파인 위에 한 층을 더 얹으면 무엇이 좋아지고 무엇을 치르나
- OSPF 가 두 길을 "같다"고 판단하는 계산은 어떻게 되나 (비용 121 이 나오는 이유)
- 위쪽 링크 하나가 끊겼을 때 라우팅 표와 RP 도달성은 어떻게 바뀌나
</div>

## 1. 배경: 스파인 포트가 상한이다

요구사항은 "기존 Pod 를 멈추지 않고 새 Pod 를 붙이고, 나중에 Pod 를 더 늘릴 수 있게"였습니다. 2단 구조로 이걸 하려면 새 리프를 기존 스파인에 붙여야 합니다. 기존 스파인 포트가 남지 않았다면 스파인을 큰 장비로 바꿔야 하고, 그건 운영 중인 Pod 를 건드리는 일입니다.

![2단과 3단 비교](/assets/img/ssp/ssp-why.svg)

| | 2단 (스파인-리프) | 3단 (Super Spine + Pod) |
|---|---|---|
| 리프 최대 수 | 스파인 포트 수 | Pod 수 × Pod 안 스파인 포트 수 |
| 늘리는 단위 | 리프 1대 | Pod 1개 (스파인 + 리프 묶음) |
| 기존 장비 영향 | 스파인 포트가 차면 교체 | 기존 Pod 스파인에 위쪽 링크만 추가 |
| 리프 간 최대 홉 | 2 (리프 → 스파인 → 리프) | 4 (Pod 를 넘어갈 때) |

RFC 7938 은 이 구조를 **5단(5-stage) Clos** 라고 부릅니다. 3.2.3 절에 "포트 밀도를 키우거나 단을 늘려서 키운다"고 적혀 있고, 스파인과 리프 묶음을 *cluster* 라고 부르며 "따로 배포 · 유지보수하는 단위"로 쓸 수 있다고 합니다. 이 프로젝트에서 Pod 라고 부르는 것이 그 cluster 입니다.

<details markdown="1">
<summary>왜 3단인데 5단(5-stage)이라고 하나요?</summary>

Clos 의 "단(stage)"은 패킷이 지나가는 장비 층의 수입니다. 리프 → 스파인 → 슈퍼 스파인 → 스파인 → 리프로 다섯 층을 지나니 5-stage 입니다. 장비 종류는 셋(Tier 1~3)이라 3단(3-tier)이라고도 합니다. 같은 구조를 두 이름으로 부르는 것입니다. 2단 스파인-리프는 리프 → 스파인 → 리프라서 3-stage 입니다.
</details>

## 2. 동작 원리

### 2-1. 구성

Site A 의 실제 구성입니다. Super Spine 두 대(A-SSP-1/2)가 Area 0 이고, 두 Pod 의 스파인이 Area 0 과 자기 Pod Area 사이의 ABR 입니다.

| 장비 | 역할 | OSPF Area | 루프백 |
|---|---|---|---|
| A-SSP-1 / 2 | Super Spine, Anycast RP | 0 | 172.16.1.11 / .12, RP 172.16.1.250 |
| A-OLD-SP-1 | 기존 Pod 스파인 (ABR) | 0 / 1 | 172.16.1.21 |
| A-NEW-SP-1 | 새 Pod 스파인 (ABR) | 0 / 2 | 172.16.1.23 |
| A-OLD-LF-1 / 2 | 기존 Pod 리프 | 1 | 172.16.1.51 / .52 |
| A-NEW-LF-1 / 2 | 새 Pod 리프 | 2 | 172.16.1.45 / .46 |

Pod 안의 스파인을 Area 0 과 자기 Area 의 경계로 둔 것이 핵심입니다. Pod 안에서 링크가 깜빡여도 그 변화는 ABR 에서 요약(Type-3 LSA)으로 바뀌어 넘어가니, 다른 Pod 의 SPF 계산까지 흔들지 않습니다. 다만 요약을 따로 설정하지 않았으니 경로 하나가 사라지면 그 경로의 Type-3 도 사라집니다. **영역을 나눴다고 모든 장애가 그 영역 안에 갇히는 것은 아닙니다.**

### 2-2. OSPF 비용은 어떻게 121 이 되나

OSPF 링크 비용은 `기준 대역폭 ÷ 인터페이스 대역폭`입니다. NX-OS 의 기준 대역폭 기본값은 40 Gb/s 이고, 실습에 쓴 9000v 의 포트는 1 Gbps 입니다. 그래서 링크 하나의 비용은 40, 루프백은 1 입니다.

![Pod 사이 두 길](/assets/img/ssp/ssp-ecmp.svg)

NEW 스파인에서 OLD 리프 루프백(172.16.1.51)까지 가는 비용을 계산해 보면 이렇습니다.

| 구간 | 비용 | 어디서 계산되나 |
|---|---|---|
| A-NEW-SP-1 → A-SSP-1 | 40 | Area 0 안 (NEW-SP 의 SPF) |
| A-SSP-1 → A-OLD-SP-1 | 40 | Area 0 안 |
| A-OLD-SP-1 → A-OLD-LF-1 루프백 | 40 + 1 | Area 1 안. OLD-SP 가 Type-3 LSA 에 41 로 실어 Area 0 에 광고 |
| 합계 | **121** | RFC 2328 16.2: ABR 까지 비용 + 요약 LSA 비용 |

SSP-2 를 거치는 길도 똑같이 40 + 40 + 41 = 121 입니다. 비용이 같으니 OSPF 는 두 길을 모두 라우팅 표에 넣습니다(RFC 2328 16.8, Equal-cost multipath). NX-OS 는 기본으로 최대 8개까지 넣습니다.

실제 출력입니다. 출력의 `[110/121]`은 `[관리 거리/메트릭]`이고, `ubest/mbest: 2/0`은 유니캐스트 최적 경로가 2개라는 뜻입니다.

```text
A-NEW-SP-1# show ip route 172.16.1.51
172.16.1.51/32, ubest/mbest: 2/0
    *via 172.18.1.4, Eth1/1, [110/121], 00:00:11, ospf-UNDERLAY, inter
    *via 172.18.1.14, Eth1/2, [110/121], 00:01:00, ospf-UNDERLAY, inter
```

반대 방향도 같습니다.

```text
A-OLD-SP-1# show ip route 172.16.1.45
172.16.1.45/32, ubest/mbest: 2/0
    *via 172.18.1.0, Eth1/1, [110/121], 00:00:06, ospf-UNDERLAY, inter
    *via 172.18.1.10, Eth1/2, [110/121], 00:01:02, ospf-UNDERLAY, inter
```

`inter`는 다른 Area 에서 요약으로 넘어온 경로라는 뜻입니다. 172.16.1.45 는 Area 2 에 있고, OLD-SP 는 Area 0 과 1 에만 속하니 inter 가 맞습니다.

<details markdown="1">
<summary>비용을 1 Gbps 기준으로 두면 실제 장비에서는 어떻게 되나요?</summary>

실장비 100 Gbps 포트라면 40 Gb/s ÷ 100 Gb/s 는 1 보다 작으니 비용은 최소값 1 이 됩니다. 400 Gbps 도 1 이라 대역폭이 다른 링크를 OSPF 가 구분하지 못합니다. 그래서 실장비에서는 `auto-cost reference-bandwidth`를 가장 빠른 링크보다 크게 올리거나, 링크마다 `ip ospf cost`를 직접 적습니다. 이 실습은 모든 링크 속도가 같아서 기본값으로도 ECMP 가 잘 맞았습니다. **모든 장비에서 같은 기준을 써야** 계산이 맞는다는 점을 기억해 두세요.
</details>

### 2-3. 두 길을 어떻게 나눠 쓰나

라우팅 표에 길이 둘 있다고 패킷을 번갈아 보내지는 않습니다. 장비는 **흐름(flow) 단위로 해시**해서 길을 고릅니다. 출발지 · 목적지 IP, 프로토콜, 출발지 · 목적지 포트 다섯 값(5-tuple)을 해시해서 나온 값으로 길 하나를 고르니, 같은 흐름의 패킷은 늘 같은 길로 가고 순서가 뒤바뀌지 않습니다.

VXLAN 에서는 문제가 하나 생깁니다. 언더레이에서 보면 바깥 헤더는 늘 "VTEP A → VTEP B, UDP 4789"라서 서버 흐름이 수천 개여도 5-tuple 이 거의 같습니다. 이걸 푸는 것이 **바깥 UDP 출발지 포트**입니다. RFC 7348 5절은 이 포트를 안쪽 패킷 헤더의 해시로 정하라고 권합니다. 그러면 안쪽 흐름이 다르면 바깥 출발지 포트도 달라지고, 언더레이 장비는 VXLAN 을 몰라도 흐름을 고르게 나눕니다.

| 해시 함정 | 무엇이 문제 | 어떻게 피하나 |
|---|---|---|
| 흐름 수가 적음 | 큰 흐름 하나는 한 길만 씀. 길이 둘이어도 흐름 하나 속도는 늘지 않음 | 흐름을 여러 개로 나눔 (앱 쪽) |
| 해시 편중 (polarization) | 층마다 같은 해시 방식이면, 위층에서 한쪽으로 간 흐름이 아래층에서도 다 같은 쪽으로 감 | 장비마다 해시 시드를 다르게 둠 (벤더 기능) |
| 크기가 다른 흐름 | 흐름 개수는 반반이어도 바이트는 한쪽에 몰릴 수 있음 | 관제로 링크별 사용률을 봄 |

### 2-4. 한쪽 길이 끊기면

SSP-1 쪽 위쪽 경로를 끊은 상태에서 같은 명령을 다시 쳤습니다.

```text
A-OLD-SP-1# show ip route 172.16.1.45
172.16.1.45/32, ubest/mbest: 1/0
    *via 172.18.1.10, Eth1/2, [110/121], 00:02:26, ospf-UNDERLAY, inter
```

2/0 이 1/0 이 됐고, SSP-2 방향(Eth1/2, 172.18.1.10)만 남았습니다. 메트릭은 121 그대로입니다. 남은 길도 원래 최적 경로 중 하나였으니 OSPF 는 새 길을 찾은 게 아니라 **목록에서 하나를 뺀 것**입니다. 끊긴 길로 가던 흐름은 남은 길로 옮겨 갑니다. 원래 SSP-2 쪽을 쓰던 흐름까지 다시 해시되는지는 장비의 해시 방식에 따라 다릅니다(경로 수가 바뀌어도 기존 흐름을 유지하는 기능을 resilient hashing 이라고 부릅니다).

얼마나 빨리 빠지는지는 장애가 어떻게 보이느냐에 달려 있습니다.

| 장애 모양 | 알아채는 방법 | 걸리는 시간 |
|---|---|---|
| 포트가 내려감 (케이블 뽑힘, 상대 장비 꺼짐) | 인터페이스 down → OSPF 이웃을 바로 내림 | 거의 즉시 + SPF 계산 |
| 포트는 살아 있는데 패킷이 안 감 (중간 장비 문제, 단방향 장애) | hello 를 못 받아 dead 타이머가 끝나야 앎 | 기본 dead 40초 |

두 번째 경우를 줄이려고 실장비에서는 BFD 를 씁니다. 이 실습은 가상 이미지에서 BFD 가 동작하지 않아 빼고 기본 타이머로 갔습니다([1편]({% post_url 2026-12-30-pnetlab-evpn-pitfalls %}) 9절).

### 2-5. Anycast RP 도 같은 원리로 산다

1세대 Pod 는 BUM 을 PIM 멀티캐스트로 나릅니다([3편]({% post_url 2026-12-30-bum-flood-learn-vs-evpn %})). 그래서 RP(Rendezvous Point)가 죽으면 BUM 이 멈춥니다. 이 RP 를 Super Spine 두 대에 **같은 주소로** 올렸습니다.

| 설정 (A-SSP-1) | 뜻 |
|---|---|
| `interface loopback250` / `ip address 172.16.1.250/32` | 두 SSP 가 똑같이 갖는 RP 주소. OSPF 로 광고 |
| `ip pim rp-address 172.16.1.250 group-list 239.1.0.0/16` | 이 그룹 대역의 RP 는 .250 |
| `ip pim anycast-rp 172.16.1.250 172.16.1.11` | RP 집합의 구성원 1 (SSP-1 고유 주소) |
| `ip pim anycast-rp 172.16.1.250 172.16.1.12` | RP 집합의 구성원 2 (SSP-2 고유 주소) |

언더레이에서 보면 172.16.1.250 은 "두 곳에서 광고되는 같은 주소"입니다. 스파인 입장에서는 그냥 비용이 같은 두 길입니다.

```text
A-OLD-SP-1# show ip route
(전체 표 가운데 172.16.1.250 부분)
172.16.1.250/32, ubest/mbest: 2/0
    *via 172.18.1.0, Eth1/1, [110/41], 1w2d, ospf-UNDERLAY, intra
    *via 172.18.1.10, Eth1/2, [110/41], 1w2d, ospf-UNDERLAY, intra
```

SSP 하나가 빠지면 .250 으로 가는 길이 하나 줄 뿐, 주소는 남은 SSP 에 그대로 있습니다. 리프 설정은 바꿀 게 없습니다. 위쪽 경로를 끊은 상태에서 OLD 리프가 RP 에 닿는지 본 결과입니다.

```text
A-OLD-LF-1# ping 172.16.1.250 source 172.16.1.51 count 5
PING 172.16.1.250 (172.16.1.250) from 172.16.1.51: 56 data bytes
64 bytes from 172.16.1.250: icmp_seq=0 ttl=253 time=19.116 ms
64 bytes from 172.16.1.250: icmp_seq=1 ttl=253 time=15.073 ms
64 bytes from 172.16.1.250: icmp_seq=2 ttl=253 time=10.04 ms
64 bytes from 172.16.1.250: icmp_seq=3 ttl=253 time=8.462 ms
64 bytes from 172.16.1.250: icmp_seq=4 ttl=253 time=8.915 ms
--- 172.16.1.250 ping statistics ---
5 packets transmitted, 5 packets received, 0.00% packet loss
round-trip min/avg/max = 8.462/12.321/19.116 ms
```

그럼 두 RP 는 서로 어떻게 맞추나요? RFC 4610 의 방식은 이렇습니다. 소스 쪽 장비가 보낸 PIM Register 를 받은 RP 는, 그것을 집합의 다른 구성원 **고유 주소**로 한 번 더 보냅니다. 그래서 `anycast-rp` 줄에 .11 과 .12 를 적고, 두 SSP 가 서로의 고유 루프백에 닿아야 합니다. SSP 끼리는 직접 붙어 있지 않지만, 스파인을 거쳐 두 길로 닿습니다.

```text
A-SSP-1# show ip route
(전체 표 가운데 172.16.1.12 부분)
172.16.1.12/32, ubest/mbest: 2/0
    *via 172.18.1.1, Eth1/1, [110/81], 1w2d, ospf-UNDERLAY, intra
    *via 172.18.1.5, Eth1/3, [110/81], 1w2d, ospf-UNDERLAY, intra
```

<details markdown="1">
<summary>SSP 끼리 직접 링크를 하나 놓으면 안 되나요?</summary>

놓을 수는 있습니다. 그런데 Clos 의 원칙은 "같은 층끼리 잇지 않는다"입니다. SSP 끼리 링크가 생기면 비용 40 짜리 지름길이 생겨 Register 경로는 짧아지지만, 스파인 → SSP-1 → SSP-2 → 스파인 같은 길이 생겨 ECMP 계산이 복잡해지고 배선도 늘어납니다. 스파인을 거쳐 두 길로 이미 닿으니 이 구성에서는 놓지 않았습니다.
</details>

## 3. 표준과 용어

| 개념 | 표준 | 이 글에서 |
|---|---|---|
| 5-stage Clos, cluster | RFC 7938 3.2.3 | Super Spine + Pod |
| 오버서브스크립션은 ToR 층에서 | RFC 7938 3.2.3 | 4절 계산 |
| ECMP 기본 | RFC 7938 6.1 (BGP 기준) / RFC 2328 16.8 (OSPF) | 2-2 |
| 영역 간 경로 계산 | RFC 2328 16.2 | 121 = 80 + 41 |
| VXLAN 바깥 UDP 출발지 포트 = 안쪽 해시 | RFC 7348 5절 | 2-3 |
| PIM Anycast RP | RFC 4610 | 2-5 |

RFC 7938 은 언더레이를 eBGP 로 짓는 문서입니다. 이 Pod 는 기존 운영 방식을 따라 OSPF 로 지었습니다. 구조(Clos, ECMP)는 같고, 경로를 고르는 프로토콜만 다릅니다. eBGP 로 짓는 쪽은 [4편]({% post_url 2026-12-30-labkit-intent-to-fabric %})에서 다뤘습니다.

## 4. 설계 판단

| 선택지 | 장점 | 단점 | 판단 |
|---|---|---|---|
| 기존 스파인을 큰 장비로 교체 | 2단 유지, 홉 수 그대로 | 운영 중인 Pod 를 멈춰야 함 | ✕ |
| 새 Pod 를 따로 짓고 DCI 처럼 잇기 | Pod 가 완전히 분리됨 | 같은 사이트인데 BGW 같은 경계가 더 생김 | ✕ |
| **Super Spine 으로 위에서 잇기** | 기존 Pod 에는 위쪽 링크만 추가, Pod 단위로 늘림 | 홉이 늘고, 장비 층이 하나 더 생김 | ○ |

Super Spine 을 두면 위쪽 링크의 대역폭이 Pod 사이 통신의 상한이 됩니다. 계산은 단순합니다. 예를 들어 Pod 스파인 하나가 아래(리프 쪽)로 25 Gbps 32개, 위(SSP 쪽)로 100 Gbps 4개를 쓰면 이렇습니다.

| | 대역폭 |
|---|---|
| 아래 | 25 × 32 = 800 Gbps |
| 위 | 100 × 4 = 400 Gbps |
| 오버서브스크립션 | 800 ÷ 400 = **2 : 1** |

모든 리프가 동시에 다른 Pod 로 최대 속도를 보내면 절반만 지나간다는 뜻입니다. 실제로는 그런 일이 드물어서 일부러 비율을 둡니다. RFC 7938 도 오버서브스크립션은 보통 ToR(리프) 층에 두고 위층은 막힘 없이 두는 편이 앱 설계를 단순하게 한다고 적고 있습니다. Pod 사이 통신이 많은 서비스라면 위쪽 링크를 늘리는 것이 증설 절차의 첫 단계입니다.

이 실습의 한계도 적어 둡니다. 계획은 Pod 마다 스파인 두 대였지만 실제로 지은 것은 한 대씩입니다. 설정에 `UNUSED planned A-OLD-SP-2 (not built)` 포트가 남아 있습니다. 그래서 리프 → 스파인 구간은 한 줄이고, ECMP 는 스파인 → SSP 구간에서만 보입니다.

## 5. 설정

손으로 넣은 부분입니다. SSP 의 Pod 쪽 링크 하나를 줄마다 풀면 이렇습니다.

```text
interface Ethernet1/1
  description to A-OLD-SP-1 Eth1/1
  ip address 172.18.1.0/31
  ip ospf network point-to-point
  ip router ospf UNDERLAY area 0.0.0.0
  ip pim sparse-mode
```

| 줄 | 뜻 |
|---|---|
| `ip address 172.18.1.0/31` | 점대점 링크라 주소 두 개면 충분 (RFC 3021) |
| `ip ospf network point-to-point` | DR/BDR 선출을 건너뜀. 이웃이 빨리 FULL 이 되고 LSA 도 줄어듦 |
| `ip router ospf UNDERLAY area 0.0.0.0` | SSP 쪽 링크는 모두 Area 0 |
| `ip pim sparse-mode` | 1세대 BUM 멀티캐스트가 이 링크로 다님 |

Pod 스파인(ABR)은 SSP 쪽 링크를 Area 0 에, 리프 쪽 링크를 자기 Pod Area 에 넣습니다. 이것만으로 ABR 이 됩니다. 기존 Pod 에서 바뀐 것은 OLD-SP 에 SSP 로 가는 링크 두 줄이 생긴 것뿐입니다. 리프는 하나도 고치지 않았습니다.

```text
router ospf UNDERLAY
  router-id 172.16.1.11
  log-adjacency-changes
```

`log-adjacency-changes` 는 이웃이 오르내릴 때 로그를 남깁니다. 2-4 의 "언제 끊겼고 언제 붙었나"는 이 로그로 맞춥니다.

## 6. 확인

| 단 | 명령 | 볼 것 |
|---|---|---|
| 제어 평면 | `show ip ospf neighbors` | SSP 마다 Pod 스파인 2대가 `FULL/ -` (점대점이라 DR 표시가 `-`) |
| 포워딩 | `show ip route <다른 Pod 리프 루프백>` | `ubest/mbest: 2/0`, 메트릭이 같은지 |
| 종단 | `ping 172.16.1.250 source <리프 루프백>` | RP 에 닿는지 |
| 장애 | 위쪽 링크 하나를 끊고 같은 명령 | 2/0 → 1/0, 메트릭 그대로, ping 계속 성공 |

SSP 의 이웃 표입니다. 지은 Pod 스파인이 두 대(OLD, NEW)라 이웃도 둘입니다.

```text
A-SSP-1# show ip ospf neighbors vrf all
 OSPF Process ID UNDERLAY VRF default
 Total number of neighbors: 2
 Neighbor ID     Pri State            Up Time  Address         Interface
 172.16.1.21       1 FULL/ -          1w2d     172.18.1.1      Eth1/1
 172.16.1.23       1 FULL/ -          1w2d     172.18.1.5      Eth1/3
```

1/0 이 정상으로 나오는 경로도 있습니다. SSP-1 에서 NEW 리프 루프백(172.16.1.45)으로 가는 길은 NEW-SP 를 거치는 하나뿐이라 `1/0` 이 맞습니다. **ECMP 가 기대되는 곳이 어디인지 먼저 알고** 출력을 봐야 1/0 이 장애인지 정상인지 구분할 수 있습니다.

## 7. 자주 하는 실수

- **기준 대역폭을 장비마다 다르게 둠.** 한 장비만 `auto-cost reference-bandwidth`를 바꾸면 그 장비만 비용이 커져 ECMP 가 깨지고 한쪽 길만 씁니다. 바꾸려면 전부 바꿉니다.
- **1/0 을 무조건 장애로 봄.** 위 6절처럼 원래 길이 하나인 목적지도 있습니다. 구성도에서 기대값을 먼저 정합니다.
- **Anycast RP 에 고유 주소를 빼먹음.** `anycast-rp` 줄에 자기 고유 주소까지 넣어야 집합이 완성됩니다. 공유 주소(.250)만 같고 서로를 모르면 소스와 수신자가 다른 RP 에 붙었을 때 멀티캐스트가 안 이어집니다.
- **영역을 나누면 장애가 갇힌다고 믿음.** 요약 없이 나누면 Pod 안 루프백 하나가 사라질 때 그 Type-3 도 사라져 다른 Pod 까지 소식이 갑니다. SPF 를 다시 돌리지 않을 뿐입니다.

## 8. 확인 문제

<details markdown="1">
<summary>1. 2단 스파인-리프에서 리프 최대 수를 정하는 것은?</summary>

스파인의 포트 수입니다. 리프가 모든 스파인에 한 줄씩 붙으니 스파인 포트가 다 차면 더 못 붙입니다. 스파인 대수는 리프 하나의 위쪽 링크 수가 정합니다.
</details>

<details markdown="1">
<summary>2. NEW 스파인에서 OLD 리프 루프백까지 비용이 121 인 이유를 구간별로 설명해 보세요.</summary>

NEW-SP → SSP 40, SSP → OLD-SP 40 (여기까지 Area 0 안 80), OLD-SP 가 광고한 Type-3 LSA 비용 41 (리프 링크 40 + 루프백 1). 합 121 입니다. SSP-1 과 SSP-2 를 거치는 길이 모두 121 이라 ECMP 가 됩니다.
</details>

<details markdown="1">
<summary>3. VXLAN 트래픽이 언더레이 ECMP 에서 한 길로 몰리지 않는 이유는?</summary>

VTEP 이 바깥 UDP 출발지 포트를 안쪽 패킷 헤더의 해시로 정하기 때문입니다(RFC 7348 5절). 안쪽 흐름이 다르면 바깥 5-tuple 도 달라져 언더레이 장비가 흐름을 나눌 수 있습니다.
</details>

<details markdown="1">
<summary>4. 위쪽 링크가 끊겼는데 메트릭이 121 그대로인 이유는?</summary>

남은 길이 원래도 최적 경로 중 하나였기 때문입니다. OSPF 는 같은 비용의 경로 목록에서 끊긴 하나를 뺐을 뿐이고, 새로 더 긴 길을 찾은 게 아닙니다.
</details>

<details markdown="1">
<summary>5. 케이블이 뽑힌 장애와 중간 장비가 패킷을 버리는 장애는 복구 시간이 왜 다른가요?</summary>

케이블이 뽑히면 인터페이스가 내려가 OSPF 가 이웃을 바로 내립니다. 포트가 살아 있으면 hello 가 안 오는 것으로만 알 수 있어 dead 타이머(기본 40초)가 끝나야 합니다. 이 차이를 줄이는 것이 BFD 입니다.
</details>

## 참고 문서

- [RFC 7938 — Use of BGP for Routing in Large-Scale Data Centers](https://www.rfc-editor.org/rfc/rfc7938) (3.2.3 5-stage Clos, 6.1 ECMP)
- [RFC 2328 — OSPF Version 2](https://www.rfc-editor.org/rfc/rfc2328) (16.2 영역 간 경로, 16.8 Equal-cost multipath)
- [RFC 7348 — VXLAN](https://www.rfc-editor.org/rfc/rfc7348) (5절 UDP 출발지 포트)
- [RFC 4610 — Anycast-RP Using PIM](https://www.rfc-editor.org/rfc/rfc4610)
- [RFC 7761 — PIM-SM](https://www.rfc-editor.org/rfc/rfc7761)
- [RFC 3021 — 31비트 접두사 점대점 링크](https://www.rfc-editor.org/rfc/rfc3021)
- [Cisco Nexus 9000 Unicast Routing 설정 가이드 10.2(x) — OSPFv2](https://www.cisco.com/c/en/us/td/docs/dcn/nx-os/nexus9000/102x/configuration/Unicast-routing/cisco-nexus-9000-series-nx-os-unicast-routing-configuration-guide-release-102x/m_configuring_ospfv2.html) (기준 대역폭 40 Gb/s, maximum-paths 기본 8, hello 10 · dead 40)
