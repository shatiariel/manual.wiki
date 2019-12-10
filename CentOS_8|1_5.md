# CentOS_8) Node.js 설치
## 목차
- [개요](#개요)
- [Node.js](#Node.js)
  - [설치](#설치)
  - [버전 확인](#버전_확인)
  - [Node.js, npm 업데이트](#node_npm_업데이트)
- [테스트](#테스트)

## 개요:
`Centos 8` 운영체제 `Node.js` 설치 가이드 문서입니다.

## Node.js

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