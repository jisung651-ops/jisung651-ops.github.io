---
date: 2026-12-30 11:50:00 +0900
title: "핑 한 번으로 검수를 끝내지 않기: 4단 검증"
description: "제어 평면 · 포워딩 상태 · 종단 통신 · 차단 정책을 따로 확인하는 이유. EVPN 테넌트 하나를 예로 각 단계에서 무엇을 보고, 실제로 1단은 통과했는데 3단에서 막힌 사례와 차단 시험에서 헷갈렸던 점까지"
tags: [Verification, Testing, EVPN, VXLAN, Operations]
---

구축이 끝나면 호스트끼리 핑을 쳐 보고 "됩니다"로 마무리하기 쉽습니다. 이 프로젝트의 요구사항에는 이런 문장이 있었습니다.

> 정상 통신만으로 검수를 종료하지 않는다. 제어 평면 경로, 포워딩 상태, 종단 통신, 차단 정책을 각각 확인한다. 장애 시험은 정상·차단·복구 전후 상태를 기록한다.

처음엔 당연한 말로 읽었는데, 실제로 해 보니 네 가지가 서로 다른 것을 잡아냈습니다. 이 글은 EVPN 테넌트 하나를 예로 네 단계를 실제 출력으로 따라가고, 각 단계만 봤다면 놓쳤을 것을 정리합니다.

<div class="callout" markdown="1">
**이 글에서 알게 되는 것**

- 제어 평면 · 포워딩 · 종단 · 차단 네 단계가 각각 무엇을 증명하고 무엇을 증명하지 못하는지
- EVPN 에서 단계마다 볼 명령과 출력 읽는 법
- 1단이 정상인데 3단이 실패한 실제 사례
- 차단 시험을 "핑이 안 된다"로 끝내면 안 되는 이유
</div>

## 1. 배경: 초록불은 무엇을 증명하나

장비가 보여 주는 "Up", "Established" 는 대부분 **제어 평면**의 상태입니다. 이웃과 말이 통하고 경로를 주고받았다는 뜻입니다. 그 경로가 하드웨어에 내려갔는지, 중간 장비가 패킷을 버리지 않는지, 막혀야 할 트래픽이 정말 막혔는지는 각각 다른 질문입니다.

![검수 4단](/assets/img/verify/verify-stages.svg)

## 2. 동작 원리: 네 단계를 나누는 기준

| 단계 | 질문 | 증명하는 것 | 증명하지 못하는 것 |
|---|---|---|---|
| 1. 제어 평면 | 경로를 알고 있나 | 라우팅 프로토콜이 맞게 주고받음 | 하드웨어 반영, 데이터 경로 |
| 2. 포워딩 상태 | 장비에 실제로 내려갔나 | 이 장비가 어디로 보낼지 앎 | 경로 중간과 상대 쪽 |
| 3. 종단 통신 | 호스트끼리 되나 | 그 순간 그 경로가 끝까지 열림 | 다른 길, 막혀야 할 길 |
| 4. 차단 정책 | 안 돼야 할 것이 안 되나 | 격리 · 보안 정책이 동작 | 이유 없이 막힌 것과 구분 안 됨 (앞 단계와 같이 봐야 함) |

순서에도 의미가 있습니다. 위에서 아래로 갈수록 범위가 넓어지고, 실패했을 때는 아래에서 위로 올라가며 어디서 끊겼는지 좁힙니다.

## 3. 예: 대한전자 테넌트, Site A → Site B L2 확장

대한전자 테넌트(VRF TN-DAEHAN-ELEC, VLAN 330, L2 VNI 10330, L3 VNI 50302)는 Site A 와 Site B 에 같은 대역 10.3.30.0/24 를 늘려 둔 테넌트입니다. Site B 리프 B-LF-3 에서 Site A 호스트 10.3.30.11 이 어떻게 보이는지 확인합니다. 1 · 2단 출력은 12월 12일 최종 상태 기록, 3단 캡처는 12월 4일 기록입니다. 그 사이 A 쪽 호스트 장비가 바뀌어 MAC 은 다릅니다.

### 3-1. 1단: 제어 평면

B-LF-3 이 Site A 호스트의 Type-2 경로를 받았는지 봅니다 (일부).

```text
B-LF-3#show bgp evpn
          Network                Next Hop              Metric  LocPref Weight  Path
 * >Ec    RD: 2:10330 mac-ip 5000.0008.0001 10.3.30.11
                                 172.17.2.200          2000    100     0       65001 i Or-ID: 172.16.2.61 C-LST: 172.16.2.21
 *  ec    RD: 2:10330 mac-ip 5000.0008.0001 10.3.30.11
                                 172.17.2.200          2000    100     0       65001 i Or-ID: 172.16.2.61 C-LST: 172.16.2.22
```

