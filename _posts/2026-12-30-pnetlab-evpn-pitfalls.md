---
date: 2026-12-30 09:00:00 +0900
order: 5
part: 기초
title: "05. PNETLab에서 EVPN 패브릭 만들다 막힌 곳 10가지"
description: "Nexus 9000v, Arista vEOS를 PNETLab에 올려 VXLAN EVPN 패브릭을 만들면서 가상 환경 때문에 생긴 문제와 해결 방법"
tags: [PNETLab, Nexus9000v, EVPN, VXLAN, MTU]
---

과정 파이널 프로젝트로 데이터센터 두 곳을 잇는 VXLAN EVPN 패브릭을 만들었습니다. 실장비는 없었고 ESXi 한 대 위에 PNETLab을 올려 Nexus 9000v, Arista vEOS, IOL 라우터 약 37대를 띄웠습니다.

설계보다 시간을 더 잡아먹은 건 **가상 환경 자체**였습니다. 실장비라면 생기지 않았을 문제들입니다. 같은 환경으로 실습하시는 분이 같은 곳에서 하루씩 날리지 않도록 정리해 둡니다.

환경은 이랬습니다.

| 항목 | 값 |
|---|---|
| 가상화 | ESXi 1대 위에 PNETLab VM 3대 |
| 장비 이미지 | Nexus 9000v 10.2(4), 10.3(8) lite / Arista vEOS 4.29 / IOL / ASAv |
| PNET 밖 연결 | PNET의 Cloud N = 리눅스 브리지 pnetN = ESXi 포트 그룹 |

처음에는 PNET 한 대였는데 메모리가 모자라 사이트별로 세 대로 나눴습니다. 그 뒤로는 PNET끼리 ESXi 포트 그룹으로 이었고, 문제 절반이 여기서 나왔습니다.

<div class="callout" markdown="1">
**이 글에서 알게 되는 것**

- ESXi 포트 그룹 두 개가 왜 하나의 L2로 합쳐질 수 있는가
- BGP 세션이 "올라오긴 하는데 계속 끊기는" 건 왜 MTU 문제인가
- VXLAN이 붙이는 50바이트는 어디서 나오고, DF 핑은 왜 8972로 하는가
</div>

---

## 1. 멀쩡하던 장비 핑이 갑자기 끊긴다

Zabbix에 빨간불이 들어와서 장비에 들어가 보면 장비는 멀쩡했습니다. 한참 뒤에 찾은 원인은 **같은 랩을 다른 계정으로 한 번 더 연 것**이었습니다.

PNET은 같은 `.unl` 파일이라도 사용자마다 세션을 따로 만들고 노드도 따로 띄웁니다. 그런데 Cloud(pnetN 브리지)는 세션과 상관없이 PNET 전체가 같이 씁니다. 그래서 같은 장비가 **같은 IP, 같은 MAC으로 하나 더** 뜨고 서로 충돌합니다.

해결은 간단합니다. 복제된 세션을 닫고, 그 뒤로는 "랩은 공유 세션 하나로만 연다"를 지켰습니다. 누가 어느 세션에 있는지는 PNET VM에서 DB로 바로 볼 수 있습니다.

```bash
mysql -upnetlab -ppnetlab pnetlab_db -e 'select pod,username,lab_session from users;'
```

참고로 `/opt/unetlab/tmp/<N>`의 N은 POD 번호도, 웹 계정 번호도 아닌 **세션 ID**입니다. 이것 때문에도 한참 헷갈렸습니다.

## 2. PNET끼리 잇자마자 STP 로그가 폭주한다

사이트 사이 DCI 링크용으로 ESXi 포트 그룹 두 개를 만들고 연결하자마자 STP 로그가 쏟아졌습니다.

원인은 두 가지가 겹친 것이었습니다.

