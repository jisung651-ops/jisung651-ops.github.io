---
date: 2026-12-30 11:20:00 +0900
title: "Zabbix 로 오버레이(EVPN · NVE)까지 관제하기"
description: "표준 SNMP 템플릿은 인터페이스와 BGP 세션까지만 봅니다. 장비 API 를 부르는 Zabbix Script 항목으로 EVPN 세션 · NVE 피어 · VNI · Multi-Site 링크 · 구성 준수까지 넓힌 방법, 기준선과 '3번 연속' 트리거, 그래도 못 잡는 것"
tags: [Zabbix, Monitoring, EVPN, NX-API, eAPI, Operations]
---

관제 화면이 전부 초록인데 서비스는 안 되는 날이 있습니다. 저는 그런 밤을 한 번 겪고 나서 관제를 다시 짰습니다. 이 글은 그때 무엇이 안 보였고, 무엇을 더해서 보이게 했고, 그래도 여전히 안 보이는 것은 무엇인지 정리합니다.

<div class="callout" markdown="1">
**이 글에서 알게 되는 것**

- 표준 SNMP 관제가 VXLAN EVPN 패브릭에서 놓치는 것
- Zabbix Script 항목으로 장비 API 를 직접 불러 오버레이 상태를 모으는 구조
- 기준선 · 연속 판정 · 서비스 트리로 알림을 쓸모 있게 만드는 법
</div>

## 1. 배경: 화면은 초록, 서비스는 빨강

12월 2일 밤, 실제로 겪은 장애 세 건입니다. 당시 관제는 Zabbix 기본 SNMP 템플릿(장비 생존, 인터페이스, BGP 이웃)이었습니다.

| # | 일어난 일 | 기본 관제에서 |
|---|---|---|
| 1 | BGP 세션 · Multi-Site 는 Up 인데 사이트 간 ping 실패 | 전부 정상으로 보임 |
| 2 | 장비를 콘솔로 다시 구성하면서 관리 설정(로그 서버, NTP, 관리 계정)이 통째로 빠짐 | 그 장비만 조용히 수집이 줄어듦 |
| 3 | boot 변수 없이 재부팅 → 부트로더(`loader>`)에서 멈춤 | 재부팅 전까지는 아무 신호 없음 |

셋의 공통점은 **장비가 살아 있고 포트도 올라와 있다**는 것입니다. SNMP 의 표준 MIB 는 그 수준까지는 잘 봅니다. 그 위, 오버레이와 설정 상태는 표준 MIB 에 없습니다.

## 2. 동작 원리

### 2-1. 표준 MIB 가 보는 것과 못 보는 것

![무엇이 보이고 무엇이 안 보이나](/assets/img/zabbix/zabbix-layers.svg)

| 층 | 표준 MIB | 비고 |
|---|---|---|
| 장비 · 인터페이스 | IF-MIB (RFC 2863) 등 | 기본 템플릿이 잘 봄 |
| BGP 세션 | BGP4-MIB (RFC 4273) | 이웃 세션 상태까지. EVPN 경로 수 같은 주소 계열별 정보는 없음 |
| VXLAN · NVE · VNI | 없음 | 벤더 전용 MIB 가 있어도 장비 · 버전마다 다름 |
| 설정 상태 (boot 변수, 저장 여부) | 없음 | |

그래서 위 두 줄은 **장비 API 로 직접** 읽기로 했습니다. NX-OS 는 NX-API, Arista 는 eAPI 로 `show` 명령을 HTTPS 로 보내고 JSON 으로 받습니다.

### 2-2. Script 항목: 수집기를 따로 두지 않는다

Zabbix 에는 JavaScript 로 값을 만드는 **Script 항목**이 있습니다. 스크립트 안에서 `HttpRequest` 로 장비 API 를 부르고, 결과를 JSON 한 줄로 돌려줍니다. 그 한 줄을 **종속 항목**들이 JSONPath 로 나눠 가집니다.

