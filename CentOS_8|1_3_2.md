# CentOS_8) 터미널 변경(bash -> zsh)
## 목차
- [개요](#개요)
- [zsh 설치](#zsh_설치)
  - [현재_쉘_확인](#현재_쉘_확인)
  - [기본_쉘_변경](#기본_쉘_변경)
- [설정완료](#설정완료)

## 개요:
`Centos 8` 운영체제에서 `zsh` 설치 및 테마 설정을 위한 가이드 문서입니다.

## zsh_설치

```shell
# dnf -y install zsh

Installed:
  zsh-5.5.1-6.el.x86_64
```
### 현재_쉘_확인
```shell
# echo $SHELL
```

### 기본_쉘_변경
```shell
$ chsh -s `which zsh`

Changing shell for [user].
Password:
Shell changed.
```
사용자 쉘 변경 후 재부팅 해주세요.  
이후 원하시는대로 설정 해주시면 됩니다.

## Oh_My_ZSH!_설치
[Oh My ZSH 홈페이지](https://ohmyz.sh/)에 접속하면 Oh My ZSH를 다운로드 받을 수 있는 방법이 설명되어 있습니다.  
본 문서에서는 wget 방식으로 다운로드를 진행합니다.

```shell
$ sh -c "$(wget https://raw.github.com/ohmyzsh/ohmyzsh/master/tools/install.sh -O -)"
```

혹시라도 git이 설치되어 있지 않은 경우에는 git을 선행 설치해주세요.
```shell
# dnf -y install git
```
### agnoster_테마_설정
```shell
$ sudo vi ~/.zshrc
```

`ZSH_THEME="robbyrussell"`에서 기본 설정되어 있는 `"robbyrussell"` 테마를 `"agnoster"`로 변경합니다.  
`:wq`로 저장 후 터미널을 재시작 하면 테마가 적용됩니다.

### 폰트 깨짐 해결하기
```shell
# sudo dnf install powerline-fonts
```
`powerline` 폰트를 설치합니다.  

터미널 프로그램의 설정으로 이동합니다.  
`Custom font` 옵션 체크 후, 폰트를 `Ubuntu Mono derivative Powerline Regular`로 변경합니다.

## 설정완료