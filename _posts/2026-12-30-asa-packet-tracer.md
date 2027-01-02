---
date: 2026-12-30 10:00:00 +0900
order: 10
part: 구축
title: "10. ASA packet-tracer로 방화벽 정책 시험하기"
description: "실제 트래픽 없이 방화벽 정책을 시험하는 packet-tracer. 보안 등급, NAT, ACL 순서가 결과를 어떻게 바꾸는지, 허용만이 아니라 차단까지 시험해야 하는 이유를 실제 출력으로 정리"
tags: [ASA, Firewall, NAT, ACL, packet-tracer]
---

방화벽 정책을 바꾸고 나서 확인하는 가장 흔한 방법은 "서버에서 직접 해 보기"입니다. 그런데 이 방법에는 한계가 있습니다. 서버에 들어갈 수 없을 때도 있고, 외부에서 들어오는 방향은 시험할 곳이 마땅치 않습니다. 무엇보다 **막혀야 하는 것**을 시험하기가 어렵습니다. 안 되는 이유가 방화벽인지, 서버가 꺼져서인지 구분이 안 됩니다.

Cisco ASA의 `packet-tracer`는 이 문제를 풉니다. 가상의 패킷 하나를 방화벽 안에서 흘려 보고, 어느 단계에서 어떤 규칙에 걸렸는지 보여 줍니다. 이 글은 [앞 글]({% post_url 2026-12-30-rt-tenant-boundary %})에서 Border Leaf 뒤로 넘겼던 방화벽 이야기입니다.

<div class="callout" markdown="1">
**이 글에서 알게 되는 것**

- packet-tracer는 무엇을 시험하고, 무엇은 시험하지 못하는가
- 보안 등급, NAT, ACL 순서가 결과를 어떻게 바꾸는가
- ACL이 허용하는데도 막히는 경우는 왜 생기는가
</div>

공인 주소는 문서용 대역 203.0.113.0/24로 바꿔 적었습니다. 끝자리는 실습 그대로입니다.

## 1. 배경: 계열사 둘, 방화벽 하나

부산 사이트의 인터넷 출구에는 ASAv 두 대가 Active/Standby로 있습니다. 테넌트 둘이 같은 방화벽을 나눠 씁니다.

| 요구 | 내용 |
|---|---|
| 계열사 분리 | 쇼핑몰(TN-WEB)과 대한전자(TN-DAEHAN-ELEC)는 서로 통신하지 않음 |
| 공개 서버 | 각 테넌트의 웹 서버 하나씩만 인터넷에서 80 · 443으로 접속 |
| WAS | 인터넷으로 나갈 때 HTTPS만 |
| DB | 인터넷으로 나가지 못함 |
| 나머지 서버 | 인터넷으로 나감. 출발지 주소는 테넌트마다 다르게 |

이 요구를 정책으로 옮기는 것은 어렵지 않습니다. 어려운 것은 **옮긴 정책이 정말 요구대로인지 확인하는 것**입니다.

## 2. 동작 원리

### 2-1. packet-tracer가 하는 일

```
packet-tracer input <들어오는 영역> <프로토콜> <출발지> <출발 포트> <목적지> <목적 포트> [detailed]
```

지정한 영역으로 이런 패킷이 **들어왔다고 치고**, 방화벽이 새 연결을 판단하는 과정을 그대로 밟습니다. 결과는 단계(Phase)별로 나옵니다. 대표적인 단계는 이렇습니다.

| 단계 | 하는 일 |
|---|---|
| ROUTE-LOOKUP | 목적지로 가려면 어느 영역으로 나가야 하나 |
| UN-NAT | 목적지가 NAT 주소라면 실제 주소로 되돌림 |
| ACCESS-LIST | 들어온 영역의 ACL(그리고 보안 등급 검사) |
| NAT | 출발지 주소를 바꿀 규칙 |
| INSPECT · IP-OPTIONS | 프로토콜 검사 |
| FLOW-CREATION | 모두 통과하면 연결을 만듦 |