![수집 흐름](/assets/img/zabbix/zabbix-flow.svg)

| 설계 선택 | 이유 |
|---|---|
| 별도 수집기 대신 Script 항목 | 템플릿 하나에 스크립트가 같이 들어감. 장비에 템플릿만 붙이면 끝 |
| 사이트 프록시가 실행 | 장비와 같은 관리 존이라 장비의 관리 ACL(사이트 서버만 허용)을 그대로 통과. 중앙에는 결과만 감 |
| 한 번 불러 여러 값 | API 호출은 1분에 한 번, 값은 JSON 하나에서 십여 개 |

NX-OS 쪽 스크립트의 뼈대입니다(일부).

```js
function nx(cmd, ascii) {
    var r = new HttpRequest();
    r.addHeader('Content-Type: application/json');
    r.addHeader('Authorization: Basic ' + btoa(p.user + ':' + p.password));
    var body = r.post('https://' + p.ip + '/ins', JSON.stringify({ins_api: {version: '1.0',
        type: ascii ? 'cli_show_ascii' : 'cli_show',
        chunk: '0', sid: '1', input: cmd, output_format: 'json'}}));
    ...
}
var e = nx('show bgp l2vpn evpn summary');   // EVPN 이웃 수 · Established 수
var v = nx('show nve peers');                // NVE 피어 중 Up 인 것
var n = nx('show nve vni');                  // VNI 중 Up 이 아닌 것
```

계정과 암호는 스크립트에 적지 않고 Zabbix 매크로(암호는 비밀 매크로)로 넘깁니다.

만들면서 알게 된 것들입니다.

| 겪은 것 | 대응 |
|---|---|
| NX-API 를 JSON-RPC 방식으로 부르면 부를 때마다 장비에 `Configured from vty` 로그가 남음 (20번 호출에 26건) | 조회 전용 `cli_show` 방식으로 바꿈 → 0건. 1분마다 부르는데 로그가 쌓이면 진짜 변경 기록이 묻힘 |
| 명령을 묶어 보내면 앞 명령이 실패할 때 뒤를 안 돌림 (예: NVE 기능이 없는 장비의 `show nve`) | 명령마다 따로 보냄 |
| 장비 역할마다 해당 없는 값이 있음 (스파인엔 NVE 없음, 리프엔 Multi-Site 없음) | 해당 없음은 `-1`. 트리거는 0 이상일 때만 판정 |
| NX-API 표는 한 줄이면 객체, 여러 줄이면 배열로 옴 | 키 이름으로 객체를 모두 찾는 함수 하나로 처리 |
| 관제 계정은 권한이 낮아 `show boot` · `show running-config diff` 가 거부됨 | 읽기에 필요한 권한이 있는 자동화 계정을 씀 |

Arista 는 eAPI 가 처음부터 JSON-RPC 이고(`runCmds`), 출력 키를 NX-OS 쪽과 똑같이 맞춰 두어 트리거 하나로 두 벤더를 봅니다. 차이도 있습니다. Arista 의 VTEP 목록에는 피어별 상태가 없어서 보이는 VTEP 수를 피어 수로 셉니다.

### 2-3. 실제로 모인 값

![Zabbix 최신 데이터: 오버레이](/assets/img/zabbix/zabbix-latest-overlay.jpg)

`component: overlay` 태그로 걸러 본 화면입니다. 장비마다 EVPN 세션 설정 수와 Established 수, 안 붙은 이웃 목록이 1분마다 들어옵니다. 설정 수와 Established 수가 다르면 그 차이만큼이 장애입니다.

### 2-4. 트리거: 기준선과 "3번 연속"

NVE 피어 수는 장비마다 정상값이 다릅니다. 리프는 다른 VTEP 수만큼, BGW 는 더 많습니다. 그래서 고정 숫자 대신 **패브릭이 정상일 때 장비별 값을 기준선으로 저장**하고, 그보다 적으면 울리게 했습니다.