- 포트 그룹 두 개를 **둘 다 VLAN ID 0**으로 만들어서, 표준 vSwitch 안에서 하나의 L2로 합쳐졌습니다.
- Nexus 9000v는 모든 포트가 **같은 MAC**을 쓰고, 포트 기본값이 L2(VLAN 1)입니다.

**왜 합쳐지나.** 표준 vSwitch에서 포트 그룹은 VLAN ID와 정책을 붙인 **이름표**일 뿐, 따로 떨어진 스위치가 아닙니다. 같은 vSwitch 안에서 VLAN ID가 같으면 이름이 달라도 같은 브로드캐스트 도메인입니다. 그래서 "DCI-1", "DCI-2"로 이름만 나눠 두면 양쪽 링크가 한 L2로 묶여 루프가 생깁니다.

여기에 9000v의 특성이 겹칩니다. 모든 포트가 같은 MAC을 쓰니, 한 포트로 나간 BPDU가 다른 포트로 돌아오면 스위치는 이걸 자기 자신의 BPDU로 봅니다.

포트 그룹마다 VLAN ID를 다르게 주고(여기서는 101, 102), 장비 포트는 **연결하기 전에** `no switchport`로 L3로 바꿔서 해결했습니다. 패브릭 링크는 원래 L3가 맞습니다. 스파인-리프에서는 STP 대신 라우팅(ECMP)으로 경로를 나누기 때문입니다.

그리고 ESXi 포트 그룹은 보안 설정 세 가지(무차별 모드, MAC 주소 변경, 위조 전송)를 모두 허용해야 PNET 안 장비의 프레임이 지나갑니다. PNET VM의 NIC 하나 뒤에 MAC이 다른 장비가 수십 대 있기 때문입니다. vSphere 7.0 부터는 MAC 주소 변경과 위조 전송의 기본값이 거부(Reject)로 바뀌어서 더 빼먹기 쉽습니다.

## 3. EVPN 세션이 붙었다 끊겼다를 반복한다

BGP EVPN 세션이 Up은 되는데 몇 분마다 holdtimer 만료로 끊겼습니다.

ESXi vSwitch와 포트 그룹은 MTU 9000으로 맞춰 뒀는데, **PNET VM 안의 NIC와 브리지가 1500**이었습니다.

**왜 이런 모양이 나오나.** 장비 인터페이스는 MTU 9000이라서, TCP는 MSS를 9000 기준(약 8960)으로 정합니다. 세션을 맺을 때 오가는 OPEN, KEEPALIVE는 수십 바이트라 1500 구간도 지나갑니다. 그래서 세션은 Established까지 갑니다.

그런데 경로가 많아지면 BGP는 UPDATE 여러 개를 TCP 세그먼트 하나에 크게 묶어 보냅니다. 이 세그먼트가 1500 구간에서 버려집니다. 리눅스 브리지는 L2 장비라 "너무 크다"는 ICMP를 돌려주지 않고 조용히 버리니, 보낸 쪽은 재전송만 반복합니다. 그동안 상대는 KEEPALIVE도 못 받고 결국 hold timer가 만료됩니다. 그래서 "붙긴 하는데 계속 끊기는" 이상한 모양이 나옵니다.

이런 증상이 보이면 경로 중간 어딘가에 MTU가 작은 구간이 있다고 의심하면 됩니다.

PNET VM 안에서도 9000으로 올리고, 재부팅 뒤에도 남도록 `/etc/network/interfaces`에 넣었습니다.

```
post-up ip link set eth5 mtu 9000
post-up ip link set pnet5 mtu 9000
```

**VXLAN 50바이트는 어디서 나오나.** VTEP은 원래 이더넷 프레임 앞에 헤더를 네 겹 더 붙입니다.

| 겹 | 크기 |
|---|---|
| 바깥 이더넷 | 14B |
| 바깥 IPv4 | 20B |
| UDP (목적지 4789) | 8B |
| VXLAN (VNI 24비트 포함) | 8B |
| 합계 | **50B** |

