---
date: 2026-12-30 10:20:00 +0900
order: 8
part: 구축
title: "08. Nexus 스파인 + Arista 리프로 EVPN 패브릭 운영하기"
description: "표준이 같아도 벤더가 섞이면 맞춰야 할 것이 생깁니다. 부산 패브릭(NX-OS 스파인 · BGW, Arista 리프 · Border Leaf)에서 맞춘 값, MLAG가 VTEP 하나처럼 보이는 원리, 스파인의 경로 종류별 개수로 패브릭 상태를 읽는 법, 운영하며 만난 벤더 차이"
tags: [EVPN, VXLAN, Arista, NX-OS, MLAG, Multi-Vendor]
---

EVPN은 표준입니다. 그래서 Cisco 스파인과 Arista 리프를 섞어도 "원칙적으로는" 붙습니다. 실제로 붙여 보면 원칙과 현실 사이에 몇 가지가 끼어 있습니다. 명령이 다른 것은 당연하고, 기본값이 다르고, 같은 개념을 다른 방식으로 구현합니다.

실습용으로 벤더를 섞는 이야기는 [19편]({% post_url 2026-12-30-labkit-intent-to-fabric %})에 있습니다. 이 글은 프로젝트의 부산 패브릭, 즉 운영을 가정하고 지은 패브릭 이야기입니다. 19편과 다르게 언더레이는 OSPF, 오버레이는 iBGP 루트 리플렉터입니다.

<div class="callout" markdown="1">
**이 글에서 알게 되는 것**

- 벤더를 섞을 때 표준이 정하지 않아서 손으로 맞춰야 하는 값은 무엇인가
- Arista MLAG 쌍이 원격에서 VTEP 하나로 보이려면 무엇이 같아야 하는가
- 스파인의 경로 종류별 개수 하나로 패브릭 전체를 읽는 법
</div>

## 1. 배경: 왜 섞었나

요구사항은 "표준 EVPN 기반 이기종 패브릭"이었습니다. 특정 벤더에 묶이지 않는다는 것을 실제로 보여야 했습니다. 역할은 이렇게 나눴습니다.

![부산 패브릭 구성](/assets/img/mixed/mixed-fabric.svg)

| 역할 | 장비 | 수 | 왜 이 벤더 |
|---|---|---|---|
| 스파인 (루트 리플렉터) | NX-OS | 2 | 서울과 같은 운영 방식. 경로 반사만 하니 기능 차이가 적음 |
| 리프 | Arista EOS | 3 (MLAG 쌍 + 1) | 서버가 붙는 곳. 이기종 요구를 가장 많이 받는 자리 |
| Border Leaf | Arista EOS | 2 | 외부 라우터와 VRF-Lite |
| BGW | NX-OS | 1 | Multi-Site BGW는 NX-OS 기능 ([11편]({% post_url 2026-12-30-evpn-multisite-pip-vip %})) |

B-LF-3은 나중에 ZTP로 붙인 리프입니다. 설정 없는 장비를 켜고 승인하면 패브릭에 들어오는 과정은 운영 자동화 글에서 따로 다룹니다.

## 2. 동작 원리

### 2-1. 표준이 정하는 것과 정하지 않는 것

EVPN 표준(RFC 7432, 8365, 9135, 9136)은 경로의 모양과 의미를 정합니다. 그런데 **어떤 값을 쓸지는 운영자에게 맡기는** 부분이 있습니다.

| 항목 | 표준이 정함 | 벤더마다 다름 | 그래서 |
|---|---|---|---|
| 경로 종류 · 형식 | ○ | | 그대로 통함 |
| VXLAN 헤더 · UDP 4789 | ○ | | 그대로 통함 (Arista는 `vxlan udp-port 4789`로 명시) |
| RT 값 | 자동 생성 규칙은 있음 | 자동값 형식 · 지원 여부 | **손으로 고정** `65000:VNI` |
| RD 값 | 형식만 | 자동값 형식 | 서로 달라도 됨 (이름표일 뿐) |
| Anycast 게이트웨이 MAC | 정하지 않음 | 명령이 다름 | **같은 값으로** `0000.2222.3333` |
| L3 VNI 표현 | 의미만 | NX-OS는 전용 VLAN 필요(최근 버전에는 없이 쓰는 방식도 있음), EOS는 불필요 | **VNI 번호만** 맞춤 |
| ARP 억제 · BUM 복제 방식 | 선택지만 | 기본값이 다름 | 동작으로 확인 |