| 볼 곳 | 값 | 뜻 |
|---|---|---|
| `>` | 첫 줄 | 이 경로를 쓰기로 고름 |
| 다음 홉 | 172.17.2.200 | Site A 리프가 아니라 **Site B BGW 의 VIP**. Multi-Site 에서는 상대 사이트 경로가 자기 사이트 BGW 를 다음 홉으로 다시 광고됨 |
| Path | 65001 | Site A 의 AS 에서 온 경로 |
| 두 줄 | C-LST .21 / .22 | 두 스파인(경로 반사기)에서 같은 경로를 받음 |

경로 종류는 [Route Type 글]({% post_url 2026-12-30-evpn-route-types %})에서, BGW VIP 는 [PIP · VIP 글]({% post_url 2026-12-30-evpn-multisite-pip-vip %})에서 다뤘습니다.

### 3-2. 2단: 포워딩 상태

경로를 받았다고 끝이 아닙니다. 그 경로가 MAC 표와 VTEP 목록, ARP 에 내려갔는지 봅니다 (일부).

```text
B-LF-3#show vxlan address-table
VLAN  Mac Address     Type      Prt  VTEP             Moves   Last Move
 330  5000.0008.0001  EVPN      Vx1  172.17.2.200     1       5 days, 9:54:06 ago

B-LF-3#show vxlan vtep
VTEP               Tunnel Type(s)
172.17.2.61        unicast, flood
172.17.2.101       unicast, flood
172.17.2.200       unicast
Total number of remote VTEPS:  5

B-LF-3#show ip arp vrf all
VRF: TN-DAEHAN-ELEC
10.3.30.11              -  5000.0008.0001  Vlan330, Vxlan1

B-LF-3#show ip route vrf all
 B I      10.3.30.11/32 [200/2000] via VTEP 172.17.2.200 VNI 50302 router-mac 02:00:ac:11:02:c8 local-interface Vxlan1
 C        10.3.30.0/24 is directly connected, Vlan330
```

| 출력 | 확인한 것 |
|---|---|
| vxlan address-table | MAC 이 `EVPN` 으로 학습되어 VTEP 172.17.2.200 으로 감 (L2 로 보낼 때) |
| vxlan vtep | 172.17.2.200 이 유니캐스트 대상 목록에 있음 |
| ARP | 10.3.30.11 이 Vxlan1 쪽으로 붙음. EVPN 이 준 MAC-IP 로 채운 항목 |
| VRF 경로 | /32 호스트 경로가 L3 VNI 50302 로 감 (라우팅으로 보낼 때) |

1단의 경로 하나가 2단에서 네 군데에 반영된 것을 보는 셈입니다. 이 중 하나라도 비어 있으면 1단이 정상이어도 통신은 안 됩니다.

여기서 하나 더 볼 것이 있습니다. 같은 VLAN 330 의 BUM(브로드캐스트 · 모르는 목적지) 복제 목록입니다.

```text
B-LF-3#show interfaces vxlan 1
  Headend replication flood vtep list is:
   330 172.17.2.61     172.17.2.101
```

ARP 요청 같은 브로드캐스트는 172.17.2.61(BGW 의 PIP)과 172.17.2.101(다른 리프 쌍)로 복제됩니다. 이 목록에 BGW 가 없으면 유니캐스트는 되는데 첫 ARP 가 상대 사이트로 안 가는 이상한 장애가 됩니다.

### 3-3. 3단: 종단 통신

호스트 10.3.30.11(A) 에서 10.3.30.21(B) 로 핑 3번을 치는 동안 경로의 모든 링크를 동시에 캡처했습니다. Site A BGW 에서 DCI 로 나가는 구간입니다 (일부).

```text
15:47:17.478296 IP 172.17.1.200.50130 > 172.17.2.61.4789: VXLAN, flags [I] (0x08), vni 10330
ARP, Request who-has 10.3.30.21 (ff:ff:ff:ff:ff:ff) tell 10.3.30.11, length 64
15:47:18.478915 IP 172.17.1.61.57936 > 172.17.2.200.4789: VXLAN, flags [I] (0x08), vni 10330
IP 10.3.30.11 > 10.3.30.21: ICMP echo request, id 63073, seq 1, length 64
15:47:18.527950 IP 172.17.2.61.60438 > 172.17.1.200.4789: VXLAN, flags [I] (0x08), vni 10330
IP 10.3.30.21 > 10.3.30.11: ICMP echo reply, id 63073, seq 1, length 64
```

