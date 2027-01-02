---
date: 2027-01-02 00:29:00 +0900
order: 29
part: BGP
title: "29. BGP 경로 보안: 필터, 최대 개수, RPKI, Route Leak"
description: "BGP는 피어의 말을 그대로 믿습니다. 하이재킹과 Route Leak이 생기는 이유, 실제 외부 연동 장비에 넣은 필터 세 겹, RPKI가 막는 것과 못 막는 것을 정리합니다."
tags: [BGP, 보안, RPKI, prefix-list, Route Leak]
---

BGP에는 "그 대역이 정말 네 것이냐"고 묻는 절차가 없습니다. 피어가 광고하면 믿습니다. 내가 실수로 남의 대역을 광고해도 마찬가지입니다. 그래서 BGP 보안의 시작은 암호가 아니라 **필터**입니다.

<div class="callout" markdown="1">
**이 글에서 알게 되는 것**

- 하이재킹과 Route Leak(경로 유출)은 어떻게 다른가
- 연동 구간에 꼭 넣을 필터와 실제 설정
- `maximum-prefix`를 넘으면 무슨 일이 생기나
- RPKI가 막아 주는 것과 못 막는 것
</div>

## 1. 무엇이 잘못될 수 있나

| 사고 | 내용 | 주된 원인 |
|---|---|---|
| 하이재킹 | 남의 대역을 내 것처럼 광고. 더 긴 프리픽스면 거의 이김 | 공격 또는 오타 |
| Route Leak | 진짜 경로를 전하면 안 되는 곳에 전함 | 필터 없음 |
| 경로 폭증 | 갑자기 수십만 개가 들어와 메모리가 참 | 상대의 실수 |
| 세션 공격 | TCP 연결 끊기, 가짜 패킷 | 공격 |

가장 흔한 것은 공격이 아니라 실수입니다.

![Route Leak](/assets/img/bgp/route-leak.svg)

회선이 두 개인 고객이 한 통신사에서 배운 경로를 다른 통신사에 그대로 넘기는 그림입니다. 고객 회선이 통신사 사이의 길이 되어 꽉 차고, 그 길을 쓰던 모두가 느려집니다. 경로 자체는 진짜라 원본 검사로는 못 잡습니다.

## 2. 필터 세 겹

### 2-1. 첫째: prefix-list

부산 외부망은 방화벽 — 라우터 — Border Leaf로 이어집니다. 라우터(AS 65012)에는 이렇게 넣었습니다.

```text
ip prefix-list PL-DEFAULT seq 10 permit 0.0.0.0/0
ip prefix-list PL-WEB-NET seq 10 permit 10.2.210.0/24

router bgp 65012
 address-family ipv4 vrf TN-WEB
  neighbor 172.20.2.2 remote-as 65002
  neighbor 172.20.2.2 prefix-list PL-WEB-NET in
  neighbor 172.20.2.2 prefix-list PL-DEFAULT out
  neighbor 172.20.2.2 maximum-prefix 10
  neighbor 192.168.20.1 remote-as 65013
  neighbor 192.168.20.1 prefix-list PL-DEFAULT in
  neighbor 192.168.20.1 prefix-list PL-WEB-NET out
  neighbor 192.168.20.1 maximum-prefix 10
```

| 피어 | 받는 것 | 주는 것 |
|---|---|---|
| 데이터센터 (65002) | 웹 서버 대역 하나 | 기본 경로 하나 |
| 방화벽 (65013) | 기본 경로 하나 | 웹 서버 대역 하나 |

두 방향 모두 **한 줄씩만** 지나갑니다. 데이터센터 안에 대역이 몇 개든 밖에서는 웹 서버 대역만 보입니다. 결과도 그대로입니다.

```text
Neighbor        V           AS MsgRcvd MsgSent   TblVer  InQ OutQ Up/Down  State/PfxRcd
172.20.2.2      4        65002   15591   14637       81    0    0 1w2d            1
172.20.2.34     4        65002   15598   14635       81    0    0 1w2d            1
192.168.20.1    4        65013   88080   88112       81    0    0 5d05h           1
192.168.30.1    4        65013   88080   88112       81    0    0 5d05h           1
```

네 피어 모두 PfxRcd가 1입니다. 이 숫자를 미리 알고 있으면 장애 때 `2`나 `0`만 봐도 이상을 압니다.

prefix-list 문법은 `ge`와 `le`만 알면 됩니다.

| 식 | 맞는 것 |
|---|---|
| `10.0.0.0/8` | 정확히 10.0.0.0/8 |
| `10.0.0.0/8 le 24` | 10으로 시작하는 /8~/24 |
| `10.0.0.0/8 ge 24 le 24` | 10 안의 /24만 |
| `0.0.0.0/0` | 기본 경로만 |
| `0.0.0.0/0 le 32` | 전부 |

