---
date: 2026-12-30 09:30:00 +0900
order: 19
part: labkit
title: "19. 의도 파일 하나로 EVPN 패브릭 짓기: 단계와 관문"
description: "스파인 · 리프 수와 이미지, 테넌트만 적은 파일에서 주소 · AS · 설정을 계산하고, 언더레이부터 호스트 ping까지 단계마다 확인하며 짓는 과정. NX-OS와 vEOS를 섞을 때 맞춰야 하는 것들"
tags: [EVPN, VXLAN, 자동화, labkit, PNETLab]
---

EVPN 실습을 하다 보면 정작 EVPN을 보는 시간보다 랩을 다시 만드는 시간이 깁니다. 노드를 올리고, 첫 부팅 질문에 답하고, 주소를 정하고, 장비마다 설정을 넣습니다. 한 줄이라도 틀리면 어디서 틀렸는지 찾느라 또 시간이 갑니다.

그래서 이 과정을 프로그램으로 만들었습니다. labkit이라는 이름으로 공개해 두었고, 앞으로 이 블로그와 강의의 실습 환경으로 씁니다. 이 글은 사용법보다 **그 안에서 무슨 일이 일어나는지**를 다룹니다. 패브릭을 손으로 짓든 자동화로 짓든 순서와 판단은 같기 때문입니다.

<div class="callout" markdown="1">
**이 글에서 알게 되는 것**

- 장비 수와 테넌트만 정하면 나머지 값(주소 · AS · 링크)은 어떤 규칙으로 정해지는가
- 왜 단계마다 확인을 두고, 어떤 순서로 확인해야 하는가
- NX-OS와 vEOS를 한 패브릭에 섞으면 무엇이 안 맞고, 어떻게 맞추는가
</div>

## 1. 배경: 손으로 지을 때 무엇이 곤란한가

스파인 2대, 리프 2대짜리 작은 패브릭도 정해야 할 값이 꽤 많습니다.

| 정할 것 | 개수 (스파인 2 · 리프 2 · 테넌트 1 · VLAN 2) |
|---|---|
| 루프백 주소 (라우터 ID · EVPN 세션) | 4 |
| VTEP 주소 | 2 |
| 링크 주소 (/31) | 4개 링크 × 2 = 8 |
| BGP AS | 3 (스파인 공통 1 + 리프마다 1) |
| BGP 피어 | 언더레이 8 + 오버레이 8 (양쪽에서 셈) |
| VNI · RT · 게이트웨이 | L2 VNI 2, L3 VNI 1, RT 3, 게이트웨이 2 |

장비가 늘면 이 표는 곱으로 늘어납니다. 더 큰 문제는 이 값들이 **서로 맞아야** 한다는 점입니다. 링크 한쪽 주소가 틀리면 BGP가 안 붙고, RT 하나가 틀리면 같은 VNI인데 통신이 안 됩니다. 이런 실수는 설정을 넣을 때가 아니라 한참 뒤 ping이 안 될 때 드러납니다.

해법은 두 가지입니다. 사람이 정하는 값을 최소로 줄이고, 나머지는 규칙으로 계산합니다. 그리고 단계마다 확인해서 틀린 곳을 바로 그 자리에서 잡습니다.

## 2. 동작 원리

### 2-1. 의도와 계획: 사람은 무엇만 정하나

사람이 적는 것은 아래가 전부입니다. 이것을 **의도(intent)**라고 부릅니다. "무엇을 원하는가"만 적고 "어떻게 넣는가"는 적지 않습니다.

```yaml
spine: {count: 2, image: nxosv9k-10.3.8-lite}
leaf:  {count: 2, image: veos-4.29.2F}
hosts_per_leaf: 2

underlay:
  spine_asn: 65000               # 스파인 공통
  leaf_asn: 65001                # 리프마다 +1
  loopback0: 10.0.0.0/24         # 라우터 ID · EVPN 세션
  vtep: 10.0.1.0/24              # 리프 loopback1
  p2p: 10.0.2.0/24               # 링크 /31
  mtu: 9214

overlay:
  anycast_mac: 0000.2222.3333
  rt_asn: 65000                  # RT = rt_asn:VNI

tenants:
  - name: BLUE
    l3vni: 50001
    vlans:
      - {id: 10, vni: 10010, gateway: 192.168.10.1/24}
      - {id: 20, vni: 10020, gateway: 192.168.20.1/24}
```

