---
date: 2026-12-30 09:50:00 +0900
order: 9
part: 구축
title: "09. RT로 테넌트 경계 정하기: Border Leaf에 VRF를 안 두는 이유"
description: "EVPN에서 테넌트가 인터넷으로 나갈지, 다른 사이트로 갈지는 필터가 아니라 VRF와 RT를 어느 장비에 두느냐로 정할 수 있습니다. 부산 패브릭 7개 테넌트의 실제 라우팅 표로 확인"
tags: [EVPN, VRF, Route-Target, Border-Leaf, Multi-Tenancy]
---

테넌트가 여럿인 패브릭에서 자주 나오는 요구가 있습니다. "이 테넌트는 인터넷으로 나가면 안 된다." "이 테넌트는 다른 사이트와 통신해야 하지만 인터넷은 안 된다."

흔히 떠올리는 방법은 필터입니다. 출구 장비에 모든 테넌트를 두고, 경로 정책이나 ACL로 막을 것을 막습니다. 이 글은 다른 방법을 다룹니다. **출구 장비에 그 테넌트의 VRF를 아예 두지 않는 것**입니다. 부산 패브릭은 이 방식으로 테넌트 7개의 경계를 정했습니다.

<div class="callout" markdown="1">
**이 글에서 알게 되는 것**

- RT는 정확히 무엇을 정하고, RD와는 무엇이 다른가
- 맞는 VRF가 없는 장비에 EVPN 경로가 오면 어떻게 되는가
- "VRF를 어디에 두느냐"로 테넌트의 출구를 정하면 필터보다 무엇이 나은가
</div>

## 1. 배경: 출구가 둘인 패브릭

부산 패브릭에는 밖으로 나가는 길이 두 개 있습니다.

| 출구 | 장비 | 어디로 |
|---|---|---|
| 인터넷 | Border Leaf (B-BL-1 · 2) | 외부 라우터 → 방화벽(ASA) → 인터넷 |
| 다른 사이트 | BGW (B-BGW-1) | DCI → 서울 사이트 ([11편]({% post_url 2026-12-30-evpn-multisite-pip-vip %})) |

테넌트마다 쓸 수 있는 출구가 다릅니다. 쇼핑몰(TN-WEB)은 인터넷만, 사이트 연동망(TN-INTERLINK)은 서울만, 계열사 대한전자(TN-DAEHAN-ELEC)는 둘 다입니다. 결제(TN-DAEHAN-PAY)는 어디로도 나가지 않습니다.

이걸 어떻게 보장할까요? 먼저 RT가 무엇을 하는지부터 정확히 보겠습니다.

## 2. 동작 원리

### 2-1. RD와 RT: 비슷하게 생겼지만 하는 일이 다르다

EVPN은 MPLS L3VPN(RFC 4364)의 개념을 그대로 가져왔습니다. 경로마다 두 값이 붙습니다.

| | RD (Route Distinguisher) | RT (Route Target) |
|---|---|---|
| 어디 붙나 | 경로의 이름 앞 (NLRI의 일부) | 경로에 딸린 확장 커뮤니티 |
| 하는 일 | 테넌트끼리 같은 주소를 써도 **서로 다른 경로로 구분** | 이 경로를 **어느 VRF가 가져갈지** 정함 |
| 같아도 되나 | 장비마다 다르게 두는 게 보통 (예: `172.16.2.41:50201`) | 같은 테넌트끼리는 같아야 함 (예: `65000:50201`) |
| 틀리면 | 경로가 겹쳐 하나만 남을 수 있음 | 경로가 **조용히 안 들어감** |

RD는 "이름표", RT는 "받는 사람 주소"라고 생각하면 됩니다. 경계를 정하는 것은 RT입니다.

### 2-2. import 규칙: 맞는 VRF가 없으면 들어갈 곳이 없다

EVPN 경로를 받은 장비는 이렇게 판단합니다.

1. 경로에 붙은 RT를 봅니다.
2. 내 VRF 중에 그 RT를 import하는 것이 있으면, 그 VRF의 라우팅 테이블에 넣습니다.
3. 없으면 **어느 VRF에도 넣지 않습니다.**

3번이 핵심입니다. VRF에 안 들어간 경로는 패킷을 보내는 데 쓰이지 않습니다.

그 경로를 BGP 표에서까지 지우는지는 장비마다 다릅니다.

