---
date: 2026-12-30 09:20:00 +0900
order: 3
part: 기초
title: "03. Flood & Learn에서 BGP EVPN으로: BUM 처리 비교"
description: "VXLAN에서 브로드캐스트 · 모르는 유니캐스트 · 멀티캐스트(BUM)를 어떻게 나르는지, 언더레이 멀티캐스트와 ingress replication을 실제 장비 출력으로 비교"
tags: [VXLAN, EVPN, BUM, PIM, Multicast]
---

VXLAN은 L2를 L3 위에 싣는 기술입니다. 그런데 L2에는 L3에 없는 버릇이 하나 있습니다. 누구에게 보낼지 모르면 **일단 다 뿌린다**는 것입니다. ARP 요청이 그렇고, 주소를 아직 모르는 유니캐스트도 그렇습니다.

언더레이는 라우팅되는 IP 망이라 "다 뿌리기"가 없습니다. 그래서 VXLAN은 이 트래픽을 따로 날라야 합니다. 이 글은 그 방법 두 가지를 같은 프로젝트의 1세대 망과 2세대 망에서 나란히 봅니다.

<div class="callout" markdown="1">
**이 글에서 알게 되는 것**

- BUM은 무엇이고, VXLAN은 왜 이걸 따로 처리해야 하는가
- 언더레이 멀티캐스트와 ingress replication은 각각 어떻게 동작하고 무엇을 요구하는가
- "MAC을 어떻게 배우나"와 "BUM을 어떻게 복제하나"가 왜 서로 다른 질문인가
</div>

## 1. BUM이 무엇이고 왜 문제인가

| 글자 | 뜻 | 예 |
|---|---|---|
| B | Broadcast | ARP 요청, DHCP Discover |
| U | Unknown unicast | 스위치가 아직 목적지 MAC을 배우지 못한 프레임 |
| M | Multicast | 서버끼리 쓰는 L2 멀티캐스트 |

일반 스위치는 이런 프레임을 같은 VLAN의 모든 포트로 내보냅니다. VXLAN에서는 "같은 VLAN의 모든 포트"가 여러 리프(VTEP)에 흩어져 있습니다. 그래서 VTEP은 BUM 프레임 하나를 **같은 VNI를 가진 다른 VTEP 모두에게** 보내야 합니다.

문제는 두 가지입니다.

1. **누구에게 보내야 하나?** 같은 VNI를 가진 VTEP 목록을 어떻게 아는가
2. **어떻게 복제하나?** 하나를 여러 개로 늘리는 일을 네트워크가 하나, 보내는 VTEP이 하나

## 2. 동작 원리

![멀티캐스트와 ingress replication 비교](/assets/img/bum/bum-replication.svg)

### 2-1. 방법 ① 언더레이 멀티캐스트

VNI마다 멀티캐스트 그룹을 하나씩 정합니다. 1세대 망에서는 이랬습니다.

| VNI | 서비스 | 멀티캐스트 그룹 |
|---|---|---|
| 10110 | NTP | 239.1.1.10 |
| 10120 | SYSLOG | 239.1.1.20 |

동작은 이렇습니다.

1. 각 VTEP은 자기가 가진 VNI의 그룹에 **가입**합니다. 언더레이 라우터에게 "239.1.1.10으로 오는 건 나한테도 줘"라고 알리는 것입니다(PIM Join).
2. 서버가 ARP를 보내면 VTEP은 VXLAN으로 싸서 바깥 목적지를 **그룹 주소 239.1.1.10**으로 보냅니다. 딱 한 개만 보냅니다.
3. 언더레이가 그 패킷을 가입한 VTEP들에게 **복제해서** 나눠 줍니다.
4. 받은 VTEP은 바깥 출발지 IP(보낸 VTEP)와 안쪽 출발지 MAC을 짝지어 기억합니다. 다음부터 그 MAC으로 가는 유니캐스트는 그 VTEP으로 바로 보냅니다.

4번이 **Flood & Learn(F&L)**입니다. 일단 뿌리고(flood), 돌아오는 패킷을 보고 배웁니다(learn). 제어 평면 없이 데이터 평면만으로 배우는 방식이고, RFC 7348이 처음 설명한 VXLAN이 이 방식입니다.

