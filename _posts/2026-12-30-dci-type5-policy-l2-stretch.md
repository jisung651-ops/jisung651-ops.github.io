---
date: 2026-12-30 10:10:00 +0900
order: 12
part: 구축
title: "12. 사이트 사이에 무엇을 넘길까: Type-5 허용 목록, 선택적 L2 연장, 공통 인터넷 출구"
description: "EVPN Multi-Site에서 두 데이터센터가 모든 것을 나누지 않게 하는 방법. BGW의 route-map으로 Type-5를 허용 목록만 통과시키고, L2는 필요한 VNI만 연장하고, 한쪽 사이트의 인터넷 출구를 다른 사이트가 함께 쓰는 구성을 실제 설정과 라우팅 표로 정리"
tags: [EVPN, Multi-Site, BGW, Route-Map, DCI]
---

[11편]({% post_url 2026-12-30-evpn-multisite-pip-vip %})에서 BGW가 두 사이트를 어떻게 잇는지 봤습니다. 그런데 이을 수 있다고 해서 모든 것을 이어야 하는 것은 아닙니다. 두 데이터센터를 따로 운영하는 이유는 한쪽 문제가 다른 쪽으로 번지지 않게 하려는 것인데, 모든 경로와 모든 L2를 나누면 그 이유가 사라집니다.

이 글은 **무엇을 넘기고 무엇을 안 넘길지** 정하는 이야기입니다. 서울과 부산 사이에서 서비스마다 넘기는 방식이 달랐습니다.

<div class="callout" markdown="1">
**이 글에서 알게 되는 것**

- BGW에서 경로를 거를 때 왜 Type-5만 허용 목록으로 거르고 나머지 경로 종류는 따로 다루는가
- L2를 사이트 사이로 늘릴 때와 L3만 넘길 때는 어떻게 고르는가
- 한 사이트의 인터넷 출구를 다른 사이트가 같이 쓰려면 무엇이 필요한가
</div>

## 1. 배경: 요구사항

| ID | 요구 | 방식 |
|---|---|---|
| 04-1 | 연동 기반 | DCI는 IPv4 BGP로 주소만 나르고, BGW끼리 MP-eBGP EVPN |
| 04-2 | 연동하면서 IP 유지 | L3 VNI + 필요한 서비스만 L2 VNI |
| 04-3 | 부산 출구 공유 | 대한전자는 부산의 기본 경로를 서울도 씀 |
| 04-4 | 경로 제어 | VRF/RT로 1차, prefix-list · route-map으로 2차 |
| 04-5 | 경로 유지 | BGW Anycast VIP로 ECMP |

1차 경계는 [9편]({% post_url 2026-12-30-rt-tenant-boundary %})에서 본 VRF 배치입니다. BGW에는 사이트 사이 테넌트(503xx)의 VRF만 있습니다. 이 글은 그 위에 얹은 2차 경계, 즉 **같은 테넌트 안에서도 어떤 경로를 넘길지**를 다룹니다.

## 2. 동작 원리

### 2-1. 서비스마다 넘는 방식이 다르다

![서비스마다 다른 방식](/assets/img/dci/dci-services.svg)

| 서비스 | 서울 | 부산 | 넘는 방식 |
|---|---|---|---|
| TN-INTERLINK (연동망) | 10.3.1.0/24 | 10.3.2.0/24 | L3만. 서로의 서브넷을 Type-5로 |
| TN-DR-REPL (DR 복제) | 10.3.21.0/24 | 10.3.22.0/24 | L3만 |
| TN-GROUP-ERP | 10.3.50.0/24 | 10.3.50.0/24 | L2 연장 (VNI 10350) |
| TN-DAEHAN-ELEC (대한전자) | 10.3.30.0/24 | 10.3.30.0/24 | L2 연장 (VNI 10330) + 부산 기본 경로 공유 |

기준은 단순합니다. **양쪽에 같은 서브넷이 있어야 하면 L2 연장, 아니면 L3만.** 같은 서브넷이 필요한 경우는 서버가 사이트를 옮겨도 IP를 바꾸면 안 될 때입니다. 장애 때 다른 사이트에서 같은 IP로 서비스를 다시 띄우거나, 애플리케이션이 같은 L2에 있다고 가정하는 경우입니다.

