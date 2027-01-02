---
date: 2027-01-02 00:28:00 +0900
order: 28
part: BGP
title: "28. BGP 부하분산: multipath, UCMP, Add-Path"
description: "BGP는 기본이 경로 하나입니다. maximum-paths를 켰을 때 무엇이 같아야 나뉘는지, 방화벽과 DCI 장비의 실제 출력으로 확인하고, AS가 다른 피어, 대역폭이 다른 회선, RR이 경로를 숨기는 경우까지 정리합니다."
tags: [BGP, ECMP, multipath, Add-Path, 부하분산]
---

OSPF는 비용이 같은 길이 두 개면 알아서 나눠 씁니다. BGP는 그러지 않습니다. 승부가 안 나면 라우터 ID까지 비교해서라도 **하나만** 고릅니다. 나눠 쓰려면 켜야 하고, 켠 뒤에도 조건이 맞아야 합니다.

<div class="callout" markdown="1">
**이 글에서 알게 되는 것**

- `maximum-paths`를 켰는데도 한 길만 쓰는 이유
- eBGP 분산, iBGP 분산, 언더레이 분산의 차이
- 피어 AS가 다를 때, 회선 속도가 다를 때의 방법
- RR을 쓰면 왜 분산이 안 되고, Add-Path가 무엇을 바꾸나
</div>

## 1. 동작 원리

### 1-1. 세 가지 분산

![BGP 부하분산의 세 모습](/assets/img/bgp/multipath.svg)

"BGP 부하분산"이라고 하면 서로 다른 세 가지를 섞어 말하기 쉽습니다.

| | 나뉘는 곳 | 켜는 명령 (IOS) | 기본값 |
|---|---|---|---|
| eBGP multipath | 바로 옆 eBGP 피어 여러 개 | `maximum-paths 4` | 1 |
| iBGP multipath | AS 안의 출구 라우터 여러 대 | `maximum-paths ibgp 4` | 1 |
| 언더레이 ECMP | next-hop 하나로 가는 IGP 길 여러 개 | IGP 쪽 설정 | OSPF는 보통 켜져 있음 |

셋째는 BGP가 나눈 것이 아닙니다. BGP next-hop(다음 홉)은 하나이고, 그 주소까지 가는 길을 IGP가 나눕니다.

### 1-2. 무엇이 같아야 하나

최적 경로 비교에서 **8단계까지 모두 같아야** 함께 씁니다.

| 비교 | eBGP multipath | iBGP multipath |
|---|---|---|
| Weight · LOCAL_PREF | 같아야 함 | 같아야 함 |
| AS_PATH 길이 | 같아야 함 | 같아야 함 |
| AS_PATH 내용 | 같아야 함 (relax로 풀 수 있음) | 같아야 함 |
| ORIGIN · MED | 같아야 함 | 같아야 함 |
| next-hop까지 IGP 비용 | - | 같아야 함 |
| next-hop 주소 | 서로 달라야 함 | 서로 달라야 함 |

"BGP 최적 경로"는 여전히 하나입니다. multipath는 그 하나와 조건이 같은 경로를 라우팅 테이블에 함께 올리는 기능입니다. **피어에게 광고하는 것도 최적 경로 하나뿐입니다.**

### 1-3. 패킷이 아니라 흐름을 나눈다

장비는 보통 출발지 · 목적지 IP와 포트를 섞은 해시값으로 길을 고릅니다. 같은 연결의 패킷은 늘 같은 길로 가야 순서가 안 뒤바뀌기 때문입니다.

그래서 연결 하나가 회선 두 개를 합친 속도를 낼 수는 없습니다. 백업처럼 큰 연결 몇 개뿐인 환경에서는 한쪽만 꽉 차기도 합니다. 회선이 반반으로 안 나뉜다고 고장은 아닙니다.

## 2. 출력으로 보기

### 2-1. 방화벽: eBGP 두 피어

ASA 방화벽(AS 65013) 한 대가 라우터 두 대(AS 65012)에서 같은 서버 대역을 배웁니다.

```text
router bgp 65013
 address-family ipv4 unicast
  neighbor 192.168.20.3 remote-as 65012
  neighbor 192.168.20.4 remote-as 65012
  maximum-paths 2
```