처음에는 한 번만 떨어져도 울렸습니다. 그런데 Site A 의 오래된 가상 스파인(메모리 97~98%)이 약 10분마다 20~40초씩 OSPF hello 를 놓쳐 이웃이 깜빡였고, 발생 · 해제 메일이 쏟아졌습니다. 설정 변경도 로그인도 없는 깜빡임이었습니다. 그래서 **최근 값 3개(1분 주기, 약 2분)가 모두 기준 아래일 때만** 울리게 바꿨습니다.

| 판정 | 장점 | 단점 |
|---|---|---|
| 한 번이라도 기준 아래 | 빠름 | 순간 깜빡임에도 울림, 알림 피로 |
| 3번 연속 기준 아래 (선택) | 깜빡임은 거름 | 진짜 끊김도 약 2분 늦게 앎 |

알림이 너무 많으면 사람이 알림을 안 봅니다. 2분 늦는 것보다 그게 더 위험하다고 판단했습니다.

### 2-5. 구성 준수와 변경 기록

1절의 장애 2 · 3 은 오버레이가 아니라 **설정 상태** 문제입니다. 5분마다 도는 두 번째 스크립트가 봅니다.

| 점검 | 읽는 것 | 잡는 장애 |
|---|---|---|
| boot 변수 | `show boot`, 이미지 파일이 실제로 있나 | 장애 3 (재부팅하면 부트로더) |
| 저장 안 한 변경 | `show running-config diff` 의 줄 수 | 재부팅하면 사라질 변경 |
| 관리 설정 필수 줄 | 실행 설정에 관리 계정 · 로그 서버 · NTP 줄이 있나 (정규식) | 장애 2 (관리 설정 누락) |
| 누가 · 언제 · 무엇을 | 장비의 명령 기록(accounting log) | 손으로 바꾼 변경 |

![변경 기록 이벤트](/assets/img/zabbix/zabbix-change-event.jpg)

사람이 장비에서 설정을 저장하자 Zabbix 에 "변경: 시각 · 계정@접속지 · 무엇" 이 이벤트로 남은 화면입니다. 자동화 도구의 계정 · 주소에서 온 변경은 정규식으로 빼서, **사람이 손으로 바꾼 것만** 남게 했습니다. 기록에는 `ping` 같은 조회 명령도 섞여 있어서 설정 · 저장 명령만 거릅니다.

### 2-6. 서비스 트리와 SLA

장애가 수십 개 떠 있으면 "그래서 어떤 서비스가 영향받나" 가 안 보입니다. Zabbix 7 의 서비스 기능으로 장애 태그를 모아 서비스 상태를 계산했습니다.

| 서비스 | 모으는 장애 태그 |
|---|---|
| 퍼블릭 DC › 사이트 간 연결 (Multi-Site) | `mfo.layer: multisite` |
| 퍼블릭 DC › EVPN Multi-Site (BGW) | `mfo.role: bgw` |
| 퍼블릭 DC › Site A · Site B 패브릭 | `mfo.fabric: …` |
| 구성 준수 › 부팅 · 저장 · 관리 설정 | `mfo.check: compliance` |

SLA 는 "사이트 간 가용성 99.9%" 하나만 걸었고, BGW 의 Multi-Site DCI · 패브릭 링크 상태만 셉니다. CPU 경고나 저장 안 한 변경은 서비스 트리에는 보이지만 SLA 에는 넣지 않았습니다. 고객이 느끼는 가용성과 운영 경고를 섞으면 SLA 숫자가 의미를 잃습니다.

## 3. 그래도 못 잡는 것

장애 1(제어 평면은 Up, 데이터는 안 감)은 **이 구성으로도 완전히는 못 잡습니다.** EVPN 세션 · NVE 피어 · Multi-Site 링크가 모두 Up 이면서 데이터만 막힐 수 있기 때문입니다.

