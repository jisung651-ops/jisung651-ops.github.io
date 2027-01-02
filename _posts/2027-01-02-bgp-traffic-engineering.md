---
date: 2027-01-02 00:27:00 +0900
order: 27
part: BGP
title: "27. BGP로 길 바꾸기: Weight, LOCAL_PREF, prepend, MED, community"
description: "나가는 길은 내가 정하고 들어오는 길은 부탁해야 합니다. 이중 회선 구성에서 다섯 가지 도구를 언제 쓰는지, 설정과 전후 출력으로 비교합니다. 남의 트래픽이 지나가지 않게 막는 필터도 넣습니다."
tags: [BGP, LOCAL_PREF, prepend, community, 이중 회선]
---

인터넷 회선을 두 개 쓰는 회사에서 가장 먼저 나오는 요구는 "평소엔 A, 죽으면 B"입니다. 설정은 몇 줄이지만 방향을 헷갈리면 반만 됩니다. 나가는 길과 들어오는 길은 따로 정해지고, 쓰는 도구도 다릅니다.

<div class="callout" markdown="1">
**이 글에서 알게 되는 것**

- 나가는 길을 바꾸는데 왜 `in`에 정책을 거나
- 라우터 한 대만 바꿀 때와 AS 전체를 바꿀 때의 도구 차이
- prepend가 안 먹히는 경우와 그때 쓰는 방법
- 우리 회사가 통신사 사이의 통로가 되지 않게 막는 법
</div>

## 1. 방향부터

![경로 방향과 트래픽 방향](/assets/img/bgp/te-direction.svg)

경로 정보와 트래픽은 **반대로** 흐릅니다. 내가 받은 경로를 보고 내가 트래픽을 보냅니다.

| 바꾸고 싶은 것 | 손댈 경로 | 정책 위치 | 도구 | 힘 |
|---|---|---|---|---|
| 나가는 길 | 받는 경로 | `in` | Weight, LOCAL_PREF | 내가 결정함 |
| 들어오는 길 | 보내는 경로 | `out` | prepend, MED, community, 더 긴 프리픽스 | 부탁하는 것. 상대가 무시할 수 있음 |

## 2. 나가는 길

토폴로지는 [26편]({% post_url 2027-01-02-bgp-best-path %})과 같습니다. AS 1의 R1이 AS 234의 R2, R4와 이어져 있습니다. 목표는 AS 234 전체가 100.100.100.1로 갈 때 **R4를 쓰게 하는 것**입니다.

### 2-1. Weight: 라우터 한 대

특정 목적지만 바꿀 때는 route-map을, 피어에게서 온 전부를 바꿀 때는 한 줄을 씁니다.

```text
! 목적지를 골라서
access-list 1 permit 33.33.33.33 0.0.0.0
route-map WEIGHT permit 10
 match ip address 1
 set weight 100
route-map WEIGHT permit 20
router bgp 1
 neighbor 10.1.14.4 route-map WEIGHT in

! 피어 전체
router bgp 234
 neighbor 4.4.4.4 weight 100
```

R2와 R3에 둘째 방법을 넣은 결과입니다.

```text
R2#sh ip bgp
      Network          Next Hop            Metric LocPrf Weight Path
 *>i 100.100.100.1/32 4.4.4.4                  0    100    100 1 i
 *                    10.1.12.1                0             0 1 i

R3#sh ip bgp
      Network          Next Hop            Metric LocPrf Weight Path
 * i 100.100.100.1/32 2.2.2.2                  0    100      0 1 i
 *>i                  4.4.4.4                  0    100    100 1 i
```

되긴 됩니다. 하지만 **라우터마다 넣어야 하고**, 한 대만 빠뜨려도 길이 갈립니다. 심하면 두 라우터가 서로에게 미루는 루프가 됩니다.

### 2-2. LOCAL_PREF: AS 전체

R4 한 곳에서만 설정합니다.

```text
! R4
access-list 1 permit 100.100.100.1 0.0.0.0
route-map LP permit 10
 match ip address 1
 set local-preference 200
route-map LP permit 20
router bgp 234
 neighbor 10.1.14.1 route-map LP in
```

