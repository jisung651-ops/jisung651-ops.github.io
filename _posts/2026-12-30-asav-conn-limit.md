---
date: 2026-12-30 11:40:00 +0900
title: "방화벽 정책은 전부 허용인데 핑이 안 나갈 때: ASAv 연결 한도 사건"
description: "ACL · 경로 · NAT 가 모두 ALLOW 인데 통과 트래픽이 버려졌습니다. 원인은 관제 서버의 SNMP 연결이 무라이선스 ASAv 의 연결 한도 100 을 다 쓴 것. show conn 에 안 보이는 연결, packet-tracer 의 마지막 줄, clear conn 의 all 까지 실제 출력으로 따라갑니다"
tags: [ASA, Firewall, Troubleshooting, SNMP, Zabbix]
---

방화벽 문제를 볼 때 보통 ACL, 경로, NAT 순서로 의심합니다. 이번에는 셋 다 맞았는데 핑이 나가지 않았습니다. 원인은 정책이 아니라 **연결 테이블의 자리**였고, 그 자리를 차지한 것은 방화벽을 감시하던 관제 서버였습니다.

<div class="callout" markdown="1">
**이 글에서 알게 되는 것**

- 상태 기반 방화벽이 UDP 까지 "연결"로 세는 이유와, 그 연결 수에 한도가 있다는 것
- 장비 자신으로 가는 연결(to-the-box)과 지나가는 연결(through-the-box)의 차이
- `show conn`, `packet-tracer`, `show resource usage` 로 범인을 좁히는 순서
- `clear conn` 에 `all` 이 없으면 왜 아무것도 안 지워지는지
</div>

## 1. 배경: 갑자기 인터넷이 안 됨

12월 4일, 패킷을 구간별로 캡처하려고 Site A 호스트(10.3.30.11)에서 8.8.8.8 로 핑을 쳤습니다. 이 호스트는 패브릭을 지나 Site B 의 방화벽(ASAv 이중화, 이름 EXT-B-FW-1)에서 NAT 를 거쳐 인터넷으로 나갑니다. 며칠 전까지 되던 길입니다.

```text
DAEHAN-ELEC> ping 8.8.8.8 -c 5

8.8.8.8 icmp_seq=1 timeout
8.8.8.8 icmp_seq=2 timeout
8.8.8.8 icmp_seq=3 timeout
8.8.8.8 icmp_seq=4 timeout
```

이 방화벽은 실습에서 라이선스를 넣지 않은 ASAv 였습니다. 결론부터 말하면 그게 원인의 절반이었습니다.

## 2. 동작 원리

### 2-1. 상태 기반 방화벽은 UDP 도 연결로 센다

ASA 는 지나가는 트래픽마다 연결 항목(conn)을 만들고, 돌아오는 패킷은 그 항목을 보고 통과시킵니다. TCP 는 세션이 있으니 당연하지만, 세션 개념이 없는 UDP 와 ICMP 도 "출발지 · 목적지 · 포트" 묶음마다 항목을 만들고 일정 시간 쓰이지 않으면 지웁니다. 그래서 짧은 UDP 질의를 자주 보내는 프로그램은 연결 항목을 많이 만듭니다.

연결 항목은 메모리를 쓰므로 장비마다 최대치가 있습니다. 문제는 ASAv 의 경우 **라이선스가 없으면 그 최대치가 100** 이라는 점입니다. Cisco 문서는 무라이선스 ASAv 의 방화벽 연결을 100 개로, 처리량을 100 Kbps 로 제한한다고 적고 있습니다. 연결 테스트용이라는 뜻입니다.

### 2-2. 지나가는 연결과 장비로 가는 연결

연결 항목에는 두 종류가 있습니다.

| 종류 | 예 | `show conn` | `show conn all` |
|---|---|---|---|
| through-the-box | 호스트 → 인터넷 | 보임 | 보임 |
| to-the-box | 관제 서버 → 방화벽 관리 IP (SNMP), failover 감시 | **안 보임** | 보임 |

`show conn` 은 기본으로 지나가는 연결만 보여 줍니다. 그런데 연결 수 합계(`show conn count`, `show resource usage`)는 두 종류를 다 셉니다. 이번 사건에서 실제로 본 숫자는 이 차이 때문에 처음엔 앞뒤가 맞지 않았습니다.

![연결 테이블 한도 100 을 누가 쓰고 있었나](/assets/img/asa-conn/asa-conn-table.svg)

### 2-3. 한도에 걸리면 어디서 버려지나

