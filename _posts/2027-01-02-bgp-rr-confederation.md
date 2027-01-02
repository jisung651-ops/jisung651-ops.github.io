---
date: 2027-01-02 00:25:00 +0900
order: 25
part: BGP
title: "25. 루트 리플렉터와 컨페더레이션: 풀 메시를 줄이는 두 방법"
description: "루트 리플렉터의 반사 규칙 세 가지를 라우터 8대 출력으로 확인하고, Originator ID와 Cluster List가 루프를 막는 방법, RR 이중화와 경로가 숨는 문제, AS를 쪼개는 컨페더레이션까지 정리합니다."
tags: [BGP, Route Reflector, Confederation, iBGP]
---

[24편]({% post_url 2027-01-02-ibgp-rules %})에서 iBGP는 모두가 서로 맺어야 한다고 했습니다. 100대면 세션이 4,950개입니다. 라우터를 한 대 늘릴 때마다 나머지 전부를 고쳐야 합니다. 이 문제를 푸는 표준이 두 개 있습니다.

<div class="callout" markdown="1">
**이 글에서 알게 되는 것**

- 루트 리플렉터(RR)는 누구에게 받은 경로를 누구에게 넘기나
- 규칙을 어기는데도 루프가 안 생기는 이유는 무엇인가
- RR을 두면 생기는 새 문제와 이중화 방법
- 컨페더레이션은 언제 쓰나
</div>

## 1. 루트 리플렉터

### 1-1. 반사 규칙

"iBGP로 받은 것은 iBGP로 안 넘긴다"를 정해진 라우터에게만 풀어 줍니다. 그 라우터가 RR이고, RR이 경로를 대신 넘겨 주는 상대가 클라이언트입니다.

![루트 리플렉터의 반사 규칙](/assets/img/bgp/rr-rules.svg)

| 받은 곳 | 클라이언트에게 | 일반 iBGP 피어에게 | eBGP 피어에게 |
|---|---|---|---|
| eBGP 피어 | 보냄 | 보냄 | 보냄 |
| 클라이언트 | 보냄 | 보냄 | 보냄 |
| 일반 iBGP 피어 | 보냄 | **안 보냄** | 보냄 |

막히는 칸은 하나뿐입니다. 일반 피어끼리는 여전히 서로 직접 맺어야 합니다.

설정은 RR에만 들어갑니다. 클라이언트는 자기가 클라이언트인지 모릅니다.

```text
router bgp 2
 neighbor 1.1.1.1 remote-as 2
 neighbor 1.1.1.1 update-source Loopback0
 neighbor 1.1.1.1 route-reflector-client
```

### 1-2. 출력으로 확인하기

R2가 RR, R1 · R3 · R5가 클라이언트, R7 · R8이 일반 피어입니다. R5는 55.55.55.55, R7은 77.77.77.77, R8은 88.88.88.88을 광고합니다.

클라이언트 R5의 표입니다.

```text
R5#sh ip bgp
      Network          Next Hop            Metric LocPrf Weight Path
 *>i 4.4.4.4/32       1.1.1.1                  0    100      0 1 i
 *>i 6.6.6.6/32       3.3.3.3                  0    100      0 3 i
 *>  55.55.55.55/32   0.0.0.0                  0         32768 i
 *>i 77.77.77.77/32   7.7.7.7                  0    100      0 i
 *>i 88.88.88.88/32   8.8.8.8                  0    100      0 i
```

일반 피어 R7의 표입니다.

```text
R7#sh ip bgp
      Network          Next Hop            Metric LocPrf Weight Path
 *>i 4.4.4.4/32       1.1.1.1                  0    100      0 1 i
 *>i 6.6.6.6/32       3.3.3.3                  0    100      0 3 i
 *>i 55.55.55.55/32   5.5.5.5                  0    100      0 i
 *>  77.77.77.77/32   0.0.0.0                  0         32768 i
```