이 파일에서 **계획(plan)**을 계산합니다. 규칙은 단순합니다.

| 값 | 규칙 | 예 |
|---|---|---|
| 루프백0 | 풀에서 스파인부터 차례로 | spine-1 10.0.0.1, …, leaf-2 10.0.0.4 |
| VTEP (루프백1) | 리프만, 차례로 | leaf-1 10.0.1.1, leaf-2 10.0.1.2 |
| 링크 | 리프 × 스파인 순서로 /31을 하나씩. 짝수는 스파인, 홀수는 리프 | leaf-1↔spine-1 = 10.0.2.0 / .1 |
| AS | 스파인은 모두 같은 값, 리프는 하나씩 올림 | 65000 / 65001, 65002 |
| 포트 | 스파인은 리프 번호대로, 리프는 스파인 번호대로 | leaf-2 Ethernet1 ↔ spine-1 Ethernet1/2 |

실제로 계산해 보면 이렇게 나옵니다. 장비에 붙지 않고 계산만 하는 명령의 결과입니다.

```
패브릭 demo  (PNET 랩 labkit-demo.unl)
  spine-1  Cisco NX-OSv 9000  nxosv9k-10.3.8-lite    AS65000  lo0 10.0.0.1
  spine-2  Cisco NX-OSv 9000  nxosv9k-10.3.8-lite    AS65000  lo0 10.0.0.2
  leaf-1   Arista vEOS        veos-4.29.2F           AS65001  lo0 10.0.0.3     vtep 10.0.1.1
  leaf-2   Arista vEOS        veos-4.29.2F           AS65002  lo0 10.0.0.4     vtep 10.0.1.2
  링크
    leaf-1 Ethernet1 10.0.2.1/31  ↔  spine-1 Ethernet1/1 10.0.2.0/31
    leaf-1 Ethernet2 10.0.2.3/31  ↔  spine-2 Ethernet1/1 10.0.2.2/31
    leaf-2 Ethernet1 10.0.2.5/31  ↔  spine-1 Ethernet1/2 10.0.2.4/31
    leaf-2 Ethernet2 10.0.2.7/31  ↔  spine-2 Ethernet1/2 10.0.2.6/31
```

규칙으로 계산한 값은 **다시 계산해도 같습니다**. 이것이 중요합니다. 같은 의도에서는 언제나 같은 설정이 나오니, 장비의 지금 설정과 비교해서 무엇이 달라졌는지 알 수 있습니다(7절).

<details markdown="1">
<summary>왜 루프백을 두 개 쓰나요?</summary>

루프백0은 라우터 ID와 EVPN 세션용, 루프백1은 VTEP(VXLAN 터널 끝점)용입니다. 하나로 써도 동작은 합니다. 나누면 역할이 분명해집니다. VTEP 주소만 바꾸거나, vPC처럼 VTEP에 보조 주소를 붙여야 할 때 EVPN 세션을 건드리지 않아도 됩니다.
</details>

<details markdown="1">
<summary>/31은 주소가 두 개뿐인데 괜찮나요?</summary>

괜찮습니다. 원래 /30은 네트워크 · 브로드캐스트 주소 때문에 4개 중 2개만 씁니다. 그런데 점대점 링크에는 브로드캐스트가 필요 없어서, RFC 3021이 /31의 두 주소를 모두 호스트로 쓰게 정했습니다. 링크 주소가 절반으로 줄어듭니다.
</details>

### 2-2. 단계와 관문

계획이 나오면 아래 순서로 짓습니다. 핵심은 각 단계 뒤에 있는 **관문**입니다. 확인이 통과해야 다음 단계로 넘어갑니다.

![단계와 관문](/assets/img/labkit/labkit-pipeline.svg)

왜 이 순서이고, 왜 관문이 필요할까요? 위층은 아래층 위에서만 동작하기 때문입니다.

| 단계 | 기대는 것 | 그래서 관문에서 보는 것 |
|---|---|---|
| 언더레이 | 링크 주소 · MTU | eBGP 피어가 다 붙었나, VTEP끼리 루프백 출발로 ping이 되나 |
| 오버레이 | 루프백끼리 닿아야 EVPN 세션이 열림 | EVPN 피어가 다 붙었나 |
| 테넌트 | EVPN이 Type-3을 날라야 원격 VTEP이 생김 | 리프마다 원격 VTEP이 보이나 |
| 호스트 | 게이트웨이 · VNI 매핑 · 원격 MAC | 게이트웨이, 같은 VLAN(L2), 다른 VLAN(L3) ping |

