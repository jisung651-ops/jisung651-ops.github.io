---
date: 2027-01-02 00:24:00 +0900
order: 24
part: BGP
title: "24. iBGP의 규칙과 블랙홀: next-hop, 스플릿 호라이즌, 풀 메시"
description: "iBGP에서 경로는 받았는데 통신이 안 되는 세 가지 이유. next-hop이 안 바뀌는 규칙, iBGP로 받은 것을 iBGP로 안 넘기는 규칙, 중간 라우터가 BGP를 모를 때 생기는 블랙홀을 실습 출력으로 봅니다."
tags: [BGP, iBGP, next-hop-self, split-horizon, 블랙홀]
---

iBGP는 설정이 세 줄이면 올라옵니다. 그런데 경로가 안 보이거나, 경로는 있는데 통신이 안 되는 일이 가장 많은 곳도 iBGP입니다. 규칙 세 개를 모르고 쓰기 때문입니다.

<div class="callout" markdown="1">
**이 글에서 알게 되는 것**

- 밖에서 배운 경로를 안쪽 라우터가 못 쓰는 이유
- iBGP 피어가 경로를 받아 놓고 옆으로 안 넘기는 이유
- 경로가 양쪽 끝에 다 있는데도 가운데서 패킷이 사라지는 이유
- iBGP를 루프백으로 맺어야 하는 이유
</div>

## 1. 규칙 1: next-hop은 바뀌지 않는다

![iBGP로 넘길 때 next-hop](/assets/img/bgp/next-hop.svg)

R4(AS 1) — R1 — R2(AS 2) 구성입니다. R1은 R4에게 eBGP로 4.4.4.4/32를 배우고, R2에게 iBGP로 넘깁니다.

R1은 문제가 없습니다. next-hop(다음 홉) 10.1.14.4가 바로 옆에 있습니다.

```text
R1#sh ip bgp
      Network          Next Hop            Metric LocPrf Weight Path
 *>  4.4.4.4/32       10.1.14.4                0             0 1 i
```

R2는 다릅니다. 경로는 왔는데 `>`가 없습니다.

```text
R2#sh ip bgp
      Network          Next Hop            Metric LocPrf Weight Path
 * i 4.4.4.4/32       10.1.14.4                0    100      0 1 i

R2#sh ip route 10.1.14.4
% Subnet not in table
```

iBGP는 next-hop을 그대로 넘깁니다. BGP가 AS 하나를 라우터 한 대로 보기 때문에, "이 AS를 나가는 지점"은 누구에게 말하든 같아야 한다고 본 것입니다. 하지만 R2는 R1과 R4 사이의 10.1.14.0/24를 모릅니다.

해결 방법은 둘입니다.

| 방법 | 장점 | 단점 |
|---|---|---|
| 경계 라우터에서 `next-hop-self` | 내부 IGP에 외부 링크가 안 들어감 | 경계 라우터마다 설정 |
| 외부 링크를 IGP에 넣음 | 경계 링크가 끊기면 IGP가 바로 알림 | IGP가 커지고 외부 링크 흔들림이 안으로 번짐 |

대부분 앞쪽을 씁니다.

```text
router bgp 2
 neighbor 2.2.2.2 next-hop-self
```

```text
R2#sh ip bgp
      Network          Next Hop            Metric LocPrf Weight Path
 *>i 4.4.4.4/32       1.1.1.1                  0    100      0 1 i

R2#sh ip route bgp
B        4.4.4.4 [200/0] via 1.1.1.1, 00:00:06
```

next-hop이 R1의 루프백으로 바뀌자 `>`가 붙고 라우팅 테이블에도 올라갔습니다. R2는 1.1.1.1을 OSPF로 다시 찾습니다. **BGP next-hop을 IGP로 한 번 더 찾는 것**을 재귀 조회라고 합니다.

`show ip bgp neighbors 2.2.2.2`에서 설정됐는지 볼 수 있습니다.

```text
  NEXT_HOP is always this router for eBGP paths
```

문구에 `for eBGP paths`가 붙은 것이 눈에 띕니다. IOS의 `next-hop-self`는 eBGP로 배운 경로에만 적용되고, 루트 리플렉터가 반사하는 iBGP 경로에는 적용되지 않습니다. 그것까지 바꾸려면 `next-hop-self all`이 따로 있습니다.

## 2. 규칙 2: iBGP로 받은 것은 iBGP로 넘기지 않는다

R1 — R2 — R3가 모두 AS 2이고, iBGP는 R1–R2, R2–R3만 맺었습니다. R2는 4.4.4.4를 압니다.