마지막에 `Action: allow` 또는 `Action: drop`과 이유가 나옵니다.

공식 문서에 적힌 성질 두 가지를 꼭 기억해야 합니다.

| 성질 | 뜻 |
|---|---|
| 기본으로 패킷을 내보내기 전에 버림 | 방화벽 **안**의 판단만 시험함. 서버가 실제로 응답하는지, 돌아오는 길이 있는지는 모름 |
| 이미 있는 연결이면 ACL을 보지 않음 | 같은 5-tuple의 연결이 연결 표에 있으면 ACL 단계를 건너뜀. 정책을 바꾼 뒤 시험할 때 함정 (7절) |

즉 packet-tracer는 "방화벽이 이 패킷을 통과시킬 것인가"에 대한 답입니다. "통신이 될 것인가"에 대한 답은 아닙니다.

### 2-2. 보안 등급: ACL보다 먼저 보는 것

ASA의 영역(nameif)마다 0~100의 보안 등급이 있습니다.

![방화벽의 영역과 NAT](/assets/img/asa/asa-zones.svg)

| 영역 | 등급 | 테넌트 |
|---|---|---|
| outside | 0 | 인터넷 |
| in-web | 100 | 쇼핑몰 |
| in-elec | 100 | 대한전자 |

등급에 따른 규칙은 이렇습니다.

| 상황 | 동작 |
|---|---|
| 영역에 ACL이 없을 때, 높은 등급 → 낮은 등급 | 허용 |
| 영역에 ACL이 없을 때, 낮은 등급 → 높은 등급 | 차단 |
| 영역에 ACL을 걸었을 때 | ACL이 정함 |
| **같은 등급끼리** | `same-security-traffic permit inter-interface`가 없으면 차단. 이 검사는 **ACL보다 먼저** 함 |

마지막 줄이 이 망의 계열사 분리를 만들었습니다. in-web과 in-elec는 둘 다 100이고, `same-security-traffic` 명령은 없습니다. 그래서 대한전자 ACL에 "내 대역에서 어디로든 허용"이라는 줄이 있어도 쇼핑몰로는 가지 못합니다(5절 첫 시험).

### 2-3. NAT: ACL에는 실제 주소를 쓴다

이 망의 NAT는 두 종류입니다.

| 방향 | 종류 | 규칙 |
|---|---|---|
| 안 → 밖 | 동적 PAT | 쇼핑몰 서버들은 203.0.113.121, 대한전자 서버들은 203.0.113.122로 나감 |
| 밖 → 안 | 정적 PAT (서비스별) | 203.0.113.111:80 · 443 → 쇼핑몰 웹 서버 10.2.210.11, 203.0.113.112:80 · 443 → 대한전자 웹 서버 10.3.30.11 |

나가는 주소를 테넌트마다 나눈 이유가 있습니다. 밖에서 보면 출발지 주소만으로 어느 계열사 트래픽인지 알 수 있습니다. 외부에서 차단 요청이 오거나 로그를 볼 때 구분이 됩니다.

여기서 자주 헷갈리는 것이 있습니다. 밖에서 들어오는 ACL에 어느 주소를 적어야 할까요? 공식 문서의 답은 이렇습니다. **ACL은 NAT를 써도 항상 실제 주소로 맞춥니다.** 그래서 이 망의 outside ACL은 203.0.113.111이 아니라 10.2.210.11을 허용합니다.

```
access-list ACL-OUTSIDE-IN extended permit tcp any object OBJ-WEB-1 eq www     ! OBJ-WEB-1 = 10.2.210.11
access-list ACL-OUTSIDE-IN extended permit tcp any object OBJ-WEB-1 eq https
```

packet-tracer 결과에서 UN-NAT 단계가 ACL 단계와 함께 나오는 이유가 이것입니다. 목적지 NAT 주소를 실제 주소로 되돌려야 ACL과 비교할 수 있습니다.

### 2-4. ACL: 처음 맞는 줄에서 끝난다