R7에는 88.88.88.88이 없습니다. R8도 일반 피어라 RR이 넘기지 않은 것입니다. R8의 표에도 77.77.77.77이 없습니다. 위 표의 "안 보냄" 칸이 이것입니다.

next-hop(다음 홉)도 눈여겨봅니다. R5에서 본 77.77.77.77의 next-hop은 RR(2.2.2.2)이 아니라 7.7.7.7입니다. **RR은 경로만 전달하고 트래픽은 지나가지 않아도 됩니다.** 그래서 next-hop을 바꾸지 않습니다.

### 1-3. 루프는 어떻게 막나

규칙을 풀었으니 루프를 막을 다른 방법이 필요합니다. RR은 반사할 때 속성 두 개를 붙입니다.

```text
R1#sh ip bgp 6.6.6.6
BGP routing table entry for 6.6.6.6/32, version 3
  3
    3.3.3.3 (metric 21) from 2.2.2.2 (2.2.2.2)
      Origin IGP, metric 0, localpref 100, valid, internal, best
      Originator: 3.3.3.3, Cluster list: 2.2.2.2
```

| 속성 | 내용 | 버리는 조건 |
|---|---|---|
| Originator ID | AS 안에서 이 경로를 처음 넣은 라우터의 ID | 내 라우터 ID와 같으면 |
| Cluster List | 지나온 RR의 클러스터 ID 목록 | 내 클러스터 ID가 있으면 (RR만 검사) |

eBGP의 AS_PATH를 AS 안에서 흉내 낸 것으로 보면 됩니다. 출력 한 줄로 경로의 이력이 다 보입니다. `3.3.3.3`이 넣었고, `2.2.2.2`가 반사했고, next-hop은 `3.3.3.3`입니다.

### 1-4. RR 이중화

RR이 하나면 그 한 대가 죽을 때 AS 전체가 경로를 잃습니다. 보통 두 대를 두고, 클라이언트는 둘 다와 맺습니다. 클러스터 ID를 어떻게 줄지는 선택입니다.

| | 같은 클러스터 ID | 다른 클러스터 ID |
|---|---|---|
| RR끼리 서로 반사한 경로 | 버림 | 받음 |
| 메모리 | 적음 | 더 씀 |
| 클라이언트가 RR 하나와만 이어져 있을 때 | 다른 RR 쪽에서 그 경로를 못 배울 수 있음 | 배움 |

예전 자료는 같은 ID를 권하는 경우가 많습니다. 요즘은 메모리보다 경로를 잃지 않는 쪽이 중요해서 다르게 두는 설계가 흔합니다. 따로 안 넣으면 라우터 ID가 클러스터 ID가 되니 자연히 달라집니다.

이 블로그의 부산 패브릭도 기본값을 그대로 썼습니다. 리프에서 보면 스파인 두 대가 각각 반사한 것이 보입니다.

```text
 * >Ec    RD: 2:10310 mac-ip 0050.7966.680b
                                 172.17.2.200          2000    100     0       65001 i Or-ID: 172.16.2.61 C-LST: 172.16.2.21
 *  ec    RD: 2:10310 mac-ip 0050.7966.680b
                                 172.17.2.200          2000    100     0       65001 i Or-ID: 172.16.2.61 C-LST: 172.16.2.22
```

만든 장비(Or-ID)는 같고 반사한 스파인(C-LST)만 다릅니다.

### 1-5. RR이 만드는 새 문제: 경로가 숨는다

RR도 BGP 라우터라 **자기가 고른 최적 경로 하나만** 넘깁니다. 출구가 두 개인 AS에서 이런 일이 생깁니다.

| 문제 | 내용 | 해결 |
|---|---|---|
| 먼 출구로 감 | RR이 자기 위치에서 가까운 출구를 고르고, 멀리 있는 클라이언트도 그걸 받음 | RR을 출구 가까이 둠, 최적 경로를 클라이언트 위치로 계산 (ORR, RFC 9107) |
| 부하분산이 안 됨 | 출구 두 개 가운데 하나만 보임 | Add-Path (RFC 7911) |
| 장애 때 느림 | 예비 경로를 미리 모름 | Add-Path, 다른 클러스터 ID의 RR 두 대 |

