---
date: 2026-12-30 09:10:00 +0900
order: 11
part: 구축
title: "11. EVPN Multi-Site: BGW, Anycast VIP, 그리고 PIP 함정"
description: "VXLAN EVPN Multi-Site의 BGW가 하는 일(경로 재생성, 재캡슐화)과 PIP · VIP의 차이, 그리고 제어 평면은 정상인데 사이트 간 통신이 안 됐던 사례"
tags: [EVPN, VXLAN, Multi-Site, BGW, DCI, Nexus9000v]
---

데이터센터 두 곳을 VXLAN EVPN으로 잇다 보면 반드시 한 번은 이런 상황을 만납니다. BGP는 전부 Established, 상대 사이트 경로도 다 들어와 있는데, 호스트끼리 핑이 안 됩니다.

이 글은 그 원인이었던 **PIP와 VIP** 이야기입니다. 그 전에 Multi-Site가 어떻게 동작하는지부터 정리합니다. 원리를 알면 이 문제는 금방 보입니다.

<div class="callout" markdown="1">
**이 글에서 알게 되는 것**

- 패브릭 하나를 두 사이트로 늘리지 않고, 왜 사이트를 나누고 BGW로 잇는가
- BGW는 경로와 패킷에 각각 무엇을 하는가 (경로 재생성, 재캡슐화)
- VTEP은 어떤 VXLAN 패킷을 받고 어떤 패킷을 버리는가
</div>

---

## 1. 배경: 사이트를 나누는 이유

요구사항은 이랬습니다.

| 요구 | 내용 |
|---|---|
| 사이트 독립 | 서울과 부산은 각자 운영. 한쪽 장애가 다른 쪽으로 번지지 않을 것 |
| 선택적 연동 | 승인된 서비스만 사이트 사이로. L3 연동이 기본, 꼭 필요한 서비스만 L2 연장 |
| 공통 출구 | 서울에 남은 일부 서비스는 부산의 인터넷 출구를 같이 씀 |

가장 쉬운 방법은 패브릭 하나를 두 사이트에 걸쳐 늘리는 것입니다. 리프끼리 사이트를 넘어 직접 VXLAN 터널을 맺습니다. 하지만 이러면 두 사이트가 **하나의 장애 영역**이 됩니다.

- 한쪽 사이트의 BUM(브로드캐스트 · 모르는 유니캐스트 · 멀티캐스트)이 다른 사이트까지 넘어갑니다.
- 리프마다 상대 사이트의 모든 VTEP과 터널을 맺어야 해서, 사이트가 늘수록 피어 수가 크게 늘어납니다.
- 어디까지가 우리 사이트인지 경계가 흐려집니다.

**EVPN Multi-Site**는 사이트마다 독립된 패브릭을 두고, 사이트 경계에 **BGW(Border Gateway)**를 세워 BGW끼리만 잇습니다. 리프는 자기 사이트 안만 알면 되고, 사이트 밖은 BGW가 대신 처리합니다. IETF에서는 RFC 9014가 이런 "오버레이 사이트 사이를 게이트웨이로 잇는" 구조를 다룹니다.

## 2. 동작 원리

### 2-1. 구성

![두 사이트와 DCI 구성](/assets/img/ms/ms-topology.svg)

| 구간 | 프로토콜 | 무엇을 주고받나 |
|---|---|---|
| 사이트 안 | OSPF(언더레이) + iBGP EVPN(스파인이 RR) | 사이트 안 VTEP 주소, EVPN 경로 |
| BGW ↔ DCI 라우터 | IPv4 eBGP | BGW의 루프백 주소만 (RID, PIP, VIP) |
| BGW ↔ 상대 BGW | MP-eBGP EVPN (루프백 사이, multihop) | 승인된 서비스의 EVPN 경로 |

사이트마다 AS를 다르게 둡니다(서울 65001, 부산 65002, DCI 65100). eBGP라서 AS-PATH로 루프를 막을 수 있고, 어느 경로가 어느 사이트에서 왔는지 바로 보입니다.

DCI 라우터는 EVPN을 전혀 모릅니다. BGW 루프백 사이의 IP 패킷만 전달합니다. VXLAN은 그냥 UDP 4789 패킷일 뿐입니다.