L2 연장에는 대가가 있습니다. BUM이 사이트를 넘고, 한쪽의 L2 문제(루프, 브로드캐스트 폭주)가 다른 쪽에 닿을 수 있습니다. 그래서 필요한 VNI만 엽니다.

### 2-2. L2 연장은 VNI마다 켠다

BGW에는 L2 VNI 세 개가 있지만, 사이트를 넘는 것은 두 개뿐입니다.

```
interface nve1
  member vni 10310                         ! INTERLINK: 사이트 안에서만
    ingress-replication protocol bgp
  member vni 10330                         ! 대한전자: 사이트 사이로
    multisite ingress-replication
    ingress-replication protocol bgp
  member vni 10350                         ! ERP: 사이트 사이로
    multisite ingress-replication
    ingress-replication protocol bgp
```

`ingress-replication protocol bgp`는 사이트 **안** 복제, `multisite ingress-replication`은 사이트 **사이** 복제입니다. BGW는 이 둘을 따로 다룹니다. 사이트 안에서 받은 BUM을 다른 사이트 BGW로 복제할지, 다른 사이트에서 받은 BUM을 사이트 안으로 복제할지를 VNI마다 정합니다. 10310에는 두 번째 줄이 없으니 연동망의 L2는 각 사이트 안에 머뭅니다. 연동망은 서브넷이 서로 다르니 L2가 넘어갈 이유가 없습니다.

### 2-3. Type-5는 허용 목록으로

L3로 넘기는 경로는 BGW 사이 EVPN 세션에 route-map을 걸어 거릅니다. 부산 BGW의 설정입니다.

```
ip prefix-list EVPN-SITE-A seq 10310 permit 10.3.1.0/24     ! 서울 연동망
ip prefix-list EVPN-SITE-A seq 10320 permit 10.3.21.0/24    ! 서울 DR
ip prefix-list EVPN-SITE-B seq 20    permit 0.0.0.0/0       ! 부산 기본 경로
ip prefix-list EVPN-SITE-B seq 10310 permit 10.3.2.0/24     ! 부산 연동망
ip prefix-list EVPN-SITE-B seq 10320 permit 10.3.22.0/24    ! 부산 DR

route-map RM-EVPN-OUT permit 10
  match ip address prefix-list EVPN-SITE-B
  match evpn route-type 5
route-map RM-EVPN-OUT permit 20
  match evpn route-type 2
route-map RM-EVPN-OUT permit 30
  match evpn route-type 3
route-map RM-EVPN-OUT permit 40
  match evpn route-type 1
```

받는 쪽(`RM-EVPN-IN`)도 같은 모양이고, 목록만 서울 것(`EVPN-SITE-A`)입니다. 내보낼 때 한 번, 받을 때 한 번 거르니 한쪽 설정이 실수로 열려도 다른 쪽에서 막힙니다.

![route-map 평가](/assets/img/dci/dci-routemap.svg)

왜 순번 10에 match를 두 개 넣었을까요? NX-OS route-map에서 한 순번 안의 match 여러 개는 **모두 맞아야(AND)** 합니다. 그래서 순번 10은 "허용 목록에 있는 **Type-5**"에만 걸립니다.

만약 `route-type 5` 조건 없이 prefix-list만 걸면 어떻게 될까요? Type-2(MAC/IP)와 Type-3(IMET)도 순번 10에서 prefix-list와 비교됩니다. 이 경로들은 허용 목록의 서브넷과 맞을 리가 없으니 떨어지고, 뒤 순번이 없다면 그대로 버려집니다. L2 연장이 통째로 멈춥니다. 경로 종류마다 순번을 나눈 이유가 이것입니다.

| 경로 종류 | 순번 | 왜 통과시키나 |
|---|---|---|
| Type-5 (IP 프리픽스) | 10, 목록에 있을 때만 | L3로 넘길 서브넷과 기본 경로 |
| Type-2 (MAC · MAC/IP) | 20 | L2 연장 VNI의 호스트 |
| Type-3 (IMET) | 30 | L2 연장 VNI의 BUM 복제 목록 |
| Type-1 (Ethernet A-D) | 40 | 멀티홈 관련 |
| 그 밖 | 암묵적 deny | 목록에 없는 Type-5 등 |

