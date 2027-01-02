---
date: 2026-12-30 09:40:00 +0900
order: 6
part: 구축
title: "06. 운영 중인 1세대 VXLAN 망에 새 Pod 붙이기"
description: "Flood & Learn으로 돌아가는 기존 업무망을 멈추지 않고 Pod 하나를 더 붙인 과정. OSPF Multi-Area로 영향 범위를 나누고, 같은 RP와 같은 VNI-그룹 매핑으로 두 Pod를 한 L2로 묶고, vPC Anycast VTEP로 서버를 이중 연결"
tags: [VXLAN, OSPF, PIM, vPC, Flood-and-Learn]
---

새 망을 처음부터 짓는 일보다 어려운 것이 **돌아가는 망에 무언가를 붙이는 일**입니다. 기존 서버는 계속 통신해야 하고, 새로 붙인 쪽은 기존 쪽과 같은 L2로 보여야 합니다. 그리고 붙이는 도중에 무언가 틀어지면 바로 되돌릴 수 있어야 합니다.

이 글은 프로젝트의 서울 업무망 이야기입니다. Flood & Learn(F&L)으로 운영 중인 1세대 VXLAN Pod 옆에 새 Pod를 하나 붙였습니다. 기술 하나하나는 익숙한 것들인데, "운영 중"이라는 조건이 붙으면 판단이 달라집니다.

<div class="callout" markdown="1">
**이 글에서 알게 되는 것**

- 새 Pod를 붙일 때 기존 Pod에 영향이 번지지 않게 하려면 언더레이를 어떻게 나누는가
- 두 Pod가 같은 L2로 보이려면 무엇이 같아야 하는가
- vPC 리프 쌍이 VTEP 하나처럼 보이는 원리와, 그때 필요한 백업 경로
</div>

## 1. 배경: 요구사항

요구사항은 넷이었습니다.

| ID | 요구 | 한 줄로 |
|---|---|---|
| 01-1 | 수용량 확장 | 서버 1,248대 → 1,632대 |
| 01-2 | 운영 중 확장 | 기존 Pod를 멈추지 않고 붙임 |
| 01-3 | Pod 간 L2 | 새 Pod 서버와 기존 Pod 서버가 같은 VLAN |
| 01-4 | 업무 · 대외 분리 | 업무망과 2세대 대외망 사이에 경로가 없어야 함 |

수용량부터 계산해 보면 이렇습니다. 3년 뒤 예상 수요가 1,370대입니다. 기존 1,248대로는 모자랍니다. 384대를 늘려 1,632대가 되면 3년차 사용률이 1,370 ÷ 1,632 ≈ 83.9%이고, 여유가 262대 남습니다. 서버 한 대가 포트 하나를 쓴다고 세면 384대는 48포트 리프 8대 분량입니다. 서버를 리프 두 대에 이중으로 붙이면 포트가 두 배로 드니 16대가 필요합니다.

수용량은 계산으로 끝나지만, 나머지 셋은 설계로 풀어야 합니다.

## 2. 동작 원리

### 2-1. 전체 구성

![기존 Pod와 새 Pod의 구성](/assets/img/newpod/newpod-topology.svg)

| 층 | OLD Pod (운영 중) | NEW Pod (새로 붙임) | 공통 |
|---|---|---|---|
| OSPF 영역 | Area 1 | Area 2 | 슈퍼 스파인(A-SSP)이 Area 0 |
| 스파인 | A-OLD-SP-1 (ABR) | A-NEW-SP-1 (ABR) | 둘 다 슈퍼 스파인 두 대에 붙음 |
| 리프 | vPC 쌍, Anycast VTEP 172.17.1.104 | vPC 쌍, Anycast VTEP 172.17.1.102 | VLAN 110 · 120 |
| BUM | PIM ASM | PIM ASM | Anycast RP 172.16.1.250 (슈퍼 스파인 두 대) |
| 학습 | F&L | F&L | VNI 10110 → 239.1.1.10, 10120 → 239.1.1.20 |

새 Pod는 슈퍼 스파인 아래에 기존 Pod와 나란히 붙습니다. 기존 Pod의 스파인과 리프는 하나도 고치지 않았습니다. 슈퍼 스파인에도 새 Pod 쪽 링크만 더했습니다. 이것이 이 설계의 첫째 원칙입니다.

### 2-2. 언더레이: 영역을 나눠 영향 범위를 자른다

