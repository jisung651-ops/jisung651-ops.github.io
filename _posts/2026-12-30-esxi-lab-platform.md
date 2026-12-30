---
date: 2026-12-30 12:00:00 +0900
title: "ESXi 한 대로 실습 랩 플랫폼 만들기: 골든 이미지 · 링크드 클론 · guestinfo"
description: "실습 VM 을 이름과 역할만 골라 1분 안에 찍어 내는 구조. 읽기 전용 골든 이미지와 링크드 클론, 네트워크가 없는 VM 에 설정을 건네는 guestinfo 와 cloud-init, 인터넷 없는 망을 위한 묶음, 서명한 업그레이드, 그리고 만들면서 걸린 것들"
tags: [ESXi, VMware, cloud-init, labkit, Automation]
---

실습 랩을 다시 만들 때마다 같은 일을 했습니다. VM 을 배포하고, 콘솔에 들어가 IP 와 계정을 넣고, 패키지를 깝니다. 한 대면 10분이지만 열 대면 오후가 갑니다. 그래서 ESXi 한 대 위에서 그 반복을 대신하는 컨트롤러(labkit)를 만들었습니다. [앞 글]({% post_url 2026-12-30-labkit-intent-to-fabric %})이 그 위에서 EVPN 패브릭을 짓는 이야기였다면, 이 글은 그 아래 **VM 을 찍어 내는 바닥**의 이야기입니다.

<div class="callout" markdown="1">
**이 글에서 알게 되는 것**

- 골든 이미지와 링크드 클론으로 VM 을 몇 초 만에, 디스크를 거의 안 쓰고 만드는 원리
- 아직 네트워크가 없는 VM 에게 이름 · IP · 계정을 건네는 통로(guestinfo + cloud-init)
- 인터넷이 없는 망에서 쓸 배포물과, 그 배포물을 믿고 업그레이드하는 방법(서명)
- 만들면서 실제로 걸린 문제와 원인
</div>

## 1. 배경: 무엇이 느렸나

처음 만든 방식은 단순했습니다. Ubuntu 이미지를 데이터스토어에 두고, 노드마다 디스크를 복사하고, 켠 뒤 SSH 로 들어가 설정합니다. 문제가 셋이었습니다.

| 문제 | 왜 |
|---|---|
| 디스크 복사가 느리고 큼 | 노드마다 수 GB 를 통째로 복사, 25 GB 디스크면 25 GB 를 다 잡음 |
| 켠 뒤 들어갈 길이 없음 | IP 를 정하기 전에는 SSH 를 못 함. DHCP 가 없는 실습 망이 많음 |
| 인터넷이 없음 | 패키지 · 컨테이너 이미지를 받을 곳이 없음 |

세 가지를 각각 링크드 클론, guestinfo, 묶음 배포로 풀었습니다.

![노드 하나가 만들어지는 길](/assets/img/labplat/node-flow.svg)

## 2. 동작 원리

### 2-1. 골든 이미지와 링크드 클론

VMware 의 가상 디스크는 부모 · 자식 관계를 가질 수 있습니다. 자식 디스크(delta)는 부모를 읽기 전용으로 참조하고, **바뀐 블록만** 자기에게 씁니다. 스냅숏이 이 구조이고, 링크드 클론은 이 구조로 새 VM 을 만드는 것입니다.

| | 전체 복사 | 링크드 클론 |
|---|---|---|
| 만드는 시간 | 디스크 크기에 비례 | 몇 초 |
| 처음 쓰는 공간 | 디스크 전체 (thick 이면 크기 그대로) | 약 1 MB |
| 부모 이미지 | 없어도 됨 | 지우거나 고치면 안 됨 (모든 노드가 참조) |
| 읽기 성능 | 독립 | 부모를 같이 읽음. 실습 규모에서는 차이를 못 느낌 |