### 2-2. BGW가 경로에 하는 일: 재생성

사이트 A의 리프가 광고한 경로를 BGW가 그대로 넘기면, 사이트 B는 사이트 A 리프의 VTEP 주소를 알아야 합니다. 그러면 사이트를 나눈 의미가 없습니다.

그래서 BGW는 경로를 **다시 만들어서(re-originate)** 넘깁니다. 이때 next-hop(다음 홉)을 **자기 사이트의 대표 주소(VIP)**로 바꿉니다. 사이트 B가 보기에 사이트 A의 모든 호스트는 "A-BGW VIP 뒤에 있는 것"이 됩니다.

실제로 B-BGW-1의 EVPN 테이블에서 사이트 A의 Type-5 경로를 보면 next-hop이 A의 VIP입니다.

```
Route Distinguisher: 1:50301
* e[5]:[0]:[0]:[24]:[10.3.1.0]/224
                      172.17.1.200             1                     0 65001 ?
```

`e`는 eBGP로 받았다는 뜻, `65001`은 사이트 A의 AS입니다. next-hop `172.17.1.200`이 A-BGW의 VIP입니다.

### 2-3. BGW가 패킷에 하는 일: 재캡슐화

경로를 VIP로 바꿔 광고했으니, 패킷도 BGW에서 한 번 끊깁니다. BGW는 받은 VXLAN을 풀고, 바깥 헤더를 새로 붙여 다시 보냅니다.

![구간마다 바뀌는 바깥 헤더](/assets/img/ms/ms-reencap.svg)

| 구간 | 바깥 출발지 | 바깥 목적지 |
|---|---|---|
| ① 사이트 A 안 | A 리프 VTEP | A-BGW VIP |
| ② DCI | A-BGW (**PIP**) | B-BGW VIP |
| ③ 사이트 B 안 | B-BGW (**PIP**) | B 리프 VTEP |

안쪽 패킷(10.3.1.11 → 10.3.2.11)과 L3VNI는 그대로입니다. 바뀌는 건 바깥 IP 뿐입니다.

여기서 ②, ③ 의 출발지를 눈여겨봐 주세요. 이 글의 사건이 바로 이 칸에서 났습니다.

### 2-4. PIP와 VIP

BGW에는 VTEP 주소가 두 개 있습니다.

| 이름 | 설정 위치 | 실습 값 (사이트 B) | 뜻 |
|---|---|---|---|
| PIP (Primary IP) | `source-interface loopback1` | 172.17.2.61 | BGW **한 대**의 고유 주소 |
| VIP (Virtual IP) | `multisite border-gateway interface loopback100` | 172.17.2.200 | 사이트를 대표하는 주소. Anycast BGW 여러 대가 **같은 값**을 씀 |

Anycast BGW는 BGW 여러 대가 같은 VIP를 갖는 방식입니다. DCI 쪽에서 보면 VIP로 가는 경로가 여러 개(ECMP)라서, 한 대가 죽어도 나머지로 갑니다. 대신 BGW 한 대 한 대를 구별해야 할 때는 PIP를 씁니다.

Cisco 문서도 두 루프백을 따로 두라고 하고, 두 주소 모두 전송망의 장비와 상대 VTEP이 알아야 한다고 적고 있습니다. 그리고 BGW에 직접 붙은 L3 서비스는 Type-5를 **PIP를 next-hop으로** 광고한다고 되어 있습니다. 같은 BGW 라도 경로에 따라 VIP로 나가기도 하고 PIP로 나가기도 한다는 뜻입니다.

### 2-5. 핵심 원리: BGW는 아는 피어에서 온 VXLAN만 받는다

EVPN에서 VTEP은 **제어 평면(BGP)으로 배운 피어** 목록을 갖고 있습니다. EVPN 경로의 next-hop, 그리고 Type-3(IMET) 경로를 광고한 주소가 피어가 됩니다. `show nve peers`에 보이는 목록이 이것입니다.