ACL은 위에서부터 한 줄씩 비교하다가 **처음 맞는 줄**에서 멈춥니다. 그래서 줄의 순서가 곧 정책입니다.

![ACL은 처음 맞는 줄에서 끝난다](/assets/img/asa/asa-acl-ladder.svg)

쇼핑몰 쪽 ACL은 좁은 대상부터 씁니다. DB를 막고, WAS의 HTTPS를 허용하고, WAS의 나머지를 막고, 그다음에 대역 전체를 허용합니다. 4번 줄이 맨 위에 있으면 DB와 WAS도 4번에서 허용되어 그냥 나갑니다. 문법은 틀리지 않았으니 장비는 아무 경고도 하지 않습니다.

### 2-5. 상태 기반: 돌아오는 길은 따로 열지 않는다

ASA는 연결을 기억합니다. 쇼핑몰 서버가 밖으로 나간 연결의 응답은 outside ACL과 상관없이 들어옵니다(ping 응답은 ICMP 검사, 즉 `inspect icmp`를 켜 둬야 그렇게 됩니다). 그래서 ACL은 **연결을 시작하는 방향**만 생각하면 됩니다. packet-tracer도 시작하는 패킷(TCP라면 SYN)으로 시험합니다.

## 3. 표준과 용어

방화벽 정책은 RFC보다 벤더 기능의 영역입니다. 용어만 정리합니다.

| 용어 | 뜻 | 이 망에서 |
|---|---|---|
| nameif · security-level | 영역 이름과 등급 | outside 0, in-web · in-elec 100 |
| access-group | ACL을 영역의 들어오는 방향에 붙임 | 영역마다 하나 |
| 객체 NAT (Auto NAT) | `object network` 안에 NAT를 적는 방식 | 동적 PAT 2개, 정적 PAT 4개 |
| 동적 PAT | 여러 주소를 주소 하나 + 포트로 바꿈 | 나갈 때 |
| 정적 PAT | 주소 · 포트 하나를 고정으로 바꿈 | 웹 서버 공개 |
| NAPT 동작 일반 | 주소와 포트를 함께 바꾸는 변환 | RFC 3022 (Traditional NAT) |
| failover | Active/Standby 쌍. 연결 상태를 STATE 링크로 넘김 | FOLINK · STATELINK |

## 4. 설계 판단

| 고를 것 | 고른 것 | 다른 선택 | 이유와 대가 |
|---|---|---|---|
| 계열사 분리 | 같은 등급(100)의 기본 차단 | 명시적 deny 줄 | 줄이 없어도 막힘. 대신 의도가 설정에 드러나지 않음 (아래) |
| 나가는 주소 | 테넌트마다 다른 PAT 주소 | 하나로 공유 | 밖에서 계열사를 구분. 공인 주소가 하나 더 듦 |
| 웹 공개 | 서비스별 정적 PAT (80 · 443만) | 주소 통째 정적 NAT | 포트 두 개만 열림. 다른 포트는 NAT 자체가 없음 |
| ACL 마지막 줄 | `deny ip any any log` | 기본 암묵적 deny에 맡김 | 동작은 같지만 걸린 패킷이 로그와 적중 수로 남음 |
| 방화벽과 패브릭 사이 | 테넌트마다 서브인터페이스 + eBGP, 받는 경로는 테넌트 대역만 | 정적 경로 | 패브릭 쪽 변화가 자동 반영. 엉뚱한 대역은 prefix-list로 거름 |

첫 줄은 솔직히 고민할 거리가 있습니다. 같은 등급 기본 차단은 확실하게 동작합니다. 하지만 설정만 읽어서는 "계열사 사이를 막는다"는 의도가 보이지 않습니다. 나중에 누군가 다른 이유로 `same-security-traffic permit inter-interface`를 켜면, 그 순간 대한전자 ACL의 "어디로든 허용" 줄이 쇼핑몰까지 열어 버립니다. 다시 한다면 각 ACL에 상대 테넌트 대역을 막는 줄을 맨 위에 넣겠습니다. 동작은 같고 의도가 글로 남습니다.

