---
date: 2026-12-30 10:50:00 +0900
title: "VXLAN 한 장 정리: 헤더 50바이트와 MTU 9000"
description: "VXLAN 이 원래 프레임 앞에 붙이는 50바이트를 칸별로 세고, 언더레이 MTU 를 왜 9000 으로 잡는지 계산합니다. 장비 설정은 모두 9000 인데 가운데 숨은 1500 하나 때문에 BGP 세션이 180초마다 끊긴 실제 로그도 같이 봅니다"
tags: [VXLAN, MTU, Underlay, BGP, Troubleshooting]
---

VXLAN 을 처음 배울 때 가장 먼저 듣는 말이 "언더레이 MTU 를 키워라"입니다. 왜 키워야 하는지는 금방 이해됩니다. 그런데 실제로 문제가 되는 건 대개 **어디 하나를 빠뜨렸을 때**이고, 그때 증상은 MTU 와 전혀 상관없어 보입니다.

이 글은 앞부분에서 VXLAN 헤더를 바이트 단위로 세고, 뒷부분에서 그 계산을 빠뜨린 구간 하나가 어떤 증상을 냈는지 실제 로그로 봅니다.

<div class="callout" markdown="1">
**이 글에서 알게 되는 것**

- VXLAN 이 붙이는 50바이트는 무엇무엇이고, MTU 계산에는 어디까지 들어가나
- 언더레이 MTU 가 모자라면 왜 "작은 건 되고 큰 건 안 되는" 이상한 증상이 나오나
- 장비 설정에 안 보이는 MTU 병목을 어떻게 찾나
</div>

## 1. 배경: 터널은 짐을 늘린다

VXLAN 은 서버가 보낸 이더넷 프레임을 통째로 UDP 패킷 안에 넣어 L3 망(언더레이) 위로 나릅니다. 덕분에 같은 서브넷을 여러 랙, 여러 사이트에 걸칠 수 있습니다. 대신 프레임 하나가 언더레이를 지날 때마다 **머리가 하나 더** 붙습니다.

언더레이 장비는 이 머리까지 포함한 크기를 다뤄야 합니다. 서버가 평범하게 1500바이트를 보냈는데 언더레이가 1500 까지만 받으면, 감싼 패킷은 넘쳐서 버려집니다.

## 2. 동작 원리

### 2-1. 50바이트 세기

![VXLAN 헤더 구조](/assets/img/vxlan/vxlan-header.svg)

| 칸 | 크기 | 하는 일 |
|---|---|---|
| 바깥 Ethernet | 14 B | 언더레이 다음 홉까지. 목적지 MAC 은 다음 라우터 |
| 바깥 IPv4 | 20 B | 출발지 = 내 VTEP, 목적지 = 상대 VTEP |
| UDP | 8 B | 목적지 포트 4789. 출발지 포트는 안쪽 헤더의 해시 |
| VXLAN | 8 B | VNI (어느 L2 망인지) |
| 합계 | **50 B** | |

VXLAN 헤더 자체는 8바이트뿐입니다. 플래그 8비트(그중 I 비트가 "VNI 가 유효하다"), 예약 24비트, **VNI 24비트**, 예약 8비트입니다. VNI 가 24비트라 2^24, 약 1,677만 개 망을 나눌 수 있습니다. VLAN ID(12비트, 4094개)의 한계를 넘으려고 만든 칸입니다(RFC 7348 3.1, 5절).

UDP 출발지 포트를 안쪽 헤더의 해시로 정하는 이유는 [10편]({% post_url 2026-12-30-super-spine-ecmp %})에서 봤습니다. 언더레이 ECMP 가 VXLAN 안을 들여다보지 않고도 흐름을 나누게 하려는 것입니다.

### 2-2. MTU 계산에는 어디까지 들어가나

여기서 자주 헷갈립니다. **MTU 는 IP 패킷 크기**입니다. 이더넷 헤더는 MTU 에 들어가지 않습니다.

| | 서버 쪽 | 언더레이 쪽 |
|---|---|---|
| IP 패킷 | 1500 (서버 MTU) | 바깥 IP 20 + UDP 8 + VXLAN 8 + 안쪽 프레임 1514 = **1550** |
| 그 앞 이더넷 헤더 | 14 | 14 (MTU 계산 밖) |