서버가 1500 바이트 패킷을 보내면 언더레이에서는 1550 바이트가 됩니다. 언더레이 MTU는 최소 1550이 필요하고, 보통 여유 있게 9000(점보 프레임)으로 맞춥니다. 경로에 한 구간이라도 1500이 있으면 큰 패킷만 사라집니다.

**DF 핑은 왜 8972 인가.** MTU 9000은 IP 패킷 크기입니다. 여기서 IP 헤더 20B와 ICMP 헤더 8B를 빼면 데이터는 8972B까지 실을 수 있습니다. DF(조각내지 말 것) 비트를 켜고 8972는 되고 8973은 안 되면, 그 경로의 MTU가 정확히 9000이라는 뜻입니다.

```
ping 10.0.0.2 df-bit packet-size 8972
```

## 4. N9Kv에 SSH가 인사말도 없이 끊긴다

Ansible로 Day-1 설정을 넣으려는데 SSH가 바로 끊겼습니다. 9000v가 **RSA 키 없이 부팅된** 경우였습니다. Day-0 설정에 한 줄 넣어 두면 됩니다.

```
ssh key rsa 2048 force
```

## 5. 재부팅했더니 `loader>`에서 멈춘다

boot 변수가 비어 있으면 재부팅 때 loader에서 멈춥니다. 처음 부팅 때 `Error 9`를 내고 loader로 떨어지는 경우도 있었습니다.

```
dir bootflash: | include nxos
boot nxos bootflash:<파일 이름>
copy running-config startup-config
```

이게 몇 번 터진 뒤로 Zabbix에 "boot 변수가 비어 있음" 항목을 넣어서 재부팅 전에 미리 잡았습니다.

## 6. 밤사이 재시작한 장비에 Ethernet 포트가 하나도 없다

이게 제일 무서웠습니다. 아침에 보니 장비가 밤사이 재시작돼 있었고, `interface ethernet1/1`을 치면 `Invalid range`가 나왔습니다. 포트 64개가 아예 없었습니다.

메모리가 91%까지 찬 뒤 포트 모듈 서비스가 다시 시작되면서 포트를 만들지 못한 것이었습니다.

여기서 중요한 건 **저장하지 말고 `reload`** 하는 것입니다. 이 상태로 저장하면 startup-config의 포트 설정까지 지워집니다. 다른 계정으로 같은 장비에 들어와 있는 사람이 있다면 저장하지 말라고 먼저 알려 두세요.

메모리도 넉넉히 주세요. Cisco 문서는 9000v에 **최소 10GB, 권장 12GB**를 적고 있습니다. 실습에서는 장비 수가 많아 8GB로 돌렸는데, 실제 사용량이 대당 5.8~7.4GB였고 이 사건도 그 끝에서 났습니다. 메모리가 빠듯하면 OSPF hello를 가끔 놓쳐서 네이버가 10분마다 끊기기도 합니다. 8GB 아래로는 줄이지 않는 게 좋습니다.

## 7. 트래픽 그래프에 몇 Tbps가 찍힌다

Zabbix 공식 Nexus 템플릿을 붙였더니 실습 랩에서 Tbps 단위 트래픽이 찍혔습니다. 9000v가 64비트 카운터 값을 **2³² 배로 부풀려서** 보내기 때문입니다.

공식 템플릿을 복사해서 Ethernet과 포트 채널 항목에만 2³²로 나누는 전처리를 넣은 보정 템플릿을 만들어 썼습니다. 실장비라면 공식 템플릿을 그대로 쓰면 됩니다.

## 8. `suppress-arp`가 거부된다

ARP 억제를 켜려는데 명령이 거부됐습니다.