prefix-list의 순번을 10310, 10320으로 쓴 것은 작은 습관입니다. VLAN 310, 320과 숫자를 맞춰서 목록을 볼 때 어느 서비스 줄인지 바로 알 수 있게 했습니다.

### 2-4. 같은 서브넷이 양쪽에 있을 때 L3는 어떻게 되나

대한전자는 10.3.30.0/24가 양쪽에 있습니다. 이 서브넷은 허용 목록에 없습니다. 그러니 Type-5로는 넘어가지 않습니다. 만약 넘긴다면 서울 BGW 입장에서 10.3.30.0/24가 "내 사이트에도 있고 부산에도 있는" 경로가 되어 엉뚱한 쪽으로 보낼 수 있습니다.

대신 **호스트 단위**로 넘어갑니다. L2 연장 VNI의 호스트는 Type-2(MAC/IP)로 광고되고, 이 경로에는 L3 VNI 정보도 함께 실려서 VRF에 /32 경로로 들어갑니다. 부산 BGW의 대한전자 VRF를 보면 서울 호스트 10.3.30.11이 /32로 서울 VIP를 향해 있습니다(6절). Type-5 허용 목록에 /32는 없으니, 이 경로는 Type-2에서 온 것입니다. 서브넷은 각자, 호스트는 정확한 위치로 갑니다.

### 2-5. 공통 인터넷 출구

대한전자는 서울에 인터넷 출구가 없습니다. 부산의 출구(Border Leaf → 외부 라우터 → 방화벽)를 같이 씁니다. 경로가 퍼지는 순서는 이렇습니다.

| 단계 | 장비 | 기본 경로의 next-hop |
|---|---|---|
| 1 | 외부 라우터 → 부산 Border Leaf | 외부 라우터 (eBGP) |
| 2 | 부산 Border Leaf → 부산 BGW (EVPN Type-5) | Border Leaf VTEP 172.17.2.51 |
| 3 | 부산 BGW → 서울 BGW (허용 목록 seq 20) | 부산 VIP 172.17.2.200 (BGW가 다시 만들어 광고) |
| 4 | 서울 BGW → 서울 리프 | 서울 VIP 172.17.1.200 |

3단계에서 BGW가 경로를 **다시 만들어 광고**하는 것이 11편에서 본 Multi-Site의 핵심입니다. 서울은 부산 Border Leaf의 주소를 모릅니다. 서울이 아는 것은 부산 VIP뿐입니다. 부산 안의 구조가 바뀌어도 서울은 영향을 받지 않습니다.

이 방식이 성립하려면 돌아오는 길도 같아야 합니다. 방화벽은 상태를 기억하니, 나간 길과 돌아오는 길이 다른 방화벽을 지나면 응답이 막힙니다. 이 망은 대한전자 출구가 부산 하나뿐이라 대칭이 자연스럽게 맞습니다.

### 2-6. DCI에는 세 주소만 보인다

DCI 라우터는 VXLAN을 모릅니다. BGW 사이 바깥 IP만 나르면 됩니다. 그래서 BGW가 DCI 쪽으로 광고하는 주소도 셋뿐입니다.

```
ip prefix-list UL-TO-DCI seq 10 permit 172.16.2.61/32    ! 라우터 ID (EVPN 세션)
ip prefix-list UL-TO-DCI seq 20 permit 172.17.2.61/32    ! PIP
ip prefix-list UL-TO-DCI seq 30 permit 172.17.2.200/32   ! VIP
route-map RM-UL-TO-DCI permit 10
  match ip address prefix-list UL-TO-DCI
```

사이트 안 리프 VTEP, 스파인 루프백, 링크 주소는 DCI에 나가지 않습니다. 사이트 사이에서 보이는 것을 최소로 줄이는 원칙이 언더레이에도 그대로 적용됩니다.

## 3. 표준과 용어

| 개념 | 표준 | NX-OS |
|---|---|---|
| EVPN 사이트 간 연결 · 게이트웨이 | RFC 9014 | `evpn multisite border-gateway` |
| Type-5 | RFC 9136 | `match evpn route-type 5` |
| Type-2 · 3 · 1 | RFC 7432 | `match evpn route-type 2 · 3 · 1` |
| 대칭 IRB (Type-2에 L3 VNI 함께) | RFC 9135 | VRF에 /32 설치 |
| 사이트 안 · 사이트 사이 복제 | RFC 9014 (BUM 처리) | `ingress-replication protocol bgp` · `multisite ingress-replication` |