그리고 마지막 구간, B-LF-3 와 상대 호스트 사이입니다 (일부).

```text
15:47:17.511351 ARP, Request who-has 10.3.30.21 (ff:ff:ff:ff:ff:ff) tell 10.3.30.11, length 78
15:47:17.511506 ARP, Reply 10.3.30.21 is-at 00:50:79:66:68:29, length 78
15:47:18.504119 IP 10.3.30.11 > 10.3.30.21: ICMP echo request, id 63073, seq 1, length 64
15:47:18.504536 IP 10.3.30.21 > 10.3.30.11: ICMP echo reply, id 63073, seq 1, length 64
```

핑 결과 3/3 만 보면 "된다"에서 끝납니다. 캡처를 같이 보면 몇 가지가 더 증명됩니다.

| 캡처에서 본 것 | 뜻 |
|---|---|
| ARP 는 바깥 출발지가 VIP(.200), 목적지가 상대 PIP(.61) | BUM 은 인그레스 복제로 상대 BGW 에 유니캐스트 |
| 요청은 PIP(.61) → 상대 VIP(.200) | 알려진 유니캐스트는 상대 VIP 로 |
| 응답이 같은 구간으로 돌아옴 | 돌아오는 길도 열려 있음 (비대칭 경로면 다른 링크 파일에 보임) |
| 끝 구간은 캡슐화 없는 원본 | 리프에서 VXLAN 이 풀림 |

### 3-4. 4단: 차단 정책

이번엔 안 돼야 할 것입니다. 12월 2일, Site B 리프 B-LF-1 의 웹 테넌트(TN-WEB) 안에서 다른 테넌트 주소로 핑을 쳤습니다 (일부).

```text
## B-LF-1# show ip route vrf TN-WEB
Gateway of last resort:
 B I      0.0.0.0/0 [200/0] via VTEP 172.17.2.51 VNI 50201 router-mac 50:ae:c6:c3:c5:e1 local-interface Vxlan1
                            via VTEP 172.17.2.52 VNI 50201 router-mac 50:f3:c3:c5:a9:88 local-interface Vxlan1

 C        10.2.210.0/24 is directly connected, Vlan210

## B-LF-1# ping vrf TN-WEB 10.3.1.11 (다른 테넌트 A 호스트)
3 packets transmitted, 0 received, 100% packet loss, time 20ms

## B-LF-1# ping vrf TN-WEB 10.3.2.1 (다른 테넌트 B 게이트웨이)
3 packets transmitted, 0 received, 100% packet loss, time 20ms
```

100% 실패, 차단 성공처럼 보입니다. 그런데 이 결과를 "격리됨"으로 적기 전에 두 가지를 더 봐야 했습니다.

**하나. 왜 막혔는가.** 경로표에 다른 테넌트 대역은 없지만 기본 경로가 있습니다. 즉 10.3.1.11 로 가는 패킷은 기본 경로를 따라 보더 리프(172.17.2.51 · .52)까지는 갑니다. 그 뒤 어디서 버려졌는지는 이 기록만으로는 알 수 없습니다. 의도한 차단(경계의 정책)인지, 우연히 안 되는 것(돌아올 경로 없음)인지 구분하려면 경계 장비에서 같은 흐름을 확인해야 합니다. 차단 시험의 합격 기준은 "안 된다"가 아니라 **"설계한 지점에서 설계한 이유로 안 된다"**입니다.

**둘. 대조군이 믿을 만한가.** 같은 기록에서 비교용으로 같은 테넌트(TN-INTERLINK) 핑도 쳤는데, 이쪽도 처음엔 100% 실패하고 다시 치니 40%, 60% 손실이었습니다.

```text
## B-LF-1# ping vrf TN-INTERLINK 10.3.1.11 (같은 테넌트, 비교용)
3 packets transmitted, 0 received, 100% packet loss, time 21ms
## B-LF-1# ping vrf TN-INTERLINK 10.3.1.11 repeat 5 (같은 테넌트, 다시)
5 packets transmitted, 3 received, 40% packet loss, time 63ms
```

"되어야 할 것"이 불안정하면 "안 되는 것"의 결과도 근거가 약해집니다. 원인은 확인하지 않았지만, 추정은 이렇습니다. 스위치에서 VRF 로 치는 핑은 출발지가 그 VRF 의 SVI 주소이고, 애니캐스트 게이트웨이는 여러 리프가 같은 주소를 쓰기 때문에 응답이 다른 리프로 갈 수 있습니다. 차단 시험의 대조군은 **스위치가 아니라 호스트에서** 치는 것이 안전합니다.