OSPF는 같은 영역 안의 모든 라우터가 **같은 지도(LSDB)**를 갖습니다. 링크 하나가 오르내리면 그 영역의 모든 라우터가 최단 경로를 다시 계산합니다(SPF). 새 Pod를 기존 영역에 그냥 넣으면, 새 Pod를 짓는 동안 생기는 모든 변화가 기존 Pod 라우터에도 전해집니다.

영역을 나누면 이렇게 바뀝니다.

| 정보 | 영역 안 | 영역 밖 |
|---|---|---|
| 라우터 · 링크 상세 (Type-1 · 2 LSA) | 전해짐 | 전해지지 않음 |
| 그 영역에 있는 주소 목록 (Type-3 LSA) | — | ABR이 요약해서 알림 |

새 Pod 안에서 링크가 오르내려도 기존 Pod 라우터는 "주소 목록이 바뀌었다"는 Type-3만 받습니다. 지도 전체를 다시 그릴 필요가 없습니다. 짓는 도중의 흔들림이 Area 2 안에 갇힙니다.

ABR은 새 Pod 스파인입니다. 위쪽(슈퍼 스파인 방향) 링크는 Area 0, 아래쪽(리프 방향) 링크는 Area 2에 둡니다. 그래서 새 Pod 리프의 라우팅 테이블에서는 기존 Pod 주소가 `inter`(영역 간 경로)로 보입니다(6절).

<details markdown="1">
<summary>영역을 나눴으면 ABR에서 주소를 요약해도 되지 않나요?</summary>

이 망에서는 요약하지 않았습니다. VTEP 루프백(/32)은 하나하나가 "이 VTEP이 살아 있다"는 신호이기도 합니다. 요약하면 VTEP 하나가 죽어도 요약 경로는 남아서, 다른 VTEP이 그 사실을 늦게 압니다. 특히 EVPN에서는 BGP가 next-hop(VTEP)의 도달 가능성을 보고 경로를 거두기 때문에, VTEP 주소를 요약하면 죽은 VTEP으로 가는 경로가 그대로 남습니다.
</details>

### 2-3. BUM: 같은 RP, 같은 그룹

F&L에서 BUM은 언더레이 멀티캐스트로 나릅니다([3편]({% post_url 2026-12-30-bum-flood-learn-vs-evpn %})). VNI마다 멀티캐스트 그룹이 하나씩 정해져 있고, 그 VNI를 가진 VTEP은 모두 그 그룹에 들어갑니다.

두 Pod가 같은 L2가 되려면 두 가지가 같아야 합니다.

| 같아야 하는 것 | 다르면 |
|---|---|
| **VNI → 그룹 매핑** | 새 Pod가 VNI 10110을 다른 그룹으로 보내면, 기존 Pod VTEP은 그 그룹에 없으니 ARP를 못 받음. 같은 VNI인데 서로 못 찾음 |
| **RP** | 그룹마다 RP는 하나여야 함. 새 Pod가 다른 RP를 보면 공유 트리가 둘로 갈라짐 |

RP는 슈퍼 스파인 두 대가 같은 주소(172.16.1.250)로 나눠 맡는 Anycast RP입니다. 이 주소가 Area 0에 있으니, 새 Pod 리프는 Type-3 경로로 RP를 찾아 PIM Join을 보냅니다. 새 Pod 쪽에서는 RP 주소만 적으면 됩니다.

### 2-4. F&L로 두 Pod가 서로를 배우는 과정

새 Pod 서버가 기존 Pod 서버에 처음 말을 거는 순간을 보겠습니다.

![첫 ARP로 서로를 배우는 과정](/assets/img/newpod/newpod-first-arp.svg)

1. 새 서버가 ARP 요청(브로드캐스트)을 보냅니다.
2. 새 Pod VTEP(.102)이 이것을 VNI 10110으로 싸서 그룹 239.1.1.10으로 보냅니다. 멀티캐스트 트리를 타고 기존 Pod VTEP(.104)에 닿습니다. 이때 기존 VTEP은 **바깥 출발지 .102 뒤에 이 MAC이 있다**고 배웁니다. .102도 피어로 등록합니다.
3. 기존 VTEP이 풀어서 VLAN 110에 뿌립니다.
4. 기존 서버의 ARP 응답은 유니캐스트입니다. 기존 VTEP은 이미 그 MAC이 .102 뒤에 있다는 걸 아니까 .102로 바로 보냅니다. 새 VTEP도 이 패킷을 보고 반대 방향을 배웁니다.