```text
R4#sh ip bgp
      Network          Next Hop            Metric LocPrf Weight Path
 *>  100.100.100.1/32 10.1.14.1                0    200      0 1 i

R3#sh ip bgp
      Network          Next Hop            Metric LocPrf Weight Path
 *>i 100.100.100.1/32 4.4.4.4                  0    200      0 1 i

R2#sh ip bgp
      Network          Next Hop            Metric LocPrf Weight Path
 *>i 100.100.100.1/32 4.4.4.4                  0    200      0 1 i
 *                    10.1.12.1                0             0 1 i
```

설정은 R4에만 했는데 R2와 R3도 4.4.4.4를 씁니다. LOCAL_PREF가 iBGP로 퍼졌기 때문입니다.

**R4의 표가 한 줄로 줄어든 것**도 볼 만합니다. 정책을 넣기 전에는 R2가 준 `2.2.2.2` 줄이 있었습니다. 이제 R2의 최적 경로가 iBGP 경로(4.4.4.4)로 바뀌었고, iBGP로 배운 것은 iBGP로 안 넘기니 R2가 광고를 거뒀습니다. R4는 예비 경로를 모르는 상태가 됩니다. 장애 때 복구가 조금 늦어질 수 있는 지점이고, [30편]({% post_url 2027-01-02-bgp-convergence %})에서 해결책을 다룹니다.

<div class="callout" markdown="1">
**`route-map` 마지막 줄을 빠뜨리면**

route-map 끝에는 보이지 않는 "나머지는 모두 거부"가 있습니다. `permit 20` 한 줄이 없으면 100.100.100.1 말고는 전부 안 받게 됩니다. 운영 중에 이 줄을 빠뜨리면 그대로 장애입니다.
</div>

## 3. 들어오는 길

### 3-1. AS_PATH prepend

이번에는 R1이 정합니다. "AS 234는 R2 쪽으로 들어와 달라"를 표현하려면 **싫은 쪽(R4)에 보내는 경로를 나쁘게** 만듭니다.

```text
! R1
access-list 1 permit 100.100.100.1 0.0.0.0
route-map ASPATH permit 10
 match ip address 1
 set as-path prepend 1 1 1 1 1
route-map ASPATH permit 20
router bgp 1
 neighbor 10.1.14.4 route-map ASPATH out
```

```text
R4#sh ip bgp
      Network          Next Hop            Metric LocPrf Weight Path
 *>i 100.100.100.1/32 2.2.2.2                  0    100      0 1 i
 *                    10.1.14.1                0             0 1 1 1 1 1 1 i

R2#sh ip bgp
      Network          Next Hop            Metric LocPrf Weight Path
 *>  100.100.100.1/32 10.1.12.1                0             0 1 i
```

다섯 개를 붙였는데 1이 여섯 개입니다. 원래 붙는 하나에 다섯을 더한 것입니다. R4는 바로 옆에 R1이 있는데도 R2를 거쳐 갑니다.

**반드시 자기 ASN을 붙입니다.** 남의 번호를 넣으면 그 AS가 루프로 보고 버립니다. 보통 2~3개면 충분합니다.

prepend의 한계는 비교 순서에 있습니다. 상대가 고객 경로에 LOCAL_PREF를 높게 주면, AS_PATH가 아무리 길어도 보지 않습니다. 통신사는 돈을 내는 고객의 경로에 높은 값을 주는 일이 흔합니다.

### 3-2. MED

같은 통신사와 회선이 두 개일 때 맞는 도구입니다. 아래는 설정 예시입니다.

```text
route-map MED-PRIMARY permit 10
 set metric 10
route-map MED-BACKUP permit 10
 set metric 100
router bgp 65001
 neighbor 192.0.2.1 route-map MED-PRIMARY out
 neighbor 198.51.100.1 route-map MED-BACKUP out
```

통신사가 서로 다르면 비교하지 않으니 소용이 없습니다. 같은 통신사라도 받은 MED를 무시하거나 0으로 바꾸는 곳이 있으니 먼저 물어봅니다.

### 3-3. Community: 태그로 부탁하기

