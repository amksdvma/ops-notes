접속 문제 보기

ss -lntp
- ss -lntp : LISTEN 중인 TCP 포트 + 프로세스 확인
- ss -lnt : LISTEN 포트 확인
- ss -nt : 현재 TCP 연결 상태 확인
- ss -lntp | grep ":8088" : 특정 포트 필터

접속이 안될 때 ss 명령어를 통해 포트 열림 여부를 확인할 수 있다.


curl
- curl -I http://localhost:8088 : 헤더(상태 코드만 빠르게)
- curl -i http://localhost:8088 | head : 상태 줄 + 헤더 일부 보기
- curl -s -o /dev/null -w "%{http_code}\n" URL : 상태 코드만 출력
- curl -L URL : 리다이렉트 따라가기
- curl --connect-timeout 3 -m 5 -I URL : 타임아웃 걸기

ss 명령어로 포트 여부를 확인 후, curl 명령어로 실제 응답 상태 및 상태 코드를 확인할 수 있다.


!! ss에 포트가 없을 경우              > 서비스가 안 떠있거나 포트가 틀림.
!! ss에 포트가 있는 경우 + curl 실패  > 방화벽/바인딩/주소/라우팅 문제
(curl이 타임아웃일 경우: 방화벽/라우팅/서버 다운/외부 차단 가능성)

!! curl 404                           > 서버는 살아있는데 경로가 없거나 틀림.
!! curl 500                           > 서버는 살아있는데 앱 내부 에러 (이 때는 로그로 돌아감) 