마지막 두 줄을 헷갈리면 "기본 경로만"이 "전부"가 됩니다. 끝에는 보이지 않는 거부가 있습니다.

### 2-2. 둘째: 상대도 같은 필터

Border Leaf(Arista)에도 짝이 되는 필터를 넣었습니다.

```text
ip prefix-list PL-DEFAULT-ONLY seq 10 permit 0.0.0.0/0
ip prefix-list PL-WEB-PUBLIC seq 10 permit 10.2.210.0/24

route-map RM-EXT-IN permit 10
   match ip address prefix-list PL-DEFAULT-ONLY
route-map RM-WEB-EXT-OUT permit 10
   match ip address prefix-list PL-WEB-PUBLIC
```

같은 규칙을 양쪽에 두는 것은 낭비가 아닙니다. 한쪽에서 실수로 필터를 지워도 다른 쪽이 막습니다. 내가 내보내는 필터는 **남을 지키고**, 내가 받는 필터는 **나를 지킵니다.**

사이트 사이 전송망도 마찬가지입니다. DCI 라우터는 사이트마다 장비 주소 세 개만 받습니다.

```text
ip prefix-list UL-FROM-A1 seq 10 permit 172.16.1.61/32
ip prefix-list UL-FROM-A1 seq 20 permit 172.17.1.61/32
ip prefix-list UL-FROM-A1 seq 30 permit 172.17.1.200/32
route-map RM-UL-FROM-A1 permit 10
 match ip address prefix-list UL-FROM-A1
```

### 2-3. 셋째: 최대 개수

필터가 틀렸을 때를 대비한 안전핀입니다.

| 설정 | 넘으면 |
|---|---|
| `maximum-prefix 10` | 세션을 끊고, 사람이 `clear`할 때까지 안 맺음 (IOS) |
| `maximum-prefix 100 80 restart 5` | 80%에서 경고, 넘으면 끊고 5분 뒤 다시 시도 |
| `maximum-prefix 10 warning-only` | 로그만 남김 |

끊긴 상태는 IOS에서 `Idle (PfxCt)`로 보입니다. 값은 평소 개수보다 넉넉하되, 사고라고 부를 만한 수보다는 작게 잡습니다. 평소 1개인 곳에 10은 여유 있는 값입니다.

`restart`는 편하지만, 상대가 안 고쳤으면 5분마다 세션이 오르내립니다. 중요한 구간이면 경고만 받고 사람이 판단하는 편이 나을 때도 있습니다.

### 2-4. 빠뜨리기 쉬운 것들

인터넷과 직접 맺는다면 다음도 막습니다.

| 받지 않을 것 | 이유 |
|---|---|
| 사설 · 문서용 · 멀티캐스트 대역 | 인터넷에 있을 수 없는 주소 |
| 내 대역 | 밖에서 내 주소가 들어올 리 없음 |
| IPv4 /24보다 긴 것 | 사실상의 약속 |
| AS_PATH에 사설 ASN이 있는 것 | 상대가 지우지 않은 것 |
| 기본 경로 | 전체 경로를 받기로 했다면 |

<div class="callout" markdown="1">
**정책이 없으면 아무것도 안 하는 것이 표준**

RFC 8212는 eBGP 피어에 정책이 없으면 받지도 보내지도 말라고 정합니다. 필터를 깜빡한 사고를 막으려는 것입니다. IOS-XR은 처음부터 이렇게 움직입니다. IOS와 NX-OS는 정책이 없으면 모두 주고받으므로 사람이 챙겨야 합니다.
</div>

## 3. RPKI: 원본 확인

RPKI는 "이 대역은 이 ASN만 처음 광고할 수 있다"는 전자서명된 기록(ROA)을 둡니다. 라우터는 검증 서버에서 결과를 받아 경로마다 셋 중 하나로 표시합니다.

| 상태 | 뜻 | 보통의 처리 |
|---|---|---|
| Valid | 대역, ASN, 길이가 모두 맞음 | 받음 |
| Invalid | 기록은 있는데 ASN이나 길이가 다름 | **버림** |
| NotFound | 기록이 없음 | 받음 |

`show ip bgp` 머리말에 늘 나오는 이 줄이 그 표시입니다.

```text
RPKI validation codes: V valid, I invalid, N Not found
```

설정 예시입니다.

```text
router bgp 65001
 bgp rpki server tcp 192.0.2.53 port 3323 refresh 600
```

