### DNS란?
- 도메인 이름(example.com)을 **IP 주소로 바꿔주는 시스템(도메인 → IP 변환)**

### 전체 흐름(한 장)
사용자(브라우저/앱)가 도메인으로 접속 →  
OS가 “이름 해석”을 수행(hosts/nsswitch/DNS 등 규칙 적용) →  
DNS 서버(리졸버)에게 질의해 IP를 받음 →  
OS가 최종적으로 선택한 IP로 접속 진행(TCP/HTTP)

- `dig` : **DNS 서버가 답하는 IP(순수 DNS 응답)** 확인
- `getent hosts` : **OS가 실제로 쓰는 최종 해석 결과** 확인(호스트 파일/NSS/IPv6 우선 등 포함)
- `resolvectl status` : **내 PC가 현재 사용하는 DNS 서버가 무엇인지** 확인
- `ip a` : **내 PC(WSL)가 네트워크에 붙었는지(내 IP 존재)** 확인
- `ip r` : **외부로 나가는 출구(default route)가 있는지** 확인
- `ping` : **길(네트워크)이 살아있는지** 확인

---

## 명령어 설명

### dig
- 도메인이 IP로 변환되는지(DNS 응답) 확인
- `dig example.com +short`
- `dig @8.8.8.8 example.com +short` (외부 DNS로 비교)

**!!** `dig example.com +short`가 비거나 timeout ⇒ **내가 쓰는 DNS 서버/네트워크 쪽 문제 가능성**
- `resolvectl status` 로 현재 DNS 서버 확인
- 외부 DNS 비교: `dig @8.8.8.8 example.com +short`

✅ `@8.8.8.8`은 되는데 기본 dig가 실패 ⇒ **내부 DNS 문제 가능성 매우 높음**

---

### getent hosts
- OS가 실제로 사용하는 해석 결과(호스트파일/NSS/IPv6 우선 등 포함) 확인
- `getent hosts example.com`

**!!** `getent hosts example.com` 실패(아무 출력 없음) ⇒ **OS 이름 해석 경로 문제 가능성**
- `cat /etc/nsswitch.conf | grep hosts`
- `cat /etc/resolv.conf`

---

### resolvectl status
- 현재 사용 중인 DNS 서버가 무엇인지 확인
- `resolvectl status`

**포인트**
- 여기서 `Current DNS Server`가 내가 실제로 질의하는 DNS 서버임
- DNS 장애 의심 시: `dig`가 timeout 나는지 + 외부 DNS(`@8.8.8.8`) 비교로 확정

---

### ping
- 인터넷 길(네트워크)이 살아있는지 확인  
  (0% loss = 살아있음 / 100% loss = 죽었거나 차단)

- `ping -c 3 8.8.8.8` (IP로 테스트 → DNS 없이 “길”만 확인)
- `ping -c 3 example.com` (DNS 후 IP로 ping → DNS + 길 섞임)

**!!** `ping 8.8.8.8` 성공 + `ping example.com` 실패  
⇒ **DNS 문제 가능성** 또는 **ICMP(ping) 차단 가능성**
- `dig example.com +short`
- `curl -I https://example.com | head -n 1`

✅ dig 실패 ⇒ DNS 문제 가능성  
✅ dig 성공인데 ping만 실패 ⇒ ICMP 차단 가능성(서비스는 살아있을 수 있음)

**!!** 둘 다 실패 ⇒ DNS 이전에 네트워크/라우팅/차단 문제 가능성
- `ip r`
- `ping -c 3 1.1.1.1`

---

### ip a
- 인터페이스/내 IP가 붙어있는지 확인
- `ip a`

포인트
- `eth0` 아래 `inet ...` 있으면 네트워크에 붙어있음
- `inet X.X.X.X/...` 에서 X.X.X.X가 내 IPv4

**!!** `ip a`에서 eth0에 inet(IP)가 없을 경우 ⇒ 네트워크가 붙지 않은 상태
- Windows 네트워크 상태 확인
- VPN/가상 어댑터 사용 중이면 껐다 켜기
- WSL 재시작: `wsl --shutdown`

---

### ip r
- 기본 게이트웨이(default route)가 있는지 확인
- `ip r`

포인트
- `default via <GW> dev <IF>` 이 한 줄이 **출구(default route)**
- 이 줄이 없으면 “밖으로 나갈 길이 없다”에 가까움

**!!** `ip r`에 default via가 없을 경우 ⇒ 외부 통신 거의 불가(출구 없음)

---

## “접속 안 됨” 1분 판단 로직 (4줄 요약)
1. **길 먼저**: `ping -c 3 8.8.8.8` (DNS 제외, 길이 살아있나?)
2. **DNS 변환**: `dig example.com +short` (IP가 나오나?)
3. **OS 최종 해석**: `getent hosts example.com` (OS는 어떻게 쓰나?)
4. **내 상태**: `ip r`에서 `default via` + 필요 시 `ip a`에서 `eth0 inet` 확인  
(참고: DNS 서버가 뭔지 확인은 `resolvectl status`)

---