새 연결을 만들어야 하는 패킷이 들어왔는데 자리가 없으면, ACL 을 통과하고 경로와 NAT 까지 정해진 뒤 **연결을 만드는 단계**에서 버려집니다. 그래서 정책만 보면 전부 허용으로 보입니다. `packet-tracer` 는 이 단계까지 따라가기 때문에 마지막 줄에서 이유를 보여 줍니다. packet-tracer 자체는 [앞 글]({% post_url 2026-12-30-asa-packet-tracer %})에서 다뤘습니다.

## 3. 실제로 따라간 순서

### 3-1. 연결이 몇 개인가

```text
EXT-B-FW-1/pri/act# show conn count
130 in use, 256 most used
```

130 개를 쓰고 있다는데, 정작 목록에는 아무것도 없었습니다. `show conn` 출력에서 TCP · UDP · ICMP 줄만 골라 봤더니 머리글뿐이었습니다.

```text
EXT-B-FW-1/pri/act# show conn
129 in use, 256 most used
```

합계는 129 인데 연결 줄이 하나도 없습니다. 지나가는 연결이 하나도 없다는 뜻입니다. 이때는 이 모순을 그냥 지나쳤습니다. 나중에 보니 이것이 가장 빠른 단서였습니다.

### 3-2. 처음 의심: 오래된 UDP 연결

UDP 연결을 지워 봤습니다.

```text
EXT-B-FW-1/pri/act# clear conn protocol udp
0 connection(s) deleted.
EXT-B-FW-1/pri/act# show conn count
127 in use, 256 most used
```

하나도 안 지워졌고 핑도 그대로였습니다. 그 사이 `show asp drop` 에는 `acl-drop` 이 9 로 보였는데, 이 카운터는 장비가 켜진 뒤 누적이라 지금 핑과 관계가 있는지는 알 수 없었습니다.

### 3-3. 방화벽 안에서 버려지는지

방화벽 안쪽과 바깥쪽에 캡처를 걸고 핑 3번을 보냈습니다.

```text
EXT-B-FW-1/pri/act# show capture CQI
3 packets captured
   1: 15:42:09.604796       802.1Q vlan#3930 P0 10.3.30.11 > 8.8.8.8: icmp: echo request
   2: 15:42:11.618544       802.1Q vlan#3930 P0 10.3.30.11 > 8.8.8.8: icmp: echo request
   3: 15:42:13.607207       802.1Q vlan#3930 P0 10.3.30.11 > 8.8.8.8: icmp: echo request
3 packets shown
EXT-B-FW-1/pri/act# show capture CQO
0 packet captured
```

안쪽(CQI)에는 3개가 들어왔고 바깥쪽(CQO)에는 0개입니다. 패브릭도 상위 회선도 아니고, **방화벽 안에서** 버려지고 있습니다.

### 3-4. packet-tracer 의 마지막 줄

```text
EXT-B-FW-1/pri/act# packet-tracer input in-elec icmp 10.3.30.11 8 0 8.8.8.8
Phase: 2
Type: ACCESS-LIST
Result: ALLOW
Phase: 3
Type: ROUTE-LOOKUP
Result: ALLOW
Phase: 5
Type: NAT
Result: ALLOW
Phase: 7
Type: IP-OPTIONS
Result: ALLOW
Result:
Action: drop
Drop-reason: (rm-conn-limit) RM connection limit reached
```

(일부. 단계별 Subtype · 추가 정보 줄은 뺐습니다.)

ACL, 경로, NAT 가 전부 ALLOW 인데 결과는 drop 입니다. 이유는 `rm-conn-limit`, 자원 관리자(Resource Manager)의 연결 한도입니다.

```text
EXT-B-FW-1/pri/act# show resource usage | i Conns|Xlates
Conns                        128         256        100           250 System
Xlates                         7          37        N/A             0 System
Conns [rate]                   0           5        N/A             0 System
```

열은 순서대로 지금 · 최대 · 한도 · 거부 횟수입니다. **한도 100 에 지금 128**, 이미 250 번 거부됐습니다.

### 3-5. 누가 128 개를 쓰나

`all` 을 붙여 장비로 가는 연결까지 보고, 출발지별로 셌습니다.

```text
 108 UDP mgmt 10.255.2.10
   2 IGRP STATELINK 192.168.22.2
   2 105 outside ...
   2 105 mgmt ...
   2 105 in-web ...
   2 105 in-elec ...
   2 105 FOLINK 192.168.21.2
   1 UDP mgmt 10.255.0.10
   1 TCP mgmt 10.255.0.10
```

(`show conn all` 출력을 첫 세 칸으로 묶어 센 것, 일부)