손으로 맞추는 값 셋(RT, 게이트웨이 MAC, L3 VNI 번호)이 틀리면 증상이 조용합니다. 세션은 붙고 경로도 오가는데 통신만 안 됩니다. 그래서 이 값들은 처음부터 규칙으로 정했습니다. RT는 `65000:VNI`, L3 VNI는 테넌트마다 5xxxx, L2 VNI는 `10000 + VLAN`입니다.

<details markdown="1">
<summary>RD는 왜 달라도 되나요?</summary>

RD는 경로를 구분하는 이름표입니다. 같은 서브넷이라도 RD가 다르면 다른 경로로 취급되고, 어느 VRF로 들어갈지는 RT가 정합니다. 그래서 Arista의 `rd auto`와 NX-OS의 `rd auto`가 서로 다른 형식의 값을 만들어도 문제가 없습니다. 이 패브릭에서 L3 VRF의 RD는 `라우터ID:L3VNI`로 손으로 적었는데, 장애 때 출력에서 "이 경로를 누가 만들었나"를 바로 읽으려는 목적이었습니다.
</details>

### 2-2. 루트 리플렉터는 벤더를 가리지 않는다

스파인은 VNI도 VRF도 없습니다. 하는 일은 리프에게서 받은 EVPN 경로를 다른 리프에게 반사하는 것뿐입니다. 루트 리플렉터는 경로를 해석하지 않고 그대로 넘기니, 반사하는 경로가 Arista가 만든 것이든 Cisco가 만든 것이든 상관없습니다.

이것이 스파인을 한 벤더로, 리프를 다른 벤더로 나누기 쉬운 이유입니다. 벤더 차이가 드러나는 곳은 경로를 **만들고 해석하는** 리프와 BGW입니다.

19편의 eBGP 오버레이와 비교하면 이렇습니다.

| | iBGP + RR (부산) | eBGP (19편 실습) |
|---|---|---|
| 스파인이 RT를 모를 때 | RR이라 그대로 보관 · 반사 | `retain route-target all` 필요 |
| next-hop | iBGP라 바꾸지 않음 | `next-hop unchanged` 필요 |
| 언더레이 | 따로 (OSPF) | 같은 eBGP |
| 자동 RT | 리프가 모두 같은 AS라 자동값도 같아질 수 있음 | AS가 달라 안 맞음 |

iBGP에서는 리프 AS가 모두 65002라 NX-OS의 자동 RT(`65002:VNI`)끼리는 맞습니다. 그래도 고정한 이유는 Arista와 Cisco가 자동값을 만드는 방식이 같다고 기대할 근거가 없고, 서울 사이트(AS 65001)와 넘나드는 테넌트도 있기 때문입니다.

### 2-3. MLAG 쌍이 VTEP 하나로 보이려면

B-LF-1과 B-LF-2는 MLAG 쌍입니다. 서버는 두 리프에 이중으로 붙습니다. [6편]({% post_url 2026-12-30-add-pod-to-legacy-vxlan %})의 NX-OS vPC와 원리는 같은데, Arista에서는 맞춰야 할 것이 하나 더 보입니다.

| 같아야 하는 것 | 설정 | 왜 |
|---|---|---|
| VTEP 주소 | 두 리프 모두 `Loopback1 172.17.2.101` | 원격에서 VTEP 하나로 보이게 |
| router-mac | `vxlan virtual-router encapsulation mac-address mlag-system-id` | 대칭 IRB에서 원격 VTEP은 안쪽 목적지 MAC으로 router-mac을 씀. 두 리프가 서로 다른 MAC을 광고하면, 같은 VTEP 주소 뒤에 MAC이 둘이 되어 한쪽으로 간 패킷이 버려질 수 있음 |
| 백업 언더레이 | Vlan4093에 /31 + OSPF | 한쪽 업링크가 다 끊겨도 짝을 거쳐 나감 |

