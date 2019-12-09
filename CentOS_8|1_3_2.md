# CentOS_8) 터미널 변경(bash -> zsh)
## 목차
- [개요](#개요)
- [zsh 설치](#zsh_설치)
  - [현재 쉘 확인](#현재_쉘_확인)
  - [기본 쉘 변경](#기본_쉘_변경)
- [Oh My ZSH! 설치](#Oh_My_ZSH!_설치)
  - [agnoster 테마 설정](#agnoster_테마_설정)
  - [폰트 깨짐 해결하기](#폰트_깨짐_해결하기)
  - [접속지 생략](#접속지_생략)
  - [플러그인 설치](#플러그인_설치)

## 개요:
`Centos 8` 운영체제에서 `zsh` 설치 및 스킨/확장플러그인 설정을 위한 가이드 문서입니다.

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
[Oh My ZSH! 홈페이지](https://ohmyz.sh/)에 접속하면 Oh My ZSH를 다운로드 받을 수 있는 방법이 설명되어 있습니다.  
본 문서에서는 wget 방식으로 다운로드를 진행합니다.

```shell
$ sh -c "$(wget https://raw.github.com/ohmyzsh/ohmyzsh/master/tools/install.sh -O -)"
```

git이 설치되어 있지 않은 경우에는 git을 선행 설치해주세요.
```shell
# dnf -y install git
```

![Screenshot from 2019-12-09 16-39-17](https://user-images.githubusercontent.com/58589866/70421880-0fcdd200-1aae-11ea-924d-8e8a71afa492.png)  

### agnoster_테마_설정
```shell
$ sudo vi ~/.zshrc
```

`ZSH_THEME="robbyrussell"`에서 기본 설정되어 있는 `"robbyrussell"` 테마를 `"agnoster"`로 변경합니다.  
`:wq`로 저장 후 터미널을 재시작 하면 테마가 적용됩니다.

### 폰트_깨짐_해결하기

![Screenshot from 2019-12-09 16-42-55](https://user-images.githubusercontent.com/58589866/70421955-34c24500-1aae-11ea-827a-42c37e0e5148.png)  

```shell
$ git clone https://github.com/powerline/fonts.git --depth=1
$ sh fonts/install.sh
$ rm -rf fonts/
```
[powerline 폰트](https://github.com/powerline/fonts)를 설치합니다.  

터미널 프로그램의 설정으로 이동합니다.  

![Screenshot from 2019-12-09 16-47-14](https://user-images.githubusercontent.com/58589866/70422012-4dcaf600-1aae-11ea-926f-bf9793d7d705.png)  

`Custom font` 옵션 체크 후, 폰트를 `Ubuntu Mono derivative Powerline Regular`로 변경합니다.

### 접속지_생략

터미널에서 `@localhost` 표시가 이쁘지 않다면 `.zshrc` 파일 하단에 다음과 같은 문구를 삽입하여 생략할 수 있습니다.

```shell
prompt_context() {
  if [[ "$USER" != "$DEFAULT_USER" || -n "$SSH_CLIENT" ]]; then
    prompt_segment black default "%(!.%{%F{yellow}%}.)$USER"
  fi
}
```

[user]명만 나오는 것을 확인할 수 있습니다.

### 플러그인_설치
Oh My ZSH!에서는 여러가지 확장 플러그인을 지원합니다.  
그 중에서 가장 간단한 두가지만 설치하도록 하겠습니다.  

- [zsh-syntax-highlighting](https://github.com/zsh-users/zsh-syntax-highlighting) : 문법 하이라이팅
- [zsh-autosuggestions](https://github.com/zsh-users/zsh-autosuggestions) : 명령어 기억

```shell
$ git clone https://github.com/zsh-users/zsh-syntax-highlighting.git ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting
$ git clone https://github.com/zsh-users/zsh-autosuggestions ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-autosuggestions

$ vi ~/.zshrc
```

플러그인이 세팅되어 있는 `plugins=([plugins])` 부분에 설치된 플러그인들을 추가해 줍니다.  

```vi
plugins=(
    git
    zsh-syntax-highlighting
    zsh-autosuggestions
)
```

`:wq`로 저장 후 `. ~/.zshrc` 명령어로 수정사항을 반영합니다.  

![Screenshot from 2019-12-09 17-58-11](https://user-images.githubusercontent.com/58589866/70422054-63402000-1aae-11ea-8bc0-5f9a7750ea8c.png)  

터미널에 vi를 입력하면 vi 명령어가 하이라이팅 되고, 이전에 입력했던 `~/.zshrc` 라인이 자동완성 추천되는 점을 확인 할 수 있습니다.  
(추천된 라인은 오른쪽 방향키로 자동완성 가능합니다.)