## 4. 1 · 2단만 보고 통과로 적은 실제 사례

12월 2일 오후, 정책에 한 줄을 넣어 사이트 간 L2 확장(VLAN 320, VNI 10320)을 배포했습니다. 필요한 7대에만 66초에 들어갔고, 사이트 간 Type-2 · Type-3 경로가 오가고 상대 사이트 MAC 도 학습됐습니다. 저는 이 시험을 결과서에 **통과**로 적었습니다.

같은 시각 호스트에서 친 핑 기록은 이렇습니다.

```text
2026-12-02 14:37:11 L2 확장 시험
## B 10.3.20.12 → A 10.3.20.11
ping 10.3.20.11 -c 5
10.3.20.11 icmp_seq=1 timeout
10.3.20.11 icmp_seq=2 timeout
10.3.20.11 icmp_seq=3 timeout
10.3.20.11 icmp_seq=4 timeout
10.3.20.11 icmp_seq=5 timeout
arp
00:50:79:66:68:10  10.3.20.11 expires in 108 seconds
```

ARP 는 풀렸는데(상대 MAC 을 앎) 핑은 안 됩니다. 같은 시각 Site A BGW 쪽 링크 캡처입니다 (일부).

```text
05:39:21.150710 IP 172.17.2.200.50377 > 172.17.1.61.4789: VXLAN, flags [I] (0x08), vni 10320
IP 10.3.20.12 > 10.3.20.11: ICMP echo request, id 2479, seq 1, length 64
```

요청은 VXLAN 으로 Site A BGW 의 PIP(172.17.1.61)까지 도착했습니다. 그 뒤로는 이어지지 않았습니다. 이 시점의 원인은 기록으로 확정하지 못했습니다. 사이트 간 데이터 경로에서 BGW 의 PIP · VIP 가 어긋나 생긴 비슷한 장애는 [PIP · VIP 글]({% post_url 2026-12-30-evpn-multisite-pip-vip %})에 정리했지만, 이 건이 같은 원인이라고 말할 근거는 없습니다.

지금 4단 기준으로 다시 보면 판정은 이렇습니다.

| 단계 | 그날 본 것 | 판정 |
|---|---|---|
| 1. 제어 평면 | Type-2 · Type-3 교환 | 통과 |
| 2. 포워딩 상태 | 상대 사이트 MAC 학습, ARP 풀림 | 통과 |
| 3. 종단 통신 | 호스트 핑 5/5 실패 | **실패** |
| 4. 차단 정책 | 보지 않음 | 미시험 |

결과서의 "통과"는 1 · 2단의 통과였습니다. 이틀 뒤 3장의 VLAN 330 L2 확장은 3단까지 확인했고, 그때는 캡처로 요청과 응답이 양쪽 BGW 를 지나는 것까지 남겼습니다. 이 사례가 제가 이 글을 쓰는 이유입니다.

## 5. 표준과 용어

| 용어 | 뜻 |
|---|---|
| 제어 평면 (control plane) | 경로를 계산하고 주고받는 부분. BGP, OSPF |
| 포워딩 상태 (data plane 상태) | 실제로 패킷을 보낼 때 쓰는 표. MAC 표, FIB, VTEP 목록, ARP |
| 종단 통신 (end-to-end) | 실제 호스트 사이 통신 |
| 음성 시험 (negative test) | 안 돼야 할 것이 안 되는지 보는 시험 |
| 대조군 | 같은 조건에서 되어야 하는 비교 대상. 음성 시험의 근거 |
| 인그레스 복제 | BUM 을 받을 VTEP 마다 유니캐스트로 복사해 보내는 방식 |

## 6. 설계 판단: 시험 계획에 넣은 것

| 판단 | 이유 |
|---|---|
| 단계마다 합격 기준을 따로 적음 | "BGP Up" 과 "핑 성공"을 같은 칸에 두면 하나만 보고 넘어감 |
| 종단 시험은 구간별 캡처와 함께 | 실패했을 때 어디까지 왔는지가 바로 남음 |
| 차단 시험에는 대조군과 차단 지점을 함께 | "안 된다"만으로는 우연과 구분 안 됨 |
| 장애 시험은 정상 · 장애 · 복구 각각에 1~4 를 다시 기록 | 복구 뒤 "돌아왔다"를 숫자로 비교하기 위해 |
| 반복할 확인은 자동화 | 배포 앞뒤 OSPF · EVPN · VTEP 수 비교처럼 ([정책 배포 글]({% post_url 2026-12-30-policy-deploy-drift-ztp %})) |