그 뒤로는 멀티캐스트를 쓰지 않습니다. 이것이 "Flood & Learn"이라는 이름 그대로입니다. 먼저 뿌리고(flood), 돌아온 패킷에서 배웁니다(learn). 제어 평면이 따로 없으니 피어 목록의 학습 방식이 `DP`(데이터 평면)로 찍힙니다.

### 2-5. vPC Anycast VTEP: 리프 두 대가 VTEP 하나처럼

서버는 리프 두 대에 이중으로 붙습니다(vPC). 그런데 서버 MAC이 어느 VTEP 뒤에 있다고 배워야 할까요? 리프 둘이 각자 자기 VTEP 주소로 보내면, 원격 VTEP은 같은 MAC을 한 번은 .45 뒤에서, 한 번은 .46 뒤에서 봅니다. MAC이 두 VTEP 사이를 계속 옮겨 다니는 것처럼 보입니다.

그래서 vPC 쌍은 **같은 보조 주소**를 VTEP으로 씁니다. 새 Pod 리프 둘 다 루프백1에 172.17.1.102를 보조 주소로 달고, NVE는 이 주소로 캡슐화합니다. 원격에서는 VTEP 하나(.102)만 보입니다. 언더레이에서는 두 리프가 같은 .102를 광고하니 ECMP로 나뉩니다.

여기서 하나가 더 필요합니다. 리프 하나의 업링크가 모두 끊기면 어떻게 될까요? 들어오는 쪽은 괜찮습니다. 그 리프의 .102 광고가 같이 빠지니 언더레이는 짝 리프로만 보냅니다. 문제는 나가는 쪽입니다. 서버가 해시로 그 리프에 보낸 프레임, 그 리프에만 붙은 서버의 프레임은 캡슐화해도 언더레이로 나갈 길이 없습니다. 그래서 두 리프 사이에 **백업 언더레이**를 둡니다. peer-link 위의 VLAN 3901에 /31 주소와 OSPF를 올리고, `system nve infra-vlans 3901`로 이 VLAN이 언더레이용이라고 알려 줍니다. 업링크를 잃은 리프는 짝 리프를 거쳐 언더레이로 나갑니다.

이 Pod는 스파인을 두 대로 계획했지만 실습 자원 때문에 한 대만 지었습니다. 리프마다 업링크가 하나뿐이라 백업 언더레이가 더 중요했습니다.

### 2-6. 업무망과 대외망 분리

같은 사이트에는 2세대 EVPN 대외망이 따로 있습니다. 요구사항은 둘 사이에 경로가 없어야 한다는 것이었습니다. 방법은 단순합니다. **언더레이부터 따로** 지었습니다. 업무망 OSPF에는 대외망 장비가 하나도 없습니다. 대외망과 연결이 꼭 필요한 서비스는 대외망 쪽 BGW([11편]({% post_url 2026-12-30-evpn-multisite-pip-vip %}))를 거쳐 승인된 것만 다룹니다.

분리를 확인하는 방법은 "통신이 안 된다"가 아니라 "경로가 없다"입니다. 6절에서 새 Pod 리프의 라우팅 테이블에 대외망 루프백이 아예 없는 것을 확인합니다.

## 3. 표준과 용어

| 개념 | 표준 | 이 망에서 |
|---|---|---|
| OSPF 영역 · ABR · LSA 종류 | RFC 2328 (3절 영역 · ABR, 12.4절 LSA 만들기) | Area 0 / 1 / 2, 스파인이 ABR |
| PIM-SM · RP · 공유 트리 | RFC 7761 | BUM 전달 |
| Anycast RP | RFC 4610 | 슈퍼 스파인 두 대가 172.16.1.250 |
| VXLAN 멀티캐스트 매핑 · 데이터 평면 학습 | RFC 7348 (4.2절) | VNI 10110 → 239.1.1.10 |
| 점대점 /31 | RFC 3021 | 스파인 · 리프 링크 |
| vPC · Anycast VTEP | (Cisco 기능) | 루프백1 보조 주소, `infra-vlans` |

## 4. 설계 판단

