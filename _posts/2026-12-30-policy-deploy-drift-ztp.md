---
date: 2026-12-30 11:30:00 +0900
title: "이기종 패브릭에 정책 배포 · 드리프트 점검 · ZTP 붙이기"
description: "Nexus 와 Arista 가 섞인 장비 20대를 정책 파일 하나로 관리한 방법. 다시 돌려도 바뀌는 줄이 0인 배포, 배포 앞뒤 상태 비교, 1시간마다 도는 드리프트 점검, 백업 덮어쓰기가 아닌 원복, 승인해야만 설정을 주는 ZTP"
tags: [Automation, Ansible, Drift, ZTP, NX-OS, EOS, Operations]
---

장비가 20대쯤 되면 "지금 장비 설정이 원래 의도와 같은가"를 사람 눈으로 답하기 어려워집니다. 저는 Nexus 와 Arista 가 섞인 두 사이트를 정책 파일 하나로 배포하고, 1시간마다 그 정책과 장비를 비교하고, 새 장비는 승인 한 번으로 붙도록 만들었습니다. 이 글은 그 구조와, 실제로 걸린 사고 하나를 정리합니다.

<div class="callout" markdown="1">
**이 글에서 알게 되는 것**

- 정책 파일을 기준으로 삼는 배포에서 멱등성(다시 돌려도 바뀌는 줄 0)을 지키는 법
- 드리프트를 "없는 줄"과 "정책에 없는 줄" 양쪽으로 보는 이유
- 원복을 백업 덮어쓰기가 아니라 정책 되돌리기로 하는 이유
- ZTP 를 열어 두면서도 아무 장비에나 설정을 주지 않는 방법
</div>

## 1. 배경: 콘솔로 다시 만든 장비 한 대

12월 2일 아침, 장비 한 대(A-BGW-1)를 콘솔에서 다시 구성했습니다. 패브릭 쪽 설정은 손으로 다시 넣었지만 관리 설정은 빠졌습니다. 로그 서버, NTP, 관리 계정, API, 관리 ACL 이 통째로 없었습니다. 장비는 살아 있고 BGP 도 올라와 있어서 [기본 관제]({% post_url 2026-12-30-zabbix-overlay-monitoring %})로는 티가 나지 않았습니다.

이 장비를 찾아낸 것은 정책 기준선 비교였고, 되살린 것은 같은 정책으로 다시 돌린 배포였습니다. 그날 백업 git 에 남은 앞뒤 차이입니다 (일부, 계정 · SNMP 줄은 뺐습니다).

```text
 A-BGW-1.cfg | 28 +++++++++++++++++++++++++++-
 1 file changed, 27 insertions(+), 1 deletion(-)
+feature nxapi
+feature lldp
+clock timezone KST 9 0
+ip access-list ACL-MGMT-SSH
+  10 permit tcp 10.255.1.10/32 any eq 22
+  20 permit tcp 10.255.0.10/32 any eq 22
+ntp server 10.255.1.1 use-vrf management
+nxapi use-vrf management
+logging server 10.255.1.10 6 use-vrf management
+logging server 10.255.0.10 6 use-vrf management
```

사람이 "뭐가 빠졌지?"를 고민할 필요가 없었습니다. 정책에 있는데 장비에 없는 줄만 다시 들어갔습니다. 이것이 이 글에서 말하려는 구조의 핵심입니다.

## 2. 동작 원리

![정책 하나를 기준으로 도는 고리](/assets/img/deploy/deploy-loop.svg)

### 2-1. 정책 파일이 기준이다

있어야 할 상태는 git 에 있는 YAML 파일 하나에 적습니다. 테넌트(VRF, VLAN, VNI, 게이트웨이)와, 장비별 관리 설정 · 언더레이 기준선이 들어 있습니다. 벤더별 설정은 템플릿이 이 파일에서 만듭니다. 같은 테넌트가 Nexus 에는 `vn-segment`, Arista 에는 `vxlan vlan … vni …` 로 나갑니다.