둘째 줄은 Arista에서 명시적으로 넣는 설정입니다. 이 줄로 "MLAG 시스템 ID를 router-mac으로 쓰라"고 알려 줍니다. 실제로 맞았는지는 다른 장비의 라우팅 표에서 확인합니다(6절).

### 2-4. 스파인 하나로 패브릭 전체를 읽는다

루트 리플렉터는 모든 경로가 지나가는 자리입니다. 그래서 스파인의 EVPN 요약을 **경로 종류별로** 보면 패브릭 전체의 모양이 보입니다.

```
B-SP-1# show bgp l2vpn evpn summary
Neighbor        T    AS PfxRcd     Type-2     Type-3     Type-4     Type-5
172.16.2.41     I 65002 16         0          8          0          8
172.16.2.42     I 65002 16         0          8          0          8
172.16.2.43     I 65002 16         0          8          0          8
172.16.2.51     I 65002 2          0          0          0          2
172.16.2.52     I 65002 2          0          0          0          2
172.16.2.61     I 65002 18         12         3          1          2
```

숫자마다 이유가 있습니다.

| 피어 | 숫자 | 왜 이 숫자인가 |
|---|---|---|
| 리프 셋 | Type-3 8 | 리프마다 L2 VNI가 8개(VLAN 210 · 220 · 221 · 230 · 310 · 320 · 330 · 350). VNI마다 IMET 하나 |
| 리프 셋 | Type-5 8 | 테넌트 게이트웨이 서브넷 8개를 `redistribute connected`로 광고 |
| 리프 셋 | Type-2 0 | 이 순간 통신 중인 호스트가 없음 (실습 호스트가 조용할 때 수집) |
| Border Leaf 둘 | Type-5 2 | 외부에서 받은 기본 경로를 VRF 둘(TN-WEB, TN-DAEHAN-ELEC)에. L2 VNI가 없으니 Type-3도 0 |
| BGW | Type-2 12 | 서울에서 넘어온 L2 연장 VNI의 호스트 경로(MAC · MAC/IP) 9개를 다시 만들어 광고 + BGW가 직접 낸 MAC 3개 |
| BGW | Type-3 3 | BGW의 L2 VNI 셋(10310 · 10330 · 10350) |
| BGW | Type-5 2 | 서울에서 허용 목록으로 넘어온 서브넷 둘(10.3.1.0/24, 10.3.21.0/24) ([12편]({% post_url 2026-12-30-dci-type5-policy-l2-stretch %})) |
| BGW | Type-4 1 | Multi-Site BGW가 같은 사이트 BGW끼리 BUM 담당(DF)을 정할 때 쓰는 Ethernet Segment 경로 (Cisco Multi-Site 설계 백서: 같은 사이트 BGW끼리 Type-4로 DF를 맞춤) |

이 표를 한 번 만들어 두면 운영이 쉬워집니다. 리프 하나의 Type-3이 7로 줄었다면 그 리프에서 VNI 하나가 빠진 것이고, Border Leaf의 Type-5가 1로 줄었다면 외부 세션 하나가 끊긴 것입니다. 장비마다 들어가 보기 전에 어느 장비의 어느 층을 볼지 정해집니다.

## 3. 표준과 용어

| 개념 | 표준 | NX-OS | Arista EOS |
|---|---|---|---|
| EVPN address-family | RFC 7432, RFC 4760 | `address-family l2vpn evpn` | `address-family evpn` |
| 루트 리플렉터 | RFC 4456 | `route-reflector-client` | `route-reflector-client` |
| VXLAN 캡슐화 · UDP 4789 | RFC 7348, RFC 8365 | `interface nve1` | `interface Vxlan1` |
| L2 VNI → RT | RFC 8365 | `evpn` → `vni ... l2` | `router bgp` → `vlan` |
| 대칭 IRB · router-mac | RFC 9135 | `vrf context` + `vni` | `vxlan vrf ... vni` |
| 호스트 학습 → Type-2 | RFC 7432 | 자동 | `redistribute learned` |
| 이중 연결 | (벤더 기능) | vPC | MLAG |
| BGP 동작 모델 | (벤더 기능) | — | `service routing protocols model multi-agent` |

## 4. 설계 판단