## 4. 설계 판단

| 고를 것 | 고른 것 | 다른 선택 | 이유와 대가 |
|---|---|---|---|
| L3 경로 | 허용 목록 | 테넌트 경로 전부 | 새 서브넷이 자동으로 넘어가지 않음. 대신 서브넷을 늘릴 때마다 목록도 고쳐야 함 |
| 목록 적용 | 양쪽 BGW의 IN · OUT 둘 다 | 한쪽만 | 한쪽 실수를 다른 쪽이 막음. 설정은 두 배 |
| L2 연장 | VNI마다 `multisite ingress-replication` | 모든 L2 VNI | BUM과 L2 장애가 필요한 VNI로만 넘어감 |
| 같은 서브넷 L3 | 호스트 /32 (Type-2) | 서브넷 Type-5 | 엉뚱한 사이트로 가지 않음. 호스트 수만큼 경로가 늚 |
| 인터넷 | 부산 출구 공유 | 사이트마다 출구 | 방화벽 · 공인 주소 · 정책이 한 곳. 대신 서울의 인터넷이 DCI와 부산에 기대게 됨 |
| DCI 광고 | RID · PIP · VIP만 | 사이트 언더레이 전체 | 전송망이 사이트 내부를 모름 |

출구 공유의 대가는 분명히 적어 둘 필요가 있습니다. DCI 회선이나 부산 출구가 끊기면 서울 대한전자도 인터넷이 끊깁니다. 이 망은 DCI 라우터 사이가 단일 회선이라 이 위험이 그대로 남았고, 설계 때부터 "단일 회선과 사이트별 DCI 단일 장비의 장애 영향"을 위험 항목으로 적어 두었습니다. BGW Anycast VIP로 이중화한 것은 BGW 구간이지 DCI 회선이 아닙니다.

## 5. 설정에서 놓치기 쉬운 것

EVPN 피어에 정책을 거는 위치입니다.

```
router bgp 65002
  neighbor 172.16.1.61
    remote-as 65001
    description A-BGW-1-EVPN
    update-source loopback0
    ebgp-multihop 5
    peer-type fabric-external              ! 상대가 다른 사이트 BGW
    address-family l2vpn evpn
      send-community
      send-community extended
      route-map RM-EVPN-IN in
      route-map RM-EVPN-OUT out
```

`peer-type fabric-external`이 "이 피어는 다른 사이트"라고 알려 주고, BGW는 이 피어로 보낼 때 경로를 다시 만듭니다(next-hop(다음 홉) = VIP). route-map은 이 피어와 주고받는 경로에만 걸립니다. 사이트 안 스파인과의 세션에는 이 정책을 걸지 않습니다. 사이트 안에서는 모든 경로가 오가야 하기 때문입니다.

## 6. 확인: 라우팅 표와 NVE

### NVE: 어느 VNI가 사이트를 넘나

```
B-BGW-1# show nve vni
Interface VNI      Multicast-group   State Mode Type [BD/VRF]      Flags
--------- -------- ----------------- ----- ---- ------------------ -----
nve1      10310    UnicastBGP        Up    CP   L2 [310]
nve1      10330    UnicastBGP        Up    CP   L2 [330]           MS-IR
nve1      10350    UnicastBGP        Up    CP   L2 [350]           MS-IR
nve1      50301    n/a               Up    CP   L3 [TN-INTERLINK]
nve1      50302    n/a               Up    CP   L3 [TN-DAEHAN-ELEC]
nve1      50303    n/a               Up    CP   L3 [TN-DR-REPL]
nve1      50304    n/a               Up    CP   L3 [TN-GROUP-ERP]
```

`Flags`의 `MS-IR`(Multisite Ingress Replication)이 붙은 10330 · 10350만 사이트를 넘는 L2입니다. 설정을 읽지 않아도 이 한 줄로 확인됩니다.

### 서울 BGW: 기본 경로는 부산 VIP로

