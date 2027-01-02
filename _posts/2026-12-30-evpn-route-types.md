---
date: 2026-12-30 10:40:00 +0900
order: 4
part: 기초
title: "04. EVPN Route Type 1~5를 실제 출력으로 읽기"
description: "EVPN 경로 다섯 종류가 각각 무엇을 알리는지, 패브릭의 누가 어떤 종류를 만드는지, NX-OS와 Arista 출력의 대괄호를 칸별로 읽는 법. 부산 패브릭 스파인의 경로 70개를 종류별로 풀어 봅니다."
tags: [EVPN, BGP, Route Type, VXLAN, NX-OS, Arista]
---

`show bgp l2vpn evpn`을 처음 치면 `[2]:[0]:[0]:[48]:[0050.7966.680b]:[32]:[10.3.1.12]/272` 같은 줄이 수십 개 쏟아집니다. 겁먹을 필요는 없습니다. **맨 앞 숫자가 종류이고, 종류마다 칸 구성이 정해져 있습니다.** 이 글에서 볼 종류는 다섯 개입니다.

이 글은 부산 패브릭이 실제로 주고받은 경로를 종류별로 하나씩 읽습니다. 다른 글에서 "Type-3이 8개", "Type-5로 기본 경로"처럼 지나가며 쓴 말들의 바탕입니다.

<div class="callout" markdown="1">
**이 글에서 알게 되는 것**

- Type-1~5는 각각 무엇을 알리는가, 왜 다섯 개나 필요한가
- 출력의 대괄호 칸은 무슨 뜻이고, NX-OS와 Arista는 어떻게 다르게 보여 주나
- 내 패브릭에서 어떤 종류가 몇 개 있어야 정상인지 어떻게 미리 알 수 있나
</div>

## 1. 배경: 왜 종류가 나뉘나

VXLAN만 있으면 VTEP은 데이터를 보고 배웁니다(Flood & Learn, [3편]({% post_url 2026-12-30-bum-flood-learn-vs-evpn %})). EVPN은 그 배움을 BGP로 옮긴 것입니다. 그런데 VTEP이 서로에게 알려야 할 것은 한 가지가 아닙니다.

| 알려야 할 것 | 예 | 담당 종류 |
|---|---|---|
| 이 MAC(과 IP)은 나한테 있다 | 서버 하나가 붙었음 | Type-2 |
| 이 VNI의 BUM은 나한테도 보내라 | VNI 10310에 참여함 | Type-3 |
| 이 서브넷(프리픽스)은 나를 거쳐 간다 | 10.3.1.0/24, 기본 경로 | Type-5 |
| 이 이중 연결(Ethernet Segment)에 나도 붙어 있다 | 서버 하나가 리프 둘에 붙음 | Type-4, Type-1 |

모양이 다른 정보를 한 형식에 다 넣을 수 없으니 종류를 나눴습니다. BGP 입장에서는 모두 `L2VPN EVPN` address-family(주소 체계)의 경로이고, 종류는 NLRI 맨 앞 1바이트로 구분합니다(RFC 7432 7절). 표준에는 6번부터 11번까지도 있습니다. 6~8번은 테넌트 멀티캐스트를 필요한 곳에만 보내려고(RFC 9251), 9~11번은 BUM 터널을 구간별로 나누려고(RFC 9572) 나중에 더한 것입니다. 이 패브릭에서는 쓰지 않아 1~5번만 봅니다.

## 2. 동작 원리

### 2-1. 출력 한 줄 읽기

![NX-OS 경로 한 줄 읽기](/assets/img/rtypes/rtypes-decode.svg)

NX-OS는 경로를 대괄호로 칸을 나눠 보여 줍니다. 읽는 순서는 이렇습니다.

| 순서 | 볼 것 | 예 |
|---|---|---|
| 1 | 맨 앞 `[숫자]`로 종류 | `[2]` 면 MAC/IP |
| 2 | 위의 `Route Distinguisher:` 줄로 누가 만들었나 | `172.16.2.43:210` → 라우터 ID 172.16.2.43 |
| 3 | 아래 줄 Next Hop으로 어느 VTEP으로 가나 | `172.17.2.43` |
| 4 | 맨 끝 Path로 사이트 밖에서 왔나 | `65001 i` → 서울(AS 65001)에서 넘어옴 |