그래서 골든 이미지를 작게, 그리고 **바꾸지 않는 것**으로 만드는 게 중요했습니다. 패키지를 줄이고(VM 용 커널만, 펌웨어 · snapd · 자동 업데이트 제거) 첫 버전 2.0 GB 를 0.78 GB 로 줄였습니다. 노드가 이미지보다 큰 디스크를 원하면 thin 데이터 디스크를 하나 더 붙이고 첫 부팅에 LVM 으로 합칩니다.

VM 은 govc(VMware 의 오픈소스 CLI, govmomi)로 만듭니다. 핵심 인자만 남기면 이렇습니다.

```text
govc vm.create -on=false -c=2 -m=2048 -firmware=efi \
  -disk=<골든 이미지 vmdk> -link=true -disk.controller=pvscsi \
  -net=<포트 그룹> -net.adapter=vmxnet3 -net.address=00:50:56:3a:xx:yy \
  -annotation=<labkit 표시 + 주인 정보> lk-web-1
```

`-link=true` 가 지정한 디스크를 부모로 두고 delta 디스크를 만든다는 뜻입니다.

### 2-2. 네트워크가 없는 VM 에게 설정 건네기

VM 이 켜지는 순간에는 IP 가 없습니다. 그러니 네트워크로는 설정을 줄 수 없습니다. 보통의 답은 DHCP · PXE 지만 실습 망에는 없을 때가 많습니다. 여기서 쓴 통로는 **VM 속성**입니다.

ESXi 는 VM 설정(extraConfig)에 `guestinfo.` 로 시작하는 키를 두면, 게스트 안의 VMware Tools 가 그 값을 읽을 수 있게 해 줍니다. cloud-init 의 VMware 데이터소스는 이 중 두 키를 읽습니다.

| 키 | 내용 (labkit 이 넣는 것) |
|---|---|
| `guestinfo.metadata` | 인스턴스 ID, 호스트 이름, 네트워크 설정(netplan v2: MAC 으로 NIC 를 찾아 고정 IP · 기본 경로 · DNS) |
| `guestinfo.userdata` | `#cloud-config`: 계정 · SSH 키 · 암호 없는 sudo · 역할 파일 · 첫 부팅 명령 |
| `….encoding` | `gzip+base64`. 값이 길어서 압축해 넣음 |

그래서 노드 만들기는 "클론 → VM 속성에 두 값 넣기 → 켜기"로 끝납니다. 켜지면 cloud-init 이 속성을 읽어 이름 · IP · 계정을 맞추고, VMware Tools 가 새 IP 를 ESXi 에 알리면 컨트롤러가 그 IP 로 SSH 해 역할 점검을 합니다.

MAC 은 IP 에서 정합니다. VMware 가 수동 지정용으로 남겨 둔 `00:50:56` 대역 안에서 IP 끝 두 옥텟을 붙입니다(예: x.x.111.170 → `00:50:56:3a:6f:aa`). netplan 이 그 MAC 으로 NIC 를 찾으니 NIC 이름이 무엇이든 상관없고, ARP 표에서 MAC 만 봐도 어느 노드인지 압니다.

실제 노드 만들기 로그입니다. 클릭부터 앱이 뜰 때까지 79초였습니다.

![노드 만들기 작업 로그](/assets/img/labplat/node-job.jpg)

| 시각 | 단계 | 걸린 시간 |
|---|---|---|
| 23:26:09 | 계획 (IP · 크기) → VM 만들기 | 1초 |
| 23:26:10 | 전원 → VMware Tools 가 IP 알림 | 42초 (부팅 + cloud-init) |
| 23:26:52 | 준비 확인 (cloud-init 끝 + 역할 점검) | 3초 |
| 23:26:55 | 앱(uptime-kuma) 올리기 | 33초 |

### 2-3. IP 고르기: 세 군데를 다 본다

IP 풀에서 다음 빈 주소를 고를 때 세 가지를 뺍니다.

| 빼는 것 | 어디서 아나 |
|---|---|
| 이미 있는 노드의 IP | ESXi VM 주석에 적어 둔 값 |
| 패브릭 장비 관리 주소 | 컨트롤러의 패브릭 정보 |
| 실제로 응답하는 주소 | ping 을 보낸 뒤 ARP 표(`ip neigh`) |

