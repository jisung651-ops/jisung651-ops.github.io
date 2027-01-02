---
date: 2027-01-02 00:34:00 +0900
order: 34
part: BGP
title: "34. BGP에서 EVPN으로: 지금까지 배운 것이 어디에 쓰이나"
description: "EVPN은 새 프로토콜이 아니라 BGP의 address-family 하나입니다. AS_PATH, next-hop, RR, RD와 RT, 부하분산이 EVPN 출력의 어느 칸에 나타나는지 두 사이트 패브릭의 실제 출력으로 짝지어 봅니다."
tags: [BGP, EVPN, VXLAN, RD, RT, MAC Mobility]
---

EVPN을 배울 때 어려운 이유는 VXLAN과 BGP를 한꺼번에 만나기 때문입니다. 순서를 바꿔 BGP를 먼저 알고 나면 EVPN은 **나르는 짐이 바뀐 BGP**로 보입니다. 이 글은 21~33편의 내용을 EVPN 출력 위에 하나씩 겹쳐 봅니다.

<div class="callout" markdown="1">
**이 글에서 알게 되는 것**

- EVPN이 BGP에서 그대로 쓰는 것과 새로 더한 것
- 출력 한 줄에서 AS_PATH, next-hop(다음 홉), RR, RD를 찾는 법
- 기본 경로 하나가 AS 세 개를 지나 서울까지 오는 과정
- 서버가 옮겨 갔을 때 BGP가 새 위치를 고르는 방법
</div>

## 1. 무엇이 같고 무엇이 다른가

![address-family마다 NLRI에 담는 것](/assets/img/bgp/evpn-nlri.svg)

| BGP에서 배운 것 | EVPN에서 |
|---|---|
| TCP 179, 상태 여섯 개 ([22편]({% post_url 2027-01-02-bgp-session %})) | 그대로 |
| AFI / SAFI ([31편]({% post_url 2027-01-02-mp-bgp %})) | 25 / 70 |
| next-hop ([24편]({% post_url 2027-01-02-ibgp-rules %})) | VTEP 주소. 터널의 끝점 |
| RR ([25편]({% post_url 2027-01-02-bgp-rr-confederation %})) | 스파인이 맡음 |
| 최적 경로 ([26편]({% post_url 2027-01-02-bgp-best-path %})) | 그대로. 앞에 MAC 이동 번호 비교가 추가됨 |
| RD · RT ([32편]({% post_url 2027-01-02-vrf-vpnv4 %})) | 그대로. VLAN 단위로도 씀 |
| MPLS 라벨 자리 | VNI가 들어감 |
| 확장 community | 라우터 MAC, MAC 이동 번호가 추가됨 |

새로 배울 것은 사실상 NLRI의 종류(Type 1~5)뿐입니다. 종류별 읽는 법은 [4편]({% post_url 2026-12-30-evpn-route-types %})에 있습니다.

왜 하필 BGP였을까요? 서버의 MAC과 IP는 수만 개가 될 수 있고, 테넌트별로 나눠야 하고, 사이트를 넘어야 합니다. 많은 경로, 태그 정책, AS 경계는 BGP가 이미 풀어 둔 문제입니다.

## 2. 출력 한 줄에 겹쳐 보기

부산 리프(B-LF-1)가 서울 서버의 MAC을 배운 줄입니다.

```text
          Network                Next Hop              Metric  LocPref Weight  Path
 * >Ec    RD: 2:10310 mac-ip 0050.7966.680b 10.3.1.12
                                 172.17.2.200          2000    100     0       65001 i Or-ID: 172.16.2.61 C-LST: 172.16.2.22
```

| 칸 | 값 | 어디서 배웠나 | 뜻 |
|---|---|---|---|
| RD | 2:10310 | [32편]({% post_url 2027-01-02-vrf-vpnv4 %}) | 게이트웨이가 다시 만든 경로. VNI 10310 |
| 목적지 | MAC + 10.3.1.12 | [4편]({% post_url 2026-12-30-evpn-route-types %}) | Type-2. 서버 한 대 |
| Next Hop | 172.17.2.200 | [24편]({% post_url 2027-01-02-ibgp-rules %}) | 부산 게이트웨이의 공용 주소. 여기로 터널 |
| LocPref | 100 | [26편]({% post_url 2027-01-02-bgp-best-path %}) | iBGP로 왔으니 값이 있음 |
| Path | 65001 | [21편]({% post_url 2027-01-02-bgp-why %}) | 서울 AS에서 시작 |
| Or-ID | 172.16.2.61 | [25편]({% post_url 2027-01-02-bgp-rr-confederation %}) | 부산 안에서는 게이트웨이가 넣음 |
| C-LST | 172.16.2.22 | [25편]({% post_url 2027-01-02-bgp-rr-confederation %}) | 스파인 2가 반사함 |

한 줄에 이야기가 다 있습니다. 서울 서버의 정보가 AS 경계를 넘어 부산 게이트웨이로 왔고, 게이트웨이가 next-hop을 자기 주소로 바꿨고, 스파인 2가 리프에게 반사했습니다.

