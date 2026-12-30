---
title: "PNETLab 에서 EVPN 패브릭 만들다 막힌 곳 10가지"
description: "Nexus 9000v, Arista vEOS 를 PNETLab 에 올려 VXLAN EVPN 패브릭을 만들면서 가상 환경 때문에 생긴 문제와 해결 방법"
tags: [PNETLab, Nexus9000v, EVPN, VXLAN, MTU]
---

과정 파이널 프로젝트로 데이터센터 두 곳을 잇는 VXLAN EVPN 패브릭을 만들었습니다. 실장비는 없었고 ESXi 한 대 위에 PNETLab 을 올려 Nexus 9000v, Arista vEOS, IOL 라우터 약 37대를 띄웠습니다.

설계보다 시간을 더 잡아먹은 건 **가상 환경 자체**였습니다. 실장비라면 생기지 않았을 문제들입니다. 같은 환경으로 실습하시는 분이 같은 곳에서 하루씩 날리지 않도록 정리해 둡니다.

환경은 이랬습니다.

| 항목 | 값 |
|---|---|
| 가상화 | ESXi 1대 위에 PNETLab VM 3대 |
| 장비 이미지 | Nexus 9000v 10.2(4), 10.3(8) lite / Arista vEOS 4.29 / IOL / ASAv |
| PNET 밖 연결 | PNET 의 Cloud N = 리눅스 브리지 pnetN = ESXi 포트 그룹 |

처음에는 PNET 한 대였는데 메모리가 모자라 사이트별로 세 대로 나눴습니다. 그 뒤로는 PNET 끼리 ESXi 포트 그룹으로 이었고, 문제 절반이 여기서 나왔습니다.

---

## 1. 멀쩡하던 장비 핑이 갑자기 끊긴다

Zabbix 에 빨간불이 들어와서 장비에 들어가 보면 장비는 멀쩡했습니다. 한참 뒤에 찾은 원인은 **같은 랩을 다른 계정으로 한 번 더 연 것**이었습니다.

PNET 은 같은 `.unl` 파일이라도 사용자마다 세션을 따로 만들고 노드도 따로 띄웁니다. 그런데 Cloud(pnetN 브리지)는 세션과 상관없이 PNET 전체가 같이 씁니다. 그래서 같은 장비가 **같은 IP, 같은 MAC 으로 하나 더** 뜨고 서로 충돌합니다.

해결은 간단합니다. 복제된 세션을 닫고, 그 뒤로는 "랩은 공유 세션 하나로만 연다"를 지켰습니다. 누가 어느 세션에 있는지는 PNET VM 에서 DB 로 바로 볼 수 있습니다.

```bash
mysql -upnetlab -ppnetlab pnetlab_db -e 'select pod,username,lab_session from users;'
```

참고로 `/opt/unetlab/tmp/<N>` 의 N 은 POD 번호도, 웹 계정 번호도 아닌 **세션 ID** 입니다. 이것 때문에도 한참 헷갈렸습니다.

## 2. PNET 끼리 잇자마자 STP 로그가 폭주한다

사이트 사이 DCI 링크용으로 ESXi 포트 그룹 두 개를 만들고 연결하자마자 STP 로그가 쏟아졌습니다.

원인은 두 가지가 겹친 것이었습니다.

- 포트 그룹 두 개를 **둘 다 VLAN ID 0** 으로 만들어서, 표준 vSwitch 안에서 하나의 L2 로 합쳐졌습니다.
- Nexus 9000v 는 모든 포트가 **같은 MAC** 을 쓰고, 포트 기본값이 L2(VLAN 1) 입니다.

포트 그룹마다 VLAN ID 를 다르게 주고(여기서는 101, 102), 장비 포트는 **연결하기 전에** `no switchport` 로 L3 로 바꿔서 해결했습니다.

그리고 ESXi 포트 그룹은 보안 설정 세 가지(무차별 모드, MAC 주소 변경, 위조 전송)를 모두 허용해야 PNET 안 장비의 프레임이 지나갑니다. 이건 PNET 을 ESXi 에 올릴 때 늘 하는 설정이라 빼먹기 쉽습니다.

## 3. EVPN 세션이 붙었다 끊겼다를 반복한다

BGP EVPN 세션이 Up 은 되는데 몇 분마다 holdtimer 만료로 끊겼습니다.

ESXi vSwitch 와 포트 그룹은 MTU 9000 으로 맞춰 뒀는데, **PNET VM 안의 NIC 와 브리지가 1500** 이었습니다. 작은 keepalive 는 지나가니까 세션은 올라오지만, 큰 BGP UPDATE 는 버려집니다. 그래서 "붙긴 하는데 계속 끊기는" 이상한 모양이 나옵니다.

PNET VM 안에서도 9000 으로 올리고, 재부팅 뒤에도 남도록 `/etc/network/interfaces` 에 넣었습니다.

```
post-up ip link set eth5 mtu 9000
post-up ip link set pnet5 mtu 9000
```

VXLAN 은 헤더가 50바이트 붙으니까 경로 전체를 9000 으로 맞춰야 합니다. 확인은 DF 비트를 켜고 큰 핑으로 합니다.

```
ping 10.0.0.2 df-bit packet-size 8972
```

## 4. N9Kv 에 SSH 가 인사말도 없이 끊긴다

Ansible 로 Day-1 설정을 넣으려는데 SSH 가 바로 끊겼습니다. 9000v 가 **RSA 키 없이 부팅된** 경우였습니다. Day-0 설정에 한 줄 넣어 두면 됩니다.