```text
B        10.2.210.0 255.255.255.0 [20/0] via 192.168.20.4, 5d05h
                                  [20/0] via 192.168.20.3, 5d05h
B        10.3.30.0 255.255.255.0 [20/0] via 192.168.30.4, 5d05h
                                 [20/0] via 192.168.30.3, 5d05h
```

목적지마다 next-hop이 두 줄입니다. 요약 출력의 숫자도 이것과 맞습니다.

```text
3 network entries using 600 bytes of memory
5 path entries using 400 bytes of memory
2 multipath network entries and 4 multipath paths
```

| 숫자 | 뜻 |
|---|---|
| 네트워크 3개 | 서버 대역 2개 + 피어에게 주는 기본 경로 1개 |
| 경로 5개 | 2 × 2 + 1 |
| multipath 네트워크 2개, 경로 4개 | 둘 다 두 길로 나뉨 |

**`multipath` 줄이 있는지**가 확인 포인트입니다. 설정했는데 이 줄이 없으면 조건 중 하나가 다릅니다.

### 2-2. DCI: 전송 장비 두 대

서울 보더 게이트웨이(AS 65001)가 DCI 라우터 두 대(AS 65100)를 거쳐 부산의 주소를 배웁니다. NX-OS 출력입니다.

```text
172.17.2.200/32, ubest/mbest: 2/0
    *via 172.19.0.1, [20/0], 21:25:10, bgp-65001, external, tag 65100
    *via 172.19.0.3, [20/0], 1w0d, bgp-65001, external, tag 65100
```

`ubest/mbest: 2/0`은 유니캐스트 최적 경로가 두 개라는 뜻입니다.

시간이 다른 것이 재미있습니다. 아래쪽은 1주째인데 위쪽은 21시간 전에 다시 생겼습니다. 21시간 전에 한쪽 경로가 사라졌다가 돌아왔고, 그사이 다른 쪽은 계속 살아 있었습니다. 분산은 속도만이 아니라 **장애 때 이미 쓰던 길이 남아 있다**는 점에서도 값집니다.

부산까지의 전체 모습은 이렇습니다.

```text
BGP router identifier 172.16.1.61, local AS number 65001
6 network entries and 9 paths using 1944 bytes of memory

Neighbor        V    AS    MsgRcvd    MsgSent   TblVer  InQ OutQ Up/Down  State/PfxRcd
172.19.0.1      4 65100      17129      15583       52    0    0     1w0d 3
172.19.0.3      4 65100      17152      15582       52    0    0     1w0d 3
```

내가 만든 3개에 상대 것 3개 × 2경로를 더하면 9경로입니다.

### 2-3. EVPN 리프: 나뉜 것처럼 보이지만

부산 리프(Arista EOS)의 표에는 `Ec`와 `ec`가 붙어 있습니다.

```text
Route status codes: * - valid, > - active, S - Stale, E - ECMP head, e - ECMP
                    c - Contributing to ECMP, % - Pending BGP convergence

 * >Ec    RD: 2:10310 mac-ip 0050.7966.680b
                                 172.17.2.200          2000    100     0       65001 i Or-ID: 172.16.2.61 C-LST: 172.16.2.21
 *  ec    RD: 2:10310 mac-ip 0050.7966.680b
                                 172.17.2.200          2000    100     0       65001 i Or-ID: 172.16.2.61 C-LST: 172.16.2.22
```

ECMP라고 나오지만 **next-hop이 둘 다 172.17.2.200**입니다. 스파인 두 대가 같은 경로를 각각 반사했을 뿐입니다. 진짜 분산은 아래층에서 일어납니다.

```text
 O        172.17.2.200/32 [110/51] via 172.18.2.0, Ethernet1
                                   via 172.18.2.10, Ethernet2
```

next-hop 하나로 가는 길을 OSPF가 둘로 나눕니다. 그림의 셋째 모습입니다. [7편]({% post_url 2026-12-30-super-spine-ecmp %})의 ECMP도 여기에 해당합니다.

## 3. 조건이 안 맞을 때

### 3-1. 피어 AS가 다르다: multipath-relax