`[48]`과 `[32]`는 뒤 칸의 길이(비트)입니다. MAC은 48비트, IPv4는 32비트입니다. MAC만 알리면 IP 칸이 `[0]:[0.0.0.0]`으로 비어 나옵니다.

Arista는 같은 경로를 낱말로 보여 줍니다.

| 종류 | NX-OS | Arista EOS |
|---|---|---|
| Type-1 | `[1]:...` | `auto-discovery` |
| Type-2 | `[2]:...` | `mac-ip` |
| Type-3 | `[3]:...` | `imet` |
| Type-4 | `[4]:...` | `ethernet-segment` |
| Type-5 | `[5]:...` | `ip-prefix` |

<div class="callout" markdown="1">
**이 글의 NX-OS 출력에 대해**

이 글의 NX-OS 출력은 12/12에 API로 모은 기록입니다. 모으는 과정에서 `>` 글자가 빠져서 최적 경로 표시(`*>i`)가 `* i`로 보입니다. 머리글 줄 `*-valid,  -best`의 빈칸도 같은 이유입니다. 최적 경로를 따질 때는 `>`가 그대로 남은 Arista 출력을 씁니다.
</div>

### 2-2. 누가 무엇을 만드나

![누가 어떤 경로를 만드나](/assets/img/rtypes/rtypes-who.svg)

스파인(B-SP-1)의 요약 표가 이 그림을 숫자로 보여 줍니다. 스파인은 루트 리플렉터라 자기가 만든 경로는 없고, 피어마다 받은 경로를 종류별로 셉니다.

```text
Neighbor        T    AS PfxRcd     Type-2     Type-3     Type-4     Type-5
172.16.2.41     I 65002 16         0          8          0          8
172.16.2.42     I 65002 16         0          8          0          8
172.16.2.43     I 65002 16         0          8          0          8
172.16.2.51     I 65002 2          0          0          0          2
172.16.2.52     I 65002 2          0          0          0          2
172.16.2.61     I 65002 18         12         3          1          2
```

| 피어 | 장비 | 읽는 법 |
|---|---|---|
| .41 .42 .43 | 리프 | L2 VNI 8개 → Type-3 8개. 서브넷 8개 → Type-5 8개. 서버 MAC은 아직 배운 게 없어 Type-2 0 |
| .51 .52 | Border Leaf | L2 VNI 없음 → Type-3 0. 외부에서 받은 기본 경로를 VRF 두 개에 → Type-5 2개 |
| .61 | BGW | Type-2 12개 = 서울에서 넘어온 9개 + BGW가 직접 낸 MAC 3개(VLAN마다 하나). L2 VNI 3개 → Type-3 3개. Type-4 1개. 서울 서브넷 → Type-5 2개 |

종류별 개수는 설계에서 바로 나옵니다. 리프 Type-3 = 그 리프의 L2 VNI 수, Type-5 = 광고하는 서브넷 수. 그래서 **설계표만 보고 기대값을 먼저 적어 둘 수 있습니다.** 실제 값이 기대값과 다르면 거기서부터 봅니다. 이 표를 모니터링에 쓰는 이야기는 [8편]({% post_url 2026-12-30-nexus-arista-evpn %})에 있습니다.

### 2-3. Type-2: MAC/IP 광고

서버가 리프에 붙어 첫 프레임을 보내면 리프는 MAC을 배웁니다. ARP를 보면 IP도 압니다. 리프는 이걸 Type-2로 광고하고, 다른 VTEP은 받은 MAC을 자기 MAC 표에 "VXLAN 너머 저 VTEP"으로 넣습니다. 데이터를 보고 배우는 대신 BGP로 미리 배우는 것입니다(RFC 7432 9.2).

부산 리프에는 서버 MAC이 없었으니, 서울 서버가 BGW를 거쳐 들어온 경로로 봅니다. 스파인이 B-BGW-1에게서 받은 것 가운데 한 MAC의 두 줄만 옮겼습니다.

```text
Route Distinguisher: 2:10310
* i[2]:[0]:[0]:[48]:[0050.7966.680b]:[0]:[0.0.0.0]/216
                      172.17.2.200          2000        100          0 65001 i
* i[2]:[0]:[0]:[48]:[0050.7966.680b]:[32]:[10.3.1.12]/272
                      172.17.2.200          2000        100          0 65001 i
```

같은 MAC이 두 줄입니다. 위는 **MAC만**, 아래는 **MAC + IP**입니다. 둘을 따로 보내는 데는 이유가 있습니다.

