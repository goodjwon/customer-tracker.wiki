Git 팀플레이 연습 (1차 github  => 2차 bit buck)

1. git 
    1. git@github.com:goodjwon/customer-tracker.git
    2. Git flow
        1. master : 제품으로 출시될 수 있는 브랜치
        2. develop : 다음 출시 버전을 개발하는 브랜치
        3. feature : 기능을 개발하는 브랜치
        4. release : 이번 출시 버전을 준비하는 브랜치
        5. hotfix : 출시 버전에서 발생한 버그를 수정 하는 브랜치
    3. 참조그림
![](http://woowabros.github.io/img/2017-10-30/git-flow_overall_graph.png)
    4. 규칙정하기
        1. 기능을 생성하기 전에 반드시 이슈를 생성한 후 진행 한다.
        2. 신규 기는 feature branch 를 생성하여 개발을 시작 한다. 
        3. 개발이 완료 (기능 및 코드리뷰 포함) 되면 기존  develop 에 commit 기능을 모두 pull 한 후 develop branch 로 머지 한다.
        4. 기능 확인 및 수정일 마친 후 release 브런치에 머지 하여 qa를 진행 한다. 
        5. 기능 수정이 없는 수정은 release 에서 정리 한 후 커밋 한다.
        6. 최종 QA를 마치면 master에 브런치에 반영한다
   
2. 
3. 이슈관리
    1. Github
4. 지식관리
    1. GitHub
5. 사용 툴
    1. Develop tool => Intellj
        1. 설치 방법
        2. 위치
    2. Build => Grade
        1. 설치 방법
        2. 위치
    3. Communications
        1. Use slack
        2. git wiki