관문이 없으면 이렇게 됩니다. 마지막에 h1→h3 ping이 안 됩니다. 원인은 링크 MTU일 수도, RT일 수도, 게이트웨이 MAC일 수도 있습니다. 어느 층인지 모르니 전부 뒤져야 합니다. 관문이 있으면 "오버레이 관문에서 EVPN 이웃 1/2"처럼 **멈춘 자리가 곧 원인의 층**입니다.

이건 자동화만의 얘기가 아닙니다. 손으로 장애를 볼 때도 아래층부터 확인하는 것이 같은 원리입니다.

### 2-3. 언더레이: 스파인은 같은 AS, 리프는 다른 AS

언더레이는 링크마다 eBGP를 맺고 루프백 두 개를 광고합니다. AS를 나누는 방식은 대형 데이터센터에서 BGP를 쓰는 방법을 정리한 RFC 7938을 따랐습니다. 스파인은 모두 같은 AS, 리프는 각자 다른 AS입니다.

![스파인 공통 AS와 RT](/assets/img/labkit/labkit-as-rt.svg)

스파인을 같은 AS로 묶으면 BGP의 루프 방지가 저절로 일을 해 줍니다. spine-1이 알린 경로가 leaf-2를 거쳐 spine-2로 돌아오면, AS_PATH에 65000이 들어 있어 spine-2가 버립니다. 스파인 → 리프 → 스파인으로 꺾이는 경로가 생기지 않습니다. 장애 때 이런 경로를 하나씩 시도하며 수렴이 늦어지는 일(path hunting)도 줄어듭니다.

리프 쪽에서 보면 다른 리프의 루프백으로 가는 경로가 스파인 수만큼 생깁니다. AS_PATH 길이가 같으니 `maximum-paths`로 둘 다 씁니다(ECMP).

### 2-4. 오버레이: 스파인은 VNI가 없는데 EVPN을 날라야 한다

EVPN 세션은 링크 주소가 아니라 **루프백 사이**에 맺습니다. 링크 하나가 끊겨도 다른 경로로 세션이 유지되게 하려는 것입니다. eBGP는 기본으로 피어가 바로 붙어 있다고 보니 `ebgp-multihop`이 필요합니다.

스파인에서 두 가지를 더 해야 합니다.

| 문제 | 왜 생기나 | 해결 |
|---|---|---|
| 스파인이 EVPN 경로를 버림 | 스파인에는 VNI도 VRF도 없어서, 아무 RT도 import하지 않음. eBGP에서는 import하지 않는 RT의 경로를 버림 | NX-OS `retain route-target all` |
| next-hop이 스파인으로 바뀜 | eBGP는 경로를 넘길 때 next-hop을 자기 주소로 바꿈. 그러면 리프가 스파인을 VTEP으로 알고 터널을 엶 | NX-OS는 `set ip next-hop unchanged` 루트맵, vEOS는 `next-hop-unchanged` |

iBGP와 루트 리플렉터로 오버레이를 짓는 패브릭에서는 둘 다 필요 없습니다. 루트 리플렉터는 RT와 상관없이 경로를 반사하고 next-hop(다음 홉)도 그대로 둡니다. [11편]({% post_url 2026-12-30-evpn-multisite-pip-vip %})의 사이트 내부가 이 방식이었습니다. eBGP 오버레이를 고르면 이 두 줄이 그 대가입니다.

### 2-5. RT: 자동 값이 왜 안 맞나

NX-OS에서 `route-target auto`를 쓰면 RT를 **자기 AS:VNI**로 만듭니다. 리프가 모두 같은 AS인 iBGP 패브릭에서는 다 같은 값이 나와서 편합니다. 그런데 리프마다 AS가 다르면 leaf-1은 65001:10010, leaf-2는 65002:10010을 만듭니다. 서로의 경로를 import하지 않으니 같은 VNI인데 붙지 않습니다.

그래서 RT를 `rt_asn:VNI`로 고정했습니다. 의도 파일의 `rt_asn` 하나로 모든 리프가 같은 값을 씁니다. 여기서 65000은 실제 AS일 필요가 없습니다. RT는 "이 경로를 누가 가져갈지" 정하는 태그일 뿐입니다.