| 줄 | 쓰는 곳 |
|---|---|
| MAC만 | L2 전달. 받은 VTEP의 MAC 표에 들어감 |
| MAC + IP | ARP 억제(받은 VTEP이 ARP에 대신 답함), 대칭 IRB의 호스트 경로(/32) |

next-hop(다음 홉) 172.17.2.200은 B-BGW-1의 Anycast VIP이고, Path `65001`은 서울에서 왔다는 표시입니다. 서울에서 이 경로는 원래 `RD 1:10310`, next-hop 172.17.1.200이었습니다. BGW가 **RD와 next-hop을 자기 것으로 바꿔 다시 만들어** 사이트 안에 넣은 것입니다([11편]({% post_url 2026-12-30-evpn-multisite-pip-vip %})).

Arista 리프에서 같은 경로를 보면 루트 리플렉터 흔적이 보입니다.

```text
 * >Ec    RD: 2:10310 mac-ip 0050.7966.680b 10.3.1.12
                                 172.17.2.200          2000    100     0       65001 i Or-ID: 172.16.2.61 C-LST: 172.16.2.22
 *  ec    RD: 2:10310 mac-ip 0050.7966.680b 10.3.1.12
                                 172.17.2.200          2000    100     0       65001 i Or-ID: 172.16.2.61 C-LST: 172.16.2.21
```

`Or-ID` (Originator ID)는 이 경로를 처음 넣은 장비(BGW, 172.16.2.61)이고, `C-LST` (Cluster List)는 거쳐 온 루트 리플렉터입니다(RFC 4456). 스파인 두 대가 같은 경로를 하나씩 반사해서 두 줄이 됐고, 그중 하나가 `>` (최적)입니다. 스파인 하나가 죽어도 다른 줄이 남습니다.

### 2-4. Type-3: "이 VNI의 BUM은 나한테도"

Type-3은 MAC을 싣지 않습니다. **이 VNI에 내가 참여한다**는 것만 알립니다. 받은 VTEP은 그 VNI의 BUM 복제 목록에 보낸 VTEP을 넣습니다. 그래서 Type-3은 VNI마다 하나씩입니다.

```text
Route Distinguisher: 172.16.2.43:310
* i[3]:[0]:[32]:[172.17.2.43]/88
                      172.17.2.43                       100          0 i
```

칸은 단순합니다. Ethernet Tag(0), 주소 길이(32), 보내는 VTEP 주소. 어느 VNI 인지는 칸에 없고, 경로에 붙는 RT와 PMSI Tunnel 속성으로 갑니다. PMSI 속성에는 BUM을 무엇으로 나를지(Ingress Replication 이냐 멀티캐스트 트리냐)도 적힙니다(RFC 8365 9절).

Arista 리프의 VTEP 목록이 Type-3 결과를 그대로 보여 줍니다.

```text
VTEP               Tunnel Type(s)
------------------ --------------
172.17.2.43        flood, unicast
172.17.2.51        unicast
172.17.2.52        unicast
172.17.2.61        flood, unicast
172.17.2.200       unicast
```

`flood`가 붙은 VTEP은 Type-3을 보낸 곳(다른 리프, BGW)입니다. Border Leaf(.51 .52)와 BGW VIP(.200)는 Type-3이 없어 `unicast`만, 즉 Type-2 · 5의 next-hop으로만 쓰입니다.

<details markdown="1">
<summary>RD 172.16.2.61:33077은 어디서 나온 숫자인가요?</summary>

BGW는 L2 VNI의 RD를 손으로 적지 않고 `rd auto`로 둡니다. 나온 값이 33077, 33097, 33117인데, 각각 VLAN 310, 330, 350에 32767을 더한 값과 같습니다. 라우터 ID 뒤에 "VLAN + 32767"을 붙이는 것이 NX-OS 자동 RD의 모양입니다. RD는 이름표일 뿐이라([9편]({% post_url 2026-12-30-rt-tenant-boundary %})) 형식이 장비마다 달라도 문제없지만, 출력에서 이런 숫자가 보이면 VLAN 번호를 거꾸로 알아낼 수 있습니다.
</details>

### 2-5. Type-5: 프리픽스

Type-2의 IP는 호스트 하나(/32)입니다. 서브넷 전체나 외부 경로(기본 경로 포함)는 Type-5로 보냅니다. Type-5는 RFC 7432이 아니라 나중에 나온 RFC 9136에 정의돼 있습니다.

