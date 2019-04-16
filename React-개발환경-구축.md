# React란
---
```
```
# 개발환경
---

|개발툴|Version|비고|
|---:|:---:|--:|
|Atom  |1.36.0  ||
|reactStrap| |css,html,js 처리|
|react-datepicker||화면 달력 기능|
|superagent||http 데이터 송수신 처리|

# 환경 구축
---

### 개발 툴 설치
---
 - [Atom](https://atom.io/) 링크를 참조하여 자신의 OS에 맞는 툴을 설치한다.
### 개발 환경 설정
---
- node.js 설치  * [Node.js](https://nodejs.org/en/)에 접속하여 node.js 설치한다.
```
**Node.js  최신 버전 설치 시 npm이 자동으로 설치 된다.**
npm(Node Package Manager)? Node.js 표준 패키지 관리 도구, npm을 이용하면 라이브러(모듈) 설치를 간단하게 할수 있음.
라이브러ㅣ 의존 관계를 해결하면서 필요한 것을 한꺼번에 설치할 수 있음.

명령어를 찾을 수 없다는 오류가 발생할 경우, 시스템 환경변수에 추가하도록 하자. 
```
- npm 사용법
```
$> npm install <모듈명> --save

--save 옵션 : 운영배포시 플러그인을 포함할 것이다라고 명시.
```

- 모듈 설치
1. create-react-app 설치
```
$> npm install -g create-react-app
```
2. reactstrap 설치
```
$> npm install --save reactstrap react react-dom
```
3. superagent 설치
```
$> npm install --save superagent
```
4. react-datepicker 설치
```
$> npm install --save react-datepicker
```
### 프로젝트 생성
---
```
$> create-react-app [project 생성 경로]
위의 명령어로 react 프로젝트를 생성 후 Atom Editor로 개발을 진행한다.
```