VXLAN 패킷이 들어오면 VTEP은 바깥 출발지 IP를 이 목록과 맞춰 봅니다. **목록에 없는 주소에서 온 VXLAN은 버립니다.** 아무나 VXLAN을 넣어 테넌트 망에 끼어들지 못하게 하는 장치입니다. VXLAN 표준(RFC 7348)이 정한 규칙은 아니고 NX-OS의 EVPN 동작입니다. 벤더나 버전이 다르면 다를 수 있습니다.

즉, 제어 평면이 알려 준 주소와 데이터 평면의 실제 출발지가 어긋나면 통신이 끊깁니다. BGP가 전부 Up이어도요.

## 3. 표준과 용어

| 개념 | 표준 · 문서 | Cisco NX-OS 용어 |
|---|---|---|
| EVPN 경로 (Type-2, Type-3) | RFC 7432, RFC 8365 | - |
| IP Prefix 경로 (Type-5) | RFC 9136 | - |
| 오버레이 사이트를 게이트웨이로 잇기 | RFC 9014 | EVPN Multi-Site, BGW |
| 사이트 대표 주소 | - | Multi-Site VIP (`multisite border-gateway interface`) |
| BGW 한 대의 주소 | - | PIP (NVE `source-interface`) |
| 상대 사이트 BGW와의 피어 | - | `peer-type fabric-external` |
| 링크 상태 추적 | - | `evpn multisite fabric-tracking` · `dci-tracking` |

Cisco 10.2 가이드는 `fabric-tracking`과 `dci-tracking`을 Anycast BGW의 패브릭 링크, DCI 링크에 **필수**로 적고 있습니다. BGW가 어느 쪽 링크를 모두 잃었는지 알아야, 쓸모없어진 BGW로 트래픽이 가지 않게 할 수 있습니다.

## 4. 설계 판단

| 방법 | 장점 | 단점 | 고른 이유 |
|---|---|---|---|
| 패브릭 하나를 두 사이트로 늘리기 | 설정이 가장 단순 | 장애 · BUM 영역이 하나, 피어 수 증가 | 제외 (사이트 독립 요구) |
| 사이트별 패브릭 + DCI는 L3 라우팅만 (VRF-Lite) | 경계가 가장 확실 | L2 연장 불가, VRF마다 설정 | 제외 (일부 서비스 IP 유지 필요) |
| **EVPN Multi-Site (BGW)** | 사이트 독립 + 필요한 VNI만 L2/L3 연장, 경로 정책으로 범위 제어 | BGW 동작을 이해해야 함 (이 글의 함정) | **선택** |

## 5. 설정

부산 BGW(B-BGW-1)의 실제 설정에서 Multi-Site에 관련된 줄만 뽑았습니다.

```
evpn multisite border-gateway 2          ! 사이트 ID. 같은 사이트 BGW 는 같은 값
  delay-restore time 300

interface loopback1
  description VTEP-PIP
  ip address 172.17.2.61/32
interface loopback100
  description MULTISITE-VIP
  ip address 172.17.2.200/32

interface nve1
  host-reachability protocol bgp
  source-interface loopback1                        ! PIP
  multisite border-gateway interface loopback100    ! VIP
  member vni 10330
    multisite ingress-replication     ! 사이트 사이로 L2 연장하는 VNI 만
    ingress-replication protocol bgp
  member vni 50301 associate-vrf      ! L3VNI

interface Ethernet1/1
  description TO-B-SP-1
  evpn multisite fabric-tracking
interface Ethernet1/3
  description TO-DCI-R1
  evpn multisite dci-tracking

router bgp 65002
  address-family ipv4 unicast
    network 172.16.2.61/32     ! RID
    network 172.17.2.61/32     ! PIP
    network 172.17.2.200/32    ! VIP  → DCI 로 이 셋만 광고
  neighbor 172.16.1.61         ! 상대 사이트 BGW
    remote-as 65001
    update-source loopback0
    ebgp-multihop 5
    peer-type fabric-external
    address-family l2vpn evpn
      route-map RM-EVPN-IN in
      route-map RM-EVPN-OUT out
```

읽을 곳은 세 가지입니다.