**ARP 억제가 하는 일.** EVPN에서는 리프가 Type-2 경로로 "이 IP는 이 MAC"을 이미 다 알고 있습니다. 그래서 서버가 ARP 요청을 보내면 패브릭 전체로 뿌리지 않고 리프가 대신 답할 수 있습니다. BUM 트래픽이 줄어듭니다. 이걸 하려면 리프가 ARP 패킷을 하드웨어에서 가로채 CPU로 올려야 하고, 그 규칙이 들어갈 TCAM 자리가 필요합니다.

9000v는 이 TCAM 영역이 기본으로 0이라, 다른 영역을 줄여서 자리를 먼저 만들어 줘야 합니다.

```
hardware access-list tcam region racl 512
hardware access-list tcam region arp-ether 256 double-wide
copy running-config startup-config
reload
```

재부팅이 필요하니 리프를 한 대씩 순서대로 하는 게 좋습니다.

## 9. BFD가 안 올라온다

BFD는 라우팅 프로토콜과 따로, 아주 짧은 주기(수백 ms)로 패킷을 주고받아 링크 장애를 1초 안에 알아내는 프로토콜입니다. OSPF나 BGP의 기본 타이머(40초에서 180초)보다 훨씬 빨라서 실장비 패브릭에서는 거의 늘 씁니다. 그런데 PNET 가상 이미지(IOL, 9000v, vEOS)에서는 BFD가 제대로 동작하지 않았습니다. 시간을 꽤 쓰다가 결국 BFD를 빼고 기본 타이머로 갔습니다. 실습 설계에 BFD가 있다면 처음부터 빼 두는 걸 권합니다.

## 10. ASAv를 지나는 핑이 갑자기 막힌다

어느 날부터 ASAv를 지나는 트래픽이 막혔습니다. 라이선스를 넣지 않은 ASAv는 **연결 100개, 처리량 100 Kbps**로 제한되는데, 이 연결 한도를 Zabbix 프록시의 SNMP 연결(약 108개)이 다 쓰고 있었습니다. ASA는 UDP도 상태(연결)로 관리해서, SNMP 폴링도 연결 하나씩 차지합니다.

```
clear conn all protocol udp address <프록시 주소>
```

`all`을 빼면 장비 자신으로 온 연결은 지워지지 않습니다. 이 사건은 패킷 캡처로 확인한 과정까지 따로 정리할 예정입니다.

---

## 덤: PNET 탓인 줄 알았는데 아니었던 것

사이트 간 BGP, EVPN, Multi-Site가 전부 Up인데 호스트끼리 통신이 안 된 적이 있습니다. 처음엔 PNET 브리지가 VXLAN을 버린다고 의심했는데, PNET VM 안에서 브리지를 `tcpdump` 해 보니 VXLAN 패킷은 상대 BGW까지 잘 도착하고 있었습니다.

진짜 원인은 9000v BGW가 PIP로 보내는데 상대는 VIP만 알고 있어서 버린 것이었습니다. 이 과정은 [11편]({% post_url 2026-12-30-evpn-multisite-pip-vip %})에서 따로 다룹니다.

PNET을 의심하게 되면 **먼저 해당 브리지에서 `tcpdump`** 해 보세요. 브리지에 패킷이 보이면 PNET은 할 일을 한 겁니다.

## 처음 만들 때 해 둘 것

- 공유 세션을 하나 정하고, 같은 랩을 다른 계정으로 따로 열지 않기
- Cloud 번호, ESXi 어댑터, 용도를 표로 먼저 정리하기 (Cloud N = pnetN = 어댑터 N+1)
- PNET 사이 포트 그룹은 VLAN ID를 서로 다르게, 보안 3종 허용, MTU 9000
- PNET VM 안 NIC와 브리지도 MTU 9000, 재부팅 뒤에도 남게
- 9000v Day-0에 `ssh key rsa 2048 force`와 `boot nxos ...` 넣고 저장
- 9000v RAM은 가능하면 권장값, 적어도 8GB 아래로는 줄이지 않기
- BFD는 계획에서 빼기