| 고를 것 | 고른 것 | 다른 선택 | 이유 |
|---|---|---|---|
| 벤더 배치 | 스파인 · BGW = NX-OS, 리프 · BL = Arista | 섞어서 배치 | RR은 벤더 차이가 거의 없음. 차이가 드러나는 자리를 한 벤더로 묶어 맞출 곳을 줄임 |
| 오버레이 | iBGP + RR | eBGP | 서울과 같은 운영 방식. RR이라 스파인 설정이 단순 |
| 언더레이 | OSPF | eBGP | 서울과 같은 방식. 두 벤더 모두 기본 기능 |
| RT · RD | RT 고정, RD는 L3 VRF만 손으로 | 전부 자동 | RT는 맞아야 하고, RD는 읽기 편하게 |
| 리프 이중화 | MLAG 쌍 + 단독 리프 | 전부 MLAG | 단독 리프(B-LF-3)는 ZTP 증설 시연용. 실제라면 쌍으로 |

## 5. 설정 나란히 보기

같은 일을 하는 설정을 벤더별로 놓으면 차이가 명령 이름 정도라는 게 보입니다.

**스파인(NX-OS) — 루트 리플렉터.**

```
nv overlay evpn
router bgp 65002
  router-id 172.16.2.21
  address-family l2vpn evpn
  template peer RR-CLIENT
    remote-as 65002
    update-source loopback0
    address-family l2vpn evpn
      send-community
      send-community extended        ! RT 는 확장 커뮤니티. 빠지면 RT 가 떨어져 나감
      route-reflector-client
  neighbor 172.16.2.41
    inherit peer RR-CLIENT
    description B-LF-1
```

**리프(Arista) — 스파인 둘과 EVPN, VLAN마다 RT.**

```
service routing protocols model multi-agent
router bgp 65002
   router-id 172.16.2.41
   no bgp default ipv4-unicast
   neighbor SPINE peer group
   neighbor SPINE remote-as 65002
   neighbor SPINE update-source Loopback0
   neighbor SPINE send-community extended
   neighbor 172.16.2.21 peer group SPINE
   neighbor 172.16.2.22 peer group SPINE
   vlan 330
      rd auto
      route-target both 65000:10330
      redistribute learned
   address-family evpn
      neighbor SPINE activate
```

**리프(Arista) — VXLAN과 MLAG.**

```
interface Loopback1
   description VTEP-MLAG-SHARED
   ip address 172.17.2.101/32
interface Vlan4093
   description MLAG-L3-UNDERLAY
   mtu 9000
   ip address 172.21.2.2/31
   ip ospf network point-to-point
interface Vxlan1
   vxlan source-interface Loopback1
   vxlan virtual-router encapsulation mac-address mlag-system-id
   vxlan udp-port 4789
   vxlan vlan 330 vni 10330
   vxlan vrf TN-DAEHAN-ELEC vni 50302
ip virtual-router mac-address 00:00:22:22:33:33
mlag configuration
   domain-id MLAG-B1
   local-interface Vlan4094
   peer-address 172.21.2.1
   peer-link Port-Channel10
```

`no bgp default ipv4-unicast`는 Arista에서 자주 빠뜨리는 줄입니다. 이게 없으면 스파인과의 세션에 IPv4 address-family(주소 체계)도 같이 켜집니다. 이 패브릭은 언더레이가 OSPF라 BGP로 IPv4를 주고받을 이유가 없습니다.

## 6. 확인: 다른 장비에서 맞았는지 본다

이기종 패브릭에서는 **상대 벤더 장비에서** 확인하는 것이 중요합니다. 내 장비의 설정이 맞아 보여도, 상대가 그것을 어떻게 받았는지가 진짜 결과입니다.

### MLAG의 router-mac이 하나로 보이나

Border Leaf(다른 장비)의 라우팅 표에서 MLAG 쌍(172.17.2.101)으로 가는 경로를 봅니다.

```
B-BL-1#show ip route vrf TN-DAEHAN-ELEC
 B I      10.3.30.0/24 [200/0] via VTEP 172.17.2.43 VNI 50302 router-mac 50:bf:88:5b:f7:b0 local-interface Vxlan1
                               via VTEP 172.17.2.101 VNI 50302 router-mac 52:08:2a:f1:42:59 local-interface Vxlan1
```

MLAG 쪽에서 본 시스템 ID입니다.