처음에는 시험용 호스트에서 사이트 간 ping 을 보내는 경로 감시를 넣었다가 뺐습니다. 시험 호스트는 시연 소품이라 꺼지면 경로 장애로 잘못 떴고, 고객 서버를 패브릭 운영자가 감시하는 것도 맞지 않았습니다. 표준적인 방법은 **리프마다 테넌트 VRF 안에 감시용 루프백을 두고 리프끼리 VRF 안에서 확인하는 것**입니다. 장비 설정과 사이트 경계 필터를 바꿔야 해서 이번에는 하지 못했습니다.

| 장애 | 이 구성에서 |
|---|---|
| 장비 · 링크 다운 | ○ (기본 템플릿, 맵 링크 빨강) |
| EVPN 세션 · NVE 피어 · VNI · Multi-Site 링크 | ○ (Script 항목) |
| boot 변수 · 저장 안 한 변경 · 관리 설정 누락 · 손 변경 | ○ (구성 준수) |
| 제어 평면 정상 + 데이터 경로 실패 | ✕ (VRF 감시 루프백이 필요) |

## 4. 표준과 용어

| 개념 | 출처 |
|---|---|
| IF-MIB | RFC 2863 |
| BGP4-MIB | RFC 4273 |
| Script 항목, 종속 항목, JSONPath 전처리 | Zabbix 7.0 매뉴얼 |
| 서비스 · SLA | Zabbix 7.0 매뉴얼 (Services) |
| 프록시 (사이트 수집 · 단절 중 보관) | Zabbix 7.0 매뉴얼 (Proxies) |

용어: Zabbix 의 "항목(item)" 은 수집하는 값 하나, "트리거" 는 항목 값으로 장애를 판정하는 식, "종속 항목" 은 다른 항목의 값을 받아 가공만 하는 항목입니다.

## 5. 설계 판단

| 선택지 | 장점 | 단점 |
|---|---|---|
| 벤더 전용 SNMP MIB | Zabbix 기본 방식 그대로 | 장비 · 버전마다 MIB 가 다르고, 가상 이미지는 지원이 들쭉날쭉 |
| 별도 수집기 (스크립트 + trapper) | 무엇이든 할 수 있음 | 서버에 프로그램이 하나 더, 사이트 → 중앙 포트도 더 열어야 함 |
| 스트리밍 텔레메트리 (gNMI) | 빠르고 정확 | 수집 체계를 새로 깔아야 함 |
| **Zabbix Script 항목 + 장비 API (선택)** | 템플릿 안에서 끝, 프록시가 실행 | 1분 주기 폴링, 스크립트를 벤더별로 관리 |

## 6. 확인

| 확인할 것 | 방법 |
|---|---|
| 스크립트가 도나 | 최신 데이터에서 `api_ok` 가 1, 값이 1분마다 바뀌는지 |
| 트리거가 맞나 | 리프 하나의 NVE 를 내려서 약 2분 뒤 기준선 트리거가 뜨는지 |
| 구성 준수 | 일부러 설정 한 줄을 바꾸고 저장 안 함 → 5분 안에 "저장 안 한 변경" |
| 사이트 단절 | 프록시 → 중앙 연결을 막았다 풀면 막힌 동안 값이 원래 시각으로 채워지는지 |

마지막 항목은 실제로 해 봤습니다. Site B 프록시에서 중앙으로 가는 연결을 5분 막자 Site B 값이 멈췄고, 풀고 13초 뒤에 막혀 있던 동안의 값 5개(1분 간격)가 원래 시각으로 채워졌습니다. 프록시가 쌓아 뒀다가 보낸 것입니다.

## 7. 자주 하는 실수