안쪽 이더넷 헤더 14바이트는 언더레이에서 보면 UDP 의 짐이라 MTU 계산에 들어가고, 바깥 이더넷 헤더 14바이트는 빠집니다. 그래서 어느 쪽으로 세도 **서버 MTU + 50** 이 언더레이에 필요한 IP MTU 입니다.

안쪽 프레임에 VLAN 태그(4바이트)가 붙으면 54 가 됩니다. 그런데 RFC 7348 6.1 은 감싸는 VTEP 이 안쪽 VLAN 태그를 떼라고 권합니다(SHOULD). 그래서 보통은 50 으로 계산합니다. 바깥 IP 가 IPv6 이면 IP 헤더가 40바이트라 70 이 됩니다.

| 경우 | 덧붙는 크기 | 서버 1500 일 때 언더레이 최소 |
|---|---|---|
| IPv4 언더레이, 안쪽 태그 없음 (보통) | 50 | 1550 |
| IPv4 언더레이, 안쪽 태그 남김 | 54 | 1554 |
| IPv6 언더레이 | 70 | 1570 |

### 2-3. 그럼 왜 1550 이 아니라 9000 인가

1550 이면 계산상 충분합니다. 그래도 데이터센터는 보통 언더레이를 9000 이상(장비 최대치 9216 등)으로 잡습니다.

| 이유 | 설명 |
|---|---|
| 서버가 점보 프레임을 쓸 수 있음 | 스토리지 · 백업 망은 서버 MTU 9000 이 흔함. 그러면 언더레이는 9050 이상 필요 |
| 계산 실수 여유 | 태그, IPv6, 다른 터널이 겹쳐도 넘치지 않게 |
| 한 번에 정해 두기 | 나중에 서버 MTU 를 올릴 때 언더레이 전체를 다시 손보지 않게 |

VTEP 은 VXLAN 패킷을 쪼개지 않습니다. RFC 7348 4.3 은 "VTEP 은 VXLAN 패킷을 단편화하면 안 된다(MUST NOT)" 고 하고, 중간에서 쪼개진 조각은 받는 VTEP 이 버려도 된다고 합니다. 그래서 언더레이 MTU 는 **처음부터 넉넉히** 잡는 수밖에 없습니다.

이 프로젝트의 실제 값입니다.

| 위치 | 설정 | 값 |
|---|---|---|
| 스파인 · 리프 · BGW 의 언더레이 포트 | `mtu 9000` | 9000 |
| BGW · DCI 라우터 사이 | `mtu 9000` | 9000 |
| NX-OS L3 VNI 용 SVI | `mtu 9214` | 9214 |
| Arista 서버 게이트웨이 SVI | `mtu 9000` | 9000 |

DCI 라우터의 실제 출력에서도 확인됩니다.

```text
GigabitEthernet1 is up, line protocol is up
  Hardware is CSR vNIC, address is 5005.8700.4200 (bia 5005.8700.4200)
  Description: TO-A-BGW-1
  Internet address is 172.19.0.3/31
  MTU 9000 bytes, BW 1000000 Kbit/sec, DLY 10 usec,
```

<details markdown="1">
<summary>게이트웨이 SVI 가 9000 이고 언더레이도 9000 이면 괜찮나요?</summary>

엄밀히는 아닙니다. 서버가 9000 짜리 패킷을 보내면 감싼 뒤 9050 이 되어 언더레이 9000 을 넘습니다. 이 실습의 서버(VPCS · 리눅스)는 기본 1500 이라 문제가 없었지만, 점보 프레임 서버를 붙일 계획이라면 **서버 쪽 MTU + 50 ≤ 언더레이 MTU** 가 되도록 언더레이를 9216 처럼 더 크게 두거나 서버 쪽을 8950 이하로 둬야 합니다. 표로 적어 두면 이런 빈틈이 바로 보입니다.
</details>

### 2-4. 모자라면 어떤 증상이 나오나

MTU 문제의 특징은 **작은 것은 된다**는 점입니다.

| 해 보는 것 | 결과 | 왜 |
|---|---|---|
| 기본 ping (100바이트 안팎) | 성공 | 감싸도 작음 |
| 라우팅 세션 맺기 (OPEN, Hello) | 성공 | 작은 메시지 |
| 경로가 많이 실린 BGP UPDATE | 실패 | 1500 넘는 TCP 세그먼트 |
| 웹 페이지 · 파일 전송 | 시작만 되고 멈춤 | 처음 주고받기는 작고, 본 데이터는 큼 |

