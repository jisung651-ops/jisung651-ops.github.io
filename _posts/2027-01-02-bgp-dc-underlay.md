---
date: 2027-01-02 00:33:00 +0900
order: 33
part: BGP
title: "33. 데이터센터의 BGP: 언더레이를 OSPF로 할까 eBGP로 할까"
description: "RFC 7938이 데이터센터에 eBGP를 권한 이유, 스파인과 리프의 ASN을 나누는 법, eBGP 위에 EVPN을 얹을 때의 함정 세 가지. OSPF 언더레이와 eBGP DCI를 함께 쓴 패브릭의 설정과 비교합니다."
tags: [BGP, 데이터센터, 언더레이, RFC 7938, EVPN]
---

"BGP는 AS 사이, OSPF는 AS 안"이라고 배웁니다. 그런데 큰 데이터센터는 랙마다 AS를 하나씩 주고 안쪽을 전부 eBGP로 돌리기도 합니다. 교과서와 다르게 쓰는 데는 이유가 있습니다.

<div class="callout" markdown="1">
**이 글에서 알게 되는 것**

- 데이터센터 안에서 eBGP를 쓰는 이유
- 스파인은 같은 ASN, 리프는 다른 ASN을 주는 이유
- 내 패브릭은 왜 OSPF로 했고, 어디에 eBGP를 썼나
- eBGP 위에 EVPN을 얹으면 깨지는 것들
</div>

## 1. 배경: 왜 eBGP인가

RFC 7938은 서버가 10만 대를 넘는 데이터센터를 운영한 경험을 정리한 문서입니다. 핵심은 이렇습니다.

| OSPF의 성질 | 규모가 커지면 | eBGP라면 |
|---|---|---|
| 모두가 같은 지도를 가짐 | 링크 하나가 흔들려도 전체가 다시 계산 | 바뀐 경로만 피어에게 전달 |
| 영역 안에서 경로를 거를 수 없음 | 사고가 영역 전체로 번짐 | 피어마다 정책 |
| 문제 추적이 LSA 단위 | 어디서 왔는지 보기 어려움 | AS_PATH에 지나온 길이 적혀 있음 |
| 서버 경로를 나르려면 | 다른 프로토콜이 필요 | 같은 BGP로 EVPN까지 |

"BGP는 느리다"는 걱정은 [30편]({% post_url 2027-01-02-bgp-convergence %})에서 봤듯 피어가 바로 옆에 있으면 해당하지 않습니다. 링크가 끊기면 세션이 바로 내려가고, 다른 스파인으로 이미 나눠 쓰고 있습니다.

## 2. ASN 나누기

![리프-스파인의 ASN 배치](/assets/img/bgp/dc-asn.svg)

| 위치 | ASN | 이유 |
|---|---|---|
| 스파인 전부 | 같은 번호 | 스파인 → 리프 → 스파인으로 내려갔다 올라가는 길을 막음 |
| 리프마다 | 서로 다른 번호 | 리프끼리 경로를 주고받을 수 있음 |
| 이중화한 리프 한 쌍 | 둘이 같은 번호 | 둘이 한 몸처럼 보이게 |

첫 줄이 이 설계의 핵심입니다. 리프 1의 경로가 스파인 1 → 리프 2 → 스파인 2로 돌아가면 AS_PATH가 `65102 65100 65101`이 됩니다. 스파인 2는 자기 번호 65100을 보고 버립니다. **루프 방지 규칙을 토폴로지 규칙으로 쓰는 것**입니다.

2바이트 사설 ASN은 1,023개뿐이라 리프가 많으면 4바이트 사설 번호(4200000000부터)를 씁니다.

### 2-1. 꼭 필요한 명령

설정 예시입니다(NX-OS).

```text
router bgp 65101
  router-id 10.0.0.11
  bestpath as-path multipath-relax
  address-family ipv4 unicast
    network 10.0.0.11/32
    maximum-paths 4
  template peer SPINE
    remote-as 65100
    timers 3 9
    address-family ipv4 unicast
  neighbor 10.1.1.0
    inherit peer SPINE
  neighbor 10.1.2.0
    inherit peer SPINE
```

| 줄 | 빠지면 |
|---|---|
| `maximum-paths 4` | 스파인이 네 대여도 한 대만 씀 |
| `multipath-relax` | 목적지가 여러 AS에서 올 때 나뉘지 않음 |
| `network` 루프백 | VTEP끼리 서로 못 찾음 |

링크마다 IP를 주는 일이 부담이면 [31편]({% post_url 2027-01-02-mp-bgp %})의 BGP unnumbered를 씁니다.

## 3. 내 패브릭은 어떻게 했나

서울과 부산의 패브릭은 **안쪽은 OSPF, 사이트 사이는 eBGP**입니다.

| 구간 | 언더레이 | 오버레이 |
|---|---|---|
| 사이트 안 | OSPF | iBGP EVPN, 스파인이 RR |
| 사이트 사이 (DCI) | eBGP IPv4 | eBGP EVPN, 루프백 사이 멀티홉 |

부산 스파인의 설정입니다. IPv4는 없고 EVPN만 있습니다.

```text
router bgp 65002
  router-id 172.16.2.21
  address-family l2vpn evpn
  template peer RR-CLIENT
    remote-as 65002
    update-source loopback0
    address-family l2vpn evpn
      send-community
      send-community extended
      route-reflector-client
  neighbor 172.16.2.41
    inherit peer RR-CLIENT
    description B-LF-1
```

장비가 열 대 안팎이면 OSPF의 단점이 드러날 일이 없습니다. 언더레이와 오버레이의 프로토콜이 다르면 **장애를 나눠 보기도 쉽습니다.** OSPF가 정상이면 아래층은 끝, BGP만 보면 됩니다.