### 2-6. 벤더를 섞을 때 맞춘 것

스파인은 NX-OS, 리프는 vEOS로 섞어도 같은 의도 파일에서 패브릭이 나옵니다. 표준은 같아도 기본값과 명령이 달라서, 아래를 맞췄습니다.

| 맞춘 것 | NX-OS | vEOS | 왜 |
|---|---|---|---|
| RT | 고정 `65000:VNI` | 고정 `65000:VNI` | 2-5절 |
| 게이트웨이 MAC | `fabric forwarding anycast-gateway-mac` | `ip virtual-router mac-address` | 호스트가 어느 리프로 옮겨도 게이트웨이 MAC이 같아야 ARP를 다시 안 함 |
| L3 VNI | 전용 VLAN(3901) + `vrf context`에 `vni` | `vxlan vrf BLUE vni 50001` (VLAN 없음) | 대칭 IRB. 다른 서브넷으로 갈 때 L3 VNI로 싸서 보냄 |
| BUM | `ingress-replication protocol bgp` | EVPN을 켜면 기본으로 Type-3 목록 사용 | 멀티캐스트 언더레이 없음 ([3편]({% post_url 2026-12-30-bum-flood-learn-vs-evpn %})) |
| ARP 억제 | `suppress-arp` + TCAM 영역 + 재부팅 | 기본 동작 | 6절 |
| BGP 동작 모델 | 해당 없음 | `multi-agent` (4.29 기본은 ribd) | ribd에서는 EVPN을 제대로 받지 않음 |

<div class="callout" markdown="1">
**대칭 IRB를 한 줄로**

h1(VLAN 10, leaf-1)이 h4(VLAN 20, leaf-2)에게 보낼 때, leaf-1이 라우팅해서 L3 VNI 50001로 싸고, leaf-2가 풀어서 다시 라우팅합니다. 양쪽 리프가 한 번씩 라우팅하니 "대칭"입니다. 각 리프는 자기가 가진 VLAN만 있으면 됩니다. 반대로 비대칭 IRB는 보내는 리프가 목적지 VLAN의 L2 VNI로 바로 싸기 때문에, 모든 리프가 모든 VLAN을 가져야 합니다 (RFC 9135).
</div>

### 2-7. Day-0: 아직 IP가 없는 장비와 대화하기

첫 부팅한 장비에는 관리 IP가 없습니다. 그래서 첫 설정은 콘솔로 넣습니다. PNETLab은 노드마다 telnet 콘솔 포트를 열어 주니, 프로그램이 그 포트에 붙어 장비가 묻는 말에 답합니다.

실제 데이터센터 장비는 이 단계를 스스로 합니다. NX-OS의 POAP, EOS의 ZTP가 그것입니다. 첫 부팅 때 DHCP로 주소와 설정 파일 위치를 받아 와서 스스로 설정합니다. 랩에는 그런 서버가 없으니 이 기능을 끄고 넘어가야 합니다.

| 장비 | 첫 부팅에 하는 일 |
|---|---|
| NX-OSv | POAP 중단 → 관리자 암호(8자 이상, 대문자 · 소문자 · 숫자) → 이름 · 관리 IP · 기능 켜기 → 저장. 리프는 TCAM 영역을 잡고 한 번 더 재부팅 |
| vEOS | ZTP 취소 → multi-agent로 바꾸고 재부팅 → 이름 · 관리 IP → 저장 |

Day-0가 끝나면 관리 IP로 API(NX-API · eAPI)를 쓸 수 있습니다. 그 뒤 단계는 콘솔이 아니라 API로 넣습니다. 콘솔은 느리고 출력을 읽어 판단하기가 까다로워서, 꼭 필요한 곳에만 씁니다.

## 3. 표준과 용어

| 개념 | 표준 | NX-OS | Arista EOS |
|---|---|---|---|
| 스파인 · 리프 eBGP 설계 | RFC 7938 5.2절 | `router bgp` | `router bgp` |
| 점대점 /31 | RFC 3021 | 같음 | 같음 |
| EVPN 경로 (Type-2 · 3 · 5) | RFC 7432, RFC 9136 | `address-family l2vpn evpn` | `address-family evpn` |
| EVPN을 VXLAN에 쓰기, RT 자동 생성 규칙 | RFC 8365 (5.1.2.1절) | `route-target auto` | 고정 RT 사용 |
| 대칭 IRB · 게이트웨이 | RFC 9135 | `fabric forwarding mode anycast-gateway` | `ip address virtual` |
| VTEP 인터페이스 | RFC 7348 | `interface nve1` | `interface Vxlan1` |
| 첫 부팅 자동 설정 | (벤더 기능) | POAP | ZTP |