원칙은 하나입니다. **장비가 정책과 다르면 장비가 틀린 것으로 본다.** 정책이 틀렸으면 정책을 고쳐 커밋합니다. 장비만 손으로 고치고 끝내지 않습니다.

### 2-2. 멱등성: 다시 돌려도 바뀌는 줄 0

배포는 Ansible 의 `cisco.nxos.nxos_config` / `arista.eos.eos_config` 로 합니다. `match: line` 이면 모듈이 장비 running-config 와 한 줄씩 비교해 **없는 줄만** 보냅니다. 그래서 같은 정책으로 몇 번을 돌려도 두 번째부터는 보낼 것이 없습니다.

말로만 하면 믿기 어려우니 실제 출력입니다. 12월 2일 저녁, 관리 설정 플레이북을 20대 전부에 미리보기로 다시 돌린 결과입니다 (일부).

```text
[19:27:58] 지시: 01_mgmt_baseline 미리보기, 정책 5108fa9, 사이트 A, B
[19:28:55] 사이트 B: 끝 (done, 57초)
[19:29:29] 사이트 A: 끝 (done, 90초)
사이트   장비            결과            ok    변경    실패    접속실패
A     A-BGW-1       변경 없음          8     0     0       0
A     A-EVPN-LF-1   변경 없음          8     0     0       0
...
B     B-LF-3        변경 없음          8     0     0       0
B     B-SP-1        변경 없음          8     0     0       0
B     B-SP-2        변경 없음          8     0     0       0
요약: 미리보기 성공
```

멱등성이 깨지는 대표적인 경우가 두 가지 있었습니다.

| 경우 | 왜 매번 "바뀜"이 되나 | 처리 |
|---|---|---|
| 줄여 쓴 명령 (`int e1/1`) | 장비는 `interface Ethernet1/1` 로 저장해서 비교가 안 맞음 | 템플릿은 running-config 에 보이는 그대로 씀 |
| `username … password` | 장비가 암호를 해시로 바꿔 저장해서 평문과 안 맞음 | 계정은 user 모듈로 따로, 없을 때만 만듦 |
| Arista 계정에 `privilege 1` 을 넘김 | 1 은 기본값이라 running-config 에 안 보여서 매번 "없음" | 1 이면 아예 안 넘김 |

### 2-3. 배포 한 번의 순서

| 순서 | 무엇 | 왜 |
|---|---|---|
| 1 | 중앙 계산: 최신 백업과 정책을 비교해 장비별 바뀔 줄 | 장비에 붙지 않아 빠름 |
| 2 | 장비 미리보기: `--check --diff` | 실제 장비 기준 바뀔 줄 |
| 3 | 배포 전 상태 재기: OSPF FULL · EVPN 세션 · VTEP 수 | 비교 기준 |
| 4 | 백업: 넣기 직전 running-config 를 git 에 | 되돌릴 근거 |
| 5 | 적용: 변경 사유가 없으면 거부, 한 번에 5대씩(`serial: 5`) | 기록 · 피해 범위 제한 |
| 6 | 배포 뒤 상태 재기: 줄었으면 20초 간격 최대 3번 다시 잼 | 순간 흔들림 거르기 |
| 7 | 기록 · 드리프트 다시 계산 | 결과가 정책과 같은지 |

저장은 `save_when: changed` 로 했습니다. 이 작업이 실제로 바꾼 장비만 startup-config 에 저장합니다. `always` 로 두면 누군가 일부러 저장하지 않은 시험 설정까지 같이 저장되기 때문입니다.

배포 앞뒤 상태 비교는 이런 모양으로 남습니다. Site B 에 바뀌는 줄이 0인 배포를 넣고 앞뒤를 잰 기록입니다 (일부).

```text
장비            OSPF FULL 전→후      EVPN 세션 전→후     VTEP 전→후
B-BGW-1                 2→2              3→3          3→3
B-SP-1                  6→6              6→6          0→0
B-LF-1                  3→3              2→2          5→5
B-LF-3                  2→2              2→2          5→5
합계                    26→26            25→25        26→26
```

