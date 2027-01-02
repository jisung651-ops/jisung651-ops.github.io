---
date: 2027-01-02 00:35:00 +0900
order: 35
part: BGP
title: "35. BGP 장애를 좁히는 다섯 질문과 명령 모음"
description: "세션, 수신, 최적 경로, 라우팅 테이블, 돌아오는 길. 다섯 질문으로 BGP 장애를 좁히는 순서와 증상별 원인 표, IOS · NX-OS · EOS 명령 대응표를 한곳에 모았습니다."
tags: [BGP, 트러블슈팅, show 명령, NX-OS, Arista]
---

BGP 장애를 볼 때 가장 흔한 실수는 설정부터 여는 것입니다. 설정은 수십 줄이고 대부분은 이번 문제와 상관이 없습니다. 경로가 **어디까지 왔는지**를 먼저 찾으면 볼 설정이 두세 줄로 줄어듭니다.

<div class="callout" markdown="1">
**이 글에서 알게 되는 것**

- 어떤 BGP 장애든 똑같이 시작하는 다섯 질문
- 증상에서 바로 원인으로 가는 표
- IOS, NX-OS, EOS에서 같은 것을 보는 명령
- 고치기 전에 남겨 둘 것
</div>

## 1. 다섯 질문

![BGP 장애를 좁히는 순서](/assets/img/bgp/trouble.svg)

> `< >` 안은 내 환경에 맞는 값으로 바꿔 넣습니다. 예: `<피어 IP>` → `10.0.0.2` (상대 라우터의 BGP 주소), `<목적지>` → `8.8.8.8`

| 순서 | 질문 | 명령 (IOS) | "아니오"면 |
|---|---|---|---|
| 1 | 세션이 맺어졌나 | `show ip bgp summary` | [22편]({% post_url 2027-01-02-bgp-session %}) |
| 2 | 경로를 받았나 | `show ip bgp neighbors <피어 IP> routes` | 상대가 안 줬거나 내가 걸렀음. [29편]({% post_url 2027-01-02-bgp-route-security %}) |
| 3 | 최적 경로인가 | `show ip bgp <목적지>` | [24편]({% post_url 2027-01-02-ibgp-rules %}), [26편]({% post_url 2027-01-02-bgp-best-path %}) |
| 4 | 라우팅 테이블에 있나 | `show ip route <목적지>` | [23편]({% post_url 2027-01-02-bgp-update-rib %}) |
| 5 | 돌아오는 길도 있나 | 상대 쪽에서 1~4를 반복 | [24편]({% post_url 2027-01-02-ibgp-rules %})의 블랙홀 |

**위에서부터 순서대로** 봅니다. 3번이 "예"면 세션과 필터는 더 볼 필요가 없습니다.

5번을 빠뜨리는 일이 많습니다. ping은 왕복입니다. 가는 길만 완벽해도 실패합니다. 그리고 ping을 칠 때 출발지를 안 정하면 나가는 인터페이스 주소를 쓰는데, 상대가 그 링크 주소를 모르면 멀쩡한 경로를 고장으로 오해합니다.

```text
ping 6.6.6.6 source loopback0
```

## 2. 증상별 원인

### 2-1. 세션

| 보이는 것 | 원인 | 고치는 곳 |
|---|---|---|
| `Idle`, 메시지 0 / 0, `never` | 피어로 가는 길 없음 | IGP 또는 정적 경로 |
| `no route to peer` | 위와 같음 | 위와 같음 |
| `Active`에서 안 바뀜 | TCP 실패 | 상대 설정, 방화벽, MD5 |
| `Connection refused by remote host` | 상대가 내 주소를 모름 | `update-source` |
| `2/2 (peer in wrong AS)` | ASN 틀림 | `remote-as` |
| `4/0 (hold time expired)` | KEEPALIVE가 안 옴 | 회선, CPU, 물리 주소로 맺은 iBGP |
| `Idle (Admin)` | 누가 `shutdown`을 넣음 | `no neighbor <피어 IP> shutdown` |
| `Idle (PfxCt)` | 최대 개수 초과 | 상대 확인 후 `clear` |
| eBGP 루프백이 `Idle` | 직접 연결 검사 | `ebgp-multihop` 또는 `disable-connected-check` |
| 맺어졌다가 경로를 보낼 때 끊김을 반복 | MTU. 작은 메시지만 통과 | 구간 MTU, `ping size 1500 df-bit` |

마지막 줄은 놓치기 쉽습니다. OPEN과 KEEPALIVE는 작아서 통과하고, 경로를 잔뜩 실은 UPDATE만 못 지나갑니다. Established가 된 뒤 Hold Time마다 끊기면 의심합니다.