Border Leaf가 외부 라우터에게서 받은 기본 경로를 EVPN으로 넣은 모습입니다.

```text
Route Distinguisher: 172.16.2.51:50302
* i[5]:[0]:[0]:[0]:[0.0.0.0]/224
                      172.17.2.51                       100          0 65012 65013 i
```

프리픽스 길이 `[0]`, 주소 `[0.0.0.0]` 이니 0.0.0.0/0입니다. RD 뒤쪽 50302는 L3 VNI(TN-DAEHAN-ELEC)이고, Path `65012 65013`은 외부 AS를 거쳐 왔다는 뜻입니다. Type-5에는 L3 VNI와 router-mac이 같이 붙어서, 받은 리프는 VRF 라우팅 표에 "이 프리픽스는 L3 VNI 50302로 저 VTEP에"라고 넣습니다([12편]({% post_url 2026-12-30-dci-type5-policy-l2-stretch %})의 허용 목록이 거르는 경로가 바로 이것입니다).

Arista 리프 MAC 표의 VLAN 4084~4092는 L3 VNI 용으로 장비가 스스로 잡은 VLAN이고, 거기 찍힌 MAC이 Type-5에 실려 온 상대 장비의 router-mac입니다.

```text
4089  50ae.c6c3.c5e1  EVPN      Vx1  172.17.2.51      1       21:29:19 ago
4089  50f3.c3c5.a988  EVPN      Vx1  172.17.2.52      1       21:29:19 ago
```

### 2-6. Type-4와 Type-1: 이중 연결(멀티호밍)

나머지 둘은 서버 하나가 리프 두 대에 붙는 경우를 표준으로 푸는 경로입니다. 이 연결 묶음을 Ethernet Segment(ES)라 부르고, 10바이트 ESI로 이름을 붙입니다.

| 종류 | 하는 일 | RFC 7432 |
|---|---|---|
| Type-4 (ES) | 같은 ES에 붙은 장비끼리 서로 찾고, BUM을 내보낼 대표(DF)를 하나 뽑음 | 7.4, 8.5 |
| Type-1 (A-D) | "이 ES는 나를 거쳐서도 닿는다" (aliasing), 링크가 끊기면 한 번에 철회 (mass withdraw) | 7.1, 8.2, 8.4 |

부산 패브릭에는 Type-4가 하나 있습니다. 리프가 아니라 BGW가 낸 것입니다.

```text
Route Distinguisher: 172.16.2.61:27001
* i[4]:[0300.0000.0000.0200.0309]:[32]:[172.17.2.61]/136
                      172.17.2.61                       100          0 i
```

Multi-Site에서는 한 사이트의 BGW 들을 하나의 ES처럼 묶어, 사이트를 넘는 BUM을 누가 내보낼지 Type-4로 정합니다(Cisco Multi-Site 백서). 부산은 BGW가 한 대라 뽑을 상대는 없지만 경로는 나옵니다. ESI 첫 바이트 `03`은 RFC 7432 5절의 형식 3(MAC 기반)이고, 그 뒤 MAC 자리에 0000.0000.0002가 있습니다. 이 BGW의 site-id 2와 같은 숫자인데, NX-OS가 이 값을 어떻게 만드는지는 공식 문서에서 확인하지 못했습니다. 관찰로만 적어 둡니다.

**Type-1은 어디에도 없습니다.** 리프 이중 연결을 표준 ES 멀티호밍이 아니라 MLAG(Arista) · vPC(NX-OS)로 했기 때문입니다. MLAG 쌍은 같은 VTEP 주소(172.17.2.101)를 함께 써서 바깥에서는 VTEP 하나로 보이니, ES를 알릴 필요가 없습니다. 이 차이는 4절에서 비교합니다.

<details markdown="1">
<summary>B-LF-1이 MLAG 짝 B-LF-2의 경로를 받고도 안 쓰는 이유</summary>

Arista B-LF-1의 표에는 B-LF-2가 만든 Type-3 · 5가 들어와 있지만 맨 앞에 `*` (유효) 표시가 없습니다.

```text
          RD: 172.16.2.42:210 imet 172.17.2.101
                                 172.17.2.101          -       100     0       i Or-ID: 172.16.2.42 C-LST: 172.16.2.21
```