```
B-LF-1#show mlag
MLAG Status:
state                              :              Active
peer-link status                   :                  Up
system-id                          :   52:08:2a:f1:42:59
```

VTEP 172.17.2.101의 router-mac이 MLAG 시스템 ID(`52:08:2a:f1:42:59`)와 같습니다. 두 리프가 같은 router-mac을 광고하고 있다는 뜻입니다. 단독 리프 B-LF-3(.43)은 자기 장비 MAC을 씁니다. 같은 서브넷에 next-hop(다음 홉)이 둘이라 ECMP로 나뉩니다.

### 원격 VTEP: flood와 unicast의 차이

```
B-LF-1#show vxlan vtep
Remote VTEPS for Vxlan1:

VTEP               Tunnel Type(s)
------------------ --------------
172.17.2.43        flood, unicast
172.17.2.51        unicast
172.17.2.52        unicast
172.17.2.61        flood, unicast
172.17.2.200       unicast
```

| VTEP | 무엇 | 왜 이 종류 |
|---|---|---|
| .43 | B-LF-3 | 같은 L2 VNI가 있어 Type-3을 받음 → BUM 복제 대상(flood) |
| .51 · .52 | Border Leaf | L2 VNI가 없음 → Type-3이 없으니 flood 아님. Type-5 next-hop으로만(unicast) |
| .61 | BGW의 PIP | 사이트 안 BUM은 BGW도 PIP로 받음 → flood |
| .200 | 부산 BGW VIP | 서울에서 넘어온 경로의 next-hop → unicast |

이 표는 [3편]({% post_url 2026-12-30-bum-flood-learn-vs-evpn %})의 내용을 그대로 확인시켜 줍니다. BUM 복제 목록(flood)은 Type-3에서, 유니캐스트 터널은 Type-2 · 5의 next-hop에서 옵니다. Cisco BGW와 Arista 리프가 같은 규칙으로 서로를 분류하고 있습니다.

## 7. 운영하며 만난 벤더 차이

설정을 넣을 때보다 **운영할 때** 차이가 더 드러났습니다.

| 상황 | NX-OS | Arista EOS | 영향 |
|---|---|---|---|
| BGP 동작 모델 | 해당 없음 | 4.29 기본이 ribd. EVPN은 multi-agent 필요, 바꾸면 재부팅 | Day-0에 넣어야 함 |
| 피어 shutdown 되돌리기 | `no neighbor ... shutdown` 하면 원래대로 | `no ...`가 설정에 `no neighbor ... shutdown` 줄을 남김. `default neighbor ... shutdown`이라야 원래 상태 | 변경 전후 설정 비교가 어긋남 |
| 설정 출력 | 주석 줄이 붙기도 함 | 들여쓰기 3칸, `!` 구분 | 자동 비교 도구가 둘을 따로 다뤄야 함 |
| 가상 이미지의 ACL · PBR | 받지만 집행은 확인 못함 | vEOS-lab은 SVI ACL 명령 거부, PBR은 "적용됨"으로 나오지만 패킷은 안 돌아감 | 가상 랩에서 보안 정책 시험은 장비 밖에서 |

둘째 줄은 자동화 도구를 만들다 겪었습니다. 장애 시험으로 피어를 내렸다가 `no`로 되돌렸는데, Arista는 그 줄을 설정에 남겨서 시험 전후 설정이 달라졌습니다. 같은 "되돌리기"인데 벤더마다 의미가 다릅니다.

넷째 줄은 실습 환경의 한계라 실장비와 다릅니다. 다만 가상 랩에서 "ACL을 넣었더니 막혔다"를 확인했다고 믿기 전에, 실제로 패킷이 막혔는지 봐야 한다는 교훈은 남습니다.

## 8. 자주 하는 실수