```
A-BGW-1# show ip route vrf TN-DAEHAN-ELEC
0.0.0.0/0, ubest/mbest: 1/0
    *via 172.17.2.200%default, [20/2000], 21:25:01, bgp-65001, external, tag 65002, segid: 50302 tunnelid: 0xac1102c8 encap: VXLAN
10.3.30.0/24, ubest/mbest: 1/0
    *via 172.17.1.41%default, [200/0], 5d09h, bgp-65001, internal, tag 65001, segid: 50302 tunnelid: 0xac110129 encap: VXLAN
10.3.30.11/32, ubest/mbest: 1/0
    *via 172.17.1.106%default, [200/0], 5d09h, bgp-65001, internal, tag 65001, segid: 50302 tunnelid: 0xac11016a encap: VXLAN
```

### 부산 BGW: 기본 경로는 Border Leaf로, 서울 호스트는 서울 VIP로

```
B-BGW-1# show ip route vrf TN-DAEHAN-ELEC
0.0.0.0/0, ubest/mbest: 1/0
    *via 172.17.2.51%default, [200/0], 5d06h, bgp-65002, internal, tag 65012, segid: 50302 tunnelid: 0xac110233 encap: VXLAN
10.3.30.0/24, ubest/mbest: 1/0
    *via 172.17.2.101%default, [200/0], 21:30:27, bgp-65002, internal, tag 65002, segid: 50302 tunnelid: 0xac110265 encap: VXLAN
10.3.30.11/32, ubest/mbest: 1/0
    *via 172.17.1.200%default, [20/2000], 21:25:03, bgp-65002, external, tag 65001, segid: 50302 tunnelid: 0xac1101c8 encap: VXLAN
```

두 표를 나란히 읽으면 이 글의 내용이 다 보입니다.

| 줄 | 서울 BGW | 부산 BGW | 읽는 법 |
|---|---|---|---|
| 0.0.0.0/0 | 부산 VIP, `external`, `tag 65002` | Border Leaf .51, `internal`, `tag 65012` | 기본 경로는 외부 라우터(AS 65012)에서 들어와 부산 안을 거쳐 서울로. 서울은 부산 VIP만 앎 |
| 10.3.30.0/24 | 서울 리프 .41 | 부산 리프 .101 | 같은 서브넷이 양쪽에 있고, 각자 자기 사이트 것을 씀. 사이트를 넘지 않음 |
| 10.3.30.11/32 | 서울 리프 .106 (`internal`) | 서울 VIP (`external`) | 서울 호스트 하나는 정확한 위치로. 부산은 Type-2로 받음 |
| `tunnelid` | `0xac1102c8` | `0xac1101c8` | next-hop을 16진수로 쓴 값. `ac.11.02.c8` = 172.17.2.200 |

`tag`는 AS_PATH의 맨 앞 AS, 즉 경로를 바로 넘겨준 AS입니다. AS_PATH가 비어 있으면 자기 AS가 나옵니다. 서울 기본 경로의 `tag 65002`는 "부산에서 왔다", 부산 기본 경로의 `tag 65012`는 "외부 라우터에서 왔다"는 뜻입니다.

### 패킷: L2 연장 구간의 바깥 헤더

L2 연장 서비스는 DCI 구간 캡처로 확인했습니다. 서울 대한전자 호스트 10.3.30.11에서 부산 10.3.30.21로 ping을 보내고 BGW–DCI 구간에서 잡은 결과는 이랬습니다.

| 칸 | 값 | 뜻 |
|---|---|---|
| 바깥 출발지 | 172.17.1.61 | 서울 BGW의 PIP (11편에서 본 동작) |
| 바깥 목적지 | 172.17.2.200 | 부산 VIP |
| VNI | 10330 | L3 VNI가 아니라 **L2 VNI**. 같은 서브넷이라 라우팅 없이 브리징 |
| 안쪽 | 10.3.30.11 → 10.3.30.21 | 같은 /24 |

같은 서비스라도 인터넷으로 나가는 트래픽은 L3 VNI 50302로, 같은 서브넷끼리는 L2 VNI 10330으로 실립니다. VNI 번호를 보면 그 패킷이 라우팅된 것인지 브리징된 것인지 알 수 있습니다.

## 7. 자주 하는 실수