next-hop 172.17.2.101이 자기 VTEP 주소이기도 하기 때문입니다. 자기한테 가라는 경로는 쓸 일이 없습니다. 같은 VNI를 자기도 이미 172.17.2.101로 광고하고 있으니(RD 172.16.2.41:210) 잃는 것도 없습니다.
</details>

## 3. 표준과 용어

| 종류 | 이름 | 정의 | 칸 (NX-OS 표시 순서) |
|---|---|---|---|
| 1 | Ethernet Auto-Discovery | RFC 7432 7.1 | ESI, Eth Tag |
| 2 | MAC/IP Advertisement | RFC 7432 7.2 | ESI · Eth Tag, MAC 길이, MAC, IP 길이, IP |
| 3 | Inclusive Multicast Ethernet Tag (IMET) | RFC 7432 7.3, VXLAN은 RFC 8365 9 | Eth Tag, 주소 길이, VTEP 주소 |
| 4 | Ethernet Segment | RFC 7432 7.4 | ESI, 주소 길이, 만든 장비 주소 |
| 5 | IP Prefix | RFC 9136 3 | ESI · Eth Tag, 프리픽스 길이, 프리픽스 |

RFC는 MPLS 기준으로 쓰였고, VXLAN에서 칸을 어떻게 채우는지(라벨 자리에 VNI 등)는 RFC 8365이 정합니다. Type-2의 IP가 대칭 IRB에서 어떻게 쓰이는지는 RFC 9135입니다.

## 4. 설계 판단: ES 멀티호밍 대 MLAG · vPC

| | 표준 ES 멀티호밍 (Type-1 · 4) | MLAG / vPC |
|---|---|---|
| 리프 사이 링크 | 없어도 됨 | 피어 링크 필요 |
| 바깥에서 보이는 VTEP | 리프마다 따로 | 쌍이 주소 하나 공유 |
| 벤더 섞기 | 표준이라 가능 (지원 여부 확인 필요) | 같은 벤더 쌍만 |
| 장애 때 | Type-1 철회로 한 번에 수렴 | 공유 주소라 바깥은 모름, 쌍 안에서 처리 |
| 이해 · 디버깅 | 경로 종류가 늘어남 | 익숙하고 단순 |

이 프로젝트는 MLAG · vPC를 골랐습니다. 쌍이 늘 같은 벤더였고, 피어 링크가 있는 구성에 익숙했고, 가상 이미지에서 확실히 도는 쪽이었습니다. 리프 쌍을 서로 다른 벤더로 묶어야 하거나 피어 링크를 없애고 싶다면 ES 멀티호밍을 검토할 차례입니다.

## 5. 확인

| 보고 싶은 것 | NX-OS | Arista EOS |
|---|---|---|
| 종류별 개수 | `show bgp l2vpn evpn summary` (스파인에서) | `show bgp evpn summary` |
| 한 종류만 | `show bgp l2vpn evpn route-type 3` | `show bgp evpn route-type imet` |
| BUM 복제 목록 | `show nve vni ingress-replication` | `show vxlan vtep` |
| Type-2가 MAC 표에 들어갔나 | `show l2route evpn mac all` | `show vxlan address-table` |
| Type-5가 VRF 표에 들어갔나 | `show ip route vrf <VRF>` | `show ip route vrf <VRF>` |

순서는 위에서 아래입니다. 개수가 맞으면 경로는 오간 것이고, 그다음은 받은 쪽 표(MAC 표, VRF 라우팅 표)에 실제로 들어갔는지입니다. 경로는 있는데 표에 없으면 RT를 의심합니다([9편]({% post_url 2026-12-30-rt-tenant-boundary %})).

## 6. 자주 하는 실수

- **`* i`만 보고 최적 경로가 없다고 판단함.** 위 상자처럼 모으는 도구가 `>`를 지운 경우가 있습니다. 장비에서 직접 친 출력과 비교합니다.
- **Type-2가 0이라 장애로 봄.** 서버가 조용하면 MAC을 배울 일이 없습니다. 서버에서 ping 한 번 보내 보고 다시 봅니다.
- **Type-3 개수로 VNI 수를 세면서 MLAG 짝을 따로 셈.** MLAG 쌍은 VTEP 주소가 같아 BUM 복제 목록에는 하나로 들어갑니다.
- **RD가 다르니 다른 경로라고 혼동함.** 같은 MAC이라도 RD가 다르면 BGP 표에는 따로 들어갑니다. BGW가 다시 만든 경로(RD 2:…)와 서울 원본(RD 1:…)이 그 예입니다.

