# CentOS_8) Docker
## 목차
- [개요](#개요)
- [설치](#설치)
  - [docker-compose](#docker-compose)

## 개요:
`Centos 8` 운영체제에서 `Docker` 사용을 위한 가이드 문서입니다.

## 설치

```shell
# dnf config-manager --add-repo=https://download.docker.com/linux/centos/docker-ce.repo
Adding repo from: https://download.docker.com/linux/centos/docker-ce.repo

# dnf -y install --nobest docker-ce
Installed:
  docker-ce-18.06.3.ce-3.el7.x86_64          libcgroup-0.41-19.el8.x86_64         
Skipped:
  docker-ce-3:19.03.5-3.el7.x86_64
```
현재 3:19 버전에 호환성 문제가 있어 `--nobest` 옵션으로 18 버전으로 설치를 진행하였습니다.

```shell
# service docker start
Redirecting to /bin/systemctl start docker.service
```
docker 서비스를 시작합니다.

```shell
# docker run hello-world
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
1b930d010525: Pull complete 
Digest: sha256:4fe721ccc2e8dc7362278a29dc660d833570ec2682f4e4194f4ee23e415e1064
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://hub.docker.com/

For more examples and ideas, visit:
 https://docs.docker.com/get-started/
```
Hello world Local 이미지를 실행합니다.

```shell
# docker ps -a
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS                     PORTS               NAMES
35601587cf11        hello-world         "/hello"            4 minutes ago       Exited (0) 4 minutes ago                       flamboyant_mestorf
```

실행중인 이미지를 조회 합니다.

```shell
# chkconfig docker on
Note: Forwarding request to 'systemctl enable docker.service'.
Created symlink /etc/systemd/system/multi-user.target.wants/docker.service → /usr/lib/systemd/system/docker.service.
```

부팅시 자동 시작 될 수 있도록 설정합니다.

### docker-compose

```shell
# curl -s https://api.github.com/repos/docker/compose/releases/latest \
  | grep browser_download_url \
  | grep docker-compose-Linux-x86_64 \
  | cut -d '"' -f 4 \
  | wget -qi -
```

다운로드가 완료된 docker-compose에 실행권한을 부여 하고, /user/local/bin/ 폴더로 옮깁니다.

```shell
# mv docker-compose-Linux-x86_64 /usr/local/bin/docker-compose
```

다운로드 된 파일중 필요없는 파일을 `rm docker-compose*` 명령어로 삭제할 수 있습니다.

```shell
# docker-compose -v
docker-compose version 1.25.0, build 0a186604
```

docker-compose 버전을 확인합니다.