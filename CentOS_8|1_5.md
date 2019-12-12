# CentOS_8) Node.js 설치
## 목차
- [개요](#개요)
- [Node.js](#Node.js)
  - [설치](#설치)
  - [버전 확인](#버전_확인)
  - [Node.js, npm 업데이트](#node_npm_업데이트)
- [테스트](#테스트)
- [http 모듈로 웹서버 만들기](#http_모듈로_웹서버_만들기)

## 개요:
`Centos 8` 운영체제 `Node.js` 설치 가이드 문서입니다.

## Node.js

`Node.js`는 `C++`로 구현 된 `V8 engine`의 서버사이드 프로그래밍 어플리케이션입니다.  
이벤트 처리 방식(Evnet-Driven)으로, 비동기로 동작 합니다.

Node.js를 사용하면 `front-end`와 `back-end`에서 같은 javascript 언어를 사용하여 프로그래밍을 할 수 있다는 장점이 있습니다.

### 설치

```shell
# curl -sL https://rpm.nodesource.com/setup_13.x | bash -
# dnf -y install nodejs
```

### 버전_확인
```shell
# node -v
# npm -v
```

### node_npm_업데이트
```shell
# npm cache clean -f
# npm i -g n
```

Node.js 버전관리 플러그인 `n`을 설치합니다.

```shell
# n stable
# node -v
```

설치된 Node.js 버전을 확인합니다.

```shell
# npm i -g npm
# npm -v
```

설치된 npm 버전을 확인합니다.

## 테스트

```shell
$ node
```

Node.js가 실행되면 프롬프트가 `>`으로 변경됩니다.  
터미널에 javascript 문법을 사용할 수 있습니다.

```javascript
> console.log('test');
test
undefined
```

종료는 `ctrl+c`를 두번눌러 진행합니다.

## http_모듈로_웹서버_만들기

```shell
$ vi nodeTestServer.js
```

vi 편집기로 `nodeTestServer.js` 파일을 생성합니다.

```javascript
const http = require('http');
const webServerPort = 3000;

http.createServer((req, res) => {
    res.write('<h1>Node.js Test!!</h1>');
    res.end('Hello Node.js!');
}).listen(webServerPort, () => {
    console.log(`${webServerPort}번 포트에서 서버 대기 중입니다.`);
});
```

nodeTestServer.js 파일 내용을 작성합니다.  
자바스크립트 문법은 `es6`를 사용하였습니다.  
`:wq`로 내용을 저장합니다.

```shell
$ node nodeTestServer.js
3000번 포트에서 서버 대기 중입니다.
```

node 명령어로 js파일을 실행합니다.  
인터넷 브라우저로 `localhost:3000`에 접속하여 구동된 서버를 확인할 수 있습니다.

터미널에서 `ctrl+c`를 눌러 서버를 종료합니다.