## 4. 설계 판단

| 고를 것 | labkit 선택 | 다른 선택 | 왜 |
|---|---|---|---|
| 언더레이 | eBGP | OSPF + iBGP 루트 리플렉터 | 프로토콜 하나로 끝나고, 벤더가 섞여도 설정 모양이 비슷함. [11편]({% post_url 2026-12-30-evpn-multisite-pip-vip %})의 실제 패브릭은 OSPF + iBGP였음. 둘 다 흔한 설계 |
| 오버레이 | 루프백 사이 eBGP | iBGP + 스파인 RR | 언더레이와 AS를 그대로 씀. 대신 스파인에 2-4절의 두 줄이 필요 |
| RT | 고정 | 자동 | 리프마다 AS가 달라서 (2-5절) |
| BUM | ingress replication | 언더레이 멀티캐스트 | PIM · RP가 필요 없음. 작은 패브릭이라 복제 부담이 작음 ([3편]({% post_url 2026-12-30-bum-flood-learn-vs-evpn %})) |
| 설정 넣기 | Day-0 콘솔, 그 뒤 API | 전부 콘솔 / 전부 POAP | 콘솔은 IP가 없을 때만. POAP 서버를 두면 랩이 무거워짐 |

자원도 판단에 들어갑니다. 실제로 재 보니 NX-OSv 9000 한 대가 부팅 뒤 쉬는 중에도 코어 1.5~1.9개, 메모리 7~7.5 GB를 씁니다. vEOS는 코어 0.6~1.1개, 메모리 2 GB입니다. 스파인 NX-OS + 리프 vEOS로 섞은 것은 벤더를 섞어 보려는 목적도 있지만, 리프를 가볍게 하려는 이유도 큽니다.

## 5. 설정: 계획이 만드는 줄

계획은 장비별 설정 파일로도 나옵니다. 몇 부분만 보겠습니다. 모두 위 의도 파일에서 계산한 결과 그대로입니다.

**스파인(NX-OS) 오버레이.** 2-4절의 두 가지가 들어 있습니다.

```
route-map LK-NH-UNCHANGED permit 10
  set ip next-hop unchanged
router bgp 65000
  address-family l2vpn evpn
    retain route-target all            ! VNI 가 없어도 EVPN 경로를 버리지 않음
  neighbor 10.0.0.3
    remote-as 65001
    update-source loopback0            ! 루프백 사이 세션
    ebgp-multihop 3
    address-family l2vpn evpn
      send-community extended          ! RT 는 확장 커뮤니티로 실림
      route-map LK-NH-UNCHANGED out    ! next-hop = 원래 리프 VTEP
```

**리프(vEOS) 테넌트.** L3 VNI에 VLAN이 없고, 게이트웨이는 `ip address virtual`입니다.

```
ip virtual-router mac-address 00:00:22:22:33:33
vrf instance BLUE
interface Vlan10
   vrf BLUE
   ip address virtual 192.168.10.1/24
interface Vxlan1
   vxlan vlan 10 vni 10010
   vxlan vrf BLUE vni 50001
router bgp 65001
   vlan 10
      rd 10.0.0.3:10
      route-target both 65000:10010    ! 고정 RT
      redistribute learned             ! 배운 MAC 을 Type-2 로
   vrf BLUE
      route-target import evpn 65000:50001
      route-target export evpn 65000:50001
      redistribute connected
```

**리프(NX-OS) 테넌트.** 같은 의도인데 리프 이미지만 NX-OS로 바꾸면 이렇게 나옵니다. L3 VNI용 VLAN 3901과 TCAM 줄이 더 붙습니다.

```
hardware access-list tcam region racl 512
hardware access-list tcam region arp-ether 256 double-wide   ! suppress-arp 용, 재부팅 필요
fabric forwarding anycast-gateway-mac 0000.2222.3333
vlan 3901
  vn-segment 50001                     ! L3 VNI 전용 VLAN
vrf context BLUE
  vni 50001
  address-family ipv4 unicast
    route-target both 65000:50001 evpn
interface nve1
  host-reachability protocol bgp
  source-interface loopback1
  member vni 10010
    suppress-arp
    ingress-replication protocol bgp
  member vni 50001 associate-vrf
evpn
  vni 10010 l2
    route-target import 65000:10010
    route-target export 65000:10010
```