그래서 "ping 은 되는데요?" 라는 말이 나오면 MTU 를 의심해야 합니다.

경로 MTU 탐색(PMTUD)이 있지 않냐고 물을 수 있습니다. PMTUD 는 **라우터**가 "너무 크다" 는 ICMP 를 돌려줘야 동작합니다. 그런데 병목이 L2 장비(스위치, 리눅스 브리지)에 있으면 ICMP 를 보낼 주체가 없습니다. 프레임은 소리 없이 사라지고, 보낸 쪽은 이유를 모릅니다. 이것을 **MTU 블랙홀**이라고 부릅니다.

## 3. 실제로 겪은 것: 180초마다 끊기는 BGP

사이트 간 L2 확장을 시험하던 12월 3일 오후, 두 사이트 BGW 사이의 EVPN 세션이 끊겼다 붙기를 반복했습니다. B-BGW-1 에 남은 로그입니다.

```text
2026 Dec  3 14:19:12 B-BGW-1 %BGP-5-ADJCHANGE:  bgp- [30955] (default) neighbor 172.16.1.61 Down - sent:  holdtimer expired error
2026 Dec  3 14:19:22 B-BGW-1 %BGP-5-ADJCHANGE:  bgp- [30955] (default) neighbor 172.16.1.61 Up
2026 Dec  3 14:22:22 B-BGW-1 %BGP-5-ADJCHANGE:  bgp- [30955] (default) neighbor 172.16.1.61 Down - sent:  holdtimer expired error
2026 Dec  3 14:22:35 B-BGW-1 %BGP-5-ADJCHANGE:  bgp- [30955] (default) neighbor 172.16.1.61 Up
2026 Dec  3 14:25:34 B-BGW-1 %BGP-5-ADJCHANGE:  bgp- [30955] (default) neighbor 172.16.1.61 Down - sent:  holdtimer expired error
2026 Dec  3 14:25:45 B-BGW-1 %BGP-5-ADJCHANGE:  bgp- [30955] (default) neighbor 172.16.1.61 Up
2026 Dec  3 14:28:45 B-BGW-1 %BGP-5-ADJCHANGE:  bgp- [30955] (default) neighbor 172.16.1.61 Down - sent:  holdtimer expired error
2026 Dec  3 14:28:56 B-BGW-1 %BGP-5-ADJCHANGE:  bgp- [30955] (default) neighbor 172.16.1.61 Up
```

상대편 A-BGW-1 에는 같은 시각에 `recv: holdtimer expired error` 가 남았습니다.

| 로그에서 읽을 것 | 뜻 |
|---|---|
| Up 에서 Down 까지 딱 180초 (14:19:22 → 14:22:22) | NX-OS 기본 hold time 180초 동안 상대에게서 **아무것도** 못 받음 |
| B 는 `sent`, A 는 `recv` | B 가 기다리다 지쳐 끊고, A 는 그 통보를 받음. A → B 방향이 막힘 |
| 10초쯤 뒤 바로 Up | 세션 맺기(작은 메시지)는 매번 성공 |

세션은 붙는데 붙은 직후부터 아무것도 안 온다면, 붙은 직후에 오가는 것이 문제입니다. 세션이 붙으면 A 는 가진 경로를 UPDATE 로 몰아서 보냅니다. 이 UPDATE 가 담긴 큰 TCP 세그먼트가 버려지면 TCP 는 그것을 계속 재전송하고, **같은 TCP 흐름 뒤에 줄 선 KEEPALIVE 도 B 에 도착하지 못합니다.** B 입장에서는 180초 동안 침묵이니 hold timer 가 끝납니다(RFC 4271 6.5).

![MTU 블랙홀](/assets/img/vxlan/vxlan-blackhole.svg)

장비 설정은 모두 9000 이었습니다. 범인은 장비 사이였습니다. 가상 랩에서 BGW 와 DCI 라우터는 서로 다른 PNET 호스트에 있었고, 그 사이를 잇는 **호스트의 NIC 두 개(eth5 · eth6)와 리눅스 브리지 두 개(pnet5 · pnet6)가 MTU 1500** 이었습니다. 장비의 `show` 명령으로는 절대 보이지 않는 곳입니다. 이 넷을 9000 으로 올리자(재부팅해도 남도록 설정 파일에도 적음) 세션은 더 끊기지 않았습니다.

