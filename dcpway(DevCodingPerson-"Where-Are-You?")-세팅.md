### VS Code 에디터 설치
https://code.visualstudio.com/


### VS Code Extensions
1. Vetur: Vue 문법강조/체크, 자동완성, 디버깅 등 지원
2. Bracket Pair Colorizer: 다중 블록({})에 대한 색을 다르게하여 손쉽게 구분
3. ESLint: ES문법 체킹
4. Prettier: indent등 코드 자동 정리
5. Debugger for Chrome: VS Code에서 크롬 디버깅을 지원
6. Active File In StatusBar: 열린 파일의 전체경로를 상태바에 표시
7. Git History: Git 로그 히스토리 조회 기능을 다양하게 지원
8. Korean Language Pack: 에디터 한글화 (영문버전으로 사용할 경우 설치X)


### Issues에 올린 dcpway.zip을 원하는 위치에 압축 해제 후
1. VS Code에서 터미널을 열어 해당 경로로 이동 (** 작업디렉터리를 Workspace 지정 혹은 폴더 저장 해놓으면 좋음)
2. 예를 들어 d:\vscode\workspace\dcpway 폴더명이 루트라면 "dcpway" 경로까지 이동
3. npm install (** node_modules 다운로드 / 한번만 하면 됨)
4. npm run dev (** 개발서버모드로 실행 / 실행모드는 package.json에 "scripts" 속성에 정의된 목록 참조)


### 후기 및 문제점..ㅋ
문제는 vuetify 세팅 마무리를 못해서.. vuetify가 정상 적용되지 않았습니다.
원래 오늘 vuetify를 추가하고 service worker 연결까지 테스트하고 배포하려 했는데..
vuetify를 vue-cli-3을 통해 처음부터 vuetify 프로젝트로 시작하는 것 말고 이미 생성된 프로젝트에 추가하는 건
뭔가 적절한 가이드가 없네요..안되면 vuetify 프로젝트로 다시 생성하는 길을 택해야 할 수도ㅜㅜ

해당 버전은 vue-cli의 pwa 템플릿을 기준으로 생성한 프로젝트입니다.
pwa 템플릿으로 생성한 뒤, eslint설정과 vue-router등을 추가 하였습니다.