**next-hop이 서울 VTEP이 아니라 부산 게이트웨이**인 점이 중요합니다. [24편]({% post_url 2027-01-02-ibgp-rules %})의 next-hop-self와 같은 생각입니다. 부산 리프는 서울의 VTEP을 하나도 몰라도 됩니다. 두 사이트를 잇는 Multi-Site의 바탕이고, [11편]({% post_url 2026-12-30-evpn-multisite-pip-vip %})에서 이 주소가 만든 함정을 다뤘습니다.

## 3. 기본 경로 하나가 지나온 길

부산의 방화벽이 만든 기본 경로가 서울까지 가는 과정입니다. 같은 경로를 세 지점에서 봅니다.

### 3-1. 부산 Border Leaf: 보통 BGP로 들어온다

Border Leaf는 외부 라우터(AS 65012)와 VRF 안에서 평범한 IPv4 eBGP를 맺습니다.

```text
VRF: TN-WEB
 B E      0.0.0.0/0 [200/0] via 172.20.2.1, Ethernet3.210
```

### 3-2. 부산 리프: EVPN Type-5로 바뀐다

```text
 * >Ec    RD: 172.16.2.51:50201 ip-prefix 0.0.0.0/0
                                 172.17.2.51           -       100     0       65012 65013 i Or-ID: 172.16.2.51 C-LST: 172.16.2.22
 * >Ec    RD: 172.16.2.52:50201 ip-prefix 0.0.0.0/0
                                 172.17.2.52           -       100     0       65012 65013 i Or-ID: 172.16.2.52 C-LST: 172.16.2.22
```

스파인 1이 반사한 같은 내용의 줄은 뺐습니다.

Path가 `65012 65013`입니다. 외부 라우터를 지나 방화벽(65013)이 만든 경로라는 이력이 EVPN 안에서도 남습니다. IPv4 경로가 EVPN 경로로 **옷만 갈아입은** 것입니다.

Border Leaf가 두 대라 두 줄이 나왔고, 두 줄 모두 `>`입니다. RD가 `172.16.2.51:50201`과 `172.16.2.52:50201`로 달라 **서로 다른 목적지**로 취급되기 때문입니다. 스파인이 RR인데도 경로가 숨지 않았습니다. [32편]({% post_url 2027-01-02-vrf-vpnv4 %})에서 RD를 장비마다 다르게 주라고 한 효과가 이것입니다.

VRF에 넣을 때는 RD를 떼므로 둘이 같은 0.0.0.0/0이 되고, 부하분산이 됩니다.

```text
VRF: TN-WEB
 B I      0.0.0.0/0 [200/0] via VTEP 172.17.2.52 VNI 50201 router-mac 50:f3:c3:c5:a9:88 local-interface Vxlan1
                            via VTEP 172.17.2.51 VNI 50201 router-mac 50:ae:c6:c3:c5:e1 local-interface Vxlan1
```

이번에는 VTEP 주소가 서로 다릅니다. [28편]({% post_url 2027-01-02-bgp-load-balancing %})에서 본 "나뉜 것처럼 보이는" 경우와 달리, 진짜 출구 두 개로 나뉩니다.

### 3-3. 서울 게이트웨이: AS를 넘어 도착한다

```text
Route Distinguisher: 2:50302
* e[5]:[0]:[0]:[0]:[0.0.0.0]/224
                      172.17.2.200          2000                     0 65002 65012 65013 i
```

이번 줄은 다른 테넌트(VNI 50302)의 기본 경로지만 지나온 길은 같습니다. 부산 AS 65002가 앞에 붙어 세 개가 됐습니다.

| AS | 위치 |
|---|---|
| 65013 | 부산 방화벽 (처음 만든 곳) |
| 65012 | 부산 외부 라우터 |
| 65002 | 부산 패브릭 |

서울에서 인터넷으로 나가는 트래픽이 부산 방화벽을 지난다는 사실을 **Path 한 칸만 보고** 말할 수 있습니다. 공통 인터넷 출구 설계가 BGP 표에 그대로 나타난 것입니다.

(이 기록 파일에는 NX-OS의 최적 표시 `>`가 빠져 있어 `* e`로 보입니다.)

## 4. 정책은 RT로

EVPN에서 "누가 누구와 통신하나"는 ACL이 아니라 RT가 정합니다. 서울 게이트웨이의 테넌트 설정입니다.

```text
vrf context TN-DAEHAN-ELEC
  vni 50302
  rd 172.16.1.61:50302
  address-family ipv4 unicast
    route-target import 65000:50302 evpn
    route-target export 65000:50302 evpn
```

| 값 | 장비마다 | 이유 |
|---|---|---|
| RD | 다름 (라우터 ID로 시작) | 경로가 숨지 않게 |
| RT | 같음 (65000:VNI) | 서로 받아들이게 |