| 장비 | 맞는 VRF가 없는 경로 |
|---|---|
| NX-OS (BGW) | BGP 표에서도 버림 |
| Arista (Border Leaf) | BGP 표에는 남겨 두고 VRF에는 안 넣음 (6절 출력) |
| 루트 리플렉터 (스파인) | 다른 장비에 반사해야 하니 RT와 상관없이 모두 갖고 있음 |

![기본 경로가 퍼지는 길](/assets/img/rt/rt-flow.svg)

Border Leaf가 외부에서 받은 기본 경로(0.0.0.0/0)를 Type-5로 광고할 때 TN-WEB의 RT(65000:50201)를 붙입니다. 스파인은 이것을 모든 리프와 BGW에게 반사합니다. 그다음은 받는 쪽이 정합니다.

| 받는 쪽 | import 50201? | 결과 |
|---|---|---|
| 리프의 TN-WEB | 예 | 기본 경로 설치 → 쇼핑몰 서버가 인터넷으로 나감 |
| 리프의 TN-INTERLINK | 아니오 (50301만) | 안 들어감 → 연동망에는 기본 경로가 없음 |
| BGW | TN-WEB VRF가 없음 | 버림 → 쇼핑몰 경로가 서울로 넘어가지 않음 |

반대 방향도 같습니다. 연동망 경로(RT 65000:50301)는 Border Leaf에 TN-INTERLINK VRF가 없으니 어느 라우팅 테이블에도 들어가지 못합니다. 외부 라우터 쪽으로 광고될 길이 처음부터 없습니다.

### 2-3. 그래서 VRF를 어디에 두느냐가 경계가 된다

리프에는 테넌트 VRF가 모두 있습니다. 서버가 붙는 곳이니까요. 차이는 출구 장비입니다.

![VRF 배치 지도](/assets/img/rt/rt-matrix.svg)

| 테넌트 | Border Leaf에 VRF | BGW에 VRF | 나갈 수 있는 곳 |
|---|---|---|---|
| TN-WEB (쇼핑몰) | 있음 | 없음 | 인터넷 |
| TN-DAEHAN-PAY (결제) | 없음 | 없음 | 부산 안에서만 |
| TN-CLOUD-CUST | 있음 (외부 세션 없음) | 없음 | 아직 없음 (8절) |
| TN-INTERLINK (연동망) | 없음 | 있음 | 서울 |
| TN-DAEHAN-ELEC (대한전자) | 있음 | 있음 | 인터넷 + 서울 |
| TN-DR-REPL · TN-GROUP-ERP | 없음 | 있음 | 서울 |

VNI 번호도 이 구분에 맞췄습니다. 502xx는 부산 전용, 503xx는 사이트 사이입니다. BGW에 두는 VRF는 모두 503xx입니다. 번호만 봐도 어느 출구에 둘지 알 수 있게 하려는 것입니다. RT는 `65000:L3VNI`로 VNI와 같은 숫자를 씁니다.

### 2-4. 필터 방식과 무엇이 다른가

같은 요구를 필터로 풀면 이렇게 됩니다. Border Leaf에 모든 테넌트 VRF를 두고, 연동망 VRF에는 기본 경로를 안 받도록 route-map을 겁니다.

| | VRF를 안 두기 | 모두 두고 필터 |
|---|---|---|
| 막는 원리 | 경로가 들어갈 테이블이 없음 | 테이블은 있고, 정책이 거름 |
| 실수하면 | 경로가 안 보여서 **안 되는 쪽**으로 틀림 | route-map 한 줄 실수로 **새는 쪽**으로 틀림 |
| 확인 | "VRF가 없다" 한 줄 | 정책을 읽고 해석해야 함 |
| 출구 장비 자원 | 필요한 VRF만 | 모든 VRF · VNI |
| 새 테넌트에 인터넷 주기 | Border Leaf에 VRF + 외부 세션 + 방화벽 추가 (의도한 작업) | 정책 한 줄 바꿈 |

가장 큰 차이는 **틀릴 때 어느 쪽으로 틀리느냐**입니다. 보안 경계는 실수했을 때 막히는 쪽으로 틀리는 편이 낫습니다. 안 되는 것은 바로 신고가 들어오지만, 새는 것은 아무도 모르고 지나갑니다.