줄어든 상황은 장비를 끊어야 해서 실제로는 시험하지 않았고, 판정 코드만 단위 시험으로 확인했습니다.

### 2-4. 드리프트 점검: 양쪽을 본다

1시간마다 각 사이트 서버가 장비 running-config 를 읽어 git 에 올립니다. 시각이 찍힌 줄은 지우고, 바뀐 것이 없으면 커밋하지 않습니다. 중앙은 정책으로 만든 기대 설정과 이 백업을 비교해서 다른 줄 수를 Zabbix trapper 항목(`mfo.drift.count`)으로 보냅니다. 0보다 크면 트리거가 울립니다.

비교는 두 방향입니다.

| 방향 | 예 | 한쪽만 보면 |
|---|---|---|
| 정책에 있는데 장비에 없는 줄 | 누가 `vxlan vlan 320 vni 10320` 을 지움 | 이것만 봐도 대부분 잡힘 |
| 정책 대상 영역인데 장비에만 있는 줄 | 스파인에 정책에 없는 BGP 이웃이 생김 | 이것을 안 보면 "몰래 더한 것"은 영원히 안 보임 |

![점검 화면: 정책과 장비 백업을 나란히](/assets/img/deploy/mfo-drift.jpg)

위 화면은 12월 2일 시험으로 B-LF-1 에서 한 줄을 지운 뒤입니다. 왼쪽이 정책으로 만든 줄, 오른쪽이 장비 백업입니다. 초록 `+` 줄이 "장비에 없어서 배포하면 들어갈 줄"입니다. 재배포 한 번으로 다시 "일치"가 됐습니다.

모든 설정을 자동화가 넣지는 않았습니다. 언더레이와 Multi-Site 처럼 손으로 만든 영역은 **감시만** 합니다.

| 모드 | 하는 일 | 쓴 곳 |
|---|---|---|
| manage | 배포가 넣고, 점검이 감시 | 관리 설정, 호스트 포트 보호, 테넌트 |
| watch | 장비에 넣지 않고, 다르면 알림만 | 언더레이, Multi-Site, OS 이미지 |

watch 기준선은 정상일 때 장비 백업에서 뽑아 정책에 넣었습니다. 이렇게 하면 손으로 만든 설정도 "어느 장비 어느 줄이 달라졌는지"는 1시간 안에 알 수 있습니다. 1장의 A-BGW-1 사고 시점 백업을 이 기준선으로 다시 비교하면 이렇게 나옵니다 (일부).

```text
== A-BGW-1 (12/02 08:38 관리 설정 빠졌을 때)
   관리 기본 설정       missing  ['20줄 없음', 'clock timezone KST 9 0', 'feature lldp', 'feature nxapi', 'nxapi use-vrf management', ...]
   사이트 간 (BGW)    missing  ['1줄 없음', 'dci-advertise-pip']
   언더레이           missing  ['1줄 없음', 'mtu 9000']
```

같은 날 저녁 20대 전체를 비교한 결과는 "다른 항목 0개"였습니다.

### 2-5. 원복: 백업을 덮지 않는다

"원복"이라고 하면 전날 백업을 장비에 통째로 덮어쓰는 것을 떠올리기 쉽습니다. 저는 그렇게 하지 않았습니다. 백업에는 그 뒤에 손으로 넣은 언더레이 변경, 다른 작업의 결과까지 같이 들어 있어서, 덮으면 그것들이 함께 사라집니다.

| 순서 | 무엇 |
|---|---|
| 1 | 되돌릴 정책 버전을 고름 |
| 2 | 미리보기: 두 버전의 정책 차이 + 장비별로 지울 줄(`no …`) |
| 3 | 고른 버전 내용으로 **새 커밋** (이력은 지우지 않고 쌓음) |
| 4 | 회수: 새 정책에서 빠진 VRF · VLAN 만 `no` 줄로 그 장비에서 지움 |
| 5 | 배포: 새 정책 기준으로 없는 줄만 넣음 |
| 6 | 확인: 배포 앞뒤 상태 비교, 다시 계산해서 "바뀔 것 없음" |

