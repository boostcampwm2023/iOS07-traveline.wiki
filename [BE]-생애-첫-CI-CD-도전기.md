# 목차

1. [들어가며...](#1-들어가며)
2. [인프라 구축](#2-인프라-구축)
3. [Docker](#3-Docker)
4. [GitHub Actions](#4-GitHub-Actions)

***

> ## 1. 들어가며...
>
> Micro 서버 사양
>
> |vCPU|메모리|디스크|
> |:--:|:--:|:--:|
> |1개|1GB|50GB|
>
> 원래 NPC에서 1년 동안 무료로 사용할 수 있는 Micro (Classic) 서버로 배포를 진행했었다. GitHub Actions를 완벽하게 작성했는데, 계속 docker run에서 타임아웃 문제가 발생했다. 무수히 많은 GitHub Actions 휴먼 에러를 수정해왔고 더 이상 틀린 부분이 없다고 확신할 수 있었다. 따라서 이는 서버 성능 문제라고 판단, 아래에 작성할 standard 서버로 변경하였고, 배포에 성공했다.

<br>
<br>
<br>

## 2. 인프라 구축

- VPC & Public Subnet

    - 개발 용이성을 위해 Reverse Proxy, WAS, DB를 모두 public subnet에 올렸다.
    - 특히 API 개발 시 CLI보다 가독성이 좋고 편리한 workbench로 DB에 접속하여 DB 내용을 그때그때 확인하고 수정해야 했다.
    - 추후 DB를 private subnet으로 옮겨 WAS에서만 DB에 연결되도록 할 예정이다.

- s2-g2-s50 Server (VPC)

   |vCPU|메모리|디스크|서버 이미지|
   |:--:|:--:|:--:|:--:|
   |2EA|8GB|50GB|Ubuntu 20.04|

   - 월 88,000원! 메모리 8GB면 1.43GB 이미지를 충분히 실행시킬 수 있겠지~?

<br>
<br>
<br>

## 3. Docker

- Ubuntu 서버에서 docker를 설치한다.

    ```bash
    apt-get update
    apt install docker.io
    snap install docker
    docker --version # 설치 확인용
    ```


<br>
<br>
<br>


## 4. GitHub Actions