### 2-2. 경로

| 보이는 것 | 원인 | 고치는 곳 |
|---|---|---|
| PfxRcd가 0 | 상대가 광고 안 함, 또는 필터 | 상대의 `advertised-routes` |
| `network`를 넣었는데 내 표에도 없음 | 라우팅 테이블에 똑같은 프리픽스 없음 | 마스크, Null0 |
| `*`는 있고 `>`가 없음 | next-hop에 못 감 | `next-hop-self` |
| `r>` | 더 믿을 만한 경로가 이미 있음 | 보통 정상 |
| 옆 라우터엔 있고 나는 없음 | iBGP 경로를 iBGP로 안 넘김 | 풀 메시, RR |
| RR이 있는데 일부만 못 받음 | 일반 피어끼리는 반사 안 함 | 클라이언트 지정 |
| AS_PATH에 내 번호가 있어 버려짐 | 같은 ASN을 여러 곳에서 씀 | `allowas-in`, ASN 재설계 |
| 정책을 바꿨는데 그대로 | 다시 적용 안 함 | `clear ip bgp <피어 IP> soft` |
| 정책을 넣었더니 전부 사라짐 | route-map 끝의 보이지 않는 거부 | 마지막에 빈 `permit` |
| 두 길인데 하나만 씀 | 조건이 다름 | [28편]({% post_url 2027-01-02-bgp-load-balancing %})의 표 |

### 2-3. 통신

| 보이는 것 | 원인 |
|---|---|
| 양 끝 표는 정상, 가운데서 멈춤 | 가운데 라우터가 목적지를 모름 |
| 한 방향만 됨 | 돌아오는 경로 없음, 방화벽을 비대칭으로 지남 |
| 작은 ping은 되고 파일 전송이 멈춤 | MTU |
| 없는 주소로 보내면 TTL이 다 될 때까지 돎 | 요약에 Null0 없음 |

### 2-4. VRF와 EVPN

| 보이는 것 | 원인 |
|---|---|
| 세션은 정상, EVPN 경로만 0 | 한쪽이 address-family를 안 켬 |
| BGP 표에는 있고 VRF에 없음 | RT가 안 맞음, 확장 community를 안 보냄 |
| next-hop이 스파인 | eBGP EVPN에서 next-hop이 바뀜 |
| 출구가 둘인데 하나만 보임 | RD가 같아 RR이 하나만 반사 |
| `show ip bgp`가 비어 있음 | VRF를 안 적음 |

Arista의 이런 줄도 실제로 만났습니다.

```text
BGP is disabled for VRF TN-CLOUD-CUST (Missing Router ID)
```

그 VRF에 IP를 가진 인터페이스가 없어 라우터 ID를 고르지 못한 것입니다. 이 장비에서는 그 VRF의 BGP 피어가 필요 없어 그대로 뒀습니다. 피어를 맺어야 한다면 VRF 아래에 `router-id`를 적습니다.

## 3. 장비별 명령

| 볼 것 | IOS · IOS-XE | NX-OS | Arista EOS |
|---|---|---|---|
| 피어 요약 | `show ip bgp summary` | `show bgp ipv4 unicast summary` | `show ip bgp summary` |
| 모든 address-family 요약 | `show bgp all summary` | `show bgp all summary vrf all` | `show bgp summary` |
| 경로 하나 자세히 | `show ip bgp 10.0.0.0/24` | `show bgp ipv4 unicast 10.0.0.0/24` | `show ip bgp 10.0.0.0/24 detail` |
| 보낸 경로 | `show ip bgp neighbors <피어 IP> advertised-routes` | `show bgp ipv4 unicast neighbors <피어 IP> advertised-routes` | `show ip bgp neighbors <피어 IP> advertised-routes` |
| 받은 원본 | `... received-routes` | `... received-routes` | `... received-routes` |
| 거른 뒤 | `... routes` | `... routes` | `... routes` |
| VRF 안 | `show ip bgp vpnv4 vrf A` | `show bgp vrf A ipv4 unicast` | `show ip bgp vrf A` |
| EVPN 요약 | `show bgp l2vpn evpn summary` | `show bgp l2vpn evpn summary` | `show bgp evpn summary` |
| 조용히 다시 적용 | `clear ip bgp <피어 IP> soft` | `clear bgp ipv4 unicast <피어 IP> soft` | `clear ip bgp <피어 IP> soft` |

`received-routes`는 IOS와 NX-OS에서 `soft-reconfiguration inbound`를 켜 둔 피어에만 됩니다.

같은 BGP라도 기본값이 다릅니다. 이기종 환경에서 가장 많이 걸리는 부분입니다.