AS_PATH가 `65101 65200`과 `65102 65200`이면 길이는 같아도 내용이 달라 나뉘지 않습니다. 통신사 두 곳에 이어졌거나, 장비마다 ASN을 다르게 준 데이터센터에서 늘 만나는 상황입니다.

| 장비 | 명령 |
|---|---|
| IOS · IOS-XE | `bgp bestpath as-path multipath-relax` |
| NX-OS | `bestpath as-path multipath-relax` |
| EOS | 기본으로 길이만 봄. `bgp bestpath as-path multipath-relax` |

데이터센터에서 eBGP를 언더레이로 쓰면 거의 필수입니다. [33편]({% post_url 2027-01-02-bgp-dc-underlay %})에서 다시 나옵니다.

### 3-2. 회선 속도가 다르다: UCMP

10G와 1G를 반반으로 나누면 1G가 먼저 찹니다. 그래서 회선 속도 비율대로 나누는 것이 UCMP(Unequal Cost Multipath)입니다. 링크 속도를 확장 community에 담아 비율을 정합니다. 설정 예시입니다.

```text
router bgp 65001
 address-family ipv4
  bgp dmzlink-bw
  neighbor 192.0.2.1 dmzlink-bw
  neighbor 198.51.100.1 dmzlink-bw
  neighbor 10.0.0.2 send-community extended
  maximum-paths 2
  maximum-paths ibgp 2
```

경계 라우터가 eBGP 링크의 속도를 경로에 붙이고, 안쪽 라우터가 그 비율로 나눕니다. 이 방법은 출구로 나가는 트래픽에만 듣습니다.

데이터센터에서는 같은 값을 "내 뒤에 살아 있는 서버 수"처럼 쓰기도 합니다. RFC 7938 6.3이 말하는 가중 ECMP입니다.

### 3-3. RR이 경로를 숨긴다: Add-Path

![기본 RR과 Add-Path의 차이](/assets/img/bgp/add-path.svg)

RR은 최적 경로 하나만 반사합니다. 출구가 둘이어도 클라이언트는 하나만 압니다. 클라이언트에서 `maximum-paths ibgp`를 아무리 올려도 나눌 상대가 없습니다.

이유는 BGP의 기본 규칙에 있습니다. 같은 프리픽스를 다시 보내면 앞의 것을 **덮어씁니다.** 두 개를 보낼 방법 자체가 없었습니다. Add-Path(RFC 7911)는 NLRI 앞에 4바이트 번호(Path ID)를 붙여 이 문제를 풉니다.

설정 예시입니다.

```text
! RR
router bgp 65001
 address-family ipv4
  bgp additional-paths select all
  bgp additional-paths send receive
  neighbor 10.0.0.11 advertise additional-paths all

! 클라이언트
router bgp 65001
 address-family ipv4
  bgp additional-paths receive
  maximum-paths ibgp 2
```

양쪽이 세션을 맺을 때 Capability 69로 합의해야 하므로 **켜는 순간 세션이 한 번 끊깁니다.** 메모리도 경로 수만큼 더 씁니다.

Add-Path 없이 푸는 방법도 있습니다.

| 방법 | 어떻게 | 맞는 곳 |
|---|---|---|
| RR 두 대가 서로 다른 최적 경로를 고르게 함 | RR을 출구마다 가까이 둠 | 작은 망 |
| 출구 주소를 하나로 | 두 출구가 같은 루프백(anycast)을 next-hop으로 | EVPN의 VTEP, 보더 게이트웨이 VIP |
| RD를 장비마다 다르게 | 같은 프리픽스도 다른 경로로 취급 | L3VPN, EVPN |

셋째는 VPN에서 가장 흔히 쓰는 방법입니다. RD가 다르면 RR 입장에서 서로 다른 목적지라 둘 다 넘깁니다. 부산 리프가 기본 경로를 Border Leaf 두 대로 나누는 출력이 그 결과입니다.

```text
VRF: TN-WEB
 B I      0.0.0.0/0 [200/0] via VTEP 172.17.2.52 VNI 50201 router-mac 50:f3:c3:c5:a9:88 local-interface Vxlan1
                            via VTEP 172.17.2.51 VNI 50201 router-mac 50:ae:c6:c3:c5:e1 local-interface Vxlan1
```

