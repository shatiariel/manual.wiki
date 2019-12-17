# CentOS_8) Cockpit
## 목차
- [개요](#개요)
- [Cockpit](#Cockpit)
- [설치](#설치)
- [접속확인](#접속확인)

## 개요
`Centos 8` 운영체제에서 `Cockpit` 사용을 위한 가이드 문서입니다.

## Cockpit

`Cockpit`은 웹 기반 시스템 모니터링/관리 툴입니다.

## 설치

```shell
# dnf -y install cockpit

Last metadata expiration check: 0:08:13 ago on Tue 17 Dec 2019 05:38:48 PM KST.
Package cockpit-185.1-1.el8_0.x86_64 is already installed.
Dependencies resolved.
Nothing to do.
Complete!
```

현재 배포중인 Centos 8은 cockpit이 설치되어 있으므로, 상기 결과처럼 표시됩니다.  
cockpit이 설치되어 있지 않은 경우, 설치가 진행됩니다.

```shell
# service cockpit status

Redirecting to /bin/systemctl status cockpit.service
● cockpit.service - Cockpit Web Service
   Loaded: loaded (/usr/lib/systemd/system/cockpit.service; static; vendor pres>
   Active: inactive (dead)
     Docs: man:cockpit-ws(8)
```

서비스가 활성화 상태가 아니므로 서비스를 실행합니다.

```shell
# service cockpit start
# systemctl enable cockpit.socket
```

firewall-cmd 명령어로 방화벽 설정을 조회합니다.

```shell
# firewall-cmd --list-all

public (active)
  target: default
  icmp-block-inversion: no
  interfaces: enp0s3
  sources: 
  services: cockpit dhcpv6-client ssh
  ports: 3389/tcp
  protocols: 
  masquerade: no
  forward-ports: 
  source-ports: 
  icmp-blocks: 
  rich rules: 
```

services 부분에 cockpit 서비스가 등록되어 있는 경우 따로 설정을 진행하지 않으셔도 무방합니다.

서비스가 등록되어 있지 않은 경우 다음 명령어로 방화벽 설정을 해주세요.

```shell
# firewall-cmd --permanent --add-service=cockpit
# firewall-cmd --reload
```

## 접속확인

![Screenshot from 2019-12-17 17-59-08](https://user-images.githubusercontent.com/58589866/70980736-19cb8280-20f7-11ea-8f69-74ac9e1423d5.png)

웹 브라우저에서 `http://[ip주소]:9090`으로 접속하여 로그인 후 시스템을 관리할 수 있습니다.

![Screenshot from 2019-12-17 17-59-46](https://user-images.githubusercontent.com/58589866/70980845-54cdb600-20f7-11ea-889b-5f92a49bf176.png)