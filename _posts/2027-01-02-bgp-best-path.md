---
date: 2027-01-02 00:26:00 +0900
order: 26
part: BGP
title: "26. BGP 속성과 최적 경로 선택: 위에서부터 하나씩 비교한다"
description: "BGP 속성을 네 종류로 나누고, 최적 경로를 고르는 순서를 Cisco와 표준으로 비교합니다. Weight, LOCAL_PREF, AS_PATH, eBGP 우선 단계가 실제로 갈리는 show ip bgp 출력을 읽습니다."
tags: [BGP, 최적 경로, LOCAL_PREF, AS_PATH, MED]
---

같은 목적지로 가는 길이 두 개면 BGP는 표를 위에서부터 읽습니다. 첫 줄에서 승부가 나면 나머지는 보지 않습니다. 점수를 더하는 방식이 아닙니다. 그래서 MED를 아무리 손봐도 LOCAL_PREF가 다르면 아무 일도 일어나지 않습니다.

<div class="callout" markdown="1">
**이 글에서 알게 되는 것**

- 속성마다 어디까지 전달되나
- 경로를 고르는 순서와 각 단계가 묻는 것
- `show ip bgp`에서 어느 단계가 승부를 냈는지 찾는 법
- MED가 생각처럼 안 움직이는 이유
</div>

## 1. 속성의 네 종류

모르는 속성을 받았을 때 어떻게 하느냐로 나눕니다.

| 종류 | 모르는 장비는 | 속성 |
|---|---|---|
| Well-known mandatory | 모를 수 없음. 늘 있어야 함 | ORIGIN, AS_PATH, NEXT_HOP |
| Well-known discretionary | 모를 수 없음. 없어도 됨 | LOCAL_PREF, ATOMIC_AGGREGATE |
| Optional transitive | 몰라도 그대로 넘김 | AGGREGATOR, COMMUNITY, 확장 · 대형 COMMUNITY |
| Optional non-transitive | 모르면 버림 | MED, ORIGINATOR_ID, CLUSTER_LIST, MP_REACH_NLRI |

MP_REACH_NLRI가 마지막 칸에 있다는 점이 중요합니다. 새 address-family(주소 체계)를 모르는 장비는 그 부분만 무시하고 나머지는 계속 씁니다. BGP가 30년 넘게 버전 4로 남아 있는 비결입니다.

자주 쓰는 속성은 전달 범위를 함께 외웁니다.

| 속성 | 좋은 값 | 전달 범위 | 기본값 (Cisco) |
|---|---|---|---|
| Weight | 큰 값 | 이 라우터 안에서만 (속성이 아니라 장비 설정값) | 받은 경로 0, 내가 만든 경로 32768 |
| LOCAL_PREF | 큰 값 | AS 안 전체 | 100 |
| AS_PATH | 짧은 쪽 | 모든 AS | - |
| ORIGIN | `i` < `e` < `?` | 모든 AS | `network`는 i, 재분배는 ? |
| MED | 작은 값 | 바로 옆 AS까지 | 없으면 0으로 봄 |
| NEXT_HOP | 갈 수 있어야 함 | eBGP에서 바뀜 | - |

## 2. 고르는 순서

![BGP 최적 경로 선택 순서](/assets/img/bgp/best-path.svg)

| 단계 | 비교 | 이기는 쪽 | 표준(RFC 4271) |
|---|---|---|---|
| 0 | next-hop에 갈 수 있나 | 못 가면 후보에서 빠짐 | 있음 |
| 1 | Weight | 큰 값 | 없음, Cisco 계열 |
| 2 | LOCAL_PREF | 큰 값 | 있음 |
| 3 | 내가 만든 경로 | 먼저 | 없음 |
| 4 | AS_PATH 길이 | 짧은 쪽 | 있음 |
| 5 | ORIGIN | 낮은 값 | 있음 |
| 6 | MED | 작은 값 (같은 피어 AS끼리만) | 있음 |
| 7 | eBGP와 iBGP | eBGP | 있음 |
| 8 | next-hop까지의 IGP 비용 | 작은 값 | 있음 |
| 9 | 먼저 배운 eBGP 경로 | 오래된 쪽 | 없음 |
| 10 | 라우터 ID | 작은 값 | 있음 |
| 11 | Cluster List 길이, 피어 주소 | 짧은 쪽, 작은 값 | 피어 주소만 |

AIGP를 쓰면 3과 4 사이에 한 단계가 더 들어갑니다(RFC 7311). 8단계까지 모두 같으면 [28편]({% post_url 2027-01-02-bgp-load-balancing %})의 부하분산 후보가 됩니다.

외울 때는 세 덩어리로 묶으면 편합니다.

1. **정책(1~6)**: 사람이 정한 값
2. **구조(7~8)**: 가까운 출구로 빨리 내보냄
3. **승부 내기(9~11)**: 무엇이든 하나를 고르기 위한 규칙