[28편]({% post_url 2027-01-02-bgp-load-balancing %})에서 Add-Path를 다시 다룹니다.

## 2. 컨페더레이션

### 2-1. AS를 작게 쪼갠다

RR이 규칙을 풀었다면, 컨페더레이션은 AS를 여러 개의 작은 AS(Sub-AS)로 나눕니다. 나눈 사이는 eBGP처럼 맺으니 "iBGP로 안 넘긴다"는 규칙에 안 걸립니다. 밖에서는 여전히 AS 하나로 보입니다.

![컨페더레이션 구조](/assets/img/bgp/confederation.svg)

Sub-AS 사이는 eBGP와 iBGP를 반씩 섞은 모습입니다.

| 항목 | 일반 eBGP | Sub-AS 사이 | iBGP |
|---|---|---|---|
| AS_PATH | 내 ASN 추가 | Sub-AS 번호를 괄호로 추가 | 그대로 |
| NEXT_HOP | 바꿈 | **그대로** | 그대로 |
| LOCAL_PREF | 안 보냄 | **보냄** | 보냄 |
| MED | 그 AS까지만 | **보냄** | 보냄 |

### 2-2. 설정과 출력

AS 2를 24(R2 · R4)와 35(R3 · R5)로 나눴습니다. R1은 바깥 AS 1입니다.

```text
! R2
router bgp 24
 bgp confederation identifier 2
 bgp confederation peers 35
 neighbor 192.168.12.1 remote-as 1
 neighbor 4.4.4.4 remote-as 24
 neighbor 4.4.4.4 update-source Loopback0
 neighbor 3.3.3.3 remote-as 35
 neighbor 3.3.3.3 ebgp-multihop 2
 neighbor 3.3.3.3 update-source Loopback0
```

| 줄 | 뜻 |
|---|---|
| `router bgp 24` | 진짜 내 번호는 Sub-AS 번호 |
| `confederation identifier 2` | 밖에는 2라고 말함 |
| `confederation peers 35` | 35는 남이 아니라 같은 연합. 빠지면 일반 eBGP로 취급 |
| `ebgp-multihop 2` | 루프백으로 맺으니 직접 연결 검사를 풂 |

R1은 R2를 `remote-as 2`로 지정합니다. 24라는 번호는 밖에 안 나갑니다.

R5가 광고한 55.55.55.55를 안과 밖에서 보면 차이가 드러납니다.

```text
R2#sh ip bgp
      Network          Next Hop            Metric LocPrf Weight Path
 *>  11.11.11.11/32   192.168.12.1             0             0 1 i
 *>  55.55.55.55/32   5.5.5.5                  0    100      0 (35) i

R1#sh ip bgp
      Network          Next Hop            Metric LocPrf Weight Path
 *>  11.11.11.11/32   0.0.0.0                  0         32768 i
 *>  55.55.55.55/32   192.168.12.2                           0 2 i
```

| 보는 곳 | Path | 뜻 |
|---|---|---|
| R2 (연합 안) | `(35)` | 괄호 = Sub-AS. 루프 검사에는 쓰고 AS_PATH 길이에는 안 셈 |
| R1 (연합 밖) | `2` | 괄호가 지워지고 대표 번호만 남음 |

R2의 둘째 줄에서 next-hop이 5.5.5.5, LocPrf가 100인 것도 봅니다. Sub-AS를 넘었는데도 iBGP처럼 그대로입니다.

그래서 [24편]({% post_url 2027-01-02-ibgp-rules %})의 next-hop 문제가 **여기서도 똑같이** 생깁니다. R1의 11.11.11.11이 안쪽으로 들어갈 때 next-hop은 192.168.12.1이고, 안쪽은 이 주소를 모릅니다. R2에서 양쪽 모두에 `next-hop-self`를 넣어야 통신이 됩니다.