- **장비 API 를 JSON-RPC 로 자주 부름.** 장비에 따라 호출마다 설정 로그가 남습니다. 조회 전용 방식이 있으면 그쪽을 씁니다.
- **고정 임계값.** NVE 피어 수 같은 값은 장비마다 정상이 다릅니다. 기준선을 저장하고, 패브릭이 바뀌면(리프 추가) 기준선도 다시 잡습니다.
- **해당 없는 값을 0 으로 둠.** 스파인의 NVE 피어 0 은 정상인데 장애로 뜹니다. "해당 없음" 을 따로 표시합니다.
- **`shutdown` 한 포트는 감시 대상에서 빠짐.** 기본 템플릿이 관리자가 내린 포트를 발견에서 빼는 경우가 있습니다. 시험할 때 알림이 안 뜨면 이것부터 봅니다.
- **SLA 에 모든 장애를 넣음.** 운영 경고까지 넣으면 숫자가 늘 낮아 아무도 안 봅니다.

## 8. 확인 문제

<details markdown="1">
<summary>1. BGP4-MIB 로 EVPN 이웃의 세션 상태는 보이는데, 왜 오버레이 관제가 따로 필요한가요?</summary>

세션 상태만 보이고 NVE 피어, VNI 상태, Multi-Site 링크, EVPN 경로 수 같은 오버레이 정보는 표준 MIB 에 없기 때문입니다. 세션은 Up 인데 VTEP 피어가 빠지는 장애를 못 봅니다.
</details>

<details markdown="1">
<summary>2. Script 항목을 중앙 서버가 아니라 사이트 프록시가 실행하게 한 이유는?</summary>

장비의 관리 ACL 이 자기 사이트 관리 서버와 중앙 서버만 허용하는데, 사이트 프록시는 장비와 같은 존에 있어 가깝고, 수집 부하와 장비 API 호출이 사이트 안에서 끝납니다. 중앙은 결과만 받고, 사이트가 끊겨도 프록시가 값을 보관합니다.
</details>

<details markdown="1">
<summary>3. NVE 피어 트리거를 "3번 연속 기준 아래" 로 바꾼 이유와 대가는?</summary>

오래된 가상 장비의 순간 깜빡임 때문에 알림이 쏟아졌기 때문입니다. 대가는 진짜 끊김도 약 2분 늦게 알게 되는 것입니다.
</details>

<details markdown="1">
<summary>4. 부트로더 장애(boot 변수 없음)를 재부팅 전에 잡으려면 무엇을 봐야 하나요?</summary>

`show boot` 로 boot 변수가 있는지, 그 이미지 파일이 실제로 장비에 있는지 봅니다. 이 구성에서는 5분마다 도는 구성 준수 스크립트가 확인합니다.
</details>

<details markdown="1">
<summary>5. 제어 평면은 정상인데 데이터가 안 가는 장애를 잡는 표준적인 방법은?</summary>

리프마다 테넌트 VRF 안에 감시용 루프백을 두고, 리프끼리 VRF 안에서 서로 확인하는 것입니다. 실제 데이터가 다니는 길(L3 VNI, VXLAN)을 그대로 지나는 확인이 됩니다.
</details>

## 참고 문서

- [Zabbix 7.0 — Script 항목](https://www.zabbix.com/documentation/7.0/en/manual/config/items/itemtypes/script)
- [Zabbix 7.0 — 종속 항목](https://www.zabbix.com/documentation/7.0/en/manual/config/items/itemtypes/dependent_items)
- [Zabbix 7.0 — JSONPath 전처리](https://www.zabbix.com/documentation/7.0/en/manual/config/items/preprocessing/jsonpath_functionality)
- [Zabbix 7.0 — 서비스 · SLA](https://www.zabbix.com/documentation/7.0/en/manual/it_services)
- [Zabbix 7.0 — 프록시](https://www.zabbix.com/documentation/7.0/en/manual/distributed_monitoring/proxies)
- [RFC 2863 — The Interfaces Group MIB](https://www.rfc-editor.org/rfc/rfc2863)
- [RFC 4273 — BGP-4 MIB](https://www.rfc-editor.org/rfc/rfc4273)