```text
R2#sh ip bgp
      Network          Next Hop            Metric LocPrf Weight Path
 *>i 4.4.4.4/32       1.1.1.1                  0    100      0 1 i

R3#sh ip bgp
R3#
```

R3의 표는 비어 있습니다. R2가 받은 경로가 iBGP(`i`)라 다른 iBGP 피어인 R3에게 안 넘긴 것입니다. 이것을 **iBGP 스플릿 호라이즌(split horizon)** 이라고 부릅니다.

이 규칙은 루프 때문에 있습니다. eBGP는 AS_PATH에 자기 번호가 있는지로 루프를 잡지만, 같은 AS 안에서는 AS_PATH가 바뀌지 않아 그럴 수 없습니다. 그래서 아예 한 번만 전하게 막았습니다.

그 결과 **AS 안의 모든 BGP 라우터가 서로 직접 맺어야** 합니다. 이것이 풀 메시입니다. R1과 R3를 직접 맺자 바로 보입니다.

```text
R3#sh ip bgp sum
Neighbor        V           AS MsgRcvd MsgSent   TblVer  InQ OutQ Up/Down  State/PfxRcd
1.1.1.1         4            2       5       4        2    0    0 00:00:28        1
2.2.2.2         4            2      31      29        2    0    0 00:24:10        0

R3#sh ip bgp
      Network          Next Hop            Metric LocPrf Weight Path
 *>i 4.4.4.4/32       1.1.1.1                  0    100      0 1 i
```

두 줄을 비교하면 규칙이 그대로 보입니다. R1에게서는 1개, R2에게서는 0개를 받았습니다. R2도 같은 경로를 알지만 여전히 안 넘깁니다.

풀 메시에 필요한 세션 수는 n(n-1)/2입니다. 10대면 45개, 100대면 4,950개입니다. 이 문제를 푸는 것이 [25편]({% post_url 2027-01-02-bgp-rr-confederation %})의 루트 리플렉터와 컨페더레이션입니다.

## 3. 규칙 3: 지나가는 라우터도 목적지를 알아야 한다

![BGP를 모르는 중간 라우터의 블랙홀](/assets/img/bgp/blackhole.svg)

AS 2가 AS 1과 AS 3 사이를 이어 주는 구성입니다. 경계는 R1과 R3이고, 가운데 길은 R2나 R5를 지납니다.

여기서 가운데 R2와 R5의 BGP를 껐습니다.

```text
R2#sh ip bgp sum
Neighbor        V           AS MsgRcvd MsgSent   TblVer  InQ OutQ Up/Down  State/PfxRcd
1.1.1.1         4            2       0       0        1    0    0 00:00:16 Idle (Admin)
3.3.3.3         4            2       0       0        1    0    0 00:00:09 Idle (Admin)

R5#sh ip bgp sum
% BGP not active
```

R1과 R3는 루프백으로 직접 맺었으니 경로 교환에는 문제가 없습니다. 양쪽 끝 라우터의 표도 멀쩡합니다.

```text
R4#sh ip route bgp
B        6.6.6.6 [20/0] via 10.1.14.1, 00:10:21

R6#sh ip route bgp
B        4.4.4.4 [20/0] via 10.1.36.3, 00:11:06
```

그런데 통신은 안 됩니다. 순서대로 따라가면 이렇습니다.

1. R4가 6.6.6.6으로 보낸 패킷이 R1에 도착한다.
2. R1은 next-hop 3.3.3.3을 OSPF로 찾아 R2에게 넘긴다.
3. R2가 받은 패킷의 목적지는 3.3.3.3이 아니라 **6.6.6.6**이다.
4. R2의 표에 6.6.6.6이 없다. 버린다.

BGP 메시지는 R1에서 R3까지 가는 유니캐스트라 가운데서 목적지가 3.3.3.3인 패킷으로 잘 지나갑니다. 실제 트래픽은 라우터마다 목적지를 새로 찾습니다. **제어 평면이 멀쩡하다고 데이터 평면도 멀쩡한 것은 아닙니다.**

해결 방법은 세 가지입니다.

| 방법 | 내용 |
|---|---|
| 지나가는 길의 모든 라우터에 BGP | 전통적인 방법 |
| 가운데는 터널로 지나감 | MPLS, VXLAN. 가운데는 바깥 주소만 알면 됨 |
| BGP 경로를 IGP에 재분배 | 인터넷 경로라면 IGP가 못 버팀. 쓰지 않음 |

둘째 방법이 통신사 망의 "BGP 없는 코어"입니다. 데이터센터 패브릭의 스파인도 같은 원리로 움직입니다. 스파인은 서버 주소를 몰라도 VXLAN 바깥 헤더만 보고 넘깁니다.