시험에서는 테넌트 하나를 원복으로 빼서 6대에서 리프마다 10줄이 회수됐고, 배포 앞뒤 OSPF 50 · EVPN 32 · VTEP 44 가 그대로였습니다.

한계도 있습니다. 회수 대상은 VRF 이름과 VLAN 번호로 고릅니다. 같은 VLAN 에서 VNI 나 게이트웨이 값만 바뀐 경우는 새 값을 넣는 배포에 맡기므로, 미리보기로 옛 값이 남는지 봐야 합니다.

### 2-6. ZTP: 승인해야만 설정을 준다

Arista EOS 는 설정 없이 부팅하면 ZTP(Zero Touch Provisioning) 모드로 들어가 관리 포트에서 DHCP 를 요청합니다. DHCP 응답의 Bootfile name(option 67)에 적힌 URL 에서 스크립트를 받아 실행합니다.

| 순서 | 장비 | 사이트 서버 · 중앙 |
|---|---|---|
| 1 | 관리 포트로 DHCP 요청 | 임시 IP + option 67 (bootstrap URL) |
| 2 | bootstrap 실행, MAC · 모델 · 버전을 hello 로 보냄 | "승인 대기"로 표시, **설정은 아직 안 줌** |
| 3 | 10초마다 설정이 있는지 물어봄 | 운영자가 이름을 골라 승인 → 첫 설정 + 언더레이 생성 |
| 4 | 설정을 startup-config 로 저장, 재부팅 | |
| 5 | 관리 IP 로 부팅 | 22번이 열리면 "관리 연결" |
| 6 | | 그 장비에만 관리 설정 배포 → Zabbix 등록 → "합류" |

![새 장비 승인 화면](/assets/img/deploy/mfo-ztp-approve.jpg)

12월 2일 B-LF-3 를 이 방식으로 붙였고, 승인부터 합류까지 약 3분 30초 걸렸습니다. 합류한 뒤에는 다른 리프와 같은 정책으로 테넌트까지 배포됐습니다.

ZTP 가 건드리는 것은 **새 장비뿐**입니다. 스파인 쪽 포트 IP 와 BGP 이웃은 미리 넣어 두었습니다. 새 장비가 들어오기 전까지 그 포트는 down, 이웃은 Idle 로 있습니다.

## 3. 표준과 용어

| 용어 | 뜻 |
|---|---|
| 선언형 (declarative) | "무엇을 할지"가 아니라 "어떤 상태여야 하는지"를 적는 방식 |
| 멱등성 (idempotency) | 같은 작업을 여러 번 해도 결과가 한 번 한 것과 같음 |
| 드리프트 (drift) | 장비의 실제 설정이 기준(정책)에서 벗어난 것 |
| check mode | Ansible 이 장비를 바꾸지 않고 바뀔 것만 계산하는 모드 (`--check`, `--diff`) |
| `match: line` | 설정 모듈이 줄 단위로 비교해 없는 줄만 보냄 |
| `save_when: changed` | 그 작업이 바꾼 경우에만 startup-config 에 저장 |
| DHCP option 67 | Bootfile name. ZTP 에서 받을 스크립트 위치로 씀 (RFC 2132 9.5) |

## 4. 설계 판단

| 고민 | 고른 것 | 버린 것과 이유 |
|---|---|---|
| 배포 방식 | 없는 줄만 넣기 (`match: line`) | 설정 전체 교체(`replace: config`)는 손으로 만든 영역까지 지움 |
| 원복 | 정책을 되돌리고 차이만 회수 | 백업 덮어쓰기는 그 사이의 다른 변경을 같이 지움 |
| 손으로 만든 영역 | watch (알림만) | 자동화가 넣게 하면 만든 사람의 의도와 부딪힘 |
| 점검 주기 | 1시간 + 배포 직후 | 더 짧으면 장비 API 부하, 더 길면 사고를 늦게 앎 |
| 장비 접속 | NX-API · eAPI (HTTPS) | SSH 화면 긁기는 벤더 · 버전마다 출력이 달라 깨지기 쉬움 |
| 변경 사유 | 필수, 없으면 거부 | 나중에 "누가 왜"를 git 과 작업 기록에서 바로 찾게 |
| ZTP | 모르는 장비는 승인 대기 | 자동 승인은 관리망에 꽂힌 아무 장비나 설정을 받아 감 |

