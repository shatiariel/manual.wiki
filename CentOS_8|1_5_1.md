# CentOS_8) express
## 목차
- [개요](#개요)
- [express](#express)
  - [express-generator 설치](#express-generator_설치)
- [프로젝트 생성](#프로젝트_생성)
- [서버 실행](#서버_실행)
- [nodemon](#nodemon)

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

## nodemon

js 파일 수정시 서버를 매번 재시작 하는 번거로움을 해결하기 위해 nodemon을 활용할 수 있습니다.

```shell
$ sudo npm i -g nodemon
```

nodemon으로 프로젝트를 실행하기 위하여 프로젝트 폴더 안의 `package.json` 파일을 수정합니다.

```shell
$ vim package.json
```

```
  "scripts": {
    "start": "node ./bin/www"
  },
```

부분의 node를 nodemon으로 변경해주세요.

```
  "scripts": {
    "start": "node ./bin/www"
  },
```

`:wq`로 저장한 뒤 `npm start` 명령으로 서버를 실행합니다.

```shell
$ npm start       

> testnodeweb@0.0.0 start /home/shatiariel/Dev/nodejs/testNodeWeb
> nodemon ./bin/www

[nodemon] 2.0.2
[nodemon] to restart at any time, enter `rs`
[nodemon] watching dir(s): *.*
[nodemon] watching extensions: js,mjs,json
[nodemon] starting `node ./bin/www`
```

![Screenshot from 2019-12-12 12-46-07](https://user-images.githubusercontent.com/58589866/70681136-ae8c4580-1cdd-11ea-8ea4-3bcb03651bad.png)

다른 터미널에서 `routes`폴더 안의 `index.js` 파일을 수정하고 저장한 결과,  
변경사항을 감지하여 자동으로 서버에 반영(재시작)됨을 확인할 수 있습니다.

```shell
[nodemon] restarting due to changes...
[nodemon] starting `node ./bin/www`
GET / 200 1199.066 ms - 170
GET /stylesheets/style.css 304 17.114 ms - -
```