마지막 줄은 장점이자 단점입니다. 인터넷 출구를 여는 일이 몇 단계 작업이 되니 번거롭습니다. 대신 누군가 무심코 여는 일도 없습니다.

## 3. 표준과 용어

| 개념 | 표준 | NX-OS | Arista EOS |
|---|---|---|---|
| RD · RT · VRF import/export | RFC 4364 (4.2절 RD, 4.3.1절 RT, 4.3.5절 RT로 VPN 만들기) | `vrf context` 안 `route-target import/export ... evpn` | `router bgp` → `vrf` 안 `route-target import/export evpn` |
| EVPN에서 RT 쓰기 | RFC 7432 (7.10절 Route Targets) | 같음 | 같음 |
| Type-5 (IP 프리픽스) | RFC 9136 | `advertise l2vpn evpn` | `redistribute connected` 등이 Type-5로 |
| 대칭 IRB · L3 VNI | RFC 9135 | `vrf context` 안 `vni` | `vxlan vrf ... vni` |
| VRF-Lite (외부와 VRF별 서브인터페이스) | (용어) | 서브인터페이스 + `vrf member` | `encapsulation dot1q` + `vrf` |

## 4. 설계 판단

| 고를 것 | 고른 것 | 다른 선택 | 이유 |
|---|---|---|---|
| 출구 경계 | VRF 배치 | 모두 두고 필터 | 실수하면 막히는 쪽으로 틀림 (2-4절) |
| RT 값 | `65000:L3VNI` 고정 | 자동 (`AS:VNI`) | Nexus와 Arista가 섞인 패브릭이라 같은 규칙을 손으로 맞춤 ([19편]({% post_url 2026-12-30-labkit-intent-to-fabric %}) 2-5절과 같은 이유) |
| VNI 번호 | 502xx 부산 · 503xx 사이트 사이 | 순서대로 | 번호가 곧 배치 규칙 |
| 외부 연결 | VRF-Lite (테넌트마다 서브인터페이스 + eBGP) | 외부 라우터까지 EVPN · MPLS | 외부 라우터는 테넌트 수가 적고 단순해야 함. 서브인터페이스 하나가 곧 테넌트 하나 |
| 공유 서비스 | 없음 (경계마다 VRF) | VRF 사이 경로 누출(leaking) | 누출은 편하지만 경계가 흐려짐. 정말 필요할 때만 방화벽을 거쳐서 |

## 5. 설정

**리프(Arista).** 테넌트 VRF는 모두 있고, RT는 L3 VNI와 같은 숫자입니다.

```
interface Vxlan1
   vxlan vrf TN-WEB vni 50201
   vxlan vrf TN-INTERLINK vni 50301
router bgp 65002
   vrf TN-WEB
      rd 172.16.2.41:50201
      route-target import evpn 65000:50201
      route-target export evpn 65000:50201
      redistribute connected
   vrf TN-INTERLINK
      rd 172.16.2.41:50301
      route-target import evpn 65000:50301
      route-target export evpn 65000:50301
      redistribute connected
```

**Border Leaf(Arista).** TN-WEB은 있고 TN-INTERLINK는 **없습니다**. 외부 라우터와는 VRF마다 서브인터페이스 하나, eBGP 세션 하나입니다.

```
interface Ethernet3.210
   description TN-WEB-TO-EXT-B-RT-2
   encapsulation dot1q vlan 210
   vrf TN-WEB
   ip address 172.20.2.0/31

ip prefix-list PL-DEFAULT-ONLY seq 10 permit 0.0.0.0/0
ip prefix-list PL-WEB-PUBLIC seq 10 permit 10.2.210.0/24
route-map RM-EXT-IN permit 10
   match ip address prefix-list PL-DEFAULT-ONLY
route-map RM-WEB-EXT-OUT permit 10
   match ip address prefix-list PL-WEB-PUBLIC

router bgp 65002
   vrf TN-WEB
      rd 172.16.2.51:50201
      route-target import evpn 65000:50201
      route-target export evpn 65000:50201
      neighbor 172.20.2.1 remote-as 65012
      neighbor 172.20.2.1 route-map RM-EXT-IN in        ! 외부에서는 기본 경로만
      neighbor 172.20.2.1 route-map RM-WEB-EXT-OUT out  ! 밖으로는 공개 대역만
      neighbor 172.20.2.1 maximum-routes 10             ! 10개를 넘게 보내면 세션을 내림
```