DCI는 사정이 다릅니다. 두 사이트는 서로 다른 AS이고, 상대의 내부 링크를 알 필요가 없습니다. 그래서 eBGP로 루프백 세 개씩만 주고받았습니다.

```text
router bgp 65001
  address-family ipv4 unicast
    network 172.16.1.61/32
    network 172.17.1.61/32
    network 172.17.1.200/32
    maximum-paths 2
  neighbor 172.19.0.1
    remote-as 65100
    address-family ipv4 unicast
      maximum-prefix 100 80 restart 5
```

DCI 라우터의 표가 이 설계를 그대로 보여 줍니다.

```text
B        172.16.1.61 [20/0] via 172.19.0.0, 1w0d
B        172.16.2.61 [20/0] via 172.19.0.4, 21:24:25
B        172.17.1.61 [20/0] via 172.19.0.0, 1w0d
B        172.17.1.200 [20/0] via 172.19.0.0, 1w0d
B        172.17.2.61 [20/0] via 172.19.0.4, 21:24:25
B        172.17.2.200 [20/0] via 172.19.0.4, 21:24:25
```

경로가 여섯 개입니다. 서버가 몇 대든 늘지 않습니다. 가운데 장비는 VXLAN 바깥 주소만 알면 되기 때문입니다.

## 4. eBGP 위에 EVPN을 얹을 때

iBGP 대신 eBGP로 EVPN을 나르면 RR이 필요 없어집니다. 대신 eBGP의 기본 동작 세 가지를 막아야 합니다.

### 4-1. next-hop이 바뀐다

스파인이 EVPN 경로를 넘기면서 next-hop(다음 홉)을 자기로 바꾸면, 리프는 터널을 스파인에게 맺으려 합니다. 스파인은 VTEP이 아닙니다.

```text
route-map NH-UNCHANGED permit 10
  set ip next-hop unchanged
router bgp 65100
  neighbor 10.0.0.11
    remote-as 65101
    update-source loopback0
    ebgp-multihop 2
    address-family l2vpn evpn
      send-community extended
      route-map NH-UNCHANGED out
```

### 4-2. 안 쓰는 RT를 버린다

스파인에는 VRF가 없습니다. 어느 VRF에도 안 맞는 경로는 버리는 것이 기본입니다. RR은 예외지만 eBGP 스파인은 RR이 아닙니다.

```text
router bgp 65100
  address-family l2vpn evpn
    retain route-target all
```

### 4-3. 자동 RT가 안 맞는다

자동 RT는 `ASN:VNI`로 만듭니다. 리프마다 ASN이 다르면 `65101:10310`과 `65102:10310`이 되어 서로 안 맞습니다.

내 두 사이트도 AS가 65001과 65002로 달라 같은 문제가 있었습니다. 그래서 RT를 손으로 통일했습니다.

```text
   vlan 310
      rd auto
      route-target both 65000:10310
      redistribute learned
```

65000은 어느 장비의 ASN도 아닙니다. RT는 태그일 뿐이라 **양쪽이 같기만 하면** 됩니다. RD는 `auto` 그대로입니다. 장비마다 달라야 좋은 값이기 때문입니다.

## 5. 설계 판단

| | OSPF + iBGP EVPN | eBGP + eBGP EVPN |
|---|---|---|
| 맞는 규모 | 수십 대까지 편함 | 수백 대 이상, 자동화 전제 |
| 프로토콜 수 | 둘 | 하나 |
| ASN 관리 | 사이트마다 하나 | 리프마다 하나 |
| EVPN에서 더 챙길 것 | RR | next-hop, RT 보존, RT 통일 |
| 장애 나눠 보기 | 층마다 프로토콜이 달라 쉬움 | AS_PATH로 추적 |
| 벤더 예시 설정 | 많음 | 많음 |

둘 다 널리 쓰이는 방법입니다. 팀이 이미 잘 아는 쪽을 고르는 것도 좋은 이유입니다. 다만 섞을 때는 재분배를 피합니다. OSPF와 BGP를 서로 재분배하면 두 방식의 단점이 모두 생깁니다.

## 확인 문제

<details markdown="1">
<summary>1. 스파인마다 ASN을 다르게 주면 무엇이 달라지나요?</summary>

스파인 1 → 리프 → 스파인 2로 경로가 넘어갈 수 있습니다. 평소엔 AS_PATH가 길어 안 쓰이지만, 장애 때 리프를 거쳐 도는 길이 생기고 수렴 중에 여러 길을 차례로 시도하게 됩니다.
</details>

<details markdown="1">
<summary>2. eBGP EVPN 패브릭에서 리프의 VXLAN 피어 목록에 스파인 주소만 보입니다. 원인은?</summary>

스파인이 next-hop을 자기로 바꿨습니다. EVPN address-family(주소 체계)에 `next-hop unchanged` 정책을 넣습니다.
</details>

<details markdown="1">
<summary>3. 두 사이트를 EVPN으로 이었는데 상대 경로가 BGP 표에는 있고 VRF에는 없습니다. 두 사이트 모두 `route-target both auto`입니다. 왜인가요?</summary>

ASN이 달라 자동 RT가 서로 다릅니다. 공통 값으로 통일하거나, 게이트웨이에서 RT를 바꿔 줍니다.
</details>

## 참고 문서

- [RFC 7938 — 대규모 데이터센터의 BGP](https://www.rfc-editor.org/rfc/rfc7938) (5.1 eBGP를 고른 이유, 5.2.1 ASN 배치, 6 ECMP)
- [RFC 6996 — 사설 ASN](https://www.rfc-editor.org/rfc/rfc6996)
- [RFC 8365 — VXLAN에서의 EVPN](https://www.rfc-editor.org/rfc/rfc8365)