<div class="callout" markdown="1">
**실장비에서도 같은 일이 생기나**

생깁니다. 가상 랩의 리눅스 브리지 자리에 실장비에서는 사업자 회선, 중간 L2 스위치, 광 전송 장비, 방화벽이 옵니다. 장비 양 끝 설정이 맞아도 **가운데 구간의 MTU 는 따로 확인해야** 합니다. DCI 회선을 받을 때 "이 회선 MTU 가 얼마냐" 를 계약 단계에서 묻는 이유입니다.
</div>

OSPF 였다면 조금 더 일찍 알았을 수도 있습니다. OSPF 는 이웃을 맺을 때 DBD 패킷에 자기 인터페이스 MTU 를 싣고, 받은 쪽 MTU 보다 크면 그 패킷을 거부합니다(RFC 2328 10.6). 그래서 MTU 가 다르면 이웃이 EXSTART 에서 멈춥니다. 다만 이것도 **양 끝 장비의 설정값**을 비교할 뿐이라, 이번처럼 장비 사이 브리지가 작으면 못 잡습니다.

## 4. 표준과 용어

| 개념 | 표준 | 이 글에서 |
|---|---|---|
| VXLAN 헤더, VNI 24비트, UDP 4789 | RFC 7348 5절 | 2-1 |
| VTEP 단편화 금지, 언더레이 MTU 권고 | RFC 7348 4.3 | 2-3 |
| 안쪽 VLAN 태그 떼기 | RFC 7348 6.1 | 2-2 |
| hold timer 만료 | RFC 4271 4.2 (Hold Time 협상), 6.5 | 3절 |
| OSPF DBD 의 MTU 비교 | RFC 2328 10.6 | 3절 |
| 경로 MTU 탐색 | RFC 1191 | 2-4 |

용어도 벤더마다 조금 다릅니다. 이 프로젝트의 NX-OS · Arista · IOS-XE 는 `mtu 9000` 이 이더넷 헤더를 뺀 크기였지만, Junos 처럼 인터페이스 MTU 에 L2 헤더까지 넣어 세는 장비도 있고, IOS-XE 처럼 인터페이스 `mtu` 와 `ip mtu` 를 따로 두는 장비도 있습니다. 숫자만 맞추지 말고 **각 장비의 `mtu` 가 무엇을 재는지** 확인해야 합니다.

## 5. 설계 판단

| 선택지 | 장점 | 단점 |
|---|---|---|
| 언더레이 9000 이상 (선택) | 서버 점보까지 여유. 한 번 정하면 끝 | 모든 구간(회선 · 중간 장비 포함)이 지원해야 함 |
| 언더레이 1550~1600 | 일반 장비 · 회선도 대부분 지원 | 서버 점보 불가. 여유 거의 없음 |
| 서버 MTU 를 1450 으로 낮춤 | 언더레이를 못 바꿀 때 유일한 방법 | 서버 전부를 손봐야 하고 빠뜨리기 쉬움. 클라우드 오버레이에서 흔한 방식 |

사이트 안은 9000 으로 통일하기 쉽습니다. 어려운 곳은 사이트를 잇는 DCI 구간입니다. 회선이 9000 을 못 주면 그 구간만 위의 셋째 방법(서버 MTU 를 낮춤)이 필요하거나, 사이트를 넘는 테넌트의 서버 MTU 를 따로 관리해야 합니다.

## 6. 확인

출력 예시는 붙이지 않습니다. 이 프로젝트에서 크기별 ping 기록을 따로 남기지 않았기 때문입니다. 대신 볼 것을 적습니다.

| 단 | 명령 | 볼 것 |
|---|---|---|
| 설정 | `show interface <포트>` (NX-OS · EOS), `show interfaces` (IOS-XE) | MTU 숫자가 구간 양 끝에서 같은지 |
| 경로 전체 | `ping <상대 VTEP> source <내 VTEP> df-bit packet-size 8972` (NX-OS) | **DF 비트를 켜고** 큰 크기로. 8972 + IP 20 + ICMP 8 = 9000 |
| 경계값 | 크기를 1472, 1500, 4000, 8972 처럼 올려 가며 | 어디서부터 실패하는지가 병목 MTU |
| 증상 | `show logging` 에서 `holdtimer expired` 가 일정 간격으로 반복 | 간격이 hold time 과 같으면 MTU 를 먼저 의심 |