전체 문제 목록(IOL, VPCS, 관리 서버 쪽 포함)은 [포트폴리오의 PNET 환경 문서](https://github.com/jisung651-ops/dc-netops-portfolio/blob/main/01-dc-mgmt-automation/8_PNET_%ED%99%98%EA%B2%BD_%EC%9D%B4%EC%8A%88%EC%99%80_%ED%95%B4%EA%B2%B0.md)에 있습니다.

## 확인 문제

<details markdown="1">
<summary>1. 같은 vSwitch에 VLAN ID 0인 포트 그룹 "A", "B"를 만들었습니다. A에 붙은 VM이 보낸 브로드캐스트는 B의 VM에게 갈까요?</summary>

갑니다. 표준 vSwitch의 포트 그룹은 정책을 붙인 이름표라서, 같은 vSwitch 안에서 VLAN ID가 같으면 같은 브로드캐스트 도메인입니다. 나누려면 VLAN ID를 다르게 주거나 vSwitch를 따로 둬야 합니다.
</details>

<details markdown="1">
<summary>2. 서버 MTU가 1500일 때 VXLAN 언더레이 MTU는 최소 얼마여야 할까요? (IPv4 언더레이, 바깥 802.1Q 태그 없음)</summary>

1550입니다. 바깥 이더넷 14 + IPv4 20 + UDP 8 + VXLAN 8 = 50 바이트가 더 붙습니다. 실무에서는 여유 있게 9000 이상으로 맞춥니다.
</details>

<details markdown="1">
<summary>3. BGP 세션이 Established 까지는 가는데 몇 분마다 hold timer 만료로 끊깁니다. 가장 먼저 의심할 것은?</summary>

경로 중간의 MTU 불일치입니다. 작은 OPEN · KEEPALIVE는 지나가지만 큰 UPDATE 세그먼트가 버려져 재전송만 반복되다 hold timer가 만료됩니다. DF 비트 큰 핑으로 구간마다 확인합니다.
</details>

<details markdown="1">
<summary>4. MTU 9000 경로에서 DF 핑 데이터 크기를 8972로 하는 이유는?</summary>

9000(IP 패킷) − IP 헤더 20 − ICMP 헤더 8 = 8972입니다. 8972는 되고 8973은 안 되면 경로 MTU가 정확히 9000입니다.
</details>

## 참고 문서

- [RFC 7348 — VXLAN](https://www.rfc-editor.org/rfc/rfc7348) (5절 프레임 형식, 4.3절 물리 인프라 요구사항 · MTU)
- [RFC 5880 — BFD](https://www.rfc-editor.org/rfc/rfc5880)
- [Cisco Nexus 9000v Guide 10.2(x) — 배포 (요구 사양)](https://www.cisco.com/c/en/us/td/docs/dcn/nx-os/nexus9000/102x/9000v-9300v-9500v/cisco-nexus-9000v-9300v-9500v-guide-release-102x/m-nexus-9000v-deployment.html)
- [Cisco Nexus 9000 VXLAN 설정 가이드 10.2(x) — VXLAN BGP EVPN (ARP 억제)](https://www.cisco.com/c/en/us/td/docs/dcn/nx-os/nexus9000/102x/configuration/vxlan/cisco-nexus-9000-series-nx-os-vxlan-configuration-guide-release-102x/m_configuring_vxlan_bgp_evpn.html)
- [vSphere — 표준 스위치 · 포트 그룹 보안 정책](https://techdocs.broadcom.com/us/en/vmware-cis/vsphere/vsphere/7-0/vsphere-networking/networking-policies/security-policy/configure-the-security-policy-for-a-vsphere-standard-switch-or-port-group.html)
- [Cisco ASAv 소개 — 라이선스 없을 때 제한](https://www.cisco.com/c/en/us/td/docs/security/asa/asa912/asav/quick-start-book/asav-912-qsg/asav_intro.html)
