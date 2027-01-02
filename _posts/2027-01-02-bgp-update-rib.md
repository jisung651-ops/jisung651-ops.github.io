---
date: 2027-01-02 00:23:00 +0900
order: 23
part: BGP
title: "23. BGP UPDATE와 테이블 세 개: 경로는 어떻게 들어오고 나가나"
description: "UPDATE 메시지의 구조, Adj-RIB-In · Loc-RIB · Adj-RIB-Out, network 명령이 경로를 못 찾는 이유, Null0 요약과 기본 경로 광고, RIB-failure 읽는 법."
tags: [BGP, UPDATE, RIB, network, 요약]
---

세션이 맺어졌는데 경로가 안 보입니다. 받은 표에는 있는데 라우팅 테이블에는 없습니다. 이런 일은 BGP 경로가 **여러 표를 차례로 거치기** 때문에 생깁니다. 어느 표까지 왔는지 알면 원인도 좁혀집니다.

<div class="callout" markdown="1">
**이 글에서 알게 되는 것**

- UPDATE 한 통에는 무엇이 들어가나
- 경로는 어떤 표를 거쳐 라우팅 테이블까지 가나
- `network` 명령이 조용히 실패하는 이유는 무엇인가
- `*`, `>`, `i`, `r`은 무슨 뜻인가
</div>

## 1. 동작 원리

### 1-1. UPDATE의 세 부분

| 부분 | 내용 |
|---|---|
| Withdrawn Routes | 이제 못 가는 목적지 목록 |
| Path Attributes | 아래 목적지 전부에 똑같이 붙는 속성 |
| NLRI | 갈 수 있는 목적지 목록 (길이 + 프리픽스) |

UPDATE 한 통에는 **속성이 한 벌만** 들어갑니다. 속성이 같은 목적지 100개는 한 통에 묶이고, 속성이 다르면 통을 나눕니다. 정책을 잘게 쪼갤수록 UPDATE 수가 늘어나는 이유입니다.

OSPF처럼 30분마다 다시 보내지 않습니다. 처음에 한 번 다 보내고, 그 뒤로는 바뀐 것만 보냅니다. TCP가 도착을 보장하니 가능한 방식입니다.

메시지 크기는 4,096바이트까지이고, 양쪽이 합의하면 65,535바이트까지 늘어납니다(RFC 8654).

### 1-2. 표 세 개

![BGP 경로가 거치는 표](/assets/img/bgp/ribs.svg)

> `< >` 안은 내 환경에 맞는 값으로 바꿔 넣습니다. 예: `<피어 IP>` → `10.0.0.2` (상대 라우터의 BGP 주소)

| 표 | 내용 | 보는 명령 (IOS) |
|---|---|---|
| Adj-RIB-In | 피어가 준 그대로 | `show ip bgp neighbors <피어 IP> received-routes` (soft-reconfiguration inbound 필요) |
| Loc-RIB | 입구 정책을 거쳐 고른 최적 경로 | `show ip bgp` (IOS는 떨어진 후보까지 함께 보여 주고, 최적에 `>`를 붙임) |
| Adj-RIB-Out | 출구 정책을 거쳐 피어에게 보낸 것 | `show ip bgp neighbors <피어 IP> advertised-routes` |

여기에 장비 전체가 쓰는 라우팅 테이블(RIB)과 하드웨어 표(FIB)가 뒤에 있습니다. BGP에서 최적이어도 라우팅 테이블에서 다른 프로토콜에 질 수 있습니다.

### 1-3. 경로를 BGP에 넣는 방법

| 방법 | 동작 | Origin |
|---|---|---|
| `network` | 라우팅 테이블에 **똑같은 프리픽스**가 있으면 올림 | `i` |
| `redistribute` | 다른 프로토콜의 경로를 옮김 | `?` |
| `aggregate-address` | BGP 표의 더 작은 경로들을 묶음 | `i` (구성 경로에 따라 다름) |

OSPF의 `network`는 "이 범위에 든 인터페이스에서 OSPF를 켜라"이고, BGP의 `network`는 "라우팅 테이블에 있는 **바로 이 경로**를 BGP에 올려라"입니다. 이름만 같습니다.

## 2. 출력으로 보기

### 2-1. 마스크가 다르면 조용히 실패한다

