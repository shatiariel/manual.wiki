# CentOS_8) gnome-tweak-tool 설치 및 테마 설정
## 목차
- [개요](#개요)
- [gnome-tweak-tool 설치](#gnome-tweak-tool_설치)
- [Gnome 테마 다운로드](#Gnome_테마_다운로드)

## 개요:
`Centos 8` 운영체제에서 `gnome-tweak-tool` 설치 및 테마 설정을 위한 가이드 문서입니다.

## gnome-tweak-tool_설치

```shell
# dnf -y install gnome-tweak-tool

Installed:
  gnome-tweaks-3.28.1-1.el8.noarch                                              
  gnome-shell-extension-user-theme-3.28.1-8.el8.noarch  
```

## Gnome_테마_다운로드
[GNOME_LOOK.ORG](https://www.gnome-look.org/browse/cat/135/order/latest/)에서 GTK3 Themes 카테고리를 선택합니다.  
원하는스킨을 선택하여 다운로드하여 압축을 풀어줍니다.

/homr/[user] 경로에 `.themes`폴더를 만들고 다운로드 받은 스킨 폴더를 복사합니다.

```shell
$ dnf -y install gnome-tweak-tool

Installed:
  gnome-tweaks-3.28.1-1.el8.noarch                                              
  gnome-shell-extension-user-theme-3.28.1-8.el8.noarch
```

## gnome-shell-extension-window-list_제거
```shell
# dnf -y remove gnome-shell-extension-window-list && init 6
```
시스템이 재시작 됩니다.

