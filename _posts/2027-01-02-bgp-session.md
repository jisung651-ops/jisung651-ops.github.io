---
date: 2027-01-02 00:22:00 +0900
order: 22
part: BGP
title: "22. BGP 세션이 맺어지기까지: 상태 여섯 개와 OPEN 57바이트"
description: "Idle에서 Established까지 상태가 바뀌는 과정을 debug 로그로 따라가고, OPEN 메시지를 한 바이트씩 풀어 봅니다. 출발지 주소, AS 번호, 도달성 때문에 세션이 안 맺어지는 경우도 정리합니다."
tags: [BGP, FSM, OPEN, NOTIFICATION, 트러블슈팅]
---

BGP 장애의 절반은 "피어가 안 올라온다"입니다. 이때 `show ip bgp summary`에 찍힌 상태 이름만 읽을 줄 알아도 볼 곳이 크게 줄어듭니다. 이 글은 debug 로그 세 개로 세션이 맺어지는 과정을 따라갑니다.

<div class="callout" markdown="1">
**이 글에서 알게 되는 것**

- Idle · Connect · Active · OpenSent · OpenConfirm · Established는 각각 무엇을 기다리는 상태인가
- OPEN 메시지에는 무엇이 들어 있고, 무엇이 다르면 거절당하나
- Connection refused, no route to peer, bad OPEN은 어디를 고쳐야 하나
</div>

## 1. 동작 원리

### 1-1. 상태 여섯 개

![BGP 상태 여섯 개](/assets/img/bgp/fsm.svg)

| 상태 | 하는 일 | 여기서 멈추면 볼 곳 |
|---|---|---|
| Idle | 쉬는 중. 시작하거나 다시 시도할 때를 기다림 | 피어 주소로 가는 경로, `shutdown` 여부 |
| Connect | TCP 연결이 끝나기를 기다림 | 방화벽, TCP 179 |
| Active | TCP 연결이 실패해 다시 시도함 | 상대 설정, 출발지 주소, MD5 |
| OpenSent | OPEN을 보내고 상대 OPEN을 기다림 | ASN, 버전, 라우터 ID |
| OpenConfirm | OPEN을 받아들이고 KEEPALIVE를 기다림 | 거의 머물지 않음 |
| Established | 경로를 주고받음 | 여기서부터는 정책 문제 |

이름 때문에 **Active를 "잘 되고 있다"로 오해하기 쉽습니다.** 반대입니다. TCP가 안 맺어져 계속 두드리는 중입니다.

`show ip bgp summary`의 마지막 칸이 `State/PfxRcd`입니다. 글자가 나오면 아직 안 맺어진 것이고, 숫자가 나오면 맺어진 것입니다. `0`도 정상입니다. 받은 경로가 없을 뿐입니다.

### 1-2. 성공한 로그 읽기

R1(1.1.1.1)과 R2(2.2.2.2)가 iBGP를 맺는 순간입니다. 핵심 줄만 남겼습니다.

```text
*Sep 5 04:58:54.175: BGP: 2.2.2.2 active went from Idle to Active
*Sep 5 04:58:54.175: BGP: 2.2.2.2 open active, local address 1.1.1.1
*Sep 5 04:58:54.177: BGP: 2.2.2.2 active went from Active to OpenSent
*Sep 5 04:58:54.177: BGP: 2.2.2.2 active sending OPEN, version 4, my as: 10, holdtime 180 seconds, ID 1010101
*Sep 5 04:58:54.190: BGP: 2.2.2.2 active rcv OPEN, version 4, holdtime 180 seconds
*Sep 5 04:58:54.190: BGP: 2.2.2.2 active went from OpenSent to OpenConfirm
*Sep 5 04:58:54.191: BGP: 2.2.2.2 active went from OpenConfirm to Established
*Sep 5 04:58:54.191: %BGP-5-ADJCHANGE: neighbor 2.2.2.2 Up
```

시작부터 끝까지 0.016초입니다. 조건만 맞으면 BGP 세션은 순식간에 맺어집니다. 몇 분씩 걸린다면 느린 게 아니라 실패를 되풀이하는 것입니다.

줄마다 붙은 `active`는 상태 이름이 아니라 **TCP를 내가 걸었다**는 뜻입니다. 상대가 걸어 온 쪽은 `passive`로 나오고, 길도 조금 다릅니다.