## 3. 출력으로 어느 단계인지 찾기

AS 1에는 R1 하나, AS 234에는 R2 · R3 · R4가 있습니다. R1은 R2와 R4 두 곳에 eBGP로 이어져 있고 100.100.100.1/32를 광고합니다.

### 3-1. 아무 정책도 없을 때: 7단계

```text
R2#sh ip bgp
      Network          Next Hop            Metric LocPrf Weight Path
 * i 100.100.100.1/32 4.4.4.4                  0    100      0 1 i
 *>                   10.1.12.1                0             0 1 i
```

위에서부터 봅니다.

| 단계 | 4.4.4.4 (iBGP) | 10.1.12.1 (eBGP) | 결과 |
|---|---|---|---|
| Weight | 0 | 0 | 같음 |
| LOCAL_PREF | 100 | 빈칸 = 100으로 봄 | 같음 |
| AS_PATH | `1` | `1` | 같음 |
| ORIGIN | i | i | 같음 |
| MED | 0 | 0 | 같음 |
| eBGP · iBGP | iBGP | **eBGP** | 여기서 결정 |

R4도 똑같이 자기 eBGP 경로를 씁니다.

```text
R4#sh ip bgp
      Network          Next Hop            Metric LocPrf Weight Path
 *>  100.100.100.1/32 10.1.14.1                0             0 1 i
 * i                  2.2.2.2                  0    100      0 1 i
```

각자 가장 가까운 출구로 내보내는 이 모습을 **hot potato**라고 합니다. 뜨거운 감자를 빨리 옆으로 넘기는 것입니다.

LocPrf가 eBGP 줄에서 비어 있는 것은 eBGP로는 LOCAL_PREF가 오지 않기 때문입니다. 비교할 때는 기본값 100으로 봅니다.

### 3-2. 6단계까지 모두 같고 둘 다 eBGP일 때

반대로 R1에서 33.33.33.33/32를 보면 두 줄 모두 eBGP입니다.

```text
R1#sh ip bgp
      Network          Next Hop            Metric LocPrf Weight Path
 *   33.33.33.33/32   10.1.14.4                              0 234 i
 *>                   10.1.12.2                              0 234 i
```

Weight, AS_PATH, ORIGIN이 모두 같습니다. 직접 연결된 피어라 IGP 비용도 같습니다. 그러면 9단계(먼저 배운 것)나 10단계(라우터 ID)에서 정해집니다. 이 출력만으로는 둘 중 무엇인지 알 수 없고, `show ip bgp 33.33.33.33`으로 자세히 봐야 합니다.

9단계가 있는 이유는 안정성입니다. 새 경로가 왔다고 매번 갈아타면 흔들리는 피어 하나가 전체를 흔듭니다. 대신 재부팅 순서에 따라 결과가 달라질 수 있습니다. 늘 같은 결과를 원하면 `bgp bestpath compare-routerid`를 씁니다.

### 3-3. 1단계 Weight로 뒤집기

```text
R1#sh ip bgp
      Network          Next Hop            Metric LocPrf Weight Path
 *>  33.33.33.33/32   10.1.14.4                            100 234 i
 *                    10.1.12.2                              0 234 i
```

첫 단계에서 100 대 0으로 끝났습니다. 아래 단계는 보지 않습니다.

### 3-4. 2단계 LOCAL_PREF

```text
R2#sh ip bgp
      Network          Next Hop            Metric LocPrf Weight Path
 *>i 100.100.100.1/32 4.4.4.4                  0    200      0 1 i
 *                    10.1.12.1                0             0 1 i
```

3-1에서는 eBGP가 이겼습니다. 이번에는 같은 두 줄인데 iBGP가 이깁니다. 2단계에서 200 대 100으로 끝나 7단계까지 가지 않았습니다.

### 3-5. 4단계 AS_PATH

```text
R4#sh ip bgp
      Network          Next Hop            Metric LocPrf Weight Path
 *>i 100.100.100.1/32 2.2.2.2                  0    100      0 1 i
 *                    10.1.14.1                0             0 1 1 1 1 1 1 i
```

길이 1 대 6입니다. 역시 7단계의 eBGP 우선보다 앞에서 결정됐습니다. 이 값들을 어떻게 넣었는지는 [27편]({% post_url 2027-01-02-bgp-traffic-engineering %})에서 다룹니다.

## 4. MED가 까다로운 이유

MED는 "우리 쪽으로 들어올 때 이 문을 써 달라"고 옆 AS에 알리는 값입니다. 그런데 조건이 붙습니다.