세 번째에서 ping 응답이 아니라 **ARP 표**를 보는 이유가 있습니다. 방화벽이 ICMP 를 막아도 같은 L2 에 있으면 ARP 응답은 옵니다. 대신 같은 L2 일 때만 의미가 있습니다.

### 2-4. 인터넷이 없는 망: 다 들고 간다

OVA 하나 안에 OS, 포털, 노드 골든 이미지, 앱 컨테이너 이미지 8개를 넣었습니다(2.54 GiB). 컨트롤러가 사설 컨테이너 저장소(registry)를 띄우고, 노드는 그곳에서 앱 이미지를 받습니다. 노드의 시계는 ESXi 호스트 시간을 따르게 했습니다. NTP 서버가 없을 수도 있기 때문입니다.

![컨트롤러 콘솔 첫 화면](/assets/img/labplat/console-ready.jpg)

배포한 컨트롤러를 처음 켜면 콘솔에 포털 주소, 인증서 지문, 8자리 설정 코드가 나옵니다. 브라우저에서 그 코드를 넣어야 첫 설정이 열립니다. VM 콘솔을 볼 수 있는 사람, 즉 ESXi 에 접근할 수 있는 사람만 첫 설정을 할 수 있게 한 것입니다. 포털 인증서는 VM 마다 첫 부팅에 새로 만듭니다(EC P-256, SAN 에 지금 주소). 콘솔 지문과 브라우저 경고 창의 지문이 같으면 그 컨트롤러가 맞습니다.

### 2-5. 업그레이드는 서명한 묶음만

OVA 를 다시 깔지 않고 포털에서 업그레이드 묶음을 올리게 했습니다. 그러면 "이 묶음이 내가 만든 것이 맞나"를 확인해야 합니다. 별도 PKI 없이 OpenSSH 의 `ssh-keygen -Y` 서명을 썼습니다.

| 단계 | 하는 일 |
|---|---|
| 만들 때 | 파일마다 sha256 목록을 만들고 ed25519 키로 서명 (`ssh-keygen -Y sign`, namespace `labkit-release`) |
| 받을 때 | 컨트롤러에 든 공개 키로 서명 확인, 파일마다 해시 대조 |
| 거절 | 서명 없음 · 다른 키 · 한 파일이라도 다름 · 자료 형식이 더 옛 판인 묶음 |
| 설치 뒤 | 새 코드를 시험 import → 바꿈 → 재시작. 90초 안에 포털이 안 뜨면 이전 판으로 |

같은 방식으로 공개 배포물의 sha256 목록에도 서명했습니다. 받는 사람은 별도 도구 없이 `ssh-keygen -Y verify` 로 확인할 수 있습니다. macOS, Linux, Windows 10 · 11 에 다 들어 있는 명령입니다.

## 3. 만들면서 걸린 것

실제로 시간을 가장 많이 쓴 것은 기능보다 이런 문제들이었습니다.