두 벤더 설정을 나란히 놓으면 차이가 명령 이름 정도라는 것이 보입니다. 표준이 같으니 결국 같은 것을 다르게 부를 뿐입니다.

## 6. 확인: 작업 로그 읽기

아래는 랩을 기준점으로 되돌리며 처음부터 다시 지은 작업 로그입니다(스파인 1 · 리프 1, 둘 다 NX-OSv 10.2.4). 시각을 보면 어디서 시간이 드는지 보입니다.

![작업 로그](/assets/img/labkit/35-job-log.png)

| 구간 | 시각 | 걸린 시간 | 읽는 법 |
|---|---|---|---|
| 랩 · 노드 · 링크 | 22:01:37 → 22:02:21 | 44초 | PNET API 호출뿐이라 빠름 |
| Day-0 | 22:02:21 → 22:18:14 | 약 16분 | 전체의 대부분. 스파인 500초, 리프 953초. 리프는 `suppress-arp` TCAM 재부팅이 더해짐 |
| 언더레이 | 22:18:58 → 22:19:21 | 23초 | `eBGP 이웃 1/1 ✓`, `VTEP ping ✓`가 관문 통과 표시 |
| 오버레이 | 22:19:21 → 22:19:33 | 12초 | `EVPN 이웃 1/1 ✓` |
| 테넌트 | 22:19:33 → 22:19:41 | 8초 | 리프 하나라 `원격 VTEP 0/0` (볼 상대가 없음) |

전체는 18분 14초였고, Day-0를 빼면 2분이 안 됩니다. 장비를 늘려도 Day-0는 동시에 돌기 때문에 시간이 장비 수만큼 늘지는 않습니다. 다만 NX-OSv 여러 대가 동시에 첫 부팅을 하면 PNET의 CPU가 차서 하나하나가 느려집니다. 4대 동시일 때 11~22분까지 걸렸습니다.

한 가지 더 볼 것은 **원격 VTEP 0/0**입니다. 실패가 아니라 리프가 하나라서 기대값이 0인 것입니다. 관문은 "몇 개가 보이나"가 아니라 "기대한 만큼 보이나"를 봅니다. 기대값은 계획에서 나옵니다.

리프 2대로 지었을 때의 결과는 이렇습니다.

| 구성 | 결과 |
|---|---|
| 스파인 2 × NX-OSv, 리프 2 × vEOS, 호스트 4 | 언더레이 eBGP 2/2 · VTEP ping, EVPN 2/2, 원격 VTEP 1/1, h1→h3 (L2) 3/3, h1→h4 (L3) 3/3 |
| 스파인 2 + 리프 2 × NX-OSv, 호스트 4 | 위와 같음 + 게이트웨이 4/4 |
| 포털에서 스파인 1 × NX-OSv, 리프 2 × vEOS | 끝까지 1246초 (vEOS Day-0 12분, NX-OSv 18분) |

다 지으면 대시보드에 장비 · BGP 세션 · 원격 VTEP · 엔드포인트가 숫자로 나옵니다. 숫자 옆 분모가 계획에서 나온 기대값입니다.

![패브릭 대시보드](/assets/img/labkit/36-fabric-dash.png)

## 7. 짓고 난 뒤: 변경도 의도로

지은 다음이 더 중요합니다. VLAN을 하나 더하거나 빼고 싶을 때도 장비에 직접 들어가지 않고 **의도를 고칩니다.** 그러면 이렇게 흘러갑니다.

1. 고친 의도로 계획을 다시 계산합니다.
2. 장비의 **지금 running-config**와 비교해서 넣을 줄과 지울 줄을 뽑습니다.
3. 그 변경이 무엇을 끊는지 분석합니다.
4. 사람이 보고 승인하면 넣고, 넣은 뒤 관문을 다시 돕니다.

2번에서 "지난번 의도"가 아니라 "지금 장비 설정"과 비교하는 데 이유가 있습니다. 누군가 장비에 직접 들어가 바꾼 줄(드리프트)이 있으면 그것까지 드러납니다. 의도와 장비가 어긋난 채로 다음 변경을 넣는 일을 막습니다.