경로가 BGP 표에는 있는데 VRF에 없으면 RT를 봅니다. 테넌트 경계를 RT로 정하는 설계는 [9편]({% post_url 2026-12-30-rt-tenant-boundary %})에 있습니다.

## 5. EVPN이 더한 것: MAC 이동

서버(가상 머신)가 리프 1에서 리프 3으로 옮겨 가면, 잠깐 두 리프가 모두 "이 MAC은 내 것"이라고 광고합니다. AS_PATH도 LOCAL_PREF도 같아 보통의 BGP 비교로는 새 위치를 못 고릅니다.

EVPN은 확장 community에 **이동 번호**를 둡니다.

1. 리프 1이 MAC을 광고한다. 번호 0 (보통 생략).
2. 서버가 옮겨 가고, 리프 3이 같은 MAC을 본다. 리프 3은 이미 남의 광고를 알고 있다.
3. 리프 3이 번호를 1로 올려 광고한다.
4. 모두가 번호가 큰 쪽을 고른다. 리프 1은 자기 광고를 거둔다.

번호가 짧은 시간에 계속 오르면 두 곳에 같은 MAC이 있거나 루프가 난 것입니다. RFC 7432는 180초 안에 5번 움직이면 중복으로 보고 멈추게 합니다. 장비 로그에서 `duplicate MAC`을 보면 이 기능이 작동한 것입니다.

## 6. 정상인지 숫자로 보기

```text
Neighbor        T    AS PfxRcd     Type-2     Type-3     Type-4     Type-5
172.16.1.25     I 65001 36         20         8          0          8
172.16.2.61     E 65002 8          3          2          0          3
```

| 피어 | 관계 | 읽는 법 |
|---|---|---|
| 172.16.1.25 | I (iBGP, 서울 스파인) | 서버 정보 20, BUM 복제 참여(Type-3) 8, 서브넷 8 |
| 172.16.2.61 | E (eBGP, 부산 게이트웨이) | 허락한 것만 8개 |

부산 안쪽 리프들은 스파인에게서 54개씩 받는데, 사이트를 넘어온 것은 8개입니다. 게이트웨이가 거른 결과입니다. 평소 숫자를 적어 두면 "부산에서 온 Type-5가 3에서 2로 줄었다"만으로 장애 범위를 짐작할 수 있습니다.

## 7. 한 문장씩 정리

| 질문 | 답 |
|---|---|
| EVPN이 무엇인가 | MP-BGP로 MAC과 IP를 나르는 address-family |
| VXLAN과의 관계 | VXLAN은 패킷을 싸는 방법, EVPN은 어디로 보낼지 알려 주는 방법 |
| 왜 BGP인가 | 많은 경로, 태그 정책, AS 경계를 이미 다룰 수 있어서 |
| 스파인이 하는 일 | 경로를 반사하고, 패킷은 바깥 IP만 보고 넘김. 서버 주소로 길을 찾지 않음 |
| RD와 RT | RD는 구별, RT는 분배 |
| next-hop | 터널의 끝점(VTEP) |

## 확인 문제

<details markdown="1">
<summary>1. 리프에서 Type-2 경로의 next-hop으로 ping이 안 됩니다. BGP를 볼까요, 언더레이를 볼까요?</summary>

언더레이입니다. next-hop은 VTEP 루프백이고 그곳까지의 길은 OSPF나 eBGP IPv4가 만듭니다.
</details>

<details markdown="1">
<summary>2. Border Leaf 두 대의 RD를 똑같이 맞추면 리프의 기본 경로는 어떻게 될 수 있나요?</summary>

RR인 스파인이 둘을 같은 경로로 보고 하나만 반사합니다. 리프는 출구 하나만 알게 되어 부하분산이 사라지고, 그 Border Leaf가 죽었을 때 전환도 느려집니다. 스파인마다 다른 쪽을 고르면 둘 다 보일 수도 있지만 운에 맡기는 셈입니다.
</details>

<details markdown="1">
<summary>3. 서울에서 본 기본 경로의 Path가 `65002 65012 65013`에서 `65002 65014`로 바뀌었습니다. 무엇을 짐작할 수 있나요?</summary>

인터넷 출구가 바뀌었습니다. 기존 방화벽(65013)이 아닌 AS 65014를 통해 나가고 있으니, 의도한 변경인지 확인해야 합니다.
</details>

## 참고 문서

- [RFC 7432 — BGP MPLS-Based Ethernet VPN](https://www.rfc-editor.org/rfc/rfc7432) (7 경로 종류, 7.9 RD, 7.10 RT, 15 MAC 이동)
- [RFC 8365 — VXLAN에서의 EVPN](https://www.rfc-editor.org/rfc/rfc8365)
- [RFC 9136 — EVPN의 IP 프리픽스 경로 (Type-5)](https://www.rfc-editor.org/rfc/rfc9136)
- [RFC 9135 — EVPN의 라우팅과 브리징 통합](https://www.rfc-editor.org/rfc/rfc9135)