**PIM-SM과 RP.** 언더레이에서 멀티캐스트 트리를 만드는 프로토콜이 PIM입니다. Sparse Mode(PIM-SM)에서는 가입자와 송신자가 처음에 **RP(Rendezvous Point)**라는 약속 장소에서 만납니다. 가입자는 RP 쪽으로 Join을 보내 공유 트리(`*,G`)를 만들고, 송신자는 RP에 등록합니다.

**Anycast RP.** RP가 한 대면 그 장비가 죽을 때 BUM이 멈춥니다. 그래서 스파인 두 대가 **같은 RP 주소(172.16.1.250)**를 나눠 갖게 합니다. 라우팅상 가까운 쪽이 RP 역할을 하고, 두 RP는 서로 등록 정보를 넘겨 같은 송신자 정보를 유지합니다(RFC 4610).

```
ip pim rp-address 172.16.1.250 group-list 239.1.0.0/16
ip pim anycast-rp 172.16.1.250 172.16.1.11
ip pim anycast-rp 172.16.1.250 172.16.1.12
```

`anycast-rp` 두 줄은 "172.16.1.250이라는 RP 주소를 172.16.1.11, 172.16.1.12 두 장비가 같이 쓴다"는 뜻입니다.

### 2-2. 방법 ② Ingress Replication

언더레이에 멀티캐스트를 쓰지 않습니다. 대신 **보내는 VTEP이 직접** 같은 VNI를 가진 VTEP 수만큼 복사해서 각각 유니캐스트로 보냅니다. Head-end replication이라고도 부릅니다.

그러려면 "같은 VNI를 가진 VTEP 목록"이 있어야 합니다. 이 목록을 손으로 적을 수도 있지만(정적), EVPN에서는 **Type-3 경로(Inclusive Multicast Ethernet Tag, IMET)**로 자동으로 배웁니다. 각 VTEP이 "나는 VNI 10310을 갖고 있고, BUM은 ingress replication으로 받겠다"고 광고합니다. 받는 방식은 경로에 붙는 PMSI Tunnel 속성에 적혀 있습니다.

EVPN은 MAC도 다르게 배웁니다. 리프가 자기 서버의 MAC · IP를 **Type-2 경로**로 미리 광고합니다. 그래서 대부분의 유니캐스트는 처음부터 어디로 보낼지 알고, unknown unicast 자체가 줄어듭니다. ARP 억제를 켜면 ARP 브로드캐스트도 리프가 대신 답해서 줄어듭니다.

### 2-3. 두 축을 나눠 보기

여기서 자주 헷갈리는 점이 있습니다. "F&L이냐 EVPN이냐"와 "멀티캐스트냐 ingress replication이냐"는 **서로 다른 질문**입니다.

![학습 방식과 복제 방식은 따로 고른다](/assets/img/bum/bum-matrix.svg)

- MAC을 어떻게 배우나: 데이터 평면(F&L) / 제어 평면(EVPN)
- BUM을 어떻게 복제하나: 언더레이 멀티캐스트 / ingress replication

그래서 EVPN에 멀티캐스트를 함께 쓸 수도 있습니다. NX-OS에서는 EVPN VNI에도 `mcast-group`을 줄 수 있습니다. 이 프로젝트의 1세대 망은 왼쪽 위(F&L + 멀티캐스트), 2세대 망은 오른쪽 아래(EVPN + ingress replication)였습니다.

## 3. 표준과 용어

| 개념 | 표준 | 장비 용어 |
|---|---|---|
| VXLAN과 멀티캐스트 매핑 | RFC 7348 (4.2절) | NX-OS `mcast-group` |
| PIM-SM | RFC 7761 | `ip pim sparse-mode` |
| PIM으로 Anycast RP | RFC 4610 | NX-OS `ip pim anycast-rp` |
| EVPN Type-3 (IMET) | RFC 7432 (7.3절) | Arista `imet` |
| PMSI Tunnel 속성 | RFC 6514 | - |
| EVPN을 VXLAN에 쓰기 | RFC 8365 | - |
| Ingress replication | - | NX-OS `ingress-replication protocol bgp`, Arista "headend" |