- `member vni 10330`에 `multisite ingress-replication`이 있습니다. 이 줄이 있는 VNI만 사이트 사이로 L2를 늘립니다. 실제로는 10350까지 둘이고(12편), 나머지 L2 VNI는 사이트 안에만 머뭅니다.
- DCI 쪽 IPv4 eBGP로는 루프백 세 개(RID, PIP, VIP)만 광고합니다. DCI는 사이트 안 주소를 전혀 모릅니다.
- 상대 BGW와의 EVPN 피어에 `route-map`이 걸려 있습니다. 어떤 Type-5를 주고받을지 허용 목록으로 제한합니다. 이 정책은 다음 글에서 다룹니다.

## 6. 확인: 출력 읽기

**① EVPN 피어와 경로 종류**

```
B-BGW-1# show bgp l2vpn evpn summary
Neighbor        T    AS PfxRcd     Type-2     Type-3     Type-4     Type-5
172.16.1.61     E 65001 13         9          2          0          2
172.16.2.21     I 65002 26         0          12         0          14
172.16.2.22     I 65002 26         0          12         0          14
```

| 칸 | 읽는 법 |
|---|---|
| `T` | `E`는 eBGP(상대 사이트 BGW), `I`는 iBGP(자기 사이트 스파인) |
| Type-2 | 상대 사이트에서 9개. L2를 늘린 VNI의 MAC · IP 경로 |
| Type-3 | BUM을 받을 VTEP 목록. 사이트 안에서 12개, 상대 사이트에서 2개 |
| Type-5 | IP 대역. 상대 사이트에서 2개만 받음 (허용 정책 결과) |

**② NVE 피어: 누구를 VTEP으로 알고 있나**

```
B-BGW-1# show nve peers detail
Peer-Ip: 172.17.1.61
    Router-Mac          : n/a
    Learnt CP VNIs      : 10310,10330,10350
    Peer Location       : DCI
Peer-Ip: 172.17.1.200
    Router-Mac          : 0200.ac11.01c8
    Learnt CP VNIs      : 10310,10330,50301-50303
    Peer Location       : DCI
```

같은 A-BGW가 피어로 **두 번** 보입니다.

- `172.17.1.200` (VIP): Router-Mac이 있고 L3VNI(503xx)를 배웠습니다. Type-2, Type-5의 next-hop으로 배운 피어입니다.
- `172.17.1.61` (PIP): Router-Mac이 없고 L2 VNI만 배웠습니다. A-BGW가 자기 L2 VNI에 대해 PIP로 광고한 Type-3 덕분에 알게 된 피어입니다.

```
Route Distinguisher: 172.16.1.61:33097
* e[3]:[0]:[32]:[172.17.1.61]/88
                      172.17.1.61                                    0 65001 i
```

이 PIP 피어가 있어서, A-BGW가 PIP로 보내는 VXLAN을 B-BGW가 받아 줍니다. 아래 사건은 이 줄이 **없었던** 때의 이야기입니다.

**③ 링크 추적**

```
B-BGW-1# show nve multisite dci-links
Interface      State
Ethernet1/3    Up
Ethernet1/4    Up
```

## 7. 사건: BGP는 다 Up인데 사이트 간 핑이 안 된다

### 증상

| 본 것 | 상태 |
|---|---|
| BGW ↔ DCI eBGP, BGW끼리 EVPN eBGP | 모두 Established |
| 상대 사이트 Type-5 (10.3.1.0/24, 10.3.2.0/24) | 있음 |
| 호스트 10.3.1.11 → 10.3.2.11 핑 | **실패** |

제어 평면은 정상입니다. 데이터 평면 어딘가에서 패킷이 사라집니다.

### 구간마다 캡처

처음엔 PNETLab의 리눅스 브리지가 VXLAN을 버린다고 의심했습니다. 짐작으로 정하지 않고, BGW 포트마다 붙은 브리지를 PNET VM에서 `tcpdump`로 봤습니다.

| 구간 | 결과 |
|---|---|
| A-BGW → DCI | 나감. 바깥 출발지 **172.17.1.61 (PIP)** |
| DCI → B-BGW | 들어옴 |
| B-BGW → 사이트 B 패브릭 | **0개** |

VXLAN은 상대 BGW까지 잘 갔습니다. PNET 문제가 아니었습니다. B-BGW가 받고 나서 버린 겁니다.

### 원인

![제어 평면과 데이터 평면이 어긋난 모습](/assets/img/ms/ms-pip-mismatch.svg)