3번은 아래처럼 보입니다. VLAN 20을 빼려고 했더니, 지금 그 VLAN에서 통신 중인 호스트 h2가 있다고 영향을 "높음"으로 표시했습니다. 엔드포인트 정보는 EVPN이 이미 알고 있는 MAC · IP에서 옵니다.

![영향 분석: 쓰는 중인 VLAN을 빼려 할 때](/assets/img/labkit/57-impact-high.png)

손으로 하던 변경 절차(작업 계획서 → 영향 검토 → 승인 → 작업 → 확인)를 그대로 옮긴 것입니다. 다른 점은 영향 검토를 사람이 머리로 하지 않고, 패브릭이 이미 아는 정보로 한다는 것뿐입니다.

## 8. 자주 하는 실수

전부 실제로 겪은 것입니다. 자동화를 만들며 겪었지만, 손으로 지을 때도 같은 곳에서 막힙니다.

| 증상 | 원인 | 고침 |
|---|---|---|
| 같은 VLAN만 리프를 못 넘음 (다른 VLAN은 됨). h3→h1은 되는데 h1→h3는 안 됨 | MAC · IMET 경로는 정상. 원격에서 온 ARP 응답을 NX-OSv 리프가 호스트로 넘기지 않음 (가상 이미지에서 본 현상) | NX-OS 리프에 `suppress-arp`. 리프가 EVPN이 아는 MAC · IP로 직접 답함. TCAM 영역을 잡고 재부팅 |
| TCAM 재부팅을 건너뜀 | `show hardware access-list tcam region`은 재부팅 전에도 설정한 값을 보여 줌 | 설정을 넣기 **전에** 읽어서 0이면, 넣은 뒤 재부팅 |
| vEOS가 EVPN 경로를 안 받음 | 4.29 기본 라우팅 모델이 ribd | `service routing protocols model multi-agent` 후 재부팅. 실제 동작 모델을 읽어서 확인 |
| NX-OS가 관리자 암호를 거부 | 첫 부팅 질문이 syslog로 다시 찍힌 것을 질문으로 알고 또 답함 → 강한 암호 검사가 켜짐 | 질문마다 한 번만 답함. 암호는 대문자 · 소문자 · 숫자 섞어 8자 이상 |
| 노드가 한참 지나도 부팅이 안 끝남 | API로 노드를 넣을 때 템플릿 기본값을 안 줘서 옛 qemu · CPU 제한으로 뜸 | 템플릿 기본값을 먼저 읽어 합친 뒤 추가 |
| NX-OSv가 첫 부팅 중 `loader >`로 떨어짐 | PNET CPU가 차서 서비스가 늦게 올라옴 → 스스로 재시작. 부트 변수 저장 전이라 loader로 | bootflash의 이미지로 부팅. NX-OSv는 30초 간격으로 켬 |
| PNET API 로그인이 안 됨 | 새로 설치한 PNETLab은 로그인 캡차가 켜져 있음 | PNET DB `control` 표에서 `ctrl_captcha = 0` |

## 9. 직접 해 보기

labkit은 공개 저장소에 있습니다. ESXi에 OVA를 올려 컨트롤러를 띄우고, 패브릭을 쓰려면 PNETLab을 연결합니다. 장비 이미지(NX-OSv, vEOS)는 들어 있지 않습니다. Cisco · Arista 계정으로 직접 받아서 PNET에 넣어야 합니다.

| 필요한 것 | 조건 |
|---|---|
| ESXi | 7.0 이상, 단독 호스트 |
| 컨트롤러 VM | 4 vCPU, 메모리 8 GB, 디스크 25 GB (씬) |
| PNETLab | 4.2.8에서 시험. NX-OSv는 한 대에 메모리 8 GB |

PNET 없이 계획만 보고 싶으면 `labkit fabric plan` 명령이 장비에 붙지 않고 주소 · 링크 · 장비별 설정을 파일로 뽑아 줍니다. 의도 파일의 숫자를 바꿔 가며 결과가 어떻게 달라지는지 보는 것만으로도 2절의 규칙이 손에 잡힙니다.

## 확인 문제

<details markdown="1">
<summary>1. 스파인을 모두 같은 AS로 두면 어떤 경로가 막히고, 그게 왜 좋은가요?</summary>

