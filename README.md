# ☁ Cloud → On-Prem Failover DR Architecture (Amazon EC2 + 로컬 VM)

---

## ✒ 개요

2025년 10월 20일 AWS us-east-1 리전 장애 사례를 보면서 클라우드 서비스에 전적으로 의존하는 구조의 위험성을 인프라 엔지니어로써 고민하게 되었습니다. </br>
그래서 AWS 환경을 사용할 수 없는 상황을 가정하고 **클라우드에서 온프레미스로 서비스가 전환되는 DR 구조**를 직접 구현해 보았습니다.

</br>

---


## 🏗️ Architecture

![image](https://github.com/user-attachments/assets/7ecb5e38-f701-4ea8-a190-00f5309e916b)

![image](https://github.com/user-attachments/assets/7e89dcff-b7c1-494b-a9a9-15cff97642fd)

| 구성 요소            | 역할                          |
| ---------------- | --------------------------- |
| Nginx (Local VM) | Reverse Proxy 및 Failover 처리 |
| AWS EC2          | Primary Spring Boot 서버      |
| AWS RDS          | Primary Database            |
| Local VM         | Secondary Spring Boot 서버    |
| Local MySQL      | Secondary Database          |
| mysqldump + cron | RDS → Local DB 동기화          |

이 프로젝트는 **Active-Passive Failover 구조**로 설계했습니다. </br>

트래픽 처리는 Local VM에 위치한 Nginx Reverse Proxy가 담당합니다.

### 🔹 동작 방식

- 사용자 요청이 Nginx로 전달

- Nginx가 Primary 서버(AWS EC2)로 요청 전달

- AWS 서버 응답 실패 시 Local 서버로 자동 Failover

</br>

---

## 🔸 데이터 동기화

#### AWS RDS 데이터를 로컬 MySQL로 주기적으로 동기화하기 위해 cron 기반 mysqldump 스크립트를 구성하고 2분마다 동기화되도록 설정했습니다.

```sh
#!/bin/bash

set -e

DB_NAME="dr_test"
DUMP_FILE="/tmp/${DB_NAME}.sql"
LOG_FILE="$HOME/dr-sync/sync.log"

echo "[$(date '+%Y-%m-%d %H:%M:%S')] sync start" >> "$LOG_FILE"

mysqldump \
  --defaults-extra-file="$HOME/.my-rds.cnf" \
  --single-transaction \
  --set-gtid-purged=OFF \
  --no-tablespaces \
  "$DB_NAME" > "$DUMP_FILE"

mysql \
  --defaults-extra-file="$HOME/.my-local.cnf" \
  -e "DROP DATABASE IF EXISTS ${DB_NAME}; CREATE DATABASE ${DB_NAME};"

mysql \
  --defaults-extra-file="$HOME/.my-local.cnf" \
  "$DB_NAME" < "$DUMP_FILE"

echo "[$(date '+%Y-%m-%d %H:%M:%S')] sync success" >> "$LOG_FILE"
```
![image](https://github.com/user-attachments/assets/47d21379-2a84-4bca-9a69-3a027b87c585)

![image](https://github.com/user-attachments/assets/d1c300b6-35d3-4f56-a991-369b66c46dc9)

</br>

---

## 📄 Nginx Failover 설정

#### Failover 처리는 Nginx upstream 설정을 사용했습니다.
```bash
sudo nano /etc/nginx/sites-available/default
```


```bash
upstream backend_cluster {
    server EC2_IP:8085 max_fails=1 fail_timeout=3s;
    server 127.0.0.1:8085 backup;
    keepalive 16;
}

server {
    listen 80 default_server;
    listen [::]:80 default_server;

    server_name _;

    location / {
        proxy_http_version 1.1;

        proxy_connect_timeout 1s;
        proxy_send_timeout 3s;
        proxy_read_timeout 3s;

        proxy_next_upstream error timeout invalid_header http_500 http_502 http_503 http_504;
        proxy_next_upstream_tries 2;

        proxy_pass http://backend_cluster;

        proxy_set_header Host $host;
        proxy_set_header Connection "";
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

| 설정                  | 역할           |
| ------------------- | ------------ |
| max_fails           | 서버 실패 감지     |
| fail_timeout        | 장애 판단 시간     |
| backup              | Secondary 서버 |
| proxy_next_upstream | Failover 트리거 |


</br>

---

## 🎞 DR 테스트 시나리오 및 결과

### 1️⃣ 정상상태

#### 📷 정상 요청 화면

![image](https://github.com/user-attachments/assets/fafcfe76-d40f-42ce-82c9-b32156a6d1ec)


</br>

---

### 2️⃣ AWS 서버 장애 발생
```bash
docker stop backend
```

</br>

---

### 3️⃣ Failover 확인

![image](https://github.com/user-attachments/assets/ee102dff-39c9-4a16-9a1d-d70c6c2cbd26)

```bash
upstream timed out while connecting to upstream
```
- Primary 서버 장애 감지 → Secondary 서버 요청 전환
</br>

---

### 4️⃣ 테스트 결과

| 상태     | 동작                     |
| ------ | ---------------------- |
| 정상     | AWS EC2 + RDS          |
| AWS 장애 | Local VM + Local MySQL |
| 서비스    | 중단 없이 유지               |



</br>

---

## 💭 회고

2025년 AWS us-east-1 리전 장애 사례를 보면서 특정 클라우드에만 의존하는 구조에 대해 고민하게 되었습니다.</br>
이론적으로는 멀티 클라우드 구조가 가장 안정적이라고 생각했지만, 혼자 실습 환경을 구성하고 검증하기에는 범위가 너무 커 현실적으로 구현해 보기 어려울 것 같았습니다.</br></br>

그래서 AWS 환경을 사용할 수 없는 상황을 가정하고 **클라우드에서 온프레미스로 전환되는 DR 구조**를 직접 구현해 보았습니다.</br>
Nginx Reverse Proxy를 통해 **평상시에는 AWS EC2가 트래픽을 처리하고 장애 발생 시 Local VM으로 자동 전환되는 Failover 구조**를 구성했습니다.</br></br>

또한 AWS RDS 데이터를 Local MySQL로 주기적으로 동기화하여 **클라우드 장애 상황에서도 서비스와 데이터를 유지할 수 있는 구조**를 실습해 보았습니다.</br>
이번 프로젝트를 통해 인프라 엔지니어에게 중요한 것은 단순히 서비스를 운영하는 것이 아니라 **장애 상황을 가정하고 대응 구조를 설계하는 것**이라는 점을 느낄 수 있었습니다.