## 5. 시험: 허용과 차단을 짝으로

시험 항목은 요구사항마다 **되어야 하는 것**과 **안 되어야 하는 것**을 짝으로 만들었습니다. 되는 것만 시험하면 "너무 많이 열린 정책"을 찾지 못합니다.

| # | 시험 | 기대 |
|---|---|---|
| 1 | 대한전자 서버 → 쇼핑몰 웹 서버, ICMP | drop (계열사 분리) |
| 2 | 대한전자 WAS → 인터넷 443 | allow, 출발지 .122로 변환 |
| 3 | 대한전자 WAS → 인터넷 80 | drop (WAS는 HTTPS만) |
| 4 | 대한전자 DB → 인터넷 443 | drop (DB는 못 나감) |

실제 출력입니다(긴 출력은 줄였습니다).

**시험 1. 계열사 사이.**

```
EXT-B-FW-1/pri/act# packet-tracer input in-elec icmp 10.3.30.11 8 0 10.2.210.11
Phase: 4
Type: ACCESS-LIST
Result: DROP
Config:
Implicit Rule
input-interface: in-elec
output-interface: in-web
Action: drop
Drop-reason: (acl-drop) Flow is denied by configured rule
```

| 칸 | 읽는 법 |
|---|---|
| `output-interface: in-web` | 경로 찾기는 끝났음. 목적지가 쇼핑몰 영역이라는 것까지 알았음 |
| `Type: ACCESS-LIST`, `Result: DROP` | ACL 단계에서 막힘 |
| `Config: Implicit Rule` | **설정한 줄이 아니라 암묵 규칙**에 걸림. ACL-IN-ELEC 4번 줄(`permit ip 10.3.30.0/24 any`)이 허용하는데도 막힌 이유는 같은 등급 검사가 먼저이기 때문 |

`Drop-reason`에는 "configured rule"이라고 나와서 헷갈리기 쉽습니다. 어느 규칙인지는 바로 위 `Config:` 칸을 봐야 합니다.

**시험 2 · 3 · 4. WAS와 DB.**

```
EXT-B-FW-1/pri/act# packet-tracer input in-elec tcp 10.3.30.21 40000 8.8.8.8 443
...
access-list ACL-IN-ELEC extended permit tcp object OBJ-ELEC-WAS-1 any eq https
Dynamic translate 10.3.30.21/40000 to 203.0.113.122/40000
Action: allow

EXT-B-FW-1/pri/act# packet-tracer input in-elec tcp 10.3.30.21 40000 8.8.8.8 80
...
access-list ACL-IN-ELEC extended deny ip object OBJ-ELEC-WAS-1 any log
Action: drop

EXT-B-FW-1/pri/act# packet-tracer input in-elec tcp 10.3.30.31 40000 8.8.8.8 443
...
access-list ACL-IN-ELEC extended deny ip object OBJ-ELEC-DB-1 any log
Action: drop
```

| 시험 | 걸린 줄 | 읽는 법 |
|---|---|---|
| WAS → 443 | 2번 `permit ... eq https` | 허용. NAT 단계에서 출발지가 203.0.113.122로 바뀜. 포트 40000이 그대로인 것은 PAT가 가능하면 원래 출발 포트를 그대로 쓰기 때문 |
| WAS → 80 | 3번 `deny ... OBJ-ELEC-WAS-1` | 2번은 443만 맞으니 지나치고, 3번에서 막힘. 순서가 의도대로 동작 |
| DB → 443 | 1번 `deny ... OBJ-ELEC-DB-1` | 맨 위 줄에서 바로 막힘 |

### 적중 수로 다시 보기

packet-tracer가 "이 패킷이라면 어느 줄에 걸리나"를 보여 준다면, ACL의 적중 수(hitcnt)는 **실제로 흐른 트래픽**이 어느 줄에 걸렸는지 보여 줍니다. 둘을 같이 보면 "정책이 맞다"와 "실제로 그렇게 쓰이고 있다"를 둘 다 확인할 수 있습니다.