## 4. 설계 판단

| 항목 | 언더레이 멀티캐스트 | Ingress replication |
|---|---|---|
| 언더레이 요구 | PIM, RP(이중화), 그룹 계획 | 유니캐스트 라우팅만 |
| 보내는 VTEP 부담 | 1개만 보냄 | VTEP 수 − 1 개 복사 |
| 업링크 대역 | BUM 크기만큼 | BUM 크기 × (VTEP 수 − 1) |
| 규모가 클 때 | 유리 | VTEP 수에 비례해 부담 증가 |
| 운영 · 장애 분석 | 멀티캐스트 트리까지 봐야 함 | 단순 |
| 벤더 섞기 | PIM 동작 차이까지 맞춰야 함 | 쉬움 |

계산 예로, VTEP이 20대이고 어떤 VNI의 BUM이 10 Mbps라면 ingress replication에서는 보내는 VTEP의 업링크로 약 190 Mbps(10 × 19)가 나갑니다. 멀티캐스트라면 10 Mbps 하나입니다.

이 프로젝트에서는 이렇게 골랐습니다.

| 망 | 고른 것 | 이유 |
|---|---|---|
| 1세대 업무망 | F&L + 멀티캐스트 (그대로 유지) | 이미 운영 중인 망. 요구사항이 "기존 방식 유지, 영향 최소화"라 새 Pod도 같은 방식으로 붙임 |
| 2세대 대외망 | EVPN + ingress replication | Nexus와 Arista를 섞는 새 패브릭. PIM을 빼서 벤더 간 맞출 것을 줄임. VTEP 수가 많지 않아 복제 부담도 작음 |

## 5. 설정

**1세대 리프 (NX-OS, F&L + 멀티캐스트)**

```
feature pim
ip pim rp-address 172.16.1.250 group-list 239.1.0.0/16

interface nve1
  member vni 10110
    mcast-group 239.1.1.10
  member vni 10120
    mcast-group 239.1.1.20
```

`host-reachability protocol bgp`가 없습니다. BGP로 MAC을 배우지 않는다는 뜻, 즉 F&L입니다. 업링크와 VTEP 루프백에는 `ip pim sparse-mode`가 들어가야 합니다.

**2세대 리프 (Arista EOS, EVPN + ingress replication)**

```
interface Vxlan1
   vxlan source-interface Loopback1
   vxlan udp-port 4789
   vxlan vlan 310 vni 10310
   vxlan vlan 330 vni 10330
   vxlan vrf TN-INTERLINK vni 50301
```

멀티캐스트 설정이 아예 없습니다. 복제 목록은 BGP EVPN의 Type-3에서 채워집니다.

## 6. 확인: 출력 읽기

### 1세대: 멀티캐스트 트리와 데이터 평면 학습

```
A-NEW-LF-1# show nve vni
Interface VNI      Multicast-group   State Mode Type [BD/VRF]      Flags
--------- -------- ----------------- ----- ---- ------------------ -----
nve1      10110    239.1.1.10        Up    DP   L2 [110]
nve1      10120    239.1.1.20        Up    DP   L2 [120]
```

`Mode`가 `DP`(Data Plane)입니다. MAC을 데이터 평면에서 배운다는 뜻입니다. EVPN이면 `CP`(Control Plane)로 나옵니다.

```
A-NEW-LF-1# show ip mroute
(*, 239.1.1.10/32), uptime: 1w4d, nve ip pim
  Incoming interface: Ethernet1/1, RPF nbr: 172.18.1.64
  Outgoing interface list: (count: 1)
    nve1, uptime: 1w4d, nve

(172.17.1.102/32, 239.1.1.10/32), uptime: 1w4d, nve mrib ip pim
  Incoming interface: loopback1, RPF nbr: 172.17.1.102
```

| 항목 | 읽는 법 |
|---|---|
| `(*, 239.1.1.10)` | 공유 트리. 들어오는 곳이 업링크(RP 방향), 나가는 곳이 `nve1`. **이 VTEP이 그룹에 가입해서 BUM을 받고 있다**는 뜻 |
| `(172.17.1.102, 239.1.1.10)` | 출발지가 자기 VTEP 주소, 들어오는 곳이 `loopback1`. **이 VTEP이 그룹으로 BUM을 보내는 송신자**라는 뜻 |