| 고를 것 | 고른 것 | 다른 선택 | 이유와 대가 |
|---|---|---|---|
| OSPF 영역 | 새 Pod만 Area 2 | 기존 영역에 넣기 | 짓는 동안의 흔들림을 가둠. 대신 ABR이 생기고 경로가 `inter`로 바뀜 |
| 학습 방식 | F&L 유지 | 새 Pod만 EVPN | 같은 VNI를 한쪽은 데이터 평면, 한쪽은 BGP로 배우면 서로의 MAC을 배우는 방법이 달라 그대로는 안 섞임. 기존 Pod를 고치지 않는 원칙과도 맞음 |
| BUM | 기존 RP · 그룹 그대로 | 새 Pod용 RP | RP를 나누면 트리가 갈라짐 |
| 요약 | 안 함 | ABR 요약 | VTEP /32 하나하나가 살아 있다는 신호 (2-2절) |
| 분리 | 언더레이부터 따로 | 같은 언더레이 + VRF | 경로 자체가 없으니 설정 실수로 새는 일이 없음. 대신 장비가 따로 필요 |

F&L 유지는 "최선"이라기보다 "운영 중"이라는 조건의 결과입니다. 처음부터 짓는다면 EVPN을 골랐을 것입니다([3편]({% post_url 2026-12-30-bum-flood-learn-vs-evpn %})). 기존 망을 바꾸는 일은 새 Pod 붙이기와 별개의 프로젝트로 다루는 편이 안전합니다.

## 5. 변경 절차: 단계마다 멈출 기준

운영 중인 망이라 순서와 멈출 기준을 먼저 정했습니다.

| 단계 | 작업 | 넘어가는 조건 |
|---|---|---|
| 1 | 현행 VNI · IP · MTU · 라우팅 상태 백업 | 기존 서비스 · 관리 접속 확인 |
| 2 | 새 스파인 · 리프 링크, OSPF · PIM | 네이버 FULL, RP · 기존 VTEP 경로 보임 |
| 3 | vPC · NVE · VLAN-VNI | vPC 일관성 성공, NVE Up |
| 4 | 두 Pod 연결 뒤 정상 · 부정 시험 | MAC 학습, ping, 분리, MTU 증적 |

예상하지 않은 경로 변경, 서비스 실패, 관리 접속 불가, 정책 불일치 중 하나라도 보이면 다음 단계로 가지 않습니다. 바꾼 범위를 확인하고 1단계 백업으로 되돌립니다.

순서에도 이유가 있습니다. 2단계가 끝나기 전에는 새 Pod가 기존 Pod와 L2로 이어지지 않습니다. NVE와 VNI는 3단계에서 올라오기 때문입니다. 그래서 2단계에서 무엇이 틀려도 기존 서버의 L2에는 닿지 않습니다. 위험한 일은 4단계 한 번에 몰고, 그 앞에서 언더레이를 다 확인해 둡니다. [19편]({% post_url 2026-12-30-labkit-intent-to-fabric %})의 "관문"과 같은 생각입니다.

## 6. 설정

**새 Pod 스파인.** 위쪽은 Area 0, 아래쪽은 Area 2. 이 두 줄의 차이가 ABR을 만듭니다.

```
ip pim rp-address 172.16.1.250 group-list 239.1.0.0/16

interface Ethernet1/1
  description to A-SSP-1 Eth1/3
  mtu 9000
  ip address 172.18.1.5/31
  ip ospf network point-to-point        ! /31 링크: DR 선출 없이 바로 FULL
  ip router ospf UNDERLAY area 0.0.0.0  ! 위쪽 = 백본
  ip pim sparse-mode

interface Ethernet1/3
  description to A-NEW-LF-1 Eth1/1
  mtu 9000
  ip address 172.18.1.64/31
  ip ospf network point-to-point
  ip router ospf UNDERLAY area 0.0.0.2  ! 아래쪽 = 새 Pod 영역
  ip pim sparse-mode
```

**새 Pod 리프.** VTEP 보조 주소, VNI-그룹 매핑, 백업 언더레이가 핵심입니다.