```
access-list ACL-IN-WEB line 1 extended deny ip host 10.2.210.31 any log informational interval 300 (hitcnt=0)
access-list ACL-IN-WEB line 2 extended permit tcp host 10.2.210.21 any eq https (hitcnt=0)
access-list ACL-IN-WEB line 3 extended deny ip host 10.2.210.21 any log informational interval 300 (hitcnt=0)
access-list ACL-IN-WEB line 4 extended permit ip 10.2.210.0 255.255.255.0 any (hitcnt=234)
access-list ACL-IN-WEB line 5 extended deny ip any any log informational interval 300 (hitcnt=0)
```

12월 12일 기준으로 쇼핑몰의 실제 트래픽은 모두 4번 줄(대역 허용)에 걸렸고, 막힌 것은 없었습니다. 실습 망이라 WAS와 DB가 실제로 밖에 나가려 한 적이 없었다는 뜻입니다. 운영 망이라면 1 · 3 · 5번 줄의 적중 수가 오르는 것은 누군가 막힌 일을 시도했다는 신호이니, `log`를 붙인 이유가 여기 있습니다.

NAT 쪽도 같이 봅니다.

```
5 (in-web) to (outside) source dynamic OBJ-WEB-SUBNET 203.0.113.121
    translate_hits = 74, untranslate_hits = 0
6 (in-elec) to (outside) source dynamic OBJ-ELEC-NET 203.0.113.122
    translate_hits = 32, untranslate_hits = 0
```

두 테넌트가 각자의 주소로 나가고 있습니다. 정적 PAT 네 줄은 적중 수가 0이었습니다. 실습 망에는 밖에서 들어오는 실제 사용자가 없으니 당연합니다. 이런 방향은 packet-tracer로만 시험할 수 있습니다.

## 6. 직접 해 보기

같은 방식으로 아래를 시험해 보면 2절의 원리가 전부 확인됩니다. 기대 결과를 먼저 적고 돌려 보세요.

| 명령 | 확인하는 원리 |
|---|---|
| `packet-tracer input outside tcp 198.51.100.10 40000 203.0.113.111 443` | UN-NAT로 실제 주소가 된 뒤 outside ACL과 비교 (2-3절) |
| `packet-tracer input outside tcp 198.51.100.10 40000 203.0.113.111 22` | 정적 PAT가 80 · 443만이라 22번은 변환 자체가 없음 |
| `packet-tracer input in-web tcp 10.2.210.31 40000 8.8.8.8 443` | 쇼핑몰 DB, 1번 줄 |
| `packet-tracer input in-web tcp 10.2.210.11 40000 10.3.30.11 443` | 같은 등급 차단 (2-2절) |
| 위 명령 끝에 `detailed` | 각 단계에서 맞은 규칙과 내부 정보까지 |

## 7. 자주 하는 실수

| 증상 | 원인 | 고침 |
|---|---|---|
| 밖에서 공개 서버로 안 들어옴 | outside ACL에 NAT 주소(203.0.113.111)를 적음 | ACL에는 실제 주소(10.2.210.11) |
| ACL을 고쳤는데 packet-tracer 결과가 그대로 | 같은 5-tuple의 연결이 이미 있어서 ACL 단계를 건너뜀 | 출발 포트를 바꿔 새 연결로 시험하거나, 그 연결을 지움 |
| ACL이 허용하는데 막힘 (`Implicit Rule`) | 같은 등급 영역 사이 | 의도한 것이면 그대로, 아니면 등급 조정이나 `same-security-traffic` |
| DB가 인터넷으로 나감 | 대역 허용 줄이 DB 차단 줄보다 위 | 좁은 대상부터. 적중 수로 확인 |
| packet-tracer는 allow인데 통신이 안 됨 | 방화벽 밖의 문제(서버, 돌아오는 경로, 외부 라우터) | packet-tracer는 방화벽 안만 봄. 다음은 캡처나 경로 확인 |
| 시험이 잘 되다가 갑자기 새 연결이 안 됨 | 라이선스 없는 ASAv는 연결 수 · 처리량 제한이 있음 | `show conn count`. 실습에서 겪은 일은 [5편]({% post_url 2026-12-30-pnetlab-evpn-pitfalls %}) |