Community는 경로에 꼬리표처럼 붙이는 32비트 태그입니다. 값 자체는 아무 일도 하지 않습니다. 받는 쪽이 "이 태그면 이렇게 하겠다"고 정해 둔 약속대로 움직입니다.

| 종류 | 크기 | 형식 | 쓰는 곳 |
|---|---|---|---|
| Standard | 4바이트 | `65001:100` | 통신사 정책 부탁, 내부 분류 |
| Extended | 8바이트 | `종류:값:값` | VPN과 EVPN의 RT, UCMP |
| Large | 12바이트 | `4바이트 AS:값:값` | 4바이트 ASN을 쓰는 곳 |

어느 장비나 같은 뜻으로 아는 값도 있습니다.

| 이름 | 값 | 뜻 |
|---|---|---|
| NO_EXPORT | 65535:65281 | 이 AS 밖으로 내보내지 말 것 |
| NO_ADVERTISE | 65535:65282 | 누구에게도 넘기지 말 것 |
| NO_EXPORT_SUBCONFED | 65535:65283 | Sub-AS 밖으로도 내보내지 말 것 |
| BLACKHOLE | 65535:666 | 이 목적지로 가는 트래픽을 버려 달라 (RFC 7999) |
| GRACEFUL_SHUTDOWN | 65535:0 | 곧 점검하니 다른 길로 가 달라 (RFC 8326) |

통신사들은 고객용 community 목록을 공개하곤 합니다. 예를 들어 "이 값을 붙이면 우리가 LOCAL_PREF를 80으로 낮추겠다" 같은 약속입니다. prepend와 달리 **상대의 2단계를 직접 움직이므로** 훨씬 확실합니다. 설정 예시입니다.

```text
ip bgp-community new-format
route-map TO-ISP2 permit 10
 set community 64500:80
router bgp 65001
 neighbor 198.51.100.1 send-community
 neighbor 198.51.100.1 route-map TO-ISP2 out
```

IOS는 **`send-community`를 안 넣으면 태그를 떼고 보냅니다.** 설정했는데 상대가 못 봤다고 하면 가장 먼저 볼 곳입니다. EVPN에서도 같은 이유로 `send-community extended`가 빠지면 RT가 사라져 경로가 VRF에 안 들어갑니다.

### 3-4. 더 긴 프리픽스

라우팅 테이블은 가장 긴 프리픽스를 먼저 봅니다. BGP의 경로 비교보다 앞서는 규칙이라, 상대가 이 프리픽스를 받아 주기만 하면 LOCAL_PREF보다도 먼저 적용됩니다. 물론 상대가 필터로 안 받을 수는 있습니다(IPv4에서는 보통 /24보다 긴 것을 거릅니다).

| 회선 | 광고 |
|---|---|
| ISP 1 | 198.18.0.0/23 + **198.18.0.0/24** |
| ISP 2 | 198.18.0.0/23 + **198.18.1.0/24** |

절반씩 나눠 받고, 한쪽이 끊기면 /23이 남아 다른 쪽으로 모입니다. 대신 전 세계 표에 줄이 늘어납니다. IPv4에서 /24보다 긴 것은 대부분 받아 주지 않습니다.

## 4. 남의 통로가 되지 않기

회선이 두 개면 꼭 막아야 할 일이 있습니다. ISP 1에서 받은 경로를 ISP 2에 그대로 광고하면, 두 통신사가 우리 회선을 지나 서로 통신하게 됩니다. BGP는 기본적으로 최적 경로를 피어에게 넘기므로 **아무것도 안 하면 이렇게 됩니다.**

내가 만든 경로만 내보내면 됩니다. AS_PATH가 비어 있는 것이 내 경로입니다.

```text
ip as-path access-list 1 permit ^$
router bgp 65001
 neighbor 192.0.2.1 filter-list 1 out
 neighbor 198.51.100.1 filter-list 1 out
```

자주 쓰는 정규식은 몇 개 안 됩니다.

| 식 | 뜻 |
|---|---|
| `^$` | 내가 만든 경로 |
| `^100$` | AS 100이 만들어 직접 준 경로 |
| `^100_` | AS 100이 준 모든 경로 |
| `_200$` | AS 200이 처음 만든 경로 |
| `_300_` | AS 300을 지나온 경로 |