R4에 루프백 11.11.11.11/**32**를 만들고 /**24**로 광고했습니다.

```text
router bgp 1
 network 11.11.11.0 mask 255.255.255.0
```

오류는 나지 않습니다. 대신 BGP 표에 아무것도 없고, 피어 R1도 모릅니다.

```text
R1#sh ip route 11.11.11.0
% Network not in table
```

라우팅 테이블에 있는 것은 `11.11.11.11/32`이지 `11.11.11.0/24`가 아닙니다. 똑같이 맞추면 올라옵니다.

```text
router bgp 1
 no network 11.11.11.0 mask 255.255.255.0
 network 11.11.11.11 mask 255.255.255.255

R1#sh ip bgp
      Network          Next Hop            Metric LocPrf Weight Path
 *>  11.11.11.11/32   10.1.14.4                0             0 1 i
```

### 2-2. 여덟 개를 하나로: Null0 요약

172.116.8.0/24부터 172.116.15.0/24까지 여덟 개를 따로 광고하면 상대 표도 여덟 줄입니다.

```text
R1#sh ip route bgp
      172.116.0.0/24 is subnetted, 8 subnets
B        172.116.8.0 [20/0] via 10.1.14.4, 00:02:15
B        172.116.9.0 [20/0] via 10.1.14.4, 00:01:44
B        172.116.10.0 [20/0] via 10.1.14.4, 00:01:44
B        172.116.11.0 [20/0] via 10.1.14.4, 00:01:44
B        172.116.12.0 [20/0] via 10.1.14.4, 00:01:44
B        172.116.13.0 [20/0] via 10.1.14.4, 00:01:44
B        172.116.14.0 [20/0] via 10.1.14.4, 00:01:44
B        172.116.15.0 [20/0] via 10.1.14.4, 00:01:44
```

`network 172.116.8.0 mask 255.255.248.0`만 넣으면 앞 절과 같은 이유로 실패합니다. 라우팅 테이블에 /21이 없기 때문입니다. 그래서 일부러 만들어 줍니다.

```text
R4(config)# ip route 172.116.8.0 255.255.248.0 null0

R4#sh ip route static
S        172.116.8.0/21 is directly connected, Null0

R4#sh ip bgp
      Network          Next Hop            Metric LocPrf Weight Path
 *>  172.116.8.0/21   0.0.0.0                  0         32768 i
```

상대 표는 한 줄이 됩니다.

```text
R1#sh ip route bgp
      172.116.0.0/21 is subnetted, 1 subnets
B        172.116.8.0 [20/0] via 10.1.14.4, 00:01:08
```

Null0은 버리는 곳인데 통신이 되는 이유는 R4에 더 긴 /24가 따로 있어서입니다. 실제 서브넷은 /24를 따라가고, 없는 주소만 Null0에서 버려집니다. 이 버림이 중요합니다. Null0이 없으면 안 쓰는 주소로 온 패킷이 기본 경로를 타고 되돌아가 두 라우터 사이를 맴돌 수 있습니다.

같은 일을 BGP 명령으로 하면 이렇습니다(설정 예시).

```text
router bgp 1
 aggregate-address 172.116.8.0 255.255.248.0 summary-only
```

| | `network` + Null0 | `aggregate-address` |
|---|---|---|
| 조건 | 정적 경로만 있으면 늘 광고 | BGP 표에 구성 경로가 하나라도 있어야 광고 |
| 안쪽이 다 죽으면 | 계속 광고 (트래픽을 빨아들여 버림) | 광고를 거둠 |
| 작은 경로 | 따로 막아야 함 | `summary-only`로 막음 |
| 표시 | 일반 경로 | ATOMIC_AGGREGATE, AGGREGATOR 속성이 붙음 |

`as-set` 옵션은 묶인 경로의 AS 목록을 남기는 기능인데, 경로 검증(RPKI)과 어울리지 않아 RFC 9774가 쓰지 말라고 정했습니다.

### 2-3. 기본 경로 광고

| 방법 | 대상 | 조건 |
|---|---|---|
| `network 0.0.0.0` | 모든 피어 | 라우팅 테이블에 0.0.0.0/0이 있어야 함 |
| `neighbor <피어 IP> default-originate` | 그 피어만 | 없어도 광고 |
| `default-information originate` + 재분배 | 모든 피어 | 재분배할 기본 경로가 있어야 함 |

R1에서 R2에게만 `default-originate`를 넣은 결과입니다. 같은 R1의 피어인 R5에는 기본 경로가 없습니다.

```text
R2#sh ip bgp
      Network          Next Hop            Metric LocPrf Weight Path
 *>i 0.0.0.0          1.1.1.1                  0    100      0 i
 *>i 4.4.4.4/32       1.1.1.1                  0    100      0 1 i

R5#sh ip bgp
      Network          Next Hop            Metric LocPrf Weight Path
 *>i 4.4.4.4/32       1.1.1.1                  0    100      0 1 i
```

`default-originate`는 편하지만 내 인터넷이 끊겨도 계속 기본 경로를 줍니다. 조건을 붙이려면 `route-map`으로 확인할 경로를 지정합니다.

### 2-4. 표시 읽기

```text
R2#sh ip bgp
Status codes: s suppressed, d damped, h history, * valid, > best, i - internal,
              r RIB-failure, S Stale, m multipath, b backup-path, ...
      Network          Next Hop            Metric LocPrf Weight Path
 r>i 1.1.1.1/32       1.1.1.1                  0    100      0 i
 * i 4.4.4.4/32       10.1.14.4                0    100      0 1 i
```

| 줄 | 읽는 법 |
|---|---|
| `r>i 1.1.1.1/32` | BGP에서는 최적(`>`)인데 라우팅 테이블에는 못 올라감(`r`) |
| `* i 4.4.4.4/32` | 올바른 형식으로 받았지만 최적이 아님. `>`가 없음 |

첫 줄은 장애가 아닙니다. 같은 목적지를 OSPF도 알고 있어서 AD 110인 OSPF가 200인 iBGP를 이긴 것입니다.

```text
O        1.1.1.1 [110/11] via 10.1.12.1, 00:42:42, Ethernet0/0
B        1.1.1.1 [200/0] via 1.1.1.1
```

IOS는 이런 경로도 기본적으로 피어에게 광고합니다. 싫다면 `bgp suppress-inactive`를 씁니다.

둘째 줄은 진짜 문제입니다. next-hop(다음 홉) 10.1.14.4로 가는 길을 R2가 모릅니다. 최적 경로 후보에서 빠지고, 라우팅 테이블에도 없고, 피어에게도 안 알립니다. 왜 이런 일이 생기는지가 다음 글의 주제입니다.

자기가 만든 경로는 Next Hop이 `0.0.0.0`, Weight가 `32768`입니다. 두 값만 봐도 내 경로인지 알 수 있습니다.

## 3. 정책을 바꾼 뒤 다시 적용하기

입구 정책을 바꿔도 이미 받은 경로에는 적용되지 않습니다. 다시 받아야 합니다.

| 방법 | 세션 | 부담 |
|---|---|---|
| `clear ip bgp *` | 끊김 | 모든 경로가 사라졌다 돌아옴. 운영 중에는 피함 |
| `clear ip bgp <피어 IP> soft in` | 유지 | 상대에게 경로를 다시 달라고 요청 (ROUTE-REFRESH) |
| `soft-reconfiguration inbound` | 유지 | 받은 원본을 통째로 저장. 메모리를 더 씀 |

요즘 장비는 거의 ROUTE-REFRESH를 지원합니다. R3가 요청을 받은 순간입니다.

```text
*Sep 5 05:04:14.186: BGP: 10.10.10.10 rcvd REFRESH_REQ for afi/safi: 1/1, refresh code is 0
*Sep 5 05:04:14.186: BGP: 10.10.10.10 sending REFRESH_REQ(5) for afi/safi: 1/1, refresh code is 1
*Sep 5 05:04:14.188: BGP: 10.10.10.10 sending REFRESH_REQ(5) for afi/safi: 1/1, refresh code is 2
```

코드 0이 요청, 1이 "다시 보내기 시작", 2가 "끝"입니다. 시작과 끝을 알려 주면 받는 쪽은 그사이에 다시 오지 않은 경로를 지울 수 있습니다. 양쪽이 Capability 70을 가졌을 때 쓰는 Enhanced Route Refresh(RFC 7313)입니다.

## 4. 자주 하는 실수

- **`network`에 클래스 기본 마스크를 기대함.** `mask`를 빼면 클래스 단위로 해석합니다. 늘 적습니다.
- **재분배로 편하게 넣음.** 내부 경로가 통째로 밖에 나갑니다. 꼭 `route-map`으로 걸러 넣습니다.
- **`r`을 장애로 봄.** 더 믿을 만한 경로가 이미 있다는 뜻일 뿐입니다.
- **정책만 바꾸고 `clear ... soft`를 안 함.** 바뀐 게 없어 보여 설정을 또 고치게 됩니다.

## 확인 문제

<details markdown="1">
<summary>1. 192.168.1.0/24와 192.168.2.0/24가 연결된 라우터에 `network 192.168.0.0 mask 255.255.0.0`을 넣었습니다. 무엇이 광고되나요?</summary>

아무것도 광고되지 않습니다. 라우팅 테이블에 192.168.0.0/16이 없습니다. OSPF였다면 두 인터페이스가 모두 포함됐을 것입니다.
</details>

<details markdown="1">
<summary>2. 요약을 `network` + Null0으로 했습니다. 안쪽 서브넷이 모두 죽으면 상대는 어떻게 되나요?</summary>

계속 이쪽으로 보냅니다. 정적 경로는 살아 있어 광고가 유지되고, 도착한 패킷은 Null0에서 버려집니다. `aggregate-address`라면 구성 경로가 모두 사라질 때 광고도 거둡니다.
</details>

<details markdown="1">
<summary>3. `* i`이고 `>`가 없는 경로 하나뿐입니다. 무엇부터 보나요?</summary>

next-hop으로 가는 길입니다. `show ip route <next-hop>`에서 못 찾으면 최적 경로 계산에서 빠집니다.
</details>

## 참고 문서

- [RFC 4271 — BGP-4](https://www.rfc-editor.org/rfc/rfc4271) (3.2 RIB, 4.3 UPDATE, 9.2.2.2 요약)
- [RFC 2918 — Route Refresh](https://www.rfc-editor.org/rfc/rfc2918) · [RFC 7313 — Enhanced Route Refresh](https://www.rfc-editor.org/rfc/rfc7313)
- [RFC 8654 — Extended Message](https://www.rfc-editor.org/rfc/rfc8654)
- [RFC 9774 — AS_SET 사용 중단](https://www.rfc-editor.org/rfc/rfc9774)