필터가 없는 것은 아닙니다. 다만 필터가 하는 일이 다릅니다. 여기서 route-map은 "어느 테넌트가 나가느냐"가 아니라 **이미 나가기로 한 테넌트가 무엇을 주고받느냐**를 정합니다. 외부에서 받는 것은 기본 경로 하나, 밖으로 주는 것은 공개 대역 하나입니다. 경계는 VRF 배치가, 내용은 정책이 맡습니다.

**BGW(NX-OS).** 503xx VRF만 있습니다.

```
vrf context TN-INTERLINK
  description INTER-SITE-L3-VRF
  vni 50301
  rd 172.16.2.61:50301
  address-family ipv4 unicast
    route-target import 65000:50301 evpn
    route-target export 65000:50301 evpn
```

## 6. 확인: 라우팅 표 읽기

### 리프에서: 테넌트마다 기본 경로가 어디서 오나

B-LF-1의 VRF별 라우팅 표입니다(12월 12일 최종 상태). 이 한 화면에 경계가 다 보입니다.

```
VRF: TN-WEB
 B I      0.0.0.0/0 [200/0] via VTEP 172.17.2.52 VNI 50201 router-mac 50:f3:c3:c5:a9:88
 C        10.2.210.0/24 is directly connected, Vlan210

VRF: TN-INTERLINK
Gateway of last resort is not set
 B I      10.3.1.0/24 [200/1] via VTEP 172.17.2.200 VNI 50301 router-mac 02:00:ac:11:02:c8
 B I      10.3.1.11/32 [200/2000] via VTEP 172.17.2.200 VNI 50301 router-mac 02:00:ac:11:02:c8
 C        10.3.2.0/24 is directly connected, Vlan310

VRF: TN-DAEHAN-ELEC
 B I      0.0.0.0/0 [200/0] via VTEP 172.17.2.51 VNI 50302 router-mac 50:ae:c6:c3:c5:e1
 B I      10.3.30.11/32 [200/2000] via VTEP 172.17.2.200 VNI 50302 router-mac 02:00:ac:11:02:c8
 C        10.3.30.0/24 is directly connected, Vlan330

VRF: TN-DAEHAN-PAY
Gateway of last resort is not set
 C        10.2.220.0/24 is directly connected, Vlan220
 C        10.2.221.0/24 is directly connected, Vlan221
```

| VRF | 읽는 법 |
|---|---|
| TN-WEB | 기본 경로의 next-hop 172.17.2.52는 Border Leaf VTEP. 인터넷으로만 나감 |
| TN-INTERLINK | `Gateway of last resort is not set` = 기본 경로 없음. 서울 대역(10.3.1.0/24)만 있고 next-hop 172.17.2.200은 BGW VIP |
| TN-DAEHAN-ELEC | 기본 경로는 Border Leaf(.51), 서울 호스트는 BGW VIP(.200). 출구 두 개를 다 씀 |
| TN-DAEHAN-PAY | 직접 연결된 대역뿐. 어디서도 경로를 받지 않음 |

`router-mac`도 같이 보면 좋습니다. 대칭 IRB에서 원격 VTEP으로 보낼 때 안쪽 목적지 MAC으로 쓰는 값입니다. BGW VIP 쪽은 `02:00:ac:11:02:c8`인데, 뒤 네 바이트 `ac.11.02.c8`이 172.17.2.200을 16진수로 쓴 것입니다. 실제 장비 MAC이 아니라 VIP에서 만든 가상 MAC이라는 뜻입니다.

### 출구 장비에서: 없어야 할 것이 없나

```
B-BL-1#show ip route vrf TN-INTERLINK
% IP Routing table for VRF TN-INTERLINK does not exist.

B-BGW-1# show ip route 10.2.210.0/24 vrf TN-WEB
No IP Route Table for VRF "TN-WEB"
```

경계 시험에서 가장 강한 증거입니다. "막혀 있다"가 아니라 "테이블이 없다"입니다. ping 시험은 방화벽 정책 때문에 실패할 수도 있어서, 이것 하나만으로는 경계를 증명하지 못합니다.

같은 Border Leaf의 **BGP 표**를 보면 연동망 경로가 남아 있습니다(일부).

