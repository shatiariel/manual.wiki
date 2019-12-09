# CentOS_8) 설치
## 목차
- [개요](#개요)
- [OS 다운로드](#OS_다운로드)
  - [설치 USB 만들기](#설치_USB_만들기)(선택)
- [설치](#설치)
  - [ibus-hangul 설치](#ibus-hangul_설치)(선택)
  - [sudo 권한 설정](#sudo_권한_설정)(선택)

## 개요:
`Centos 8` 운영체제 설치 가이드 문서입니다.  
본 가이드는 리눅스에 대한 가장 기본적인 지식(#/$차이, 터미널 사용법 등)이 있는 사용자를 대상으로 작성된 문서입니다.

## OS_다운로드
[CentOS 공식 홈페이지](https://www.centos.org/)에서 CentOS를 다운로드 합니다.  
(가이드 작성일 기준으로 최신 CentOS 이미지 파일은 `CentOS-8-x86_64-1905-dvd1.iso` 파일입니다.)

### 설치_USB_만들기
`본 항목은 선택사항입니다.`

설치용 USB를 제작하기 위한 툴로 [Rufus](https://rufus.ie/)를 추천합니다.  
해당 프로그램의 사용법은 넘어가도록 하겠습니다.  

## 설치
설치 디스크(USB)를 컴퓨터에 연결하고 컴퓨터를 부팅합니다.  
(바이오스 설정은 따로 설명하지 않겠습니다.)

![설치01](https://user-images.githubusercontent.com/58589866/70402645-7a175000-1a77-11ea-9857-d2dafa6d755d.png)  
`Test this Media & install CentOS Linuw 8.0.1905`를 선택합니다.

![설치02](https://user-images.githubusercontent.com/58589866/70402646-7aafe680-1a77-11ea-98c7-cb13538096f5.png)  
사용할 언어를 선택해 주세요.  
여기서는 영문으로 진행하도록 하겠습니다.

![설치03](https://user-images.githubusercontent.com/58589866/70402647-7aafe680-1a77-11ea-895d-bdc351065527.png)  
`SYSTEM`->`Network & Host Name` 항목에서 인터넷 연결을 설정해 주세요.  
이후 `LOCALIZATION`->`Time & Date` 항목에서 시간 설정 후, `SYSTEM`->`Installation Destination` 항목에서 설치할 저장소를 설정해주세요.
`SOFTWARE`->`Software Selection`은 GUI 환경의 서버 설정으로 진행하겠습니다.

![설치05](https://user-images.githubusercontent.com/58589866/70402651-7aafe680-1a77-11ea-969b-1a721089457d.png)  
설정이 모두 완료되면 `Begin Installation` 버튼을 눌러 설치를 진행합니다.

![설치06](https://user-images.githubusercontent.com/58589866/70402652-7b487d00-1a77-11ea-9fd3-3069b30ef77a.png)  
설치가 진행되는 도중 `Root Password`와 `User Creation`을 설정해줍니다.

![설치08](https://user-images.githubusercontent.com/58589866/70402654-7b487d00-1a77-11ea-8dc7-a1c5ee7c0a4a.png)  
설치가 완료되면 `Reboot` 버튼을 눌러 시스템을 재부팅 합니다.  
(마운트된 설치 디스크는 제거해주세요.)

![설치09](https://user-images.githubusercontent.com/58589866/70402655-7be11380-1a77-11ea-90eb-31768a0c18e8.png)  
약관에 동의하시면 CentOS를 사용할 준비가 마무리 됩니다.

![설치10](https://user-images.githubusercontent.com/58589866/70402656-7be11380-1a77-11ea-912c-642066254f85.png)  
설정한 아이디를 선택 후 패스워드를 입력해 주세요.

![설치11](https://user-images.githubusercontent.com/58589866/70402657-7be11380-1a77-11ea-8584-7568f52ba212.png)  
간단한 몇가지 설정 후 바탕화면이 나타납니다.


### ibus-hangul_설치
`본 항목은 선택사항입니다.`

CentOS 설치시 영문 기준으로 설치하였으므로, 한글 키보드 사용을 위해 hangul 입력기를 설치합니다.
```shell
# dnf -y install ibus ibus-hangul
```

![설치12](https://user-images.githubusercontent.com/58589866/70402658-7be11380-1a77-11ea-8ce7-15b9c7c04a47.png)  
시스템 재시작 후 `Settings`->`Region & Language`->`Input Sources` 항목에 `Korean (Hangul)`을 추가합니다.  
(기존에 있던 입력 항목들은 모두 제거해 주세요)  

![설치13](https://user-images.githubusercontent.com/58589866/70402659-7c79aa00-1a77-11ea-8655-b9df39dc5d8e.png)  
옵션(톱니바퀴) 아이콘을 클릭하여, 한/영키로 사용할 키를 세팅해주세요.

### sudo_권한_설정
`본 항목은 선택사항입니다.`

```shell
[user] is not in the sudoers file. This incident will be reported.
```

`sudoers` 파일에 유저정보가 없다고 나오는 경우, 사용자 정보를 등록해야 sudo 명령어를 사용할 수 있습니다.

```shell
# find / -name sudoers

find: '/run/user/1000/gvfs': Permission denied
/etc/sudoers
...
```
find 명령어로 sudoers 파일 위치를 찾아 해당 경로까지 이동합니다.
```shell
# cd /etc/
# ls -al | grep sudoers
-r--r-----.  1 root root    4328 Dec  9 13:51 sudoers
drwxr-x---.  2 root root       6 May 12  2019 sudoers
```
sudoers 파일은 기본적으로 읽기전용이므로, 수정권한을 임시로 부여하여 수정을 진행해야 합니다.
```shell
# chmod 755 sudoers
# vi sudoers
```
문서의 `root    ALL=(ALL)    ALL` 항목 아래에 사용자 정보를 추가해 주세요.
```vi
## Allow root to run any commands anywhere
root    ALL=(ALL)    ALL
[user]  ALL=(ALL)    ALL
```
`:wq` 명령어로 파일을 저장합니다.
```shell
# chmod 440 sudoers
# ls -al | grep sudoers
-r--r-----.  1 root root    4353 Dec  9 13:51 sudoers
drwxr-x---.  2 root root       6 May 12  2019 sudoers
```
다시 권한을 읽기 전용으로 변경해준 뒤 제대로 적용이 되었는지 확인합니다.  
이제 [user] 사용자로 sudo 명령어를 사용할 수 있습니다.