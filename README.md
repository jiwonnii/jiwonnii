### 강지원 Jiwon Kang

명지대학교 정보통신공학과에서 웹 보안과 애플리케이션 보안을 공부합니다. 서버가 요청자의 권한을 어떻게 확인하고, 같은 요청이 반복될 때 어떤 결과를 돌려주는지에 관심이 있습니다.

[포트폴리오](https://jiwonnii.github.io/)　[LinkedIn](https://www.linkedin.com/in/지원-강-721a38456/)　[영문 CV](https://jiwonnii.github.io/cv.pdf)

### 웹 보안 점검과 교육

**[HSPACEMall](https://jiwonnii.github.io/cases/hspace.html)**　모의 쇼핑몰에서 주문별 응답을 비교해 조회 권한을 점검했습니다. 10팀은 웹과 내부 서버에서 취약점 10건을 확인하고, 심각 등급 5건 중 3건을 우선 조치 대상으로 정했습니다. [개인 분석서 (PDF)](https://jiwonnii.github.io/assets/hspacemall-jiwon-kang.pdf)　[팀 결과 요약 (PDF)](https://jiwonnii.github.io/assets/hspacemall-team-summary.pdf)

**[MJSEC](https://jiwonnii.github.io/cases/mentor.html)**　학습부장으로 신입 부원에게 HTTP 요청과 응답을 읽는 법을 가르치고 XSS와 CSRF를 다뤘습니다.

### 대표 프로젝트

**[MSG CTF 2026](https://msg-ctf.github.io/)**　[플랫폼 코드](https://github.com/MSG-CTF/msg-backend)

75팀 150명이 참가한 보드게임형 해킹 대회입니다. 주사위를 굴려 도착한 칸에서 보안 문제를 풀면 점수와 보상을 받습니다.

<p>
  <a href="https://msg-ctf.github.io/platform.html#platform"><img src="https://raw.githubusercontent.com/MSG-CTF/front-team/3975fa447fc934b1e2ba253c360ec5dc186b22c6/docs/readme/board.jpg" width="54%" alt="MSG CTF 참가자 화면에 표시된 원형 보드와 주사위, 찬스 카드"></a>
  <a href="https://msg-ctf.github.io/#photos"><img src="https://raw.githubusercontent.com/MSG-CTF/msg-ctf.github.io/main/assets/event/hall-thumb.webp" width="43.5%" alt="2026년 11월 8일 MSG CTF 대회장에서 문제를 푸는 참가자들"></a>
</p>

<sub><a href="https://github.com/MSG-CTF/front-team/blob/3975fa447fc934b1e2ba253c360ec5dc186b22c6/docs/readme/board.jpg">참가자 보드 화면</a>　<a href="https://msg-ctf.github.io/#photos">대회 현장 사진</a>　<a href="https://msg-ctf.github.io/platform.html#contributors">팀별 담당 업무</a></sub>

Django로 보드와 보상 API를 개발하고 거점 점령전 채점을 맡았습니다. 한 거점의 토큰이 다른 거점에서도 유효한 문제를 고쳐 팀과 문제별로 토큰을 구분했습니다. 같은 요청을 다시 보내도 주사위나 보상이 중복 처리되지 않도록 요청 키와 첫 응답을 PostgreSQL에 저장했습니다.

보드 조회에 불필요한 잠금을 줄이고 쿼리를 통합했습니다. 로컬에서 진행한 [동시 요청 1,000건 부하 테스트](https://github.com/MSG-CTF/msg-backend/pull/94)에서 보드 조회 응답 시간(p95)을 **19.0초에서 8.1초로 줄였습니다.**

**[산책하개](https://jiwonnii.github.io/cases/walk.html)**  
반려견 산책 코스를 추천하는 서비스입니다. 대기질 API가 응답하지 않아도 날씨와 반려견 정보로 산책 시간을 계산하도록 TypeScript 코드를 수정했습니다.

**[Sync.day](https://jiwonnii.github.io/cases/sync.html)**  
명지대 두 캠퍼스의 학생들이 일상 사진으로 대화 상대를 찾는 서비스입니다. 사진에서 두 사람의 공통점을 찾아 한 문장으로 설명하는 기능을 만들었습니다.