```text
B-BL-1#show bgp evpn
 * >Ec    RD: 172.16.2.41:50301 ip-prefix 10.3.2.0/24
                                 172.17.2.101          -       100     0       i Or-ID: 172.16.2.41 C-LST: 172.16.2.22
```

경계가 샌 것이 아닙니다. 받은 경로를 들고만 있고, 넣을 VRF가 없어 쓰지 못하는 상태입니다. 그래서 경계는 BGP 표가 아니라 **VRF 라우팅 표**로 확인합니다.

있어야 할 쪽도 확인합니다.

```
B-BL-1#show ip route vrf TN-WEB
 B E      0.0.0.0/0 [200/0] via 172.20.2.1, Ethernet3.210
 B I      10.2.210.0/24 [200/0] via VTEP 172.17.2.43 VNI 50201 router-mac 50:bf:88:5b:f7:b0
 C        172.20.2.0/31 is directly connected, Ethernet3.210

B-BGW-1# show ip route vrf TN-INTERLINK
10.3.1.0/24, ubest/mbest: 1/0
    *via 172.17.1.200%default, [20/1], 21:25:03, bgp-65002, external, tag 65001, segid: 50301 tunnelid: 0xac1101c8 encap: VXLAN
```

Border Leaf의 TN-WEB에는 외부에서 받은 기본 경로(`B E`, eBGP)와 패브릭 안 쇼핑몰 대역(`B I`, EVPN)이 함께 있습니다. 이 둘이 한 VRF에서 만나니 Border Leaf가 그 테넌트의 출구가 됩니다. BGW의 TN-INTERLINK에는 서울 BGW VIP(172.17.1.200)에서 온 서울 대역이 `external`로 들어와 있습니다.

## 7. 그 너머: 방화벽

Border Leaf까지가 패브릭의 일이고, 그 뒤는 외부 라우터와 방화벽입니다. 외부 라우터는 테넌트마다 서브인터페이스로 받아 방화벽의 테넌트별 영역(`in-web`, `in-elec`)으로 넘깁니다. 테넌트끼리의 통신, 서버 역할별 인터넷 허용(WEB 공개, WAS는 HTTPS만, DB는 차단)은 방화벽 정책이 정합니다.

층을 나눠 보면 이렇습니다.

| 질문 | 누가 답하나 |
|---|---|
| 이 테넌트가 인터넷 쪽으로 나갈 길이 있나 | VRF 배치 (Border Leaf) |
| 나간다면 어떤 대역을 주고받나 | 경로 정책 (Border Leaf · 외부 라우터) |
| 어떤 서버가 어떤 포트로 나가나 | 방화벽 |

방화벽 정책을 `packet-tracer`로 시험하는 이야기는 다음 글에서 따로 다룹니다.

## 8. 자주 하는 실수

| 증상 | 원인 | 확인 · 고침 |
|---|---|---|
| 같은 테넌트인데 다른 리프의 대역이 안 보임 | 한쪽 RT 오타 (`65000:50201` vs `65000:52001`) | 양쪽 `show bgp evpn route-type ip-prefix`에서 경로의 RT와 VRF의 import를 나란히 비교 |
| RD를 같게 맞췄는데 안 됨 | RD는 이름표일 뿐 import를 정하지 않음 | RT를 봄 |
| 출구 장비에 VRF를 만들었는데 경로가 하나도 없음 | EOS에서 그 VRF에 주소 있는 인터페이스가 없고 BGP `router-id`도 안 정해서 VRF BGP가 꺼짐 | `show ip bgp summary vrf all`. VRF 안에 `router-id`를 적음 |
| 인터넷이 안 되는 테넌트를 "방화벽 문제"로 오래 봄 | Border Leaf에 VRF가 없어 처음부터 출구가 없음 | 방화벽보다 먼저 리프의 기본 경로 유무 확인 |
| 외부 라우터에서 경로가 수천 개 들어와 Border Leaf가 흔들림 | 받는 쪽 정책 없음 | 기본 경로만 받는 route-map + `maximum-routes` |

셋째 줄은 최종 상태에 실제로 남아 있던 것입니다. TN-CLOUD-CUST는 나중에 추가한 테넌트라 Border Leaf에 VRF는 만들었지만 외부 세션은 아직 붙이지 않았습니다. 그 상태에서 출력은 이랬습니다.