<details markdown="1">
<summary>옛 문서에 나오는 synchronization은 무엇인가요?</summary>

이 블랙홀을 막으려던 옛 규칙입니다. iBGP로 배운 경로가 IGP에도 있을 때만 쓰고 광고하게 했습니다. 지금은 모든 라우터에 BGP를 켜거나 MPLS를 쓰기 때문에 IOS 기본값도 꺼져 있습니다. 설정에서 보이는 `no synchronization`이 그 흔적입니다.
</details>

## 4. 루프백으로 맺는 이유

같은 구성에서 R1과 R3를 물리 주소(10.1.12.1 ↔ 10.1.23.3)로 맺고, R2–R3 링크를 끊었습니다.

```text
R3#
*Mar  5 03:18:49.220: %LINK-3-UPDOWN: Interface Ethernet0/1, changed state to down
*Mar  5 03:18:49.221: %OSPF-5-ADJCHG: Process 1, Nbr 2.2.2.2 on Ethernet0/1 from FULL to DOWN, Neighbor Down: Interface down or detached
*Mar  5 03:21:35.010: %BGP-3-NOTIFICATION: sent to neighbor 10.1.12.1 4/0 (hold time expired) 0 bytes
*Mar  5 03:21:35.010: %BGP-5-ADJCHANGE: neighbor 10.1.12.1 Down BGP Notification sent
```

R5를 지나는 다른 길이 있는데도 세션이 죽었습니다. R3의 주소 10.1.23.3이 끊긴 인터페이스에 붙어 있었기 때문입니다. OSPF는 그 자리에서 알아챘지만 BGP는 **2분 46초 뒤에야** 알았습니다.

루프백은 인터페이스가 하나 끊겨도 살아 있고, IGP가 남은 길로 이어 줍니다. 그래서 iBGP는 루프백으로 맺습니다.

```text
router bgp 2
 neighbor 3.3.3.3 remote-as 2
 neighbor 3.3.3.3 update-source Loopback0
 neighbor 3.3.3.3 next-hop-self
```

이 세 줄이 경계 라우터 iBGP의 기본형입니다. 첫 줄은 누구와, 둘째 줄은 어느 주소로, 셋째 줄은 밖에서 배운 경로를 안에서 쓸 수 있게 하는 설정입니다.

eBGP는 반대로 보통 물리 주소로 맺습니다. 링크가 곧 경계이고, 링크가 끊기면 세션도 바로 내려가는 편이 낫습니다.

## 5. 증상으로 찾기

| 보이는 것 | 걸린 규칙 | 고치는 곳 |
|---|---|---|
| `* i`, `>` 없음 | next-hop을 모름 | 경계 라우터의 `next-hop-self` |
| 표에 아예 없음, 옆 라우터에는 있음 | iBGP → iBGP 금지 | 풀 메시, RR |
| 양 끝 표는 정상, ping만 실패 | 가운데가 목적지를 모름 | 가운데 라우터 BGP, 터널 |
| 링크 하나에 세션이 같이 죽음 | 물리 주소로 맺음 | 루프백 + `update-source` |
| `Idle`, 메시지 수 0 | 루프백으로 가는 길 없음 | IGP |

## 확인 문제

<details markdown="1">
<summary>1. 라우터 6대짜리 AS를 풀 메시로 맺으면 세션은 몇 개인가요?</summary>

6 × 5 / 2 = 15개입니다.
</details>

<details markdown="1">
<summary>2. R3의 요약 표에서 R1의 PfxRcd는 1, R2의 PfxRcd는 0입니다. R2가 경로를 모르는 걸까요?</summary>

아닙니다. R2도 압니다. iBGP로 배운 경로라 R3에게 안 넘긴 것입니다. `show ip bgp neighbors 3.3.3.3 advertised-routes`를 R2에서 치면 비어 있을 것입니다.
</details>

<details markdown="1">
<summary>3. traceroute가 AS 안 첫 라우터까지만 나오고 멈춥니다. 양쪽 경계의 BGP 표는 정상입니다. 무엇을 의심하나요?</summary>

그다음 라우터가 목적지를 모르는 블랙홀입니다. 그 라우터에서 `show ip route 8.8.8.8`처럼 목적지 주소로 경로를 찾아봅니다. 되돌아오는 방향도 따로 확인합니다.
</details>

## 참고 문서

- [RFC 4271 — BGP-4](https://www.rfc-editor.org/rfc/rfc4271) (5.1.3 NEXT_HOP, 9.1.2.1 next-hop 도달성, 9.2 내부 피어 광고)
- [RFC 4456 — BGP Route Reflection](https://www.rfc-editor.org/rfc/rfc4456) (1 풀 메시 문제)