ZTP 쪽 안전장치는 따로 정리합니다.

| 위험 | 대응 |
|---|---|
| 아무 장비나 설정을 받아 감 | 이름을 골라 승인해야 설정 생성 |
| DHCP 가 다른 망에 새어 나감 | DHCP 서버는 관리망 NIC 에서만 |
| 장비용 HTTP 는 인증이 없음 | 방화벽으로 관리망에서만 열고, 조회 · 승인은 HTTPS + 토큰으로만 |
| 기존 장비가 DHCP 를 받음 | 기존 장비는 고정 IP, 임시 풀은 관리 IP 규칙과 안 겹침 |

## 5. 설정

플레이북의 공통 작업은 이 정도입니다. 실제 파일에서 핵심만 남겼습니다.

{% raw %}
```yaml
- name: Nexus 설정 넣기
  cisco.nxos.nxos_config:
    src: "{{ cfg_file }}.nouser"          # 계정 줄을 뺀 사본
    match: "{{ cfg_match | default('line') }}"
    save_when: changed
    backup: true
  when: ansible_network_os == 'cisco.nxos.nxos'
  register: push_nxos
  changed_when: (push_nxos.commands | default([]) | length) > 0

- name: Arista 설정 넣기
  arista.eos.eos_config:
    src: "{{ cfg_file }}.nouser"
    match: "{{ cfg_match | default('line') }}"
    save_when: changed
    backup: true
  when: ansible_network_os == 'arista.eos.eos'
  register: push_eos
  changed_when: (push_eos.commands | default([]) | length) > 0
```
{% endraw %}

`changed_when` 을 따로 둔 이유가 있습니다. `backup: true` 를 켜면 백업 파일만 쓰고 보낸 명령이 없어도 결과가 "changed" 로 나올 수 있었습니다. 그러면 멱등성 확인이 무의미해지니, **실제로 보낸 명령이 있을 때만** 바뀐 것으로 셉니다.

계정은 설정 파일에서 `username` 줄을 정규식으로 빼고, `nxos_user` / `eos_user` 에 `update_password: on_create` 로 따로 넣습니다. 이미 있는 계정의 암호는 건드리지 않습니다.

플레이는 `serial: 5`, 접속은 `ansible.netcommon.httpapi` 입니다. 미리보기는 같은 플레이북에 `--check --diff` 만 붙입니다.

## 6. 확인

| 확인 | 기대 결과 |
|---|---|
| 같은 정책으로 미리보기 다시 실행 | 전 장비 "변경 없음" |
| 장비에서 정책 줄 하나 지우고 점검 | 그 장비 1건, 그 줄이 `+` 로 보임 |
| 재배포 뒤 다시 점검 | "일치", `mfo.drift.count` 0 |
| 배포 앞뒤 상태 | OSPF · EVPN · VTEP 수가 같음 |
| 사유 없이 적용 | 거부 |
| ZTP 장비 hello | "승인 대기"에서 멈춤, 승인 전엔 설정 없음 |

## 7. 자주 하는 실수

