# CentOS_8) nodemon
## 목차
- [nodemon](#nodemon)

## nodemon

js 파일 수정시 서버를 매번 재시작 하는 번거로움을 해결하기 위해 `nodemon`을 활용할 수 있습니다.

```shell
$ sudo npm i -g nodemon
```

nodemon으로 프로젝트를 실행하기 위하여 프로젝트 폴더 안의 `package.json` 파일을 수정합니다.

```shell
$ vim package.json
```

```
...
  "scripts": {
    "start": "node ./bin/www"
  },
...
```

부분의 node를 nodemon으로 변경해주세요.

```
...
  "scripts": {
    "start": "nodemon ./bin/www"
  },
...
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