둘째 줄이 가장 많이 속는 경우입니다. 정책을 바꾸기 전에 같은 명령으로 한 번 시험했다면, 그 시험이 남긴 연결은 없더라도 실제 트래픽이 만든 연결이 남아 있을 수 있습니다. 시험할 때마다 출발 포트를 바꾸는 습관을 들이면 편합니다.

## 확인 문제

<details markdown="1">
<summary>1. packet-tracer 결과가 allow면 통신이 된다고 말할 수 있나요?</summary>

아닙니다. packet-tracer는 기본으로 패킷을 내보내기 전에 버리고, 방화벽 안의 판단만 보여 줍니다. 서버가 응답하는지, 돌아오는 경로가 있는지는 따로 확인해야 합니다.
</details>

<details markdown="1">
<summary>2. 대한전자 ACL에 "내 대역 → any 허용"이 있는데 쇼핑몰로 가는 ICMP가 Implicit Rule로 막혔습니다. 왜인가요?</summary>

두 영역이 같은 보안 등급(100)이고 `same-security-traffic permit inter-interface`가 없기 때문입니다. 같은 등급 검사는 ACL보다 먼저 하므로 ACL 줄까지 가지 않습니다.
</details>

<details markdown="1">
<summary>3. 정적 NAT로 공개한 웹 서버를 허용하는 outside ACL에는 어느 주소를 적나요?</summary>

실제 주소(내부 주소)입니다. ASA의 접근 규칙은 NAT를 써도 항상 실제 주소로 비교합니다.
</details>

<details markdown="1">
<summary>4. ACL을 고친 뒤 같은 packet-tracer 명령을 다시 돌렸는데 결과가 안 바뀝니다. 무엇을 의심하나요?</summary>

같은 5-tuple의 연결이 이미 연결 표에 있는 경우입니다. 그러면 packet-tracer가 ACL을 보지 않습니다. 출발 포트를 바꿔 새 연결로 시험합니다.
</details>

<details markdown="1">
<summary>5. 허용 시험만 하고 차단 시험을 빼면 어떤 문제를 놓치나요?</summary>

너무 많이 열린 정책입니다. 줄 순서가 틀려 DB가 나가거나, 같은 등급 차단에 기대던 분리가 다른 변경으로 풀린 경우는 허용 시험으로는 드러나지 않습니다.
</details>

## 참고 문서

- [Cisco ASA 명령 참조 — packet-tracer](https://www.cisco.com/c/en/us/td/docs/security/asa/asa-cli-reference/I-R/asa-command-ref-I-R/pa-pn-commands.html) (내보내기 전 버림, 기존 연결은 ACL을 보지 않음, `detailed`)
- [Cisco ASA 방화벽 설정 가이드 9.24 — 접근 규칙](https://www.cisco.com/c/en/us/td/docs/security/asa/asa924/configuration/firewall/asa-924-firewall-config/access-rules.html) (같은 등급 영역, NAT와 접근 규칙: 실제 주소)
- [Cisco ASA 일반 설정 가이드 9.24 — 라우티드 모드 인터페이스와 보안 등급](https://www.cisco.com/c/en/us/td/docs/security/asa/asa924/configuration/general/asa-924-general-config/interface-routed-tfw.html)
- [Cisco ASA 방화벽 설정 가이드 9.24 — NAT 기초](https://www.cisco.com/c/en/us/td/docs/security/asa/asa924/configuration/firewall/asa-924-firewall-config/nat-basics.html)
- [Cisco ASAv 소개 9.12 (라이선스 없을 때 제한)](https://www.cisco.com/c/en/us/td/docs/security/asa/asa912/asav/quick-start-book/asav-912-qsg/asav_intro.html)
- [RFC 3022 — Traditional IP Network Address Translator](https://www.rfc-editor.org/rfc/rfc3022)