2-3과 달리 VTEP 주소가 서로 다릅니다. 진짜 출구 두 개로 나뉜 것입니다. 과정은 [34편]({% post_url 2027-01-02-bgp-to-evpn %})에서 봅니다.

### 3-4. 들어오는 트래픽

`maximum-paths`는 **나가는 길만** 나눕니다. 들어오는 쪽은 상대가 나눕니다. 대역을 쪼개 광고하거나 community로 부탁합니다. [27편]({% post_url 2027-01-02-bgp-traffic-engineering %})의 3장입니다.

## 4. 설계 판단

| 상황 | 방법 |
|---|---|
| 같은 상대와 회선 여러 개 | 루프백으로 세션 하나를 맺고 정적 경로를 여러 개 두거나, 회선마다 세션 + `maximum-paths` |
| 상대 라우터 두 대 | `maximum-paths 2` |
| 통신사 두 곳 | multipath-relax. 다만 방화벽과 NAT 위치를 먼저 확인 |
| 리프-스파인 eBGP | `maximum-paths`를 스파인 수 이상, multipath-relax |
| RR이 있는 망 | Add-Path 또는 출구 주소를 하나로 |

방화벽이나 NAT를 지나는 구간은 조심합니다. 나간 길과 돌아온 길이 다른 장비를 지나면 연결이 끊깁니다. 위의 ASA 예에서 나뉘는 곳은 **방화벽 한 대의 뒤쪽**이라 어느 길로 와도 같은 방화벽을 지납니다.

## 5. 확인 순서

> `< >` 안은 내 환경에 맞는 값으로 바꿔 넣습니다. 예: `<목적지>` → `8.8.8.8` (경로를 확인할 주소)

1. `show ip route <목적지>`에 next-hop이 몇 개인지 본다.
2. 하나뿐이면 `show ip bgp <목적지>`에서 경로가 몇 개 도착했는지 본다. 하나면 상대나 RR이 안 준 것이다.
3. 두 개가 왔는데 하나만 쓰면 `multipath` 표시가 있는지 보고, 1-2 표의 값을 차례로 비교한다.
4. 실제로 나뉘는지는 링크 사용량으로 본다. `show ip cef exact-route <출발지> <목적지>`로 한 흐름의 길도 볼 수 있다.

## 확인 문제

<details markdown="1">
<summary>1. `maximum-paths 4`를 넣었는데 한 길만 씁니다. 두 경로의 Path는 `100 300`과 `200 300`입니다. 왜인가요?</summary>

AS_PATH 내용이 다르기 때문입니다. 길이가 같으니 multipath-relax를 켜면 나뉩니다.
</details>

<details markdown="1">
<summary>2. 두 경로로 나눠 쓰는 라우터가 다음 피어에게 광고하는 경로는 몇 개인가요?</summary>

하나입니다. 최적 경로만 광고합니다. Add-Path를 합의한 피어에게는 여러 개를 보낼 수 있습니다.
</details>

<details markdown="1">
<summary>3. 10G 회선 두 개로 분산했는데 대용량 백업 하나가 10G를 못 넘습니다. 설정이 틀렸나요?</summary>

아닙니다. 흐름 단위로 나누므로 연결 하나는 한 회선만 씁니다.
</details>

<details markdown="1">
<summary>4. EVPN 표에 `Ec`와 `ec`가 보입니다. VTEP 두 대로 나뉘고 있다고 말할 수 있나요?</summary>

next-hop을 봐야 압니다. next-hop이 같으면 RR 두 대에게서 같은 경로를 받은 것이고, 분산은 언더레이가 합니다.
</details>

## 참고 문서

- [RFC 7911 — Add-Path](https://www.rfc-editor.org/rfc/rfc7911) (2 경로 구분, 3 NLRI 형식)
- [RFC 7938 — 대규모 데이터센터의 BGP](https://www.rfc-editor.org/rfc/rfc7938) (6 ECMP)
- [RFC 4271 — BGP-4](https://www.rfc-editor.org/rfc/rfc4271) (9.1.2 경로 선택)