여기에 내 대역만 허용하는 prefix-list를 하나 더 겹치는 편이 안전합니다. [29편]({% post_url 2027-01-02-bgp-route-security %})에서 이어집니다.

## 5. 설계: 주 회선과 예비 회선

| 방향 | 주 회선 (ISP 1) | 예비 회선 (ISP 2) |
|---|---|---|
| 나가는 길 | 받은 경로에 LP 200 | LP 100 (기본값) |
| 들어오는 길 | 그대로 광고 | 내 ASN을 3번 더 붙여 광고 |
| 통로 방지 | `^$`만 내보냄 | `^$`만 내보냄 |

두 회선을 다 쓰고 싶으면 목적지를 나눕니다. "포털 A는 ISP 1, 포털 B는 ISP 2, 나머지는 둘 다"라면 해당 대역에만 LOCAL_PREF를 줍니다.

나가는 길과 들어오는 길이 다르면 **방화벽**이 문제가 됩니다. 나갈 때 지난 방화벽과 돌아올 때 지난 방화벽이 다르면 연결 정보가 없어 버립니다. 회선마다 방화벽이 따로 있다면 두 방향을 꼭 맞춥니다.

## 6. 적용하고 확인하기

> `< >` 안은 내 환경에 맞는 값으로 바꿔 넣습니다. 예: `<피어 IP>` → `10.0.0.2` (상대 라우터의 BGP 주소)

1. 바꾸기 전 `show ip bgp`와 `traceroute`를 저장한다.
2. 정책을 넣고 `clear ip bgp <피어 IP> soft in` 또는 `soft out`을 친다.
3. `show ip bgp neighbors <피어 IP> advertised-routes`로 실제로 나간 것을 본다.
4. 들어오는 길은 내 장비에서 안 보인다. 외부의 looking glass나 상대에게 확인한다.
5. 주 회선을 실제로 끊어 예비로 넘어가는지 본다. 되돌아오는 것까지 본다.

## 확인 문제

<details markdown="1">
<summary>1. 나가는 트래픽을 ISP 1로 모으려고 ISP 1에 prepend를 걸었습니다. 어떻게 되나요?</summary>

나가는 길은 그대로이고, 들어오는 트래픽만 ISP 1을 피하게 됩니다. 의도와 반대입니다. 나가는 길은 받는 경로의 LOCAL_PREF로 바꿉니다.
</details>

<details markdown="1">
<summary>2. 통신사가 서로 다른 두 회선에 MED 10과 100을 줬습니다. 효과가 있나요?</summary>

거의 없습니다. 두 통신사는 각자 자기 경로 하나만 받고, 제3의 AS는 서로 다른 피어 AS의 MED를 비교하지 않습니다. MED가 다음 AS로 넘어가지도 않습니다.
</details>

<details markdown="1">
<summary>3. community를 붙였는데 상대 표에 안 보입니다. 가장 먼저 볼 곳은?</summary>

`neighbor <피어 IP> send-community`입니다. IOS 기본값은 보내지 않음입니다.
</details>

<details markdown="1">
<summary>4. R4에 LOCAL_PREF 200을 넣은 뒤 R4의 표에서 R2가 준 줄이 사라졌습니다. 고장인가요?</summary>

정상입니다. R2의 최적 경로가 iBGP 경로로 바뀌어 더 이상 R4에게 넘길 것이 없습니다.
</details>

## 참고 문서

- [RFC 4271 — BGP-4](https://www.rfc-editor.org/rfc/rfc4271) (5.1.4 MED, 5.1.5 LOCAL_PREF)
- [RFC 1997 — BGP Communities](https://www.rfc-editor.org/rfc/rfc1997) · [RFC 4360 — 확장 Community](https://www.rfc-editor.org/rfc/rfc4360) · [RFC 8092 — 대형 Community](https://www.rfc-editor.org/rfc/rfc8092)
- [RFC 7999 — BLACKHOLE](https://www.rfc-editor.org/rfc/rfc7999) · [RFC 8326 — Graceful Shutdown](https://www.rfc-editor.org/rfc/rfc8326)