## 7. 확인: 단계별 명령 모음

| 단계 | NX-OS | EOS |
|---|---|---|
| 1 | `show bgp l2vpn evpn summary`, `show bgp l2vpn evpn` | `show bgp evpn summary`, `show bgp evpn` |
| 2 | `show l2route evpn mac all`, `show mac address-table`, `show nve peers`, `show ip arp vrf <VRF>`, `show ip route vrf <VRF>` | `show vxlan address-table`, `show vxlan vtep`, `show ip arp vrf <VRF>`, `show ip route vrf <VRF>` |
| 3 | 호스트 핑 + 구간 캡처 | 같음 |
| 4 | 다른 테넌트 · 비인가 대역 핑, 경계 장비에서 같은 흐름 추적 (방화벽이면 `packet-tracer`) | 같음 |

## 8. 자주 하는 실수

| 실수 | 결과 | 바로잡기 |
|---|---|---|
| 세션 Up 을 보고 합격 | 데이터 경로 장애를 놓침 | 2 · 3단을 따로 |
| 한 방향 핑만 | 비대칭 경로 · 한쪽 ARP 문제를 놓침 | 양방향, 캡처로 응답 경로 확인 |
| 차단 시험을 "안 됨"으로 합격 | 고장과 정책 차단을 구분 못 함 | 차단 지점 · 이유 확인 |
| 스위치에서 친 핑을 대조군으로 씀 | 애니캐스트 게이트웨이 때문에 결과가 흔들림 | 호스트에서 |
| 장애 시험에서 장애 중만 기록 | 복구됐다는 근거가 없음 | 정상 · 장애 · 복구 세 시점 |
| 1 · 2단 출력과 3단 캡처를 다른 날 것으로 섞음 | 바뀐 값(MAC 등) 때문에 해석이 틀림 | 같은 시점에 모으거나, 날짜를 적어 둠 |

## 9. 확인 문제

<details markdown="1">
<summary>1. BGP EVPN 경로도 있고 MAC 표에도 올라와 있는데 핑이 안 됩니다. 다음에 무엇을 하나요?</summary>

1 · 2단은 이 장비 기준으로 정상이라는 뜻이니, 3단을 구간별로 봅니다. 경로 위 링크에서 캡처해 패킷이 어디까지 오는지 확인하면 범위가 장비 하나로 좁혀집니다.
</details>

<details markdown="1">
<summary>2. B-LF-3 에서 Site A 호스트 경로의 다음 홉이 Site A 리프가 아니라 172.17.2.200 인 이유는?</summary>

Multi-Site 에서는 BGW 가 상대 사이트 경로를 받아 자기 VIP 를 다음 홉으로 다시 광고합니다. 그래서 사이트 안 리프는 모든 원격 경로를 자기 사이트 BGW 로 보냅니다.
</details>

<details markdown="1">
<summary>3. 다른 테넌트로 핑이 100% 실패했습니다. 차단 시험 합격이라고 적어도 되나요?</summary>

아직 아닙니다. 기본 경로가 있다면 패킷은 경계까지 나갑니다. 설계한 지점에서 설계한 이유로 막혔는지 확인하고, 같은 조건의 대조군(되어야 할 통신)이 안정적으로 되는지도 확인해야 합니다.
</details>

<details markdown="1">
<summary>4. ARP 는 풀렸는데 핑이 안 되는 상황은 무엇을 말해 주나요?</summary>

BUM 경로(ARP 브로드캐스트 복제)는 되고 알려진 유니캐스트 경로는 안 된다는 뜻일 수 있습니다. EVPN Multi-Site 에서는 두 경로의 출발지 · 목적지 주소(PIP · VIP)가 달라서 한쪽만 깨질 수 있습니다.
</details>

<details markdown="1">
<summary>5. 장애 시험에서 정상 · 장애 · 복구 세 시점을 모두 기록하는 이유는?</summary>

정상 기록이 있어야 장애 중 무엇이 줄었는지 알 수 있고, 복구 기록을 정상과 비교해야 "완전히 돌아왔다"고 말할 수 있습니다.
</details>

## 참고 문서

- [RFC 7432 — BGP MPLS-Based Ethernet VPN](https://www.rfc-editor.org/rfc/rfc7432)
- [RFC 8365 — A Network Virtualization Overlay Solution Using EVPN](https://www.rfc-editor.org/rfc/rfc8365)
- [RFC 9136 — IP Prefix Advertisement in EVPN](https://www.rfc-editor.org/rfc/rfc9136)
- [RFC 7348 — VXLAN](https://www.rfc-editor.org/rfc/rfc7348)
