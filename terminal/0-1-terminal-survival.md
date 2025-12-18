오늘한 것 
터미널 기본 명령어에 대해 공부하고, 익숙해지기 위해 실습 예제들을 풀이하며 반복학습

가장 헷갈린 명령어 1개 + 해결법
명령어 : rm
해결법 : 연습 폴더에서만 삭제 + rm -i로 확인 습관 + 폴더 삭제는 rm -r (주의 : 복구 X) 

실무에서 언제 쓰나
- pwd : 현재 디렉토리 위치 확인 -> pwd 
- cd : 디렉토리 이동            -> cd ~/lab/terminal-01
- ls : 디렉토리의 폴더 확인     -> ls -al
- mkdir : 폴더 생성             -> mkdir -p logs/configs
- touch : 파일 생성             -> touch logs/app.log
- nano : 파일 편집(파일 생성)   -> nano logs/app.log
- cat : 파일 내용 전체 보기     -> cat logs/app.log
- less : 파일을 뷰어로 열기     -> less logs/app.log (q로 종료)
- head : 파일의 처음 N줄 보기   -> head -n 5 logs/app.log
- tail : 파일의 마지막 N줄 보기 -> tail -n 5 logs/app.log
- cp : 파일 및 폴더 복사        -> cp logs/app.log tmp/app.log
- mv : 파일 및 폴더 이동        -> mv tmp/app.log logs/app2.log
- rm : 파일 및 폴더 삭제        -> rm -i logs/app2.log

+
문서의 N줄을 복사해 새로 문서로 만들 수 있다.
- > : 명령 결과를 파일로 저장(덮어쓰기)
tail -n 5 logs/app.log > app_tail5.log
head -n 5 logs/app.log > app_head5.log

mkdir -p : 중간 디렉토리까지 생성 + 이미 있어도 에러 발생X

rm -i : 파일 삭제 시 확인
rm -r : 폴더 안에 파일/폴더가 있어도 통째로 삭제 (주의 : 복구 X)  