VTEP은 같은 그룹의 가입자이면서 송신자이기도 합니다. 그래서 두 줄이 함께 보입니다.

```
A-NEW-LF-1# show nve peers detail
Peer-Ip: 172.17.1.104
    Peer State          : Up
    Router-Mac          : n/a
    Learnt CP VNIs      :
```

`Learnt CP VNIs`가 비어 있습니다. 이 피어는 BGP로 배운 게 아니라, 그 VTEP에서 VXLAN 패킷이 와서 알게 된 피어입니다.

이 망의 시험 기록에는 MAC 테이블에서 원격 MAC이 `nve1(172.17.1.104)`로 학습된 모습과, NEW Pod 업링크에서 잡은 캡처(바깥 IP `172.17.1.102 → 239.1.1.10`, UDP 4789, VNI 10110, 안쪽은 ARP 브로드캐스트)가 남아 있습니다. ARP 하나가 그룹 주소로 한 번만 나가는 것을 그대로 볼 수 있습니다.

### 2세대: Type-3로 만든 복제 목록

```
B-LF-1#show interfaces vxlan 1
  Source interface is Loopback1 and is active with 172.17.2.101
  Replication/Flood Mode is headend with Flood List Source: EVPN
  Remote MAC learning via EVPN
  Headend replication flood vtep list is:
   210 172.17.2.43
   310 172.17.2.61     172.17.2.43
   330 172.17.2.61     172.17.2.43
```

| 줄 | 읽는 법 |
|---|---|
| `headend with Flood List Source: EVPN` | ingress replication이고, 복제 목록을 EVPN(Type-3)에서 가져옴 |
| `Remote MAC learning via EVPN` | 원격 MAC은 Type-2로 배움 (F&L 아님) |
| `310 172.17.2.61 172.17.2.43` | VLAN 310의 BUM은 이 두 VTEP에 각각 복사해 보냄 |

VLAN 310과 330에만 172.17.2.61이 있는 건, 그 VTEP이 사이트 경계 장비(BGW)이고 사이트 사이로 늘린 VNI만 갖고 있기 때문입니다.

이 목록의 출처가 Type-3입니다.

```
B-LF-1#show bgp evpn
 * >Ec    RD: 172.16.2.43:210 imet 172.17.2.43
```

`imet 172.17.2.43`은 "172.17.2.43이 VNI 10210(VLAN 210)에 대해 BUM을 받겠다"는 Type-3 경로입니다.

```
B-LF-1#show vxlan vtep
VTEP               Tunnel Type(s)
------------------ --------------
172.17.2.43        flood, unicast
172.17.2.51        unicast
172.17.2.61        flood, unicast
172.17.2.200       unicast
```

`flood`가 붙은 VTEP은 BUM 복제 대상, `unicast`만 있는 VTEP은 Type-2 · Type-5로 유니캐스트만 주고받는 상대입니다. 172.17.2.51은 L3 경로만 주고받는 Border Leaf라 `unicast`만 있습니다.

## 7. 자주 하는 실수

- **RP를 한 대만 두기.** 그 장비가 죽으면 새 VTEP이 트리에 못 붙습니다. Anycast RP로 두 대 이상.
- **PIM을 일부 인터페이스에만 켜기.** 업링크 하나라도 빠지면 그쪽 경로로는 트리가 안 생깁니다. VTEP 루프백(`source-interface`)에도 켜야 합니다.
- **멀티캐스트 그룹 범위와 RP의 `group-list`를 안 맞추기.** 범위 밖 그룹은 RP를 못 찾습니다.
- **ingress replication의 대역을 잊기.** BUM이 많은 VNI(예: L2 멀티캐스트를 쓰는 서비스)가 있으면 업링크가 VTEP 수만큼 곱해서 찹니다.
- **"EVPN이면 BUM이 없다"고 생각하기.** EVPN은 BUM을 줄여 줄 뿐 없애지 않습니다. ARP 억제를 켜도 처음 보는 주소, DHCP 같은 것은 여전히 뿌려집니다.