```
vlan 110
  name NTP-SVC
  vn-segment 10110
vlan 120
  name SYSLOG-SVC
  vn-segment 10120
system nve infra-vlans 3901             ! 이 VLAN 은 언더레이용

vpc domain 20
  peer-switch
  peer-gateway
  peer-keepalive destination 172.21.1.3 source 172.21.1.2 vrf VPC-KEEPALIVE

interface Vlan3901
  description backup underlay to A-NEW-LF-2
  mtu 9000
  ip address 172.21.1.34/31
  ip ospf network point-to-point
  ip router ospf UNDERLAY area 0.0.0.2
  ip pim sparse-mode

interface loopback1
  description VTEP source (secondary = vPC anycast VTEP)
  ip address 172.17.1.45/32
  ip address 172.17.1.102/32 secondary  ! 짝 리프도 같은 보조 주소
  ip router ospf UNDERLAY area 0.0.0.2
  ip pim sparse-mode

interface nve1
  source-interface loopback1
  member vni 10110
    mcast-group 239.1.1.10              ! 기존 Pod 와 같은 그룹
  member vni 10120
    mcast-group 239.1.1.20
```

서버 포트에는 `storm-control broadcast · multicast level 1.00`을 걸었습니다. F&L에서는 서버 하나가 브로드캐스트를 쏟아내면 그 VNI의 모든 VTEP으로 퍼집니다. 포트에서 먼저 자르는 것이 싸게 먹힙니다.

## 7. 확인: 출력 읽기

### 언더레이: 네이버와 영역 간 경로

```
A-NEW-SP-1# show ip ospf neighbors
 Neighbor ID     Pri State            Up Time  Address         Interface
 172.16.1.11       1 FULL/ -          1w2d     172.18.1.4      Eth1/1
 172.16.1.12       1 FULL/ -          1w2d     172.18.1.14     Eth1/2
 172.16.1.45       1 FULL/ -          1w2d     172.18.1.65     Eth1/3
 172.16.1.46       1 FULL/ -          1w2d     172.18.1.67     Eth1/4
```

| 칸 | 읽는 법 |
|---|---|
| `FULL/ -` | 지도를 다 주고받은 상태. `-`는 DR · BDR이 없다는 뜻(점대점) |
| .11 · .12 | 슈퍼 스파인 두 대 (Area 0) |
| .45 · .46 | 새 Pod 리프 두 대 (Area 2) |

```
A-NEW-LF-1# show ip route 172.17.1.104
172.17.1.104/32, ubest/mbest: 1/0
    *via 172.18.1.64, Eth1/1, [110/161], ospf-UNDERLAY, inter
```

기존 Pod의 Anycast VTEP(.104)이 `inter`로 보입니다. Area 1의 주소를 ABR들이 Type-3로 넘겨준 결과입니다. 리프 짝의 VTEP(.46)은 같은 영역이라 `intra`로 보이고, next-hop(다음 홉)이 Vlan3901(백업 언더레이)입니다.

```
172.17.1.46/32, ubest/mbest: 1/0
    *via 172.21.1.35, Vlan3901, [110/41], ospf-UNDERLAY, intra
```

### MTU: 경계를 양쪽에서

```
A-NEW-LF-1# ping 172.17.1.104 source-interface loopback1 packet-size 8972 df-bit count 5
5 packets transmitted, 5 packets received, 0.00% packet loss
A-NEW-LF-1# ping 172.17.1.104 source-interface loopback1 packet-size 8973 df-bit count 5
5 packets transmitted, 0 packets received, 100.00% packet loss
```

8972 + ICMP 8 + IP 20 = 9000바이트까지 지나가고, 1바이트 더하면 막힙니다. 경계가 정확히 9000이라는 뜻입니다. 되는 쪽만 보면 "9000 이상일 수도 있다"까지만 알 수 있습니다. 안 되는 쪽까지 봐야 경계가 확정됩니다([5편]({% post_url 2026-12-30-pnetlab-evpn-pitfalls %})).

### L2: 데이터 평면 학습

```
A-NEW-SRV-1> ping 10.1.110.13
84 bytes from 10.1.110.13 icmp_seq=1 ttl=64 time=27.350 ms
84 bytes from 10.1.110.13 icmp_seq=2 ttl=64 time=30.684 ms
```

**TTL 64**가 중요합니다. 출발한 값 그대로입니다. 중간에 라우터를 하나도 거치지 않았다는 뜻이고, 다른 Pod의 서버인데도 같은 L2에 있다는 증거입니다. 라우팅으로 넘어갔다면 63 이하가 나왔을 것입니다.