108 개가 관리 인터페이스로 들어오는 **관제 서버 10.255.2.10 의 UDP** 였습니다. 이 서버는 Site B 의 Zabbix 프록시로, 방화벽을 SNMP 로 폴링합니다. 나머지는 failover 링크, 그리고 이중화 두 대가 인터페이스마다 주고받는 감시 연결(프로토콜 105)입니다.

관찰: 폴링 한 번마다 새 출발지 포트를 쓰는지까지는 기록을 남기지 않았습니다. 다만 숫자로 보면 SNMP 질의가 연결 항목을 하나씩 만들고, 항목이 사라지기 전에 다음 질의가 계속 쌓였다고 보는 것이 맞습니다.

### 3-6. 지우는 데도 함정

관제 서버 주소로 지워 봤습니다.

```text
EXT-B-FW-1/pri/act# clear conn address 10.255.2.10
EXT-B-FW-1/pri/act# show resource usage | i ^Conns
Conns                        126         256        100           250 System
```

거의 그대로입니다. `clear conn` 도 `show conn` 처럼 기본으로는 지나가는 연결만 다룹니다. 장비로 가는 연결을 지우려면 `all` 이 필요합니다.

```text
EXT-B-FW-1/pri/act# clear conn all protocol udp address 10.255.2.10
EXT-B-FW-1/pri/act# show resource usage | i ^Conns
Conns                         21         256        100           255 System
```

```text
84 bytes from 8.8.8.8 icmp_seq=2 ttl=250 time=47.232 ms
84 bytes from 8.8.8.8 icmp_seq=3 ttl=250 time=53.043 ms
84 bytes from 8.8.8.8 icmp_seq=4 ttl=250 time=72.686 ms
84 bytes from 8.8.8.8 icmp_seq=5 ttl=250 time=59.018 ms
```

128 → 21, 핑이 바로 나갔습니다. `protocol udp address 10.255.2.10` 으로 범위를 좁힌 이유는 failover 와 BGP 연결까지 지우지 않기 위해서입니다. 그냥 `clear conn all` 을 치면 지금 접속한 관리 세션도 끊깁니다.

이것은 임시 조치입니다. 관제 연결은 몇 분 안에 다시 찼고, 캡처는 그 사이에 끝냈습니다.

## 4. 표준과 용어

| 용어 | 뜻 |
|---|---|
| 상태 기반 방화벽 (stateful) | 연결 항목을 만들고, 돌아오는 패킷을 그 항목으로 허용 |
| conn | ASA 의 연결 항목. UDP · ICMP 도 만듦 |
| to-the-box / through-the-box | 장비 자신으로 가는 / 장비를 지나가는 트래픽 |
| Identity Ifc | `show conn all` 에서 장비 자신 쪽 끝을 뜻하는 표시 |
| rm-conn-limit | 자원 관리자의 연결 한도에 걸려 버림 |
| ASP drop | 데이터 경로에서 버린 패킷의 이유별 누적 카운터 |
| 무라이선스 ASAv | 연결 100, 처리량 100 Kbps 로 제한된 상태 |

## 5. 설계 판단: 실제 환경이라면

실습에서는 라이선스를 넣을 수 없어서 캡처 직전에 비우는 것으로 넘어갔습니다. 실제 환경이라면 이렇게 판단했을 것입니다. 아래는 시험해 보지 않은 선택지입니다.

| 선택지 | 효과 | 대가 |
|---|---|---|
| 라이선스 적용 | 한도가 메모리 기준 플랫폼 값으로 올라감 | 비용 |
| 폴링 항목 · 주기 줄이기 | 관제 연결 수가 줄어듦 | 관제 해상도 |
| 관제 연결 수 자체를 관제 | 한도에 가까워지면 미리 알림 | 항목 하나 추가 |

세 번째는 꼭 넣을 만합니다. 관제가 방화벽의 자원을 먹는다면, 관제가 그 자원의 사용률도 보고 있어야 합니다.

이 사건에서 얻은 더 일반적인 교훈은 이것입니다. **관제 트래픽도 트래픽이다.** 관제 서버는 보통 "읽기만 하니 안전하다"고 생각하지만, 상태를 가진 장비에서는 읽기 질의도 자원을 차지합니다. 관리망을 서비스망과 나눌 때([관리망 설계 글]({% post_url 2026-12-30-oob-management-network %}))도 관리 인터페이스로 들어오는 연결은 같은 연결 테이블을 쓴다는 점을 기억해야 합니다.

## 6. 확인