```
ssh key rsa 2048 force
```

## 5. 재부팅했더니 `loader>` 에서 멈춘다

boot 변수가 비어 있으면 재부팅 때 loader 에서 멈춥니다. 처음 부팅 때 `Error 9` 를 내고 loader 로 떨어지는 경우도 있었습니다.

```
dir bootflash: | include nxos
boot nxos bootflash:<파일 이름>
copy running-config startup-config
```

이게 몇 번 터진 뒤로 Zabbix 에 "boot 변수가 비어 있음" 항목을 넣어서 재부팅 전에 미리 잡았습니다.

## 6. 밤사이 재시작한 장비에 Ethernet 포트가 하나도 없다

이게 제일 무서웠습니다. 아침에 보니 장비가 밤사이 재시작돼 있었고, `interface ethernet1/1` 을 치면 `Invalid range` 가 나왔습니다. 포트 64개가 아예 없었습니다.

메모리가 91% 까지 찬 뒤 포트 모듈 서비스가 다시 시작되면서 포트를 만들지 못한 것이었습니다.

여기서 중요한 건 **저장하지 말고 `reload`** 하는 것입니다. 이 상태로 저장하면 startup-config 의 포트 설정까지 지워집니다. 다른 계정으로 같은 장비에 들어와 있는 사람이 있다면 저장하지 말라고 먼저 알려 두세요.

그리고 9000v 는 **RAM 을 8GB 아래로 줄이지 마세요.** 실제로 대당 5.8~7.4GB 를 썼습니다. 메모리가 빠듯하면 OSPF hello 를 가끔 놓쳐서 이웃이 10분마다 끊기기도 합니다.

## 7. 트래픽 그래프에 몇 Tbps 가 찍힌다

Zabbix 공식 Nexus 템플릿을 붙였더니 실습 랩에서 Tbps 단위 트래픽이 찍혔습니다. 9000v 가 64비트 카운터 값을 **2³² 배로 부풀려서** 보내기 때문입니다.

공식 템플릿을 복사해서 Ethernet 과 포트 채널 항목에만 2³² 로 나누는 전처리를 넣은 보정 템플릿을 만들어 썼습니다. 실장비라면 공식 템플릿을 그대로 쓰면 됩니다.

## 8. `suppress-arp` 가 거부된다

ARP 억제를 켜려는데 명령이 거부됐습니다. 9000v 는 TCAM 영역을 먼저 나눠 줘야 합니다.

```
hardware access-list tcam region racl 512
hardware access-list tcam region arp-ether 256 double-wide
copy running-config startup-config
reload
```

재부팅이 필요하니 리프를 한 대씩 순서대로 하는 게 좋습니다.

## 9. BFD 가 안 올라온다

PNET 가상 이미지(IOL, 9000v, vEOS)에서는 BFD 가 제대로 동작하지 않았습니다. 시간을 꽤 쓰다가 결국 BFD 를 빼고 기본 타이머로 갔습니다. 실습 설계에 BFD 가 있다면 처음부터 빼 두는 걸 권합니다.

## 10. ASAv 를 지나는 핑이 갑자기 막힌다

어느 날부터 ASAv 를 지나는 트래픽이 막혔습니다. 평가판 라이선스의 **연결 한도 100** 을 Zabbix 프록시의 SNMP 연결(약 108개)이 다 쓰고 있었습니다.

```
clear conn all protocol udp address <프록시 주소>
```

`all` 을 빼면 장비 자신으로 온 연결은 지워지지 않습니다. 이 사건은 패킷 캡처로 확인한 과정까지 따로 정리할 예정입니다.

---

## 덤: PNET 탓인 줄 알았는데 아니었던 것

사이트 간 BGP, EVPN, Multi-Site 가 전부 Up 인데 호스트끼리 통신이 안 된 적이 있습니다. 처음엔 PNET 브리지가 VXLAN 을 버린다고 의심했는데, PNET VM 안에서 브리지를 `tcpdump` 해 보니 VXLAN 패킷은 상대 BGW 까지 잘 도착하고 있었습니다.

진짜 원인은 9000v BGW 가 PIP 로 보내는데 상대는 VIP 만 알고 있어서 버린 것이었습니다. 이 과정은 다음 글에서 따로 다루겠습니다.

PNET 을 의심하게 되면 **먼저 해당 브리지에서 `tcpdump`** 해 보세요. 브리지에 패킷이 보이면 PNET 은 할 일을 한 겁니다.

## 처음 만들 때 해 둘 것

- 공유 세션을 하나 정하고, 같은 랩을 다른 계정으로 따로 열지 않기
- Cloud 번호, ESXi 어댑터, 용도를 표로 먼저 정리하기 (Cloud N = pnetN = 어댑터 N+1)
- PNET 사이 포트 그룹은 VLAN ID 를 서로 다르게, 보안 3종 허용, MTU 9000
- PNET VM 안 NIC 와 브리지도 MTU 9000, 재부팅 뒤에도 남게
- 9000v Day-0 에 `ssh key rsa 2048 force` 와 `boot nxos ...` 넣고 저장
- 9000v RAM 8GB 유지
- BFD 는 계획에서 빼기

전체 문제 목록(IOL, VPCS, 관리 서버 쪽 포함)은 [포트폴리오의 PNET 환경 문서](https://github.com/jisung651-ops/dc-netops-portfolio/blob/main/01-dc-mgmt-automation/8_PNET_%ED%99%98%EA%B2%BD_%EC%9D%B4%EC%8A%88%EC%99%80_%ED%95%B4%EA%B2%B0.md)에 있습니다.
