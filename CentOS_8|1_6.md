# CentOS_8) Docker
## 목차
- [개요](#개요)
- [설치](#설치)

## 개요:
`Centos 8` 운영체제에서 `Docker` 사용을 위한 가이드 문서입니다.

## 설치

```shell
# dnf config-manager --add-repo=https://download.docker.com/linux/centos/docker-ce.repo
Adding repo from: https://download.docker.com/linux/centos/docker-ce.repo

# dnf repolist -v
```

```shell
# dnf -y install --nobest docker-ce
```