```text
router bgp 24
 neighbor 3.3.3.3 next-hop-self
 neighbor 4.4.4.4 next-hop-self
```

<div class="callout" markdown="1">
**경로 선택에서 헷갈리기 쉬운 점**

Sub-AS 사이에서 배운 경로는 이름에 eBGP가 들어가지만, "eBGP를 iBGP보다 먼저" 단계에서는 **내부 경로로 봅니다**(RFC 5065 5.3). 진짜 바깥에서 온 경로만 이 단계에서 이깁니다.
</div>

## 3. 설계 판단

| | 풀 메시 | 루트 리플렉터 | 컨페더레이션 |
|---|---|---|---|
| 맞는 규모 | 10대 안팎 | 대부분 | 아주 큰 망, 합병 |
| 바꿀 장비 | 전부 | RR만 | 전부 (`router bgp` 번호부터) |
| 경로 숨는 문제 | 없음 | 있음 | 있음 |
| 안쪽 정책 나누기 | 안 됨 | 안 됨 | Sub-AS마다 가능 |
| 어려움 | 쉬움 | 쉬움 | 어려움 |

거의 모든 경우 RR입니다. 컨페더레이션이 빛나는 곳은 회사 둘이 합칠 때입니다. 각자 쓰던 구조를 Sub-AS로 남겨 두고 밖에서만 하나로 보이게 할 수 있습니다. 둘을 섞어 Sub-AS 안에 RR을 두는 것도 됩니다.

EVPN 패브릭에서는 보통 스파인이 RR을 맡습니다. 모든 리프가 이미 스파인에 이어져 있고, 스파인 수는 적기 때문입니다.

## 4. 자주 하는 실수

- **클라이언트 쪽에 `route-reflector-client`를 넣음.** RR에서 상대를 지정하는 명령입니다.
- **RR에서 next-hop까지 바꿔 버림.** next-hop을 바꾸는 것은 경계 라우터가 할 일입니다. IOS의 `next-hop-self`는 반사하는 경로를 건드리지 않지만, `next-hop-self all`을 넣으면 그것까지 RR로 바뀌어 트래픽이 모두 RR로 몰립니다. 다른 벤더는 `next-hop-self`만으로 바뀌기도 하니 문서를 확인합니다.
- **RR과 클라이언트 연결이 실제 회선과 다름.** 반사 경로와 실제 경로가 엇갈리면 루프가 생길 수 있습니다. RR 배치는 물리 구조를 따라갑니다.
- **`confederation peers`를 한쪽만 넣음.** Sub-AS 경계 라우터 모두에 필요합니다.

## 확인 문제

<details markdown="1">
<summary>1. 일반 피어 R7이 보낸 경로를 RR은 누구에게 넘기나요?</summary>

클라이언트와 eBGP 피어에게 넘깁니다. 다른 일반 피어(R8)에게는 안 넘깁니다.
</details>

<details markdown="1">
<summary>2. AS 안에서 본 Path가 `(24 35) 7 i`입니다. AS_PATH 길이는 얼마로 계산되나요?</summary>

1입니다. 괄호 안은 길이에 넣지 않습니다.
</details>

<details markdown="1">
<summary>3. `Originator: 3.3.3.3, Cluster list: 2.2.2.2`인 경로를 3.3.3.3이 받으면?</summary>

버립니다. 자기가 넣은 경로가 RR을 돌아 되돌아온 것입니다.
</details>

## 참고 문서

- [RFC 4456 — BGP Route Reflection](https://www.rfc-editor.org/rfc/rfc4456) (6 동작, 7 이중화, 8 루프 방지)
- [RFC 5065 — AS Confederations](https://www.rfc-editor.org/rfc/rfc5065) (4 AS_PATH 처리, 5.3 경로 선택)
- [RFC 9107 — Optimal Route Reflection](https://www.rfc-editor.org/rfc/rfc9107)
- [RFC 7911 — Add-Path](https://www.rfc-editor.org/rfc/rfc7911)