| 확인 | 명령 | 정상 |
|---|---|---|
| 연결 수와 한도 | `show resource usage \| i Conns` | 지금 값이 한도보다 충분히 작고, 거부 횟수가 늘지 않음 |
| 장비로 가는 연결까지 | `show conn all` | 한 출발지가 대부분을 차지하지 않음 |
| 특정 흐름의 결과 | `packet-tracer input …` | `Action: allow` |
| 방화벽 안에서 버리는지 | 안 · 밖 `capture` | 들어온 수 = 나간 수 |

## 7. 자주 하는 실수

| 실수 | 결과 | 바로잡기 |
|---|---|---|
| `show conn` 이 비어 있으니 연결 문제가 아니라고 판단 | 장비로 가는 연결을 놓침 | 합계와 목록이 안 맞으면 `show conn all` |
| `clear conn` 에 `all` 없이 관제 연결을 지움 | 0 개 삭제 | `clear conn all` + 주소 · 프로토콜로 범위 좁히기 |
| 범위 없이 `clear conn all` | failover · 라우팅 · 내 SSH 까지 끊김 | 항상 address · protocol 을 붙임 |
| ASP drop 누적값을 지금 원인으로 봄 | 엉뚱한 ACL 을 고침 | `clear asp drop` 뒤 다시 재거나 packet-tracer 로 확인 |
| ACL · NAT 만 보고 "정책 문제 없음"으로 끝냄 | 자원 한도 같은 원인을 못 봄 | packet-tracer 의 마지막 `Action` · `Drop-reason` 까지 봄 |
| 무라이선스 가상 방화벽에 관제를 그대로 붙임 | 관제가 한도를 다 씀 | 실습이면 폴링을 줄이고, 운영이면 라이선스 |

## 8. 확인 문제

<details markdown="1">
<summary>1. show conn count 는 129 인데 show conn 에 아무 줄도 안 나옵니다. 무엇을 뜻하나요?</summary>

지나가는 연결은 없고, 합계 대부분이 장비 자신으로 가는 연결이라는 뜻입니다. `show conn all` 로 봐야 보입니다.
</details>

<details markdown="1">
<summary>2. packet-tracer 에서 ACL · 경로 · NAT 가 전부 ALLOW 인데 Action 이 drop 입니다. 어디를 보나요?</summary>

마지막의 `Drop-reason` 입니다. 이번에는 `rm-conn-limit` 이었고, `show resource usage` 로 한도와 거부 횟수를 확인했습니다.
</details>

<details markdown="1">
<summary>3. clear conn address 10.255.2.10 으로 관제 연결이 안 지워진 이유는?</summary>

관제 연결은 방화벽 관리 IP 로 가는 to-the-box 연결인데, `clear conn` 은 `all` 이 없으면 지나가는 연결만 지웁니다.
</details>

<details markdown="1">
<summary>4. TCP 도 아닌 SNMP(UDP) 가 왜 연결 한도를 차지하나요?</summary>

상태 기반 방화벽은 UDP 도 출발지 · 목적지 · 포트 묶음마다 연결 항목을 만들어 돌아오는 응답을 허용합니다. 질의가 잦으면 항목이 사라지기 전에 계속 쌓입니다.
</details>

<details markdown="1">
<summary>5. 같은 일이 다시 일어나기 전에 알려면 무엇을 관제하나요?</summary>

방화벽의 연결 수와 한도 대비 사용률, 거부 횟수입니다. 거부 횟수가 늘기 시작하면 이미 트래픽이 버려지고 있다는 뜻입니다.
</details>

## 참고 문서

- [Cisco — ASA Virtual 소개 (라이선스 없을 때 연결 100 · 100 Kbps)](https://www.cisco.com/c/en/us/td/docs/security/asa/asa923/asav/getting-started/asa-virtual-923-gsg/asav_intro.html)
- [Cisco ASA 명령 참조 — clear conn](https://www.cisco.com/c/en/us/td/docs/security/asa/asa-cli-reference/A-H/asa-command-ref-A-H/clear-a-to-clear-k-commands.html)
- [Cisco ASA 명령 참조 — show conn](https://www.cisco.com/c/en/us/td/docs/security/asa/asa-cli-reference/S/asa-command-ref-S/show-b-to-show-cq-commands.html)
- [Cisco ASA 명령 참조 — show resource usage](https://www.cisco.com/c/en/us/td/docs/security/asa/asa-cli-reference/S/asa-command-ref-S/m_show_p-show_r.html)
- [Cisco ASA 명령 참조 — packet-tracer](https://www.cisco.com/c/en/us/td/docs/security/asa/asa-cli-reference/I-R/asa-command-ref-I-R/pa-pn-commands.html)
