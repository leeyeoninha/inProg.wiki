# Database install 
## Docker 설치
Docker는 컨테이너를 사용해 어플리케이션을 신속하게 구축, 테스트 및 배포할수 있는 소프트웨어 플랫폼이며

[Docker](https://www.docker.com/products/docker-desktop/)에서 os에 맞는 버전 설치

```bash
# Docker version 확인
$ docker -v
```

## Mysql 설치
Mysql은 Docker를 이용하서 설치한다.
```bash
# Mysql 이미지 다운로드
$ docker pull mysql

# 이미지 확인
$ docker images

## Mysql Docker 컨테이너 생성 및 실행
$ docker run --name mysql-container -e MYSQL_ROOT_PASSWORD=<password> -d -p 3306:3306 mysql:latest
# ex) docker run --name mysql-container -e MYSQL_ROOT_PASSWORD=1234 -d -p 3306:3306 mysql:latest

# 모든 컨테이너 확인
$ docker ps -a

# 실행중인 컨테이너 확인
$ docker ps
```



## Mysql Docker 컨테이너 중지/시작/재시작
```bash
# MySQL Docker 컨테이너 중지
$ docker stop mysql-container

# MySQL Docker 컨테이너 시작
$ docker start mysql-container

# MySQL Docker 컨테이너 재시작
$ docker restart mysql-container
```

## Mysql Docker 컨테이너 접속
```bash
$ docker exec -it mysql-container bash
root@dc557b92f573:/# mysql -u root -p
Enter password: 
```

## Mysql database, user 생성 및 접속
```bash
# database 생성
CREATE DATABASE my_database default CHARACTER SET UTF8; 

# database 확인
SHOW DATABASES; # > #은 mysql에서 주석 입니다.
USE my_database
```

## Sampel Table 생성& 확인
```bash
#Sample Table
CREATE TABLE member (
    id INT AUTO_INCREMENT,
    name VARCHAR(255),
    age INT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (id)
);

INSERT INTO member (name, age) VALUES ('Kim', 30);
INSERT INTO member (name, age) VALUES ('Lee', 40);
INSERT INTO member (name, age) VALUES ('Park', 50);

# 확인
select * from member;
```