- 제어 평면: A-BGW는 EVPN으로 VIP(172.17.1.200)만 알렸습니다.
- 데이터 평면: 9000v BGW는 DCI 쪽으로 다시 싼 VXLAN의 출발지로 PIP(172.17.1.61)를 썼습니다.
- B-BGW가 보기에 PIP는 한 번도 광고받은 적 없는 **모르는 VTEP**입니다. 2-5의 원리대로 버립니다.

### 해결과 그 뒤

| 시점 | 한 일 | 결과 |
|---|---|---|
| 첫 해결 (9000v 10.2(4)) | 양쪽 BGW의 `evpn multisite border-gateway` 아래에 `dci-advertise-pip` 추가 | DCI 쪽 광고에 PIP도 실려, 상대가 PIP를 피어로 등록. 사이트 간 핑 성공 |
| 다음 날 (A-BGW를 10.3(8)로 교체) | - | L2 연장 VNI의 BUM이 끊김. PIP로 광고하면서 BUM은 VIP로 보내서, 상대가 BUM을 버림 |
| 최종 | 양쪽에서 `dci-advertise-pip`를 다시 뺌 | BUM 정상, L3도 정상. PIP는 L2 VNI의 Type-3로 알려짐 (6절 ② 의 상태) |

`dci-advertise-pip`는 Cisco 10.2 설정 가이드에 설명이 없습니다. 10.5 문서에 기능 이름만 나옵니다. 그래서 위 동작은 **이 실습 장비(9000v)에서 관찰한 것**이고, 버전마다 다르게 동작했습니다. 같은 문제를 만나면 설정부터 바꾸지 말고 `show nve peers`와 캡처로 "제어 평면이 알려 준 주소"와 "실제 출발지"를 먼저 맞춰 보는 걸 권합니다.

시도했다가 안 된 것도 있습니다. NVE에 `unknown-peer-forwarding enable` (모르는 VTEP에서 온 것도 받기)를 넣어 보려 했지만, 9000v 10.2(4)에서는 `Invalid command`였습니다. 되더라도 보안 장치를 끄는 우회라 쓰지 않는 게 맞다고 봤습니다.

### 같은 원리, 두 번째 사건

며칠 뒤 같은 원리가 사이트 **안쪽**에서 다시 나왔습니다.

자동화 도구의 드리프트 점검에서 BGW에 "정책에 없는 L2 VNI(10310)"가 잡혔습니다. 정책대로 지우자 사이트 간 호스트 핑이 끊겼습니다.

| 항목 | 지우기 전 | 지운 뒤 |
|---|---|---|
| BGW → 리프 VXLAN의 바깥 출발지 | BGW PIP | BGW PIP (그대로) |
| 리프의 NVE 피어 | 짝 리프, **BGW PIP**, BGW VIP | 짝 리프, BGW VIP — **PIP 없음** |

9000v BGW는 패브릭 안쪽으로 보낼 때도 PIP를 출발지로 씁니다. 리프가 그 PIP를 알 수 있었던 건 BGW의 L2 VNI가 광고한 Type-3 덕분이었습니다. L2 VNI를 지우자 그 고리가 끊겼습니다. 지운 줄을 되돌려 9분 만에 복구했고, 정책에 "BGW에 L2 VNI 하나는 둔다"를 이유와 함께 적었습니다.

이때 하나 더 배웠습니다. 리프에서 쏜 시험 핑은 통과했는데 **호스트 간 핑만** 실패했습니다. 리프 출발 핑은 응답이 리프 자기 PIP로 돌아와서 이 경로를 타지 않았기 때문입니다. 변경 뒤 확인은 반드시 실제 호스트 사이에서 해야 합니다.

## 8. 자주 하는 실수

- **"BGP Up = 통신 됨"으로 판단하기.** 제어 평면과 데이터 평면은 따로 확인합니다. 관제에서도 EVPN 세션 수와 함께 **NVE 피어 수**를 기준선과 비교하게 했습니다.
- **"정책에 없는 설정 = 필요 없는 설정"으로 지우기.** 지우기 전에 그 줄이 데이터 평면에 쓰이는지(NVE 피어, 캡처) 확인합니다.
- **PNET · 가상 환경부터 의심하기.** 브리지에서 `tcpdump` 한 번이면 가상 환경 탓인지 바로 갈립니다.
- **DCI MTU를 잊기.** 재캡슐화된 VXLAN도 50바이트가 붙습니다. DCI 구간도 9000으로 맞춥니다.