```
A-NEW-LF-1# show nve vni
Interface VNI      Multicast-group   State Mode Type [BD/VRF]      Flags
--------- -------- ----------------- ----- ---- ------------------ -----
nve1      10110    239.1.1.10        Up    DP   L2 [110]
nve1      10120    239.1.1.20        Up    DP   L2 [120]

A-NEW-LF-1# show nve peers
Interface Peer-IP                State LearnType Uptime   Router-Mac
--------- ---------------------- ----- --------- -------- ----------
nve1      172.17.1.104           Up    DP        1d00h    n/a

A-NEW-LF-1# show mac address-table vlan 110
   VLAN     MAC Address      Type      age       Secure NTFY Ports
---------+-----------------+--------+---------+------+----+------------------
*  110     0050.7966.681e   dynamic  NA         F      F    Eth1/5
+  110     0050.7966.6820   dynamic  NA         F      F    nve1(172.17.1.104)
```

| 칸 | 읽는 법 |
|---|---|
| `Mode DP` | 이 VNI는 데이터 평면으로 배움 (F&L) |
| `LearnType DP` | 피어 .104를 BGP가 아니라 패킷을 보고 알았음 |
| `Router-Mac n/a` | EVPN 대칭 IRB(L3 VNI)를 쓰지 않음. 이 Pod는 L2만 늘림 |
| `nve1(172.17.1.104)` | 기존 Pod 서버 MAC이 기존 Pod Anycast VTEP 뒤에 있음. 리프 둘이 아니라 VTEP 하나로 보임 (2-5절) |
| `+` | 범례상 vPC peer-link를 쓰는 항목. vPC 쌍은 MAC 표를 서로 맞춰 가짐 |

### 분리: 경로가 없음을 확인

새 Pod 리프 라우팅 테이블에 있는 /32 루프백을 모두 뽑아 보면 이렇습니다.

```
172.16.1.11  172.16.1.12  172.16.1.21  172.16.1.23  172.16.1.45  172.16.1.46
172.16.1.51  172.16.1.52  172.16.1.250
172.17.1.45  172.17.1.46  172.17.1.51  172.17.1.52  172.17.1.102  172.17.1.104
```

슈퍼 스파인, 두 Pod 스파인, 두 Pod 리프, RP뿐입니다. 같은 사이트 2세대 대외망 장비의 루프백(스파인 172.16.1.25, 리프 172.16.1.41 · 172.17.1.41)은 없습니다. 이 라우팅 테이블에는 기본 경로도 없습니다(기본 경로는 관리 VRF에만 있음). 기본 경로가 있으면 모르는 주소도 일단 그쪽으로 나가니 이것까지 봐야 합니다. 언더레이가 따로라서 대외망 VTEP으로 가는 길 자체가 없습니다. ping이 안 되는 것보다 강한 증거입니다. ping은 방화벽이나 ACL 때문에도 안 될 수 있지만, 경로가 없으면 어떤 패킷도 갈 수 없습니다.

## 8. 자주 하는 실수

| 증상 | 원인 | 확인 · 고침 |
|---|---|---|
| 같은 VLAN인데 Pod 사이 ARP가 안 감 | 새 Pod에서 VNI → 그룹 매핑을 다르게 적음 | 두 Pod의 `show nve vni` Multicast-group 칸을 나란히 비교 |
| 새 Pod 리프의 `(*,G)` Incoming이 Null | RP 주소로 가는 경로가 없음. RP 루프백이 Area 0에 광고되지 않았거나 ABR이 안 됨 | `show ip route 172.16.1.250`, `show ip pim rp` |
| OSPF 네이버가 FULL까지 한참 걸림 | /31 링크를 브로드캐스트 타입으로 둬서 DR 선출 대기 | `ip ospf network point-to-point` |
| 작은 ping은 되는데 큰 파일 전송이 멈춤 | 경로 중 한 홉의 MTU가 1500 | 8972 · 8973 DF ping을 VTEP 루프백 출발로 |
| `show nve peers`에 Down 피어가 남아 있음 | 예전에 쓰던 VNI(이 망에서는 회수한 VNI 10310) 때 배운 피어가 지워지지 않고 남음 | 피어의 `Peer First VNI`를 보고 지금 쓰는 VNI인지 확인. 장애로 오인하지 않기 |
| vPC 한쪽 업링크가 끊기자 그 리프에 붙은 서버만 끊김 | 백업 언더레이 없음 | peer-link 위 SVI에 OSPF + `system nve infra-vlans` |