| 증상 | 원인 | 고침 |
|---|---|---|
| 세션 · 경로는 있는데 같은 VNI끼리 통신 안 됨 | 벤더별 자동 RT가 달라서 import 안 됨 | RT 고정, 양쪽에서 경로의 RT 비교 |
| 다른 서브넷 호스트가 MLAG 쌍 뒤로 가끔 안 감 | 두 리프의 router-mac이 다름 | `vxlan virtual-router encapsulation mac-address mlag-system-id`, 다른 장비에서 router-mac 확인 |
| Arista 리프에서 EVPN 경로를 안 받음 | ribd 모델 | multi-agent + 재부팅, `show ip route summary`의 동작 모델 줄로 확인 |
| 호스트를 옮기면 게이트웨이 ARP가 다시 필요 | 벤더별 Anycast MAC이 다름 | 같은 MAC으로 |
| Arista 세션에 IPv4 패밀리까지 켜짐 | `no bgp default ipv4-unicast` 없음 | 넣음 |
| 장애 시험 뒤 설정 비교에 차이가 남음 | Arista `no` vs `default` | 되돌리기는 `default` |

## 확인 문제

<details markdown="1">
<summary>1. 벤더를 섞을 때 손으로 같은 값을 맞춰야 하는 셋은?</summary>

RT, Anycast 게이트웨이 MAC, L3 VNI 번호입니다. 표준이 형식은 정해도 값은 운영자에게 맡기고, 벤더마다 자동값이나 기본값이 다를 수 있습니다. RD는 달라도 됩니다.
</details>

<details markdown="1">
<summary>2. 스파인을 리프와 다른 벤더로 두기 쉬운 이유는?</summary>

스파인이 루트 리플렉터로 경로를 해석하지 않고 반사만 하기 때문입니다. 벤더 차이가 드러나는 곳은 경로를 만들고 해석하는 리프와 BGW입니다.
</details>

<details markdown="1">
<summary>3. Border Leaf가 리프의 원격 VTEP 목록에 unicast로만 나오는 이유는?</summary>

Border Leaf에는 L2 VNI가 없어서 Type-3(IMET)을 보내지 않습니다. BUM 복제 목록은 Type-3에서 만들어지니 flood 대상이 아니고, Type-5의 next-hop으로만 쓰입니다.
</details>

<details markdown="1">
<summary>4. 스파인 요약에서 어떤 리프의 Type-3이 8에서 7로 줄었습니다. 무엇을 의심하나요?</summary>

그 리프에서 L2 VNI 하나가 빠졌거나 내려간 것입니다. Type-3은 VNI마다 하나씩이니, 그 리프의 VLAN-VNI 매핑과 `show vxlan vni`부터 봅니다.
</details>

<details markdown="1">
<summary>5. MLAG 쌍의 router-mac이 맞았는지 어디서 확인하는 게 좋을까요?</summary>

MLAG 쌍이 아닌 다른 장비입니다. 예를 들어 Border Leaf의 VRF 라우팅 표에서 MLAG VTEP 주소로 가는 경로의 router-mac이 MLAG 시스템 ID와 같은지 봅니다. 상대가 받은 값이 진짜 결과입니다.
</details>

## 참고 문서

- [RFC 7432 — BGP MPLS-Based Ethernet VPN](https://www.rfc-editor.org/rfc/rfc7432)
- [RFC 8365 — EVPN을 NVO(VXLAN)에 쓰기](https://www.rfc-editor.org/rfc/rfc8365)
- [RFC 9135 — Integrated Routing and Bridging in EVPN](https://www.rfc-editor.org/rfc/rfc9135) (router-mac, 대칭 IRB)
- [RFC 4456 — BGP Route Reflection](https://www.rfc-editor.org/rfc/rfc4456)
- [Arista EOS — VXLAN 설정](https://www.arista.com/en/um-eos/eos-vxlan-configuration)
- [Arista EOS — EVPN 설정](https://www.arista.com/en/um-eos/eos-configuring-evpn)
- [Arista EOS — EVPN 예시 설정 (스파인 · 리프 피어 그룹)](https://www.arista.com/en/um-eos/eos-sample-configurations)
- [Cisco Nexus 9000 VXLAN 설정 가이드 10.2(x) — VXLAN BGP EVPN](https://www.cisco.com/c/en/us/td/docs/dcn/nx-os/nexus9000/102x/configuration/vxlan/cisco-nexus-9000-series-nx-os-vxlan-configuration-guide-release-102x/m_configuring_vxlan_bgp_evpn.html)
- [Cisco VXLAN EVPN Multi-Site 설계 백서](https://www.cisco.com/c/en/us/products/collateral/switches/nexus-9000-series-switches/white-paper-c11-739942.html) (BGW DF 선출, Type-4)