| 항목 | IOS | NX-OS | EOS |
|---|---|---|---|
| eBGP AD | 20 | 20 | 200 |
| IPv4 피어 자동 활성화 | 예 | 아니오, 직접 켬 | 예 |
| community 보내기 | 안 보냄 | 안 보냄 | 안 보냄 |
| 요약 출력의 숫자 | PfxRcd = 받아들인 수 | 같음 | PfxRcd(받은 수)와 PfxAcc(받아들인 수)를 나눠 보여 줌 |

첫 줄은 실제 출력에서 보입니다. 부산 Border Leaf(EOS)의 eBGP 기본 경로입니다.

```text
 B E      0.0.0.0/0 [200/0] via 172.20.2.1, Ethernet3.210
```

`B E`는 eBGP인데 AD가 200입니다. IOS에 익숙하면 iBGP로 잘못 읽기 쉽습니다. OSPF와 같은 목적지를 배우면 IOS와 반대 결과가 나옵니다.

EOS의 PfxRcd와 PfxAcc는 아주 편합니다. 두 수가 다르면 **내 필터가 걸러 낸 것**입니다.

## 4. 고치기 전에 남길 것

1. `show ip bgp summary`와 문제 목적지의 `show ip bgp`, `show ip route`
2. `show logging`에서 `BGP-5-ADJCHANGE`와 `NOTIFICATION` 줄
3. 마지막으로 바뀐 설정과 시각
4. 정상일 때의 PfxRcd. 평소 값을 모르면 이상한지 알 수 없다

`clear ip bgp *`는 증거를 지우고 모든 피어를 끊습니다. 원인을 모를 때 가장 먼저 치고 싶은 명령이지만 **가장 나중에** 씁니다. 그 전에 `soft`로 해 보고, 그래도 안 되면 문제의 피어 하나만 끊습니다.

`debug`는 피어를 지정하고 짧게 켭니다. 경로가 많은 장비에서 `debug ip bgp updates`를 그냥 켜면 장비가 멈출 수 있습니다.

## 5. 시리즈 정리

| 묶음 | 글 | 한 줄 |
|---|---|---|
| 기본 | 21 · 22 · 23 | 믿지 않는 상대와 TCP로 맺고, 표 세 개를 거친다 |
| 내부 | 24 · 25 | iBGP는 한 번만 전한다. 그래서 RR이 있다 |
| 정책 | 26 · 27 · 28 | 위에서부터 비교한다. 나가는 길은 정하고, 들어오는 길은 부탁한다 |
| 운영 | 29 · 30 | 필터가 먼저다. 빠른 복구는 이미 쓰는 길로 모으는 것이다 |
| 확장 | 31 · 32 · 33 · 34 | 봉투는 그대로, 짐만 바뀐다. IPv6, VPN, MAC |

## 확인 문제

<details markdown="1">
<summary>1. 세션은 Established, PfxRcd는 5인데 특정 목적지가 라우팅 테이블에 없습니다. 어디부터 보나요?</summary>

세 번째 질문입니다. `show ip bgp <목적지>`로 그 경로가 5개 안에 있는지, `>`가 붙었는지 봅니다.
</details>

<details markdown="1">
<summary>2. EOS 요약에서 PfxRcd 68, PfxAcc 40입니다. 상대에게 연락해야 하나요?</summary>

먼저 내 입구 정책을 봅니다. 상대는 68개를 보냈고 내가 28개를 걸렀습니다.
</details>

<details markdown="1">
<summary>3. 세션이 맺어지고 정확히 3분 뒤 끊기기를 되풀이합니다. 무엇을 의심하나요?</summary>

MTU입니다. 작은 메시지로 세션은 맺어지지만 큰 UPDATE가 막혀 TCP가 멈추고, 뒤따르는 KEEPALIVE도 못 가 Hold Time 180초가 지나면 끊깁니다.
</details>

<details markdown="1">
<summary>4. 같은 목적지를 OSPF와 eBGP로 배웠습니다. IOS와 EOS의 결과는?</summary>

기본값이면 IOS는 eBGP(20)를, EOS는 OSPF(110)를 씁니다. EOS의 eBGP AD가 200이기 때문입니다.
</details>

## 참고 문서

- [RFC 4271 — BGP-4](https://www.rfc-editor.org/rfc/rfc4271) (6 오류 처리, 8 FSM)
- [RFC 4486 — Cease 하위 코드](https://www.rfc-editor.org/rfc/rfc4486)
- [RFC 7454 — BGP 운영과 보안](https://www.rfc-editor.org/rfc/rfc7454)