## 확인 문제

<details markdown="1">
<summary>1. BGW가 상대 사이트로 경로를 넘길 때 next-hop을 자기 VIP로 바꾸는 이유는?</summary>

상대 사이트가 우리 사이트 안의 리프 VTEP 주소를 몰라도 되게 하려는 것입니다. 상대에게 우리 사이트는 "VIP 하나"로 보이고, 사이트 안 변화(리프 추가 · 장애)가 밖으로 드러나지 않습니다.
</details>

<details markdown="1">
<summary>2. Anycast BGW에서 VIP와 PIP는 각각 몇 개일까요? (BGW 2대인 사이트)</summary>

VIP는 1개(두 대가 같은 값), PIP는 2개(대당 하나)입니다. DCI에서 VIP로 가는 경로가 두 개라 ECMP와 장애 우회가 됩니다.
</details>

<details markdown="1">
<summary>3. BGP EVPN이 모두 Established이고 경로도 있는데 사이트 간 통신이 안 됩니다. 어떤 출력 두 가지를 비교해야 할까요?</summary>

받는 쪽 VTEP의 `show nve peers` (제어 평면으로 배운 피어 목록)와, 캡처로 본 VXLAN 바깥 출발지 IP입니다. 출발지가 피어 목록에 없으면 VTEP이 버립니다.
</details>

<details markdown="1">
<summary>4. B-BGW의 NVE 피어에 A-BGW의 PIP는 Router-Mac이 n/a이고 L2 VNI만, VIP는 Router-Mac이 있고 L3VNI까지 보입니다. 왜 다를까요?</summary>

PIP는 A-BGW가 자기 L2 VNI에 대해 광고한 Type-3(IMET)로 배운 피어라 L2 정보만 있습니다. VIP는 Type-2(MAC · IP), Type-5(IP 대역) 경로의 next-hop으로 배운 피어라 L3VNI와 Router-Mac(대칭 IRB 용)이 함께 옵니다.
</details>

<details markdown="1">
<summary>5. 사이트 사이로 L2를 늘릴 VNI는 설정에서 어떻게 구별하나요? (NX-OS)</summary>

BGW의 `interface nve1`에서 해당 `member vni` 아래에 `multisite ingress-replication`이 있는 VNI만 사이트 사이로 BUM을 복제합니다.
</details>

## 참고 문서

- [RFC 9014 — Interconnect Solution for EVPN Overlay Networks](https://www.rfc-editor.org/rfc/rfc9014)
- [RFC 7432 — BGP MPLS-Based Ethernet VPN](https://www.rfc-editor.org/rfc/rfc7432) (7.3절 Inclusive Multicast Ethernet Tag 경로)
- [RFC 8365 — EVPN을 NVO(VXLAN)에 쓰기](https://www.rfc-editor.org/rfc/rfc8365)
- [RFC 9136 — EVPN IP Prefix 경로 (Type-5)](https://www.rfc-editor.org/rfc/rfc9136)
- [Cisco Nexus 9000 VXLAN 설정 가이드 10.2(x) — Multi-Site](https://www.cisco.com/c/en/us/td/docs/dcn/nx-os/nexus9000/102x/configuration/vxlan/cisco-nexus-9000-series-nx-os-vxlan-configuration-guide-release-102x/m_configuring_multisite_93x.html)
- [Cisco VXLAN EVPN Multi-Site 설계 · 구축 백서](https://www.cisco.com/c/en/us/products/collateral/switches/nexus-9000-series-switches/white-paper-c11-739942.html)
- [Cisco Nexus 9000 VXLAN 설정 가이드 10.5(x) — Multi-Site (DCI advertise PIP 언급)](https://www.cisco.com/c/en/us/td/docs/dcn/nx-os/nexus9000/105x/configuration/vxlan/cisco-nexus-9000-series-nx-os-vxlan-configuration-guide-release-105x/m_configuring_multisite_93x.html)
