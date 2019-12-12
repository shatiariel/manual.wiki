# CentOS_8) express
## 목차
- [개요](#개요)
- [express](#express)
  - [express-generator 설치](#express-generator_설치)
- [프로젝트 생성](#프로젝트_생성)
- [서버 실행](#서버_실행)

## 개요:
`express` 프레임워크를 활용한 `Node.js` 웹 서버 구동 가이드 문서입니다.

## express

Node.js 웹 서버 구동을 위하여 본 가이드에서는 `express`를 활용합니다.  
express는 Node.js로 서버 제작시 발생하는 불편함을 줄이이 위해 일반적으로 사용되는 웹 서버 프레임워크입니다.

### express-generator_설치

`express-generator`를 활용하면 express 사용을 위해 필요한 패키지가 포함된 `package.json` 파일을 손쉽게 구성할 수 있습니다.  
또한 웹 서버 제작을 위한 기본 폴더 구조까지 자동적으로 설정됩니다.

```shell
$ sudo npm i -g express-generator
```

npm을 사용하여 express-generator를 전역설치 합니다.

### 프로젝트_생성

프로젝트 생성을 위한 폴더로 이동합니다.  
(본 가이드는 `~/Dev/nodejs/` 경로를 기준으로 작성되었습니다.)

```shell
$ cd ~/Dev/nodejs/
```

express-generator를 사용하여 프로젝트를 생성합니다.

```shell
$ express [projectName] --view=pug
```

본 가이드에서는 view를 `pug`로 설정하였습니다.  
pug에 대한 자세한 설명은 생략하겠습니다.

```shell
$ cd [projectName] && npm i
```

npm install 명령어를 사용하여 프로젝트에 필요한 패키지를 설치합니다.

## 서버_실행

```shell
$ npm start

> [projectName]@0.0.0 start [projectPath]
> node ./bin/www
```

npm start 명령으로 서버를 실행합니다.

![Screenshot from 2019-12-10 12-52-11](https://user-images.githubusercontent.com/58589866/70493767-232f7a80-1b4c-11ea-801d-7bbb17751efc.png)  

인터넷 브라우저로 `[ip주소]:3000` 접속시 Express 기본 페이지가 출력됩니다.