| 증상 | 원인 | 고침 |
|---|---|---|
| 노드 부팅이 매번 30초 늦음 | 내 cloud-init 설정 `90-labkit.cfg` 를 패키지의 `90_dpkg.cfg` 가 뒤에서 덮음 → 다른 클라우드 메타데이터를 찾느라 DHCP 를 30초 기다림 | 파일 이름을 `99-labkit.cfg` 로. 부팅 70초 → 28.5초 |
| 노드 디스크가 크기 그대로 할당됨 | 데이터스토어 복사(`datastore.cp`)는 thin 지정이 안 됨 | 링크드 클론 + thin 데이터 디스크 |
| 첫 노드가 initramfs 셸로 떨어짐 | 이미지 빌드 중 chroot 안 `update-grub` 이 root 를 빌드용 장치 이름으로 적음 | 빌더가 grub.cfg 를 실제 LV 경로로 고치고, 남아 있으면 빌드 실패 |
| 컨트롤러 첫 부팅이 멈춤 | 첫 부팅 스크립트가 포털을 재시작하는데, 포털은 첫 부팅 스크립트가 끝나길 기다림 (교착) | 첫 부팅 중에는 재시작하지 않음 |
| DHCP 없는 망에서 부팅 2분 대기 | cloud-init 기본값이 DHCP 응답을 기다림 | DHCP 를 선택 사항으로, 고정 IP 는 콘솔 메뉴에서 |
| 두 번째 컨트롤러가 첫 컨트롤러의 노드를 지움 | VM 주석에 "labkit 노드" 표시만 있고 주인이 없었음 | 주석에 주인을 적고, 남의 노드는 목록 · 조작 모두 제외 |
| 지운 노드의 IP 를 몇 분간 안 줌 | ARP 표에 남은 옛 기록(STALE)을 "쓰는 중"으로 봄 | MAC 이 labkit 규칙 MAC 이면 지운 노드의 흔적으로 봄 |
| 콘솔의 설정 코드를 잘못 읽음 | 콘솔 글꼴에서 Z 와 2 가 거의 같음 | 코드에서 Z · S · B 를 빼고, 입력은 Z→2 · S→5 · B→8 로 맞춰 비교 |

첫 줄이 가장 아까웠습니다. 기능은 다 동작하는데 노드마다 30초씩 늦었고, cloud-init 설정 파일이 **이름 순서로 합쳐진다**는 것을 놓친 탓이었습니다.

## 4. 표준과 용어

| 용어 | 뜻 |
|---|---|
| 골든 이미지 | 모든 노드의 출발점이 되는, 바꾸지 않는 디스크 이미지 |
| 링크드 클론 | 부모 디스크를 읽기 전용으로 공유하고 바뀐 블록만 delta 디스크에 쓰는 VM |
| thin 디스크 | 실제로 쓴 만큼만 데이터스토어 공간을 차지하는 디스크 |
| guestinfo | VM 설정에 넣어 게스트가 VMware Tools 로 읽을 수 있는 키 · 값 |
| cloud-init | 첫 부팅에 메타데이터 · 사용자 데이터를 읽어 이름 · 네트워크 · 계정 등을 맞추는 도구 |
| 데이터소스 | cloud-init 이 메타데이터를 읽어 오는 곳. VMware, EC2, NoCloud 등 |
| netplan v2 | Ubuntu 의 네트워크 설정 형식. cloud-init 네트워크 설정도 같은 형식 |
| OVA | VM 정의(OVF)와 디스크를 묶은 배포 파일 하나 |

## 5. 설계 판단

| 고민 | 고른 것 | 버린 것과 이유 |
|---|---|---|
| ESXi 다루기 | govc (단일 실행 파일) | vCenter API · pyVmomi 는 단독 ESXi 실습에 무겁고 의존성이 많음 |
| 첫 부팅 설정 | guestinfo + cloud-init | DHCP · PXE 는 실습 망에 없을 때가 많음. 콘솔 자동 입력은 깨지기 쉬움 |
| 노드 디스크 | 링크드 클론 | 전체 복사는 느리고 공간을 많이 씀 |
| 인터넷 | 다 넣은 OVA + 사설 저장소 | 받아 오는 방식은 닫힌 망에서 안 됨 |
| 업그레이드 신뢰 | `ssh-keygen -Y` 서명 | 별도 PKI 는 실습 도구에 과함. OpenSSH 는 어디에나 있음 |
| 언어 | Python 표준 라이브러리 위주, 화면은 빌드 없는 JavaScript | 닫힌 망에서 의존성 설치가 어려움 |

## 6. 확인

| 확인 | 기대 |
|---|---|
| 노드 디스크 크기 | 만든 직후 delta 디스크가 MB 단위 |
| 첫 부팅 | 콘솔 입력 없이 이름 · IP · SSH 키가 맞음 |
| VM 속성 | ESXi 에서 VM 설정을 보면 `guestinfo.metadata` · `guestinfo.userdata` 가 있음 |
| 노드 안 | `cloud-init status` 가 done, `/var/lib/labkit/ready` 가 있음 |
| 업그레이드 | 서명 없는 묶음 · 파일 하나 고친 묶음은 거절 |

