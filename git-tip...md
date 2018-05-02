## case 불필요 하게 commit 및 push 된 건 형상관리에서 삭제
* git log (현재 포인터 상태 보기)
* git rm -r —cache ./.idea (.idea는 형상관리 하지 않음)
* git commit -m “message” (메세지 입력 후 commit 하기)
* git push (서버에 형상 맞추기)
※ 주의 : cache 를 붙이지 않으면 파일도 삭제 됨.


## git 한글깨짐 문제 해결
* git config --global gui.encoding utf-8

## git 설정 확인
* git config --list

사용자 이름등을 확인 한다. 사용자 이름 및 이메일 등 정보가 잘못되어 push를 하지만 표시가 안되는 경우도 있다.

