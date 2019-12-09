# CentOS_8) SAMBA
## 목차
- [개요](#개요)
- [SAMBA 설치](#SAMBA_설치)
- [방화벽 설정](#방화벽_설정)
- [사용자 추가](#사용자_추가)
- [SAMBA 설정](#SAMBA_설정)
  - [사용자 홈 디렉토리 공유 비활성](#사용자_홈_디렉토리_공유_비활성)
- [공유 폴더 지정](#공유_폴더_지정)
- [시작 및 자동시작 등록](#시작_및_자동시작_등록)

## 개요:
`Centos 8` 운영체제 `SAMBA` 설치 가이드 문서입니다.

## SAMBA_설치

```shell
# dnf -y install samba

Installed:
  samba-4.9.1-8.el8.x86_64           samba-common-tools-4.9.1-8.el8.x86_64     
  samba-libs-4.9.1-8.el8.x86_64  
```

## 방화벽_설정

```shell
# firewall-cmd --permanent --zone=public --add-service=samba
# firewall-cmd --reload
```

## 사용자_추가

```shell
# smbpasswd -a [user]
```

## SAMBA_설정

```shell
# vi /etc/samba/smb.conf
```

`[global]` 설정 부분의 `workgroup = SAMBA` 항목의 'SAMBA' 문자열을 기기가 속한 작업그룹 명으로 변경합니다.  
workgroup 설정 하단에 `netbios name = [netbiosName]` 항목을 추가합니다.  

[netbiosName]은 네트워크에 표시될 컴퓨터 이름입니다. (윈도우즈와 통신할때 사용되는 netbios 이름)

```shell
[global]
        workgroup = [WORKGROUP]
        netbios name = [netbiosName]
        security = user

        passdb backend = tdbsam

        printing = cups
        printcap name = cups
        load printers = yes
        cups options = raw
```

### 사용자_홈_디렉토리_공유_비활성
`본 항목은 선택사항입니다.`

SAMBA 기본 설정은 사용자 홈 디렉토리를 공유하도록 설정되어 있습니다.

```shell
#[homes]
#       comment = Home Directories
#       valid users = %S, %D%w%S
#       browseable = No
#       read only = No
#       inherit acls = Yes
```

사용자 홈 디렉토리 공유를 비활성 하고 싶다면 해당 부분을 주석처리 하거나 삭제해주세요.

## 공유_폴더_지정

```shell
$ mkdir Shared
$ sudo chmod 777 Shared
```

공유하고자 하는 폴더를 생성 후 권한을 777로 부여합니다.

`/etc/samba/smb.conf` 파일에 다음 코드를 추가합니다.

```shell
[Shared Folder]
        comment = Shared Folder
        path = /home/[user]/Shared
        public = yes
        writable = yes
        write list = [user]
        cresate mask = 0777
        directory mask = 0777
```

`:wq`로 저장합니다.

## 시작_및_자동시작_등록

```shell
# systemctl start smb
# systemctl enable smb
# systemctl start nmb
# systemctl enable nmb
```

윈도우에서 `win+r`키를 눌러 실행창에 `\\[centos_ip주소]` 혹은 `\\[netbiosName]`을 입력하여 공유폴더에 접근할 수 있습니다.