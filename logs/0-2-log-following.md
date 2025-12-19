로그 확인하기

tail
- tail -n N : 파일의 마지막 로그의 N줄을 출력
- tail -f : 실시간 로그 확인 및 출력

로그 파일의 최근(마지막) 부분을 빠르게 확인할 때 사용 한다.


grep
- grep : 해당 문서의 필터를 적용해서 로그 출력
- grep -n : 라인 번호 포함 출력
- grep -i : 대소문자 무시 출력
- grep -E "A|B" : A 와 B 라인 모두 출력
- grep -v : 해당 필터 제외하고 모두 출력
- grep -r : 폴더 전체에서 로그 출력
( grep -r "ERROR" /var/log | head )
파일에서 원하는 키워드만 확인하고 싶을 때 사용


+ 조합 grep | grep
grep -i "error" logs/app.log | grep -v "db"
grep "ERROR" logs/app.log | grep "timeout"
grep -E "WARN|ERROR" logs/app.log | grep -v "timeout"

+ 조합 tail | grep
tail -f logs/app.log | grep "ERROR"
tail -f logs/app.log | grep -E "WARN|ERROR" 

| : 앞 명령 출력 -> 뒤 명령 입력으로 전달