## 확인 문제

<details markdown="1">
<summary>1. VXLAN이 BUM을 따로 처리해야 하는 이유는?</summary>

언더레이는 라우팅되는 IP 망이라 "같은 VLAN 전체에 뿌리기"가 없습니다. 그런데 같은 VNI의 포트들은 여러 VTEP에 흩어져 있으니, VTEP이 BUM 하나를 다른 VTEP 모두에게 따로 날라야 합니다.
</details>

<details markdown="1">
<summary>2. `show nve vni`의 Mode가 DP와 CP일 때 각각 무슨 뜻인가요?</summary>

DP는 원격 MAC을 데이터 평면에서(들어온 VXLAN 패킷을 보고) 배우는 F&L, CP는 제어 평면(BGP EVPN Type-2)으로 배우는 방식입니다.
</details>

<details markdown="1">
<summary>3. Anycast RP는 무엇을 해결하나요?</summary>

RP 한 대가 장애 지점이 되는 문제입니다. 여러 장비가 같은 RP 주소를 갖고, 라우팅상 가까운 쪽이 RP 역할을 합니다. 한 대가 죽어도 나머지가 이어받습니다. RP끼리는 등록 정보를 넘겨 같은 송신자를 알고 있습니다.
</details>

<details markdown="1">
<summary>4. EVPN 패브릭에서 ingress replication의 복제 목록은 어디서 오나요?</summary>

Type-3(IMET) 경로입니다. 각 VTEP이 자기가 가진 VNI마다 "BUM을 이 주소로, 이 방식으로 받겠다"고 광고하고, 받는 쪽은 이것으로 VNI별 복제 목록을 만듭니다.
</details>

<details markdown="1">
<summary>5. VTEP 30대, 어떤 VNI의 BUM이 5 Mbps일 때, ingress replication에서 보내는 VTEP 업링크로 나가는 BUM 대역은?</summary>

5 × (30 − 1) = 145 Mbps입니다. 그 VNI를 가진 VTEP이 30대 모두라고 가정한 값입니다. 실제로는 Type-3 목록에 있는 VTEP 수만큼만 복사합니다.
</details>

## 참고 문서

- [RFC 7348 — VXLAN](https://www.rfc-editor.org/rfc/rfc7348) (4.2절 브로드캐스트와 멀티캐스트 매핑)
- [RFC 7761 — PIM Sparse Mode](https://www.rfc-editor.org/rfc/rfc7761)
- [RFC 4610 — Anycast-RP Using PIM](https://www.rfc-editor.org/rfc/rfc4610)
- [RFC 7432 — BGP MPLS-Based Ethernet VPN](https://www.rfc-editor.org/rfc/rfc7432) (7.3절 Inclusive Multicast Ethernet Tag 경로)
- [RFC 6514 — BGP Encodings and Procedures for Multicast in MPLS/BGP IP VPNs](https://www.rfc-editor.org/rfc/rfc6514) (5절 PMSI Tunnel 속성)
- [RFC 8365 — EVPN을 NVO(VXLAN)에 쓰기](https://www.rfc-editor.org/rfc/rfc8365)
- [Cisco Nexus 9000 VXLAN 설정 가이드 10.2(x) — VXLAN (멀티캐스트 · F&L)](https://www.cisco.com/c/en/us/td/docs/dcn/nx-os/nexus9000/102x/configuration/vxlan/cisco-nexus-9000-series-nx-os-vxlan-configuration-guide-release-102x/m_configuring_vxlan_93x.html)
- [Cisco Nexus 9000 VXLAN 설정 가이드 10.2(x) — VXLAN BGP EVPN (ingress replication)](https://www.cisco.com/c/en/us/td/docs/dcn/nx-os/nexus9000/102x/configuration/vxlan/cisco-nexus-9000-series-nx-os-vxlan-configuration-guide-release-102x/m_configuring_vxlan_bgp_evpn.html)
- [Arista EOS — VXLAN 설정](https://www.arista.com/en/um-eos/eos-vxlan-configuration)