막는 것과 못 막는 것은 분명히 나뉩니다.

| 상황 | RPKI가 막나 |
|---|---|
| 오타로 남의 대역을 광고 | 막음 |
| 남의 대역을 더 길게 쪼개 광고 | ROA의 최대 길이를 좁게 잡았다면 막음 |
| Route Leak | **못 막음.** 처음 만든 AS는 진짜 |
| AS_PATH 끝에 진짜 ASN을 붙여 위조 | **못 막음** |

그래서 RPKI는 필터를 대신하지 않습니다. Route Leak 쪽은 BGP Role(RFC 9234)이 맡습니다. 세션을 맺을 때 "나는 고객, 너는 통신사"라고 관계를 정하고, 관계에 어긋난 전달을 속성으로 잡아냅니다.

ROA를 만들 때 최대 길이를 넉넉히 주는 실수가 잦습니다. /23을 쓰면서 최대 /24로 적으면, 안 쓰는 /24를 남이 내 ASN을 붙여 광고해도 Valid가 됩니다. 실제로 광고하는 길이만 적습니다.

## 4. 세션 보호와 공격 대응

[22편]({% post_url 2027-01-02-bgp-session %})의 MD5 · TCP-AO · GTSM이 세션을 지킵니다. 필터는 내용을, 이쪽은 통로를 지킵니다. 둘은 서로를 대신하지 않습니다.

대량 트래픽 공격을 받을 때도 BGP를 씁니다.

| 방법 | 내용 | 대가 |
|---|---|---|
| BLACKHOLE community | 공격받는 /32에 65535:666을 붙여 통신사가 버리게 함 | 그 주소는 완전히 끊김. 나머지를 살림 |
| Flowspec | "이 포트의 UDP만 버려라" 같은 규칙을 BGP로 전달 (RFC 8955) | 지원 장비와 통신사 협의 필요 |

## 5. 점검표

> `< >` 안은 내 환경에 맞는 값으로 바꿔 넣습니다. 예: `<피어 IP>` → `10.0.0.2` (상대 라우터의 BGP 주소)

| 항목 | 확인 |
|---|---|
| 모든 eBGP 피어에 in과 out 정책이 있나 | `show run \| section router bgp` |
| 내보내는 것이 내 대역뿐인가 | `show ip bgp neighbors <피어 IP> advertised-routes` |
| 받은 개수가 예상과 같나 | `show ip bgp summary`의 PfxRcd |
| 최대 개수가 걸려 있나 | `show ip bgp neighbors <피어 IP>`의 Maximum prefixes |
| 세션 인증과 TTL 보호가 있나 | 설정 |
| 내 대역의 ROA가 있고 길이가 맞나 | RPKI 조회 사이트 |

## 확인 문제

<details markdown="1">
<summary>1. prefix-list에 `permit 0.0.0.0/0 le 32`를 넣으면 기본 경로만 통과하나요?</summary>

아닙니다. 모든 경로가 통과합니다. 기본 경로만이면 `le` 없이 `permit 0.0.0.0/0`입니다.
</details>

<details markdown="1">
<summary>2. 고객이 통신사 A의 경로를 통신사 B에 유출했습니다. B가 RPKI 검증을 하고 있다면 막히나요?</summary>

안 막힙니다. 경로를 처음 만든 AS와 대역은 맞기 때문입니다. B가 고객에게 받을 대역을 prefix-list로 정해 두거나 최대 개수를 걸어야 합니다.
</details>

<details markdown="1">
<summary>3. 상태가 `Idle (PfxCt)`입니다. 무엇부터 하나요?</summary>

받은 개수가 한계를 넘어 끊긴 것입니다. 바로 `clear`하지 말고 상대가 왜 많이 보냈는지 확인한 뒤, 정상이면 한계를 올리고 다시 맺습니다.
</details>

## 참고 문서

- [RFC 7454 — BGP 운영과 보안](https://www.rfc-editor.org/rfc/rfc7454)
- [RFC 8212 — 정책 없는 eBGP의 기본 동작](https://www.rfc-editor.org/rfc/rfc8212)
- [RFC 6811 — BGP Prefix Origin Validation](https://www.rfc-editor.org/rfc/rfc6811)
- [RFC 7908 — Route Leak의 정의와 분류](https://www.rfc-editor.org/rfc/rfc7908) · [RFC 9234 — BGP Role](https://www.rfc-editor.org/rfc/rfc9234)
- [RFC 7999 — BLACKHOLE](https://www.rfc-editor.org/rfc/rfc7999) · [RFC 8955 — Flowspec](https://www.rfc-editor.org/rfc/rfc8955)