| 실수 | 결과 | 바로잡기 |
|---|---|---|
| 템플릿에 줄인 명령이나 다른 공백을 씀 | 매번 "바뀜", 드리프트도 계속 1 이상 | running-config 에 보이는 그대로 씀 |
| `save_when: always` | 실행할 때마다 저장, 일부러 저장 안 한 시험 설정까지 저장 | `changed` |
| 원복을 백업 덮어쓰기로 함 | 그 사이 손으로 한 변경이 사라짐 | 정책 되돌리기 + 차이만 회수 |
| 드리프트를 "없는 줄"만 봄 | 몰래 더한 이웃 · ACL 을 못 봄 | 정책 대상 영역의 장비에만 있는 줄도 셈 |
| 백업에서 시각 줄을 안 지움 | 매시간 커밋이 생겨 진짜 변경이 묻힘 | 시각 줄 제거 후 같으면 안 올림 |
| ZTP 장비를 배포 대상에 같이 넣음 | 아직 없는 장비 때문에 배포가 실패로 끝남 | 승인 대기 장비는 별도 그룹, 합류 뒤 편입 |

## 8. 확인 문제

<details markdown="1">
<summary>1. 같은 정책으로 배포를 두 번 돌렸는데 두 번째에도 "바뀜"이 나옵니다. 무엇부터 보나요?</summary>

그 장비의 diff 에 나온 줄을 봅니다. 줄인 명령, 공백 차이, 장비가 다른 모양으로 저장하는 줄(암호 해시 같은 것)이 대부분입니다. 템플릿을 running-config 에 보이는 그대로 맞추면 사라집니다.
</details>

<details markdown="1">
<summary>2. 드리프트 점검이 "정책에 없는 줄"까지 봐야 하는 이유는?</summary>

"없는 줄"만 보면 지워진 것은 잡지만 더해진 것은 못 잡습니다. 정책에 없는 BGP 이웃이나 ACL 줄처럼 누가 몰래 더한 것은 이쪽에서만 보입니다. 다만 정책이 다루지 않는 영역까지 세면 소음이 되므로 "정책 대상 영역 안"으로 한정합니다.
</details>

<details markdown="1">
<summary>3. 원복을 백업 덮어쓰기가 아니라 정책 되돌리기로 하면 무엇이 좋아지나요?</summary>

그 사이에 들어간 다른 변경(손으로 만든 언더레이 같은 것)이 살아남고, 장비에서 실제로 바뀌는 줄이 두 정책 버전의 차이로 좁혀집니다. 이력도 새 커밋으로 쌓여서 "언제 왜 되돌렸는지"가 남습니다.
</details>

<details markdown="1">
<summary>4. ZTP 에서 DHCP option 67 은 무엇을 알려 주나요?</summary>

Bootfile name 입니다. ZTP 에서는 장비가 내려받아 실행할 스크립트의 위치(URL)로 씁니다.
</details>

<details markdown="1">
<summary>5. 언더레이를 manage 가 아니라 watch 로 둔 이유는?</summary>

언더레이는 손으로 만들고 고치는 영역이라, 자동화가 넣게 하면 만든 쪽의 변경과 서로 덮어쓰게 됩니다. 넣지는 않되 기준선과 달라지면 어느 장비 어느 줄인지 알림을 주는 것으로 충분했습니다.
</details>

## 참고 문서

- [Ansible — cisco.nxos.nxos_config 모듈](https://docs.ansible.com/ansible/latest/collections/cisco/nxos/nxos_config_module.html)
- [Ansible — arista.eos.eos_config 모듈](https://docs.ansible.com/ansible/latest/collections/arista/eos/eos_config_module.html)
- [Ansible — check mode 와 diff mode](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_checkmode.html)
- [Ansible — 실행 전략과 serial](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_strategies.html)
- [Ansible 네트워크 FAQ — 줄인 명령이 매번 changed 가 되는 이유](https://docs.ansible.com/ansible/latest/network/user_guide/faq.html)
- [Zabbix 7.0 — Trapper 항목](https://www.zabbix.com/documentation/7.0/en/manual/config/items/itemtypes/trapper)
- [RFC 2131 — Dynamic Host Configuration Protocol](https://www.rfc-editor.org/rfc/rfc2131)
- [RFC 2132 — DHCP Options and BOOTP Vendor Extensions (9.5 Bootfile name)](https://www.rfc-editor.org/rfc/rfc2132)