| 증상 | 원인 | 고침 |
|---|---|---|
| 허용 목록을 건 순간 L2 연장이 끊김 | prefix-list만 걸고 `route-type 5` 조건과 Type-2 · 3 순번을 안 둠 | 경로 종류마다 순번을 나눔 (2-3절) |
| 새 서브넷이 다른 사이트에서 안 보임 | 허용 목록에 안 넣음 | 의도한 동작. 넣을 때는 양쪽 BGW의 IN · OUT 목록 모두 |
| L2 연장 VNI인데 다른 사이트로 ARP가 안 감 | `multisite ingress-replication` 빠짐 | `show nve vni`에서 `MS-IR` 확인 |
| 같은 서브넷의 호스트가 엉뚱한 사이트로 감 | 같은 서브넷을 Type-5로도 넘김 | 같은 서브넷은 목록에서 빼고 Type-2 호스트 경로에 맡김 |
| 서울에서 인터넷은 되는데 응답이 가끔 안 옴 | 출구가 둘이 되어 나간 방화벽과 돌아오는 방화벽이 다름 | 출구를 하나로 두거나 경로를 대칭으로 맞춤 |
| DCI 라우터에 사이트 내부 주소가 잔뜩 보임 | 언더레이 광고를 거르지 않음 | RID · PIP · VIP만 내보내는 route-map |

## 확인 문제

<details markdown="1">
<summary>1. BGW route-map에서 prefix-list와 route-type 5를 같은 순번에 넣는 이유는?</summary>

한 순번 안의 match는 AND라서 "허용 목록에 있는 Type-5"만 고르게 됩니다. prefix-list만 두면 Type-2 · Type-3도 그 목록과 비교되어 떨어지고, L2 연장에 필요한 경로가 버려집니다.
</details>

<details markdown="1">
<summary>2. 양쪽 사이트에 같은 서브넷이 있을 때 그 서브넷을 Type-5로 넘기지 않는 이유는?</summary>

받는 쪽 입장에서 같은 서브넷이 자기 사이트와 다른 사이트에 동시에 있게 되어, 자기 사이트 호스트로 갈 트래픽을 다른 사이트로 보낼 수 있습니다. 호스트 단위 경로(Type-2 MAC/IP)로 정확한 위치를 알리는 편이 맞습니다.
</details>

<details markdown="1">
<summary>3. show nve vni에서 사이트를 넘는 L2 VNI를 어떻게 알아보나요?</summary>

Flags 칸의 MS-IR(Multisite Ingress Replication)입니다. 이 표시가 없는 L2 VNI는 사이트 안에서만 복제됩니다.
</details>

<details markdown="1">
<summary>4. 서울 BGW의 기본 경로 next-hop이 부산 Border Leaf가 아니라 부산 VIP인 이유는?</summary>

부산 BGW가 다른 사이트로 경로를 보낼 때 next-hop을 자기 VIP로 바꿔 다시 만들어 광고하기 때문입니다. 서울은 부산 내부 구조를 모르고, 부산 VIP까지만 보내면 부산 BGW가 Border Leaf로 다시 싸서 보냅니다.
</details>

<details markdown="1">
<summary>5. 부산 출구를 서울이 같이 쓰는 구성의 가장 큰 위험은?</summary>

서울의 인터넷이 DCI 회선과 부산 출구에 기대게 된다는 점입니다. BGW를 Anycast VIP로 이중화해도 DCI 회선이 하나면 그 회선 장애에 서울 인터넷도 함께 끊깁니다.
</details>

## 참고 문서

- [RFC 9014 — Interconnect Solution for EVPN Overlay Networks](https://www.rfc-editor.org/rfc/rfc9014)
- [RFC 9136 — IP Prefix Advertisement in EVPN](https://www.rfc-editor.org/rfc/rfc9136)
- [RFC 7432 — BGP MPLS-Based Ethernet VPN](https://www.rfc-editor.org/rfc/rfc7432) (7절 경로 종류)
- [RFC 9135 — Integrated Routing and Bridging in EVPN](https://www.rfc-editor.org/rfc/rfc9135)
- [Cisco Nexus 9000 VXLAN 설정 가이드 10.2(x) — Multi-Site](https://www.cisco.com/c/en/us/td/docs/dcn/nx-os/nexus9000/102x/configuration/vxlan/cisco-nexus-9000-series-nx-os-vxlan-configuration-guide-release-102x/m_configuring_multisite_93x.html) (BGW, multisite ingress-replication, peer-type fabric-external)
- [Cisco VXLAN EVPN Multi-Site 설계 백서](https://www.cisco.com/c/en/us/products/collateral/switches/nexus-9000-series-switches/white-paper-c11-739942.html)