| 조건 | 내용 | 바꾸는 명령 (IOS) |
|---|---|---|
| 같은 피어 AS끼리만 비교 | KT가 준 50과 SKB가 준 10은 비교하지 않음 | `bgp always-compare-med` |
| 값이 없으면 0 | 안 적은 쪽이 이김 | `bgp bestpath med missing-as-worst` |
| 비교 순서에 따라 결과가 달라짐 | 경로 세 개 이상에서 도착 순서가 영향을 줌 | `bgp deterministic-med` |

셋째가 가장 골치 아픕니다. 경로가 A, B, C일 때 MED는 일부끼리만 비교되므로 "A가 B를, B가 C를, C가 A를 이기는" 상황이 생길 수 있습니다. RR과 만나면 경로가 끝없이 바뀌는 일도 있습니다(RFC 3345). MED를 쓴다면 `deterministic-med`는 AS 안 모든 라우터에 켜는 것이 원칙입니다.

다중 사이트 패브릭의 EVPN에서도 MED 값이 보입니다. 부산 리프의 출력입니다.

```text
          Network                Next Hop              Metric  LocPref Weight  Path
 * >Ec    RD: 2:10310 mac-ip 0050.7966.680b
                                 172.17.2.200          2000    100     0       65001 i Or-ID: 172.16.2.61 C-LST: 172.16.2.21
```

이 구간에서 보더 게이트웨이를 거친 경로는 Metric이 2000이었습니다. 숫자가 이상해 보여도 오류가 아닙니다.

## 5. 확인 순서

> `< >` 안은 내 환경에 맞는 값으로 바꿔 넣습니다. 예: `<목적지>` → `8.8.8.8` (경로를 확인할 주소)

1. `show ip bgp <목적지>`로 경로 전부를 본다. 표 형식보다 한 경로씩 나온 쪽이 읽기 쉽다.
2. next-hop(다음 홉)마다 `(metric N)`이 있는지 본다. `inaccessible`이면 0단계 탈락이다.
3. 위 표의 순서대로 두 경로를 나란히 놓고 처음 다른 값을 찾는다.
4. 장비와 버전에 따라 떨어진 이유를 직접 보여 주기도 한다. NX-OS와 EOS의 자세한 출력을 먼저 본다.

## 6. 자주 하는 실수

- **MED를 바꿨는데 그대로다.** 앞 단계가 이미 결정했거나, 피어 AS가 서로 다릅니다.
- **Weight를 한 대에만 넣고 AS 전체가 바뀌길 기대한다.** Weight는 그 라우터 밖으로 안 나갑니다.
- **LOCAL_PREF를 eBGP 피어에게 보낸다.** 전달되지 않습니다. 상대 AS의 선택은 community나 prepend로 부탁합니다.
- **정책이 없는 상태를 확인하지 않는다.** 바꾸기 전 표를 저장해 두지 않으면 무엇이 바뀌었는지 알 수 없습니다.

## 확인 문제

<details markdown="1">
<summary>1. 경로 A는 LOCAL_PREF 150에 AS_PATH 5개, B는 LOCAL_PREF 100에 AS_PATH 1개입니다. 무엇이 이기나요?</summary>

A입니다. LOCAL_PREF가 먼저라 AS_PATH는 비교하지 않습니다.
</details>

<details markdown="1">
<summary>2. 경로 A는 AS 100에서 MED 10, B는 AS 200에서 MED 5로 왔습니다. 나머지는 같습니다. B가 이기나요?</summary>

MED로는 정해지지 않습니다. 피어 AS가 달라 비교하지 않고 다음 단계로 넘어갑니다. `always-compare-med`를 켰다면 B입니다.
</details>

<details markdown="1">
<summary>3. Path가 `(65010 65020) 300 i`인 경로와 `400 500 i`인 경로의 AS_PATH 길이는?</summary>

1과 2입니다. 괄호 안 Sub-AS는 세지 않습니다.
</details>

<details markdown="1">
<summary>4. 경로 둘이 8단계까지 똑같고 부하분산은 꺼져 있습니다. 재부팅할 때마다 결과가 달라집니다. 왜인가요?</summary>

9단계에서 먼저 배운 eBGP 경로를 고르기 때문입니다. `bgp bestpath compare-routerid`로 늘 같은 결과를 만들 수 있습니다.
</details>

## 참고 문서

- [RFC 4271 — BGP-4](https://www.rfc-editor.org/rfc/rfc4271) (5 속성, 9.1.2.2 동점일 때의 규칙)
- [RFC 4451 — MED 고려 사항](https://www.rfc-editor.org/rfc/rfc4451) (3.3 다른 AS 사이의 MED 비교)
- [RFC 3345 — 경로가 계속 흔들리는 조건](https://www.rfc-editor.org/rfc/rfc3345)
- [RFC 7311 — AIGP](https://www.rfc-editor.org/rfc/rfc7311) · [RFC 5004 — 외부 경로 사이의 전환 줄이기](https://www.rfc-editor.org/rfc/rfc5004)
