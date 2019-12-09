# CentOS_8) gnome-tweak-tool 설치 및 테마 설정
## 목차
- [개요](#개요)
- [gnome-tweak-tool 설치](#gnome-tweak-tool_설치)
  - [gnome-shell-extension-window-list 제거](#gnome-shell-extension-window-list_제거)
- [Gnome 테마 다운로드 및 적용](#Gnome_테마_다운로드_및_적용)
- [아이콘 테마 다운로드 및 적용](#아이콘_테마_다운로드_및_적용)
- [dash-to-dock 설치](#dash-to-dock_설치)
- [설정완료](#설정완료)

## 개요:
`Centos 8` 운영체제에서 `gnome-tweak-tool` 설치 및 테마 설정을 위한 가이드 문서입니다.

## gnome-tweak-tool_설치

```shell
# dnf -y install gnome-tweak-tool

Installed:
  gnome-tweaks-3.28.1-1.el8.noarch                                              
  gnome-shell-extension-user-theme-3.28.1-8.el8.noarch  
```

### gnome-shell-extension-window-list_제거
`본 항목은 선택사항입니다.`

shell 테마 사용 및 기존의 확장 프로그램과 관련된 설정을 제거하기 위한 단계입니다.
```shell
# dnf -y remove gnome-shell-extension-window-list && init 6
```
시스템이 재시작 됩니다.

![Screenshot from 2019-12-09 14-23-03](https://user-images.githubusercontent.com/58589866/70412803-0f770c00-1a99-11ea-91eb-fb04c79461c7.png)  
`Tweaks`(gnome-tweak-tool) 프로그램이 설치된 것을 확인 할 수 있습니다.

## Gnome_테마_다운로드_및_적용
[GNOME_LOOK.ORG](https://www.gnome-look.org/browse/cat/135/order/latest/)에서 GTK3 Themes 카테고리를 선택합니다.  
원하는스킨을 선택하여 다운로드하여 압축을 풀어줍니다.

```shell
$ mkdir ~/.themes
```

/homr/[user] 경로에 `.themes`폴더를 만들고 다운로드 받은 스킨 폴더를 복사합니다.  

![Screenshot from 2019-12-09 14-23-20](https://user-images.githubusercontent.com/58589866/70412804-100fa280-1a99-11ea-9c54-025a870a6c7b.png)  

`Tweaks`를 실행합니다.  
`Appearance`->`Themes`->`Applications` 항목을 변경하면 테마를 변경할 수 있습니다.

## 아이콘_테마_다운로드_및_적용
[GNOME_LOOK.ORG](https://www.gnome-look.org/browse/cat/132/order/latest/)에서 Full Icon Themes 카테고리를 선택합니다.  
원하는 아이콘 테마를 선택하여 다운로드하여 압축을 풀어줍니다.

```shell
$ mkdir ~/.icons
```

/homr/[user] 경로에 `.icons`폴더를 만들고 다운로드 받은 아이콘 폴더를 복사합니다.  

![Screenshot from 2019-12-09 14-23-20](https://user-images.githubusercontent.com/58589866/70412804-100fa280-1a99-11ea-9c54-025a870a6c7b.png)  

`Tweaks`를 실행합니다.  
`Appearance`->`Themes`->`Icons` 항목을 변경하면 아이콘 테마를 변경할 수 있습니다.  
(마우스 커서 스킨도 .icons 폴더를 활용하여 변경할 수 있습니다.)

## dash-to-dock_설치
`Software` 프로그램을 열고 `dash to dock`을 검색합니다.  

![Screenshot from 2019-12-09 15-37-04](https://user-images.githubusercontent.com/58589866/70413395-a85a5700-1a9a-11ea-9567-e0a61820f87b.png)  

확장프로그램을 설치하면 `gnome-tweak-tool`에서 해당 확장기능을 사용할 수 있게 됩니다.

![Screenshot from 2019-12-09 15-37-31](https://user-images.githubusercontent.com/58589866/70413396-a85a5700-1a9a-11ea-99cb-bb9218d5f173.png)  

`Tweaks` 프로그램에서 `Extensions`->`Dash to dock`을 활성화 합니다.  
톱니바퀴 아이콘을 눌러 원하는대로 설정을 마무리 합니다.

## 설정완료
![Screenshot from 2019-12-09 15-39-37](https://user-images.githubusercontent.com/58589866/70413397-a85a5700-1a9a-11ea-994e-e2599b70a561.png)  
설정이 완료된 예시 화면입니다.  
(Kimi 테마, Papirus 아이콘 적용)