## 확인 문제

<details markdown="1">
<summary>1. 리프 하나에 L2 VNI가 8개, VRF가 7개, 광고하는 서브넷이 8개입니다. 스파인 요약에서 이 리프의 Type-3과 Type-5 기대값은?</summary>

Type-3은 L2 VNI마다 하나라 8, Type-5는 서브넷마다 하나라 8입니다. VRF 수(7)는 직접 개수가 아닙니다. 부산 리프의 실제 값이 0 / 8 / 0 / 8이었습니다.
</details>

<details markdown="1">
<summary>2. 같은 MAC에 대해 Type-2가 두 줄(IP 없음, IP 있음) 오는 이유는?</summary>

MAC만 있는 줄은 L2 전달(MAC 표)에, MAC + IP 줄은 ARP 억제와 대칭 IRB 호스트 경로에 쓰입니다. 쓰임이 달라서 따로 광고합니다.
</details>

<details markdown="1">
<summary>3. Arista의 `show vxlan vtep`에서 어떤 VTEP은 `flood, unicast`, 어떤 VTEP은 `unicast` 만입니다. 차이는?</summary>

`flood`는 그 VTEP에게서 Type-3을 받아 BUM 복제 목록에 넣었다는 뜻입니다. Border Leaf처럼 L2 VNI가 없어 Type-3을 안 보내는 VTEP은 Type-2 · 5의 next-hop으로만 쓰여 `unicast`만 붙습니다.
</details>

<details markdown="1">
<summary>4. 이 패브릭에 Type-1이 하나도 없는 이유는?</summary>

리프 이중 연결을 표준 ES 멀티호밍 대신 MLAG · vPC로 했기 때문입니다. MLAG 쌍은 VTEP 주소를 공유해서 바깥에서는 VTEP 하나로 보이니 ES를 알릴 필요가 없습니다.
</details>

<details markdown="1">
<summary>5. Arista 출력에서 같은 경로가 Or-ID는 같고 C-LST만 다른 두 줄로 보입니다. 무엇을 뜻하나요?</summary>

경로를 처음 만든 장비는 같고(Or-ID), 루트 리플렉터 두 대가 각각 반사해 준 것입니다(C-LST). 하나가 최적(`>`)으로 쓰이고, 다른 하나는 스파인 하나가 죽었을 때를 위한 예비입니다.
</details>

## 참고 문서

- [RFC 7432 — BGP MPLS-Based Ethernet VPN](https://www.rfc-editor.org/rfc/rfc7432) (5 ESI 형식, 7.1~7.4 경로 종류, 8 멀티호밍, 9.2 원격 학습)
- [RFC 8365 — EVPN을 NVO(VXLAN)에 쓰기](https://www.rfc-editor.org/rfc/rfc8365) (5.1.3 경로 구성, 8 멀티호밍, 9 IMET와 PMSI)
- [RFC 9136 — IP Prefix Advertisement in EVPN](https://www.rfc-editor.org/rfc/rfc9136) (3 Type-5)
- [RFC 9251 — IGMP and MLD Proxies for EVPN](https://www.rfc-editor.org/rfc/rfc9251) (9 Type-6~8) · [RFC 9572 — Updates to EVPN BUM Procedures](https://www.rfc-editor.org/rfc/rfc9572) (3 Type-9~11)
- [RFC 9135 — Integrated Routing and Bridging in EVPN](https://www.rfc-editor.org/rfc/rfc9135)
- [RFC 4456 — BGP Route Reflection](https://www.rfc-editor.org/rfc/rfc4456) (Originator ID, Cluster List)
- [Arista EOS — EVPN 설정](https://www.arista.com/en/um-eos/eos-configuring-evpn)
- [Cisco Nexus 9000 VXLAN 설정 가이드 10.2(x) — VXLAN BGP EVPN](https://www.cisco.com/c/en/us/td/docs/dcn/nx-os/nexus9000/102x/configuration/vxlan/cisco-nexus-9000-series-nx-os-vxlan-configuration-guide-release-102x/m_configuring_vxlan_bgp_evpn.html)
- [Cisco VXLAN EVPN Multi-Site 설계 백서](https://www.cisco.com/c/en/us/products/collateral/switches/nexus-9000-series-switches/white-paper-c11-739942.html) (BGW DF 선출, Type-4)
