# CentOS_8) SELinux_해제_가이드
## 목차
- [개요](#개요)
- [SELinux](#SELinux)
  - [SELinux 모드 확인](#SELinux_모드_확인)
  - [SELinux 해제](#SELinux_해제)

## 개요:
`Centos 8` 운영체제에서 `SELinux` 사용을 중단하기 위한 가이드 문서입니다.

## SELinux

### SELinux_모드_확인
```shell
# sestatus 

SELinux status: enabled
SELinuxfs mount: /selinux
Current mode: enforcing
Mode from config file: enforcing
Policy version: 24
Policy from config file: targeted
```

### SELinux_해제
```shell
# vi /etc/sysconfig/selinux
```
'**SELINUX=enforcing**'으로 되어 있는 부분을 '**SELINUX=disabled**'로 변경합니다.
```shell
# reboot
```
reboot 명령어로 시스템을 재시작 합니다.