```text
*Sep 5 05:02:10.055: BGP: 10.10.10.10 passive open to 10.10.10.20
*Sep 5 05:02:10.055: BGP: 10.10.10.10 passive went from Idle to Connect
*Sep 5 05:02:10.060: BGP: 10.10.10.10 passive went from Connect to OpenSent
*Sep 5 05:02:10.060: BGP: 10.10.10.10 passive went from OpenSent to OpenConfirm
*Sep 5 05:02:10.061: BGP: 10.10.10.10 passive went from OpenConfirm to Established
```

양쪽이 동시에 걸면 TCP 연결이 두 개 생깁니다. 이때는 라우터 ID가 큰 쪽이 건 연결만 남기고 나머지를 닫습니다(RFC 4271 6.8).

### 1-3. OPEN 메시지 57바이트

R3에 상대 ASN을 틀리게 넣었더니, IOS가 문제가 된 메시지를 통째로 로그에 남겼습니다.

```text
%BGP-4-MSGDUMP: unsupported or mal-formatted message received from 10.10.10.10:
FFFF FFFF FFFF FFFF FFFF FFFF FFFF FFFF 0039 0104 000A 00B4 0202 0202 1C02 0601
0400 0100 0102 0280 0002 0202 0002 0246 0002 0641 0400 0000 0A
```

![OPEN 메시지 바이트 풀기](/assets/img/bgp/open-bytes.svg)

| 바이트 | 값 | 뜻 |
|---|---|---|
| `FF` × 16 | 모두 1 | Marker. 메시지 시작 표시 |
| `0039` | 57 | 전체 길이 (헤더 19 + 내용 38) |
| `01` | 1 | 종류 = OPEN |
| `04` | 4 | BGP 버전 |
| `000A` | 10 | 보낸 쪽 ASN |
| `00B4` | 180 | Hold Time 제안 |
| `02020202` | 2.2.2.2 | 라우터 ID |
| `1C` | 28 | 뒤따르는 옵션 길이 |
| `02 06 01 04 0001 00 01` | Capability 1 | AFI 1 / SAFI 1, 즉 IPv4 유니캐스트 |
| `02 02 80 00` | Capability 128 | Route Refresh (옛 코드) |
| `02 02 02 00` | Capability 2 | Route Refresh |
| `02 02 46 00` | Capability 70 | Enhanced Route Refresh |
| `02 06 41 04 0000000A` | Capability 65 | 4바이트 ASN, 값은 10 |

로그의 `length (excl. header) 38`과도 맞습니다. 57에서 공통 헤더 19를 뺀 값입니다.

Capability는 "나는 이런 것도 할 줄 안다"는 목록입니다. 양쪽이 모두 가진 기능만 씁니다. EVPN을 쓰려면 여기에 AFI 25 / SAFI 70이 더 들어갑니다. [31편]({% post_url 2027-01-02-mp-bgp %})에서 이어집니다.

### 1-4. 메시지 다섯 가지

| 종류 | 이름 | 쓰는 때 | 크기 |
|---|---|---|---|
| 1 | OPEN | TCP가 맺어진 직후 한 번 | 29바이트 이상 |
| 2 | UPDATE | 경로를 알리거나 거둘 때 | 23바이트 이상 |
| 3 | NOTIFICATION | 오류를 알리고 끊을 때 | 21바이트 이상 |
| 4 | KEEPALIVE | OPEN에 대한 승낙, 이후 주기적으로 | 19바이트 (헤더만) |
| 5 | ROUTE-REFRESH | 경로를 다시 보내 달라고 할 때 | 23바이트 (RFC 2918) |

### 1-5. Hold Time은 작은 쪽으로 맞춘다

양쪽이 제안한 값 가운데 **작은 값**을 씁니다. Cisco 기본값은 Keepalive 60초, Hold 180초입니다. RFC 4271은 90초를 제안합니다.

실제 예가 있습니다. 부산 외부망의 ASA는 `timers bgp 5 15`이고, 피어 라우터는 타이머를 따로 넣지 않았습니다. 그러면 Hold Time은 15초로 맞춰집니다. 메시지 수가 이를 보여 줍니다.

```text
Neighbor        V           AS MsgRcvd MsgSent   TblVer  InQ OutQ Up/Down  State/PfxRcd
192.168.20.1    4        65013   88080   88112       81    0    0 5d05h           1
```

5일 5시간은 약 45만 초입니다. 5초마다 하나면 9만 개쯤이고, 실제로 8만 8천 개를 받았습니다. 타이머를 따로 안 넣은 쪽도 짧은 주기를 따라간 것입니다.

## 2. 안 맺어지는 경우

### 2-1. Connection refused: 출발지 주소가 다르다

R1이 2.2.2.2를 피어로 지정했지만 출발지를 정하지 않은 상태입니다.

```text
*Sep 5 04:58:46.994: BGP: 2.2.2.2 open active, local address 10.1.1.1
*Sep 5 04:58:46.996: BGP: 2.2.2.2 open failed: Connection refused by remote host
*Sep 5 04:58:46.996: BGP: 2.2.2.2 Active open failed - tcb is not available, open active delayed 7168ms (35000ms max, 60% jitter)
```

답은 첫 줄의 `local address 10.1.1.1`에 있습니다. R2는 피어를 1.1.1.1로 알고 있는데, 10.1.1.1이 두드리니 모르는 상대라며 거절했습니다. 고치는 명령은 한 줄입니다.

```text
R1(config-router)#nei 2.2.2.2 up lo0
*Sep 5 04:58:54.175: BGP: 2.2.2.2 open active, local address 1.1.1.1
```

주소가 1.1.1.1로 바뀌자마자 올라왔습니다. 루프백으로 맺을 때 `update-source`가 꼭 필요한 이유입니다.

### 2-2. no route to peer: 피어에게 갈 길이 없다

루프백끼리 맺으면서 IGP를 안 켠 경우입니다.

```text
R3#sh ip bgp sum
Neighbor        V           AS MsgRcvd MsgSent   TblVer  InQ OutQ Up/Down  State/PfxRcd
4.4.4.4         4            2       0       0        1    0    0 never    Idle

*Aug 25 02:47:10.463: BGP: 4.4.4.4 Active open failed - no route to peer, open active delayed 14336ms (35000ms max, 60% jitter)
```

보낸 메시지도 받은 메시지도 0이고 상태는 `Idle`입니다. TCP를 걸어 볼 길조차 없습니다. OSPF로 루프백을 서로 알리면 풀립니다.

```text
R3#sh ip route ospf
      4.0.0.0/32 is subnetted, 1 subnets
O        4.4.4.4 [110/11] via 10.1.34.4, 00:13:41, Ethernet0/0

*Feb 27 03:12:37.833: %BGP-5-ADJCHANGE: neighbor 4.4.4.4 Up
```

### 2-3. bad OPEN: ASN이 다르다

AS 10인 상대를 `remote-as 20`으로 넣은 경우입니다.

```text
*Sep 5 05:01:41.348: BGP: 10.10.10.10 passive bad OPEN, remote AS is 10, expected 20
*Sep 5 05:01:41.348: %BGP-3-NOTIFICATION: sent to neighbor 10.10.10.10 passive 2/2 (peer in wrong AS) 2 bytes 000A
*Sep 5 05:01:45.895: %BGP-5-NBR_RESET: Neighbor 10.10.10.10 passive reset (BGP Notification sent)
```

`2/2`는 오류 코드 2(OPEN 오류), 하위 코드 2(상대 AS 틀림)입니다. 뒤의 `000A`는 문제가 된 값, 즉 10입니다. **NOTIFICATION을 보낸 쪽 설정이 틀렸을 수도, 받은 쪽이 틀렸을 수도 있습니다.** 여기서는 보낸 R3의 설정이 틀렸습니다.

### 2-4. NOTIFICATION 코드 표

| 코드 | 뜻 | 흔한 원인 |
|---|---|---|
| 1 | 헤더 오류 | 깨진 메시지 |
| 2 | OPEN 오류 | 2/2 ASN 틀림, 2/3 라우터 ID 문제, 2/6 Hold Time 거절 |
| 3 | UPDATE 오류 | 속성 형식 문제. 요즘은 세션을 안 끊고 그 경로만 철회로 처리하는 경우가 많음 (RFC 7606) |
| 4 | Hold Timer 만료 | KEEPALIVE가 끊김 |
| 5 | FSM(상태 머신) 오류 | 상태에 맞지 않는 메시지 |
| 6 | Cease | 6/1 최대 경로 수 초과, 6/2 관리자가 내림, 6/4 관리자 초기화 (RFC 4486) |

### 2-5. eBGP를 루프백으로 맺을 때

eBGP는 피어가 바로 옆에 있다고 가정합니다. IOS는 피어 주소가 직접 연결된 서브넷에 없으면 TCP를 시도하지도 않습니다. 푸는 방법이 둘입니다.

> `< >` 안은 내 환경에 맞는 값으로 바꿔 넣습니다. 예: `<피어 IP>` → `10.0.0.2` (상대 라우터의 BGP 주소)

| 명령 | 하는 일 | 맞는 곳 |
|---|---|---|
| `neighbor <피어 IP> ebgp-multihop 2` | TTL을 2로 올리고 직접 연결 검사도 끔 | 라우터를 하나 이상 건너야 할 때 |
| `neighbor <피어 IP> disable-connected-check` | TTL 1은 그대로, 검사만 끔 | 바로 옆 장비와 루프백으로 맺을 때 |

바로 옆 장비의 루프백은 한 홉 더 먼 곳이 아닙니다. 패킷이 그 장비에 도착하면 끝입니다. 그래서 TTL 1로도 되고, 막고 있던 것은 검사뿐입니다. 멀티홉을 쓴 실습에서는 이렇게 보입니다.

```text
R2#sh ip bgp nei 3.3.3.3
  Connection is ECN Disabled, Mininum incoming TTL 0, Outgoing TTL 2
    External BGP neighbor may be up to 2 hops away.
```

## 3. 세션을 지키는 방법

| 방법 | 막는 것 | 근거 |
|---|---|---|
| TCP MD5 | 비밀번호를 모르는 상대. 오래된 방식이지만 널리 지원 | RFC 2385 |
| TCP-AO | MD5를 대신함. 키 교체가 쉬움 | RFC 5925 |
| GTSM (`ttl-security`) | 멀리서 보낸 가짜 패킷. TTL 255로 보내고 254 이상만 받음 | RFC 5082 |
| ACL / CoPP | 피어가 아닌 곳에서 오는 TCP 179 | 장비 기능 |

MD5가 안 맞으면 상대는 아무 답도 하지 않습니다. 로그에 `Connection refused`가 아니라 시간 초과로 보이는 것이 구별점입니다. `ttl-security`와 `ebgp-multihop`은 한 피어에 함께 쓸 수 없습니다.

## 4. 확인 순서

1. `show ip bgp summary`로 상태를 본다. 숫자면 이 글은 끝, 글자면 다음.
2. `show ip route <피어 IP>`로 길이 있는지 본다.
3. `ping <피어 IP> source <내 출발지>`. 출발지를 꼭 붙인다.
4. `telnet <피어 IP> 179 /source-interface lo0`으로 TCP를 본다.
5. 양쪽의 `neighbor` 주소와 `remote-as`가 거울처럼 맞는지 본다.
6. 그래도 모르면 `debug ip bgp <피어 IP>`를 짧게 켠다.

## 확인 문제

<details markdown="1">
<summary>1. 상태가 Active로 몇 분째 그대로입니다. 경로를 볼까요, ASN을 볼까요?</summary>

TCP부터 봅니다. Active는 TCP 연결이 실패해 다시 시도하는 상태입니다. ASN 비교는 TCP가 맺어지고 OPEN을 받은 뒤에 합니다.
</details>

<details markdown="1">
<summary>2. 한쪽 Hold Time이 180초, 다른 쪽이 15초입니다. 실제 값과 Keepalive 주기는?</summary>

Hold Time은 작은 쪽인 15초입니다. Keepalive는 보통 그 3분의 1인 5초가 됩니다.
</details>

<details markdown="1">
<summary>3. OPEN의 ASN 칸에 23456이 들어 있습니다. 무슨 뜻인가요?</summary>

보낸 쪽이 4바이트 ASN을 씁니다. 2바이트 칸에 안 들어가니 대신 쓰는 번호(AS_TRANS)를 넣고, 진짜 값은 Capability 65에 넣습니다.
</details>

## 참고 문서

- [RFC 4271 — BGP-4](https://www.rfc-editor.org/rfc/rfc4271) (4 메시지 형식, 6 오류 처리, 8 FSM)
- [RFC 5492 — Capabilities Advertisement](https://www.rfc-editor.org/rfc/rfc5492)
- [RFC 4486 — Cease 하위 코드](https://www.rfc-editor.org/rfc/rfc4486)
- [RFC 5082 — GTSM](https://www.rfc-editor.org/rfc/rfc5082)
- [RFC 2385 — TCP MD5](https://www.rfc-editor.org/rfc/rfc2385) · [RFC 5925 — TCP-AO](https://www.rfc-editor.org/rfc/rfc5925)
- [RFC 7606 — UPDATE 오류 처리 개정](https://www.rfc-editor.org/rfc/rfc7606)