DF(Don't Fragment) 비트를 켜지 않으면 중간 라우터가 쪼개서 보내 버려 성공한 것처럼 보일 수 있습니다. 반대로 L2 병목은 DF 와 상관없이 버리니, **큰 크기 ping 이 아무 응답 없이 시간 초과**로 끝나면 L2 블랙홀일 가능성이 큽니다.

## 7. 자주 하는 실수

- **장비 설정만 확인함.** 가상 랩이면 하이퍼바이저 브리지와 vSwitch, 실장비면 회선과 중간 장비까지가 경로입니다.
- **기본 크기 ping 으로 확인 끝.** 기본 ping 은 작아서 MTU 문제를 못 찾습니다. DF + 큰 크기로 봅니다.
- **MTU 숫자의 기준이 장비마다 다른 걸 모름.** L2 헤더를 넣어 세는지 빼고 세는지 확인합니다.
- **holdtimer 반복을 BGP 설정 문제로만 봄.** 타이머를 늘리면 끊기는 간격만 길어집니다. 간격이 hold time 과 똑같으면 "세션은 붙는데 데이터가 안 간다" 는 신호입니다.

## 8. 확인 문제

<details markdown="1">
<summary>1. VXLAN 이 덧붙이는 50바이트를 칸별로 나눠 보세요.</summary>

바깥 Ethernet 14 + 바깥 IPv4 20 + UDP 8 + VXLAN 8 = 50 입니다.
</details>

<details markdown="1">
<summary>2. 바깥 이더넷 헤더는 MTU 에 안 들어가는데, 왜 필요한 MTU 는 여전히 서버 MTU + 50 인가요?</summary>

안쪽 이더넷 헤더 14바이트가 언더레이에서는 UDP 의 짐(IP 패킷 안쪽)이 되어 MTU 에 들어가기 때문입니다. 빠지는 바깥 14 와 들어오는 안쪽 14 가 같아서 결과는 +50 입니다.
</details>

<details markdown="1">
<summary>3. 기본 ping 과 BGP 세션 맺기는 되는데 세션이 180초마다 끊깁니다. 무엇을 먼저 의심하고 어떻게 확인하나요?</summary>

경로 어딘가의 MTU 병목입니다. 작은 메시지(OPEN, KEEPALIVE)는 지나가고 큰 UPDATE 가 버려지면, TCP 흐름이 막혀 KEEPALIVE 도 못 가서 hold time 만큼 지나 끊깁니다. DF 비트를 켠 큰 크기 ping 으로 어디서 실패하는지 봅니다.
</details>

<details markdown="1">
<summary>4. PMTUD 가 이 문제를 못 푼 이유는?</summary>

병목이 L2 브리지에 있어서 "너무 크다" 는 ICMP 를 돌려줄 라우터가 없었기 때문입니다. 프레임은 소리 없이 사라졌습니다.
</details>

<details markdown="1">
<summary>5. 서버 MTU 가 9000 인 스토리지 망을 VXLAN 으로 넘기려면 언더레이 MTU 는 최소 얼마여야 하나요?</summary>

IPv4 언더레이, 안쪽 태그 없음 기준 9050 입니다. 장비 최대치가 9216 이면 9216 으로 두는 것이 보통입니다.
</details>

## 참고 문서

- [RFC 7348 — VXLAN](https://www.rfc-editor.org/rfc/rfc7348) (4.3 언더레이 요구 사항 · 단편화, 5 헤더 형식, 6.1 안쪽 VLAN 태그)
- [RFC 4271 — BGP-4](https://www.rfc-editor.org/rfc/rfc4271) (4.2 Hold Time, 6.5 Hold Timer Expired)
- [RFC 2328 — OSPF Version 2](https://www.rfc-editor.org/rfc/rfc2328) (10.6 DBD 수신과 MTU 비교)
- [RFC 1191 — Path MTU Discovery](https://www.rfc-editor.org/rfc/rfc1191)
- [Cisco Nexus 9000 VXLAN 설정 가이드 10.2(x) — VXLAN BGP EVPN](https://www.cisco.com/c/en/us/td/docs/dcn/nx-os/nexus9000/102x/configuration/vxlan/cisco-nexus-9000-series-nx-os-vxlan-configuration-guide-release-102x/m_configuring_vxlan_bgp_evpn.html)
- [Arista EOS — VXLAN 설정](https://www.arista.com/en/um-eos/eos-vxlan-configuration)