다섯째 줄은 실제로 최종 상태 출력에 남아 있던 것입니다. 12월 12일 기준 출력에 172.17.1.105 피어가 `Down`, `Peer First VNI : 10310`으로 찍혀 있었습니다. 지금 쓰는 VNI는 10110 · 10120이니 장애가 아니라 흔적입니다. 데이터 평면으로 배운 피어는 누가 정리해 주지 않으면 이렇게 남습니다. 관제에서 "NVE 피어 Down"을 경보로 잡는다면 이런 흔적부터 정리해 두어야 헛경보가 없습니다.

## 확인 문제

<details markdown="1">
<summary>1. 새 Pod를 기존 OSPF 영역에 넣지 않고 Area 2로 나눈 이유는?</summary>

새 Pod 안의 링크 변화(라우터 · 링크 LSA)가 기존 Pod 라우터에 전해지지 않게 하려는 것입니다. 기존 Pod는 ABR이 넘겨주는 주소 목록(Type-3)만 받으니, 새 Pod를 짓는 동안의 흔들림이 Area 2 안에 갇힙니다.
</details>

<details markdown="1">
<summary>2. 두 Pod가 F&L로 같은 L2가 되려면 무엇이 같아야 하나요?</summary>

같은 VNI의 멀티캐스트 그룹과 그 그룹의 RP입니다. 그룹이 다르면 BUM이 상대 Pod VTEP에 닿지 않고, RP가 다르면 공유 트리가 갈라집니다. 물론 VLAN → VNI 매핑과 언더레이 MTU도 맞아야 합니다.
</details>

<details markdown="1">
<summary>3. 다른 Pod 서버로 ping을 했더니 TTL 64가 돌아왔습니다. 무엇을 알 수 있나요?</summary>

중간에 라우팅 홉이 하나도 없었다는 것입니다. VXLAN 캡슐화는 안쪽 패킷의 TTL을 건드리지 않으니, 두 서버가 같은 L2 세그먼트에 있다는 증거입니다.
</details>

<details markdown="1">
<summary>4. vPC 리프 쌍이 같은 보조 주소를 VTEP으로 쓰지 않으면 어떤 일이 생기나요?</summary>

원격 VTEP이 같은 서버 MAC을 리프 두 대의 서로 다른 VTEP 주소 뒤에서 번갈아 보게 됩니다. MAC이 두 VTEP 사이를 오가는 것처럼 보여 학습이 흔들리고, 트래픽이 한쪽으로 몰리거나 잠깐씩 끊깁니다.
</details>

<details markdown="1">
<summary>5. 업무망과 대외망이 분리됐다는 것을 ping 실패보다 강하게 보이는 방법은?</summary>

라우팅 테이블에 상대 망의 주소도, 기본 경로도 없는 것을 보이는 것입니다. ping 실패는 ACL이나 방화벽 때문일 수도 있지만, 경로가 없으면 어떤 패킷도 갈 수 없습니다.
</details>

## 참고 문서

- [RFC 2328 — OSPF Version 2](https://www.rfc-editor.org/rfc/rfc2328) (3절 영역과 영역 간 라우팅, 12.4절 LSA를 만드는 규칙)
- [RFC 7761 — PIM Sparse Mode](https://www.rfc-editor.org/rfc/rfc7761)
- [RFC 4610 — Anycast-RP Using PIM](https://www.rfc-editor.org/rfc/rfc4610)
- [RFC 7348 — VXLAN](https://www.rfc-editor.org/rfc/rfc7348) (4.2절 브로드캐스트와 멀티캐스트 매핑)
- [RFC 3021 — Using 31-Bit Prefixes on IPv4 Point-to-Point Links](https://www.rfc-editor.org/rfc/rfc3021)
- [Cisco Nexus 9000 VXLAN 설정 가이드 10.2(x) — VXLAN (멀티캐스트 · F&L · vPC VTEP)](https://www.cisco.com/c/en/us/td/docs/dcn/nx-os/nexus9000/102x/configuration/vxlan/cisco-nexus-9000-series-nx-os-vxlan-configuration-guide-release-102x/m_configuring_vxlan_93x.html)
- [Cisco Nexus 9000 설정 가이드 목록 (Unicast Routing · Multicast Routing · Interfaces의 vPC)](https://www.cisco.com/c/en/us/support/switches/nexus-9000-series-switches/products-installation-and-configuration-guides-list.html)