```
B-BL-1#show ip bgp summary vrf all
BGP is disabled for VRF TN-CLOUD-CUST (Missing Router ID)
```

다른 VRF는 외부 세션을 만들면서 `router-id`를 적었고, 이 VRF만 없었습니다. VRF 안에 주소를 가진 인터페이스도 없으니 EOS가 라우터 ID를 정하지 못해 그 VRF의 BGP를 꺼 둔 것입니다. 그래서 Border Leaf의 TN-CLOUD-CUST 라우팅 표는 비어 있었습니다. 결과만 보면 "출구 없음"으로 안전하게 틀렸습니다. 2-4절에서 말한 "막히는 쪽으로 틀린다"의 실제 예입니다. 하지만 의도한 상태는 아니니, VRF를 만들 때 `router-id`까지 같이 넣는 것이 맞습니다.

## 확인 문제

<details markdown="1">
<summary>1. RD와 RT 중 어느 것이 경로가 어느 VRF에 들어갈지 정하나요?</summary>

RT입니다. RD는 테넌트끼리 같은 주소를 써도 경로를 구분하기 위한 이름표이고, RT는 어느 VRF가 그 경로를 import할지 정하는 태그입니다.
</details>

<details markdown="1">
<summary>2. VRF가 없는 리프에 그 테넌트 RT가 붙은 Type-5가 오면 어떻게 되나요? 스파인이라면?</summary>

리프는 어느 VRF에도 넣지 않아 트래픽에 쓰지 않습니다. BGP 표에서까지 지우는지는 장비마다 다릅니다. 스파인이 루트 리플렉터라면 다른 장비에 반사해야 하므로 RT와 상관없이 가지고 있습니다.
</details>

<details markdown="1">
<summary>3. Border Leaf에 TN-INTERLINK VRF를 두지 않으면 어떤 두 가지가 동시에 보장되나요?</summary>

연동망 경로가 Border Leaf에 들어가지 않으니 외부로 광고될 수 없고, Border Leaf가 TN-INTERLINK로 기본 경로를 줄 수도 없으니 연동망에서 인터넷으로 나가는 길도 없습니다.
</details>

<details markdown="1">
<summary>4. VRF 배치로 경계를 정하는 방식이 필터 방식보다 보안상 나은 이유를 한 문장으로?</summary>

실수했을 때 경로가 안 보이는 쪽, 즉 막히는 쪽으로 틀리기 때문입니다. 필터 방식은 정책 한 줄 실수가 새는 쪽으로 이어집니다.
</details>

<details markdown="1">
<summary>5. 리프의 TN-INTERLINK에 "Gateway of last resort is not set"이 찍혔습니다. 정상인가요?</summary>

정상입니다. 연동망은 인터넷 출구가 없게 설계했으니 기본 경로가 없어야 맞습니다. 서울 대역만 BGW VIP를 next-hop(다음 홉)으로 들어와 있으면 됩니다.
</details>

## 참고 문서

- [RFC 4364 — BGP/MPLS IP Virtual Private Networks](https://www.rfc-editor.org/rfc/rfc4364) (4.2절 RD, 4.3.1절 RT 속성, 4.3.5절 RT로 VPN 만들기)
- [RFC 7432 — BGP MPLS-Based Ethernet VPN](https://www.rfc-editor.org/rfc/rfc7432) (7.10절 Route Target)
- [RFC 9136 — IP Prefix Advertisement in EVPN](https://www.rfc-editor.org/rfc/rfc9136) (Type-5)
- [RFC 9135 — Integrated Routing and Bridging in EVPN](https://www.rfc-editor.org/rfc/rfc9135) (대칭 IRB, L3 VNI)
- [Arista EOS — EVPN 설정](https://www.arista.com/en/um-eos/eos-configuring-evpn) (VRF, 대칭 IRB, Type-5)
- [Arista EOS — EVPN 예시 설정 (멀티 테넌트)](https://www.arista.com/en/um-eos/eos-sample-configurations)
- [Cisco Nexus 9000 VXLAN 설정 가이드 10.2(x) — VXLAN BGP EVPN](https://www.cisco.com/c/en/us/td/docs/dcn/nx-os/nexus9000/102x/configuration/vxlan/cisco-nexus-9000-series-nx-os-vxlan-configuration-guide-release-102x/m_configuring_vxlan_bgp_evpn.html) (테넌트 VRF, L3 VNI)