## 7. 자주 하는 실수

| 실수 | 결과 | 바로잡기 |
|---|---|---|
| 골든 이미지를 고치거나 옮김 | 그 이미지를 부모로 쓰는 노드가 전부 깨짐 | 새 판은 새 파일로, 옛 판은 노드가 다 없어질 때까지 둠 |
| cloud-init 설정 파일 이름을 아무렇게나 | 뒤 번호 파일이 내 설정을 덮음 | `99-` 처럼 마지막에 오게 |
| 이미지에 `instance-id` 를 고정 | cloud-init 이 "이미 한 VM"으로 보고 첫 부팅 설정을 건너뜀 | 노드마다 다른 instance-id |
| 같은 ESXi 를 두 도구가 같이 관리 | 서로의 VM 을 자기 것으로 봄 | VM 주석이나 폴더로 주인을 표시 |
| ping 응답만으로 빈 IP 판단 | ICMP 를 막은 장비와 충돌 | 같은 L2 면 ARP 표까지 |
| 배포물에 빌드 흔적을 남김 | 빌드 VM 이름 · 로그 · 개인 정보가 나감 | 봉인 단계에서 로그 · 키 · 인증서 지우고, 남아 있으면 빌드 실패 |

## 8. 확인 문제

<details markdown="1">
<summary>1. 링크드 클론 노드가 처음에 1 MB 정도만 차지하는 이유는?</summary>

디스크 내용은 읽기 전용 부모(골든 이미지)를 함께 쓰고, 노드 자신의 delta 디스크에는 바뀐 블록만 쓰기 때문입니다.
</details>

<details markdown="1">
<summary>2. IP 가 없는 VM 에게 IP 설정을 어떻게 건넸나요?</summary>

VM 설정의 `guestinfo.metadata` 에 netplan 형식의 네트워크 설정을 넣었습니다. 게스트 안의 cloud-init 이 VMware 데이터소스로 그 값을 읽어 적용합니다. 네트워크가 아니라 하이퍼바이저를 통로로 쓰는 것입니다.
</details>

<details markdown="1">
<summary>3. 빈 IP 를 고를 때 ping 대신 ARP 표를 보는 이유는?</summary>

ICMP 를 막은 장비도 같은 L2 에서는 ARP 에 응답하기 때문입니다. 다만 다른 서브넷의 주소에는 쓸 수 없습니다.
</details>

<details markdown="1">
<summary>4. 업그레이드 묶음의 파일 하나가 바뀌면 어떻게 되나요?</summary>

서명은 파일별 sha256 목록에 대한 것이므로, 목록과 실제 해시가 다르면 설치를 거절합니다. 목록 자체를 바꾸면 서명 확인이 실패합니다.
</details>

<details markdown="1">
<summary>5. cloud-init 설정 파일 이름 하나 때문에 부팅이 30초 늦어진 이유는?</summary>

`/etc/cloud/cloud.cfg.d/` 의 파일은 이름 순서로 합쳐져 뒤의 값이 앞을 덮습니다. 내 `90-labkit.cfg` 가 패키지의 `90_dpkg.cfg` 보다 앞이라 데이터소스 목록이 덮였고, cloud-init 이 다른 데이터소스를 찾느라 DHCP 를 기다렸습니다.
</details>

## 참고 문서

- [cloud-init — VMware 데이터소스 (guestinfo)](https://docs.cloud-init.io/en/latest/reference/datasources/vmware.html)
- [cloud-init — 네트워크 설정 v2 형식](https://docs.cloud-init.io/en/latest/reference/network-config-format-v2.html)
- [govc 사용법 (govmomi)](https://github.com/vmware/govmomi/blob/main/govc/USAGE.md)
- [ssh-keygen 매뉴얼 (-Y sign · verify)](https://man.openbsd.org/ssh-keygen)
- [docker image save](https://docs.docker.com/reference/cli/docker/image/save/)
- [labkit 공개 저장소](https://github.com/jisung651-ops/labkit)