스파인 → 리프 → 다른 스파인으로 꺾여 돌아오는 경로입니다. 돌아온 경로의 AS_PATH에 스파인 AS가 이미 있어서 BGP 루프 방지로 버려집니다. 리프 사이 트래픽이 항상 리프-스파인-리프 두 홉으로만 다니고, 장애 때 쓸모없는 우회 경로를 시도하며 수렴이 늦어지는 일도 줄어듭니다.
</details>

<details markdown="1">
<summary>2. eBGP로 EVPN을 맺을 때 스파인에 retain route-target all이 필요한 이유는?</summary>

스파인에는 VNI도 VRF도 없어서 어떤 RT도 import하지 않습니다. eBGP에서는 import하지 않는 RT의 경로를 받자마자 버리기 때문에, 스파인이 경로를 다른 리프에게 넘겨줄 수 없습니다. 이 명령으로 RT와 상관없이 경로를 보관하게 합니다. iBGP 루트 리플렉터라면 필요 없습니다.
</details>

<details markdown="1">
<summary>3. 리프마다 AS가 다른 패브릭에서 route-target auto를 쓰면 무슨 일이 생기나요?</summary>

NX-OS의 자동 RT는 자기 AS:VNI라서 리프마다 다른 RT가 만들어집니다(65001:10010, 65002:10010). 서로의 경로를 import하지 않으니 EVPN 세션은 붙어도 같은 VNI끼리 통신이 안 됩니다. 모든 리프에서 같은 값으로 고정해야 합니다.
</details>

<details markdown="1">
<summary>4. 오버레이 관문에서 EVPN 피어가 1/2로 멈췄습니다. 가장 먼저 의심할 층은?</summary>

언더레이입니다. EVPN 세션은 루프백 사이에 맺으니, 그 피어의 루프백까지 언더레이 경로가 있는지(루프백을 광고했는지, 링크 eBGP가 붙었는지)부터 봅니다. 언더레이 관문을 통과했다면 다음은 `ebgp-multihop`, `update-source`, 상대 AS 같은 세션 설정입니다.
</details>

<details markdown="1">
<summary>5. 리프 1대짜리 패브릭에서 원격 VTEP이 0/0으로 나왔습니다. 문제가 있나요?</summary>

없습니다. 원격 VTEP은 같은 VNI를 가진 다른 리프이니 리프가 하나면 기대값이 0입니다. 관문은 계획에서 나온 기대값과 실제 값이 같은지를 봅니다.
</details>

## 참고 문서

- [labkit 저장소 (OVA · 사용 가이드)](https://github.com/jisung651-ops/labkit)
- [RFC 7938 — Use of BGP for Routing in Large-Scale Data Centers](https://www.rfc-editor.org/rfc/rfc7938) (5.2.1절 AS 배치 지침: 스파인 공통 AS, ToR마다 다른 AS, 사설 AS)
- [RFC 3021 — Using 31-Bit Prefixes on IPv4 Point-to-Point Links](https://www.rfc-editor.org/rfc/rfc3021)
- [RFC 7432 — BGP MPLS-Based Ethernet VPN](https://www.rfc-editor.org/rfc/rfc7432)
- [RFC 8365 — EVPN을 NVO(VXLAN)에 쓰기](https://www.rfc-editor.org/rfc/rfc8365) (5.1.2.1절 RT 자동 생성)
- [RFC 9135 — Integrated Routing and Bridging in EVPN](https://www.rfc-editor.org/rfc/rfc9135) (대칭 · 비대칭 IRB)
- [Cisco Nexus 9000 VXLAN 설정 가이드 10.2(x) — VXLAN BGP EVPN](https://www.cisco.com/c/en/us/td/docs/dcn/nx-os/nexus9000/102x/configuration/vxlan/cisco-nexus-9000-series-nx-os-vxlan-configuration-guide-release-102x/m_configuring_vxlan_bgp_evpn.html) (eBGP 언더레이, retain route-target, ARP 억제 TCAM)
- [Cisco Nexus 9000v 배포 가이드 10.2(x)](https://www.cisco.com/c/en/us/td/docs/dcn/nx-os/nexus9000/102x/9000v-9300v-9500v/cisco-nexus-9000v-9300v-9500v-guide-release-102x/m-nexus-9000v-deployment.html) (요구 사양)
- [Arista EOS — EVPN 설정](https://www.arista.com/en/um-eos/eos-configuring-evpn) (대칭 IRB, multi-agent)
- [Arista EOS — EVPN 예시 설정](https://www.arista.com/en/um-eos/eos-sample-configurations)
