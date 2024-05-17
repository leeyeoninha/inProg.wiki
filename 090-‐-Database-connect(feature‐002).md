# 0-참고 PPT
[feature.002.pptx](https://github.com/leeyeoninha/inProg/files/14001687/feature.002.pptx)


[샘플코드](https://github.com/leeyeoninha/inProg/tree/feature-002)

# 1-Database setting

## 1.1- Mysql 접속
```bash
$ mysql -u root -p
Enter password: 
```

## 1.2-Database, User, Sample Table 생성

### 1.2.1-Mysql database 생성
```bash
# database 생성
CREATE DATABASE my_database default CHARACTER SET UTF8; 

# database 확인
SHOW DATABASES;
# my_database 사용, 접속
USE my_database
```

### 1.2.2-Sampel Table 생성& 확인
```bash
#Sample Member Table
CREATE TABLE IF NOT EXISTS member (
    id VARCHAR(20) PRIMARY KEY,
    passwd VARCHAR(20),
    name VARCHAR(30),
    age INT,
    email VARCHAR(50),
    signuptime TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
# Sample Data Insert
INSERT INTO member(id,passwd,name,age,email) values('id93','pwd1234','lee',24,'lee93@naver.com');

# insert 확인
select * from member;
```

# 2-SpringBoot 데이터베이스 연결 설정
## 2.1-의존성 추가

- SpringBoot에서 데이터베이스 연결을 위한 의존성을 추가한다. 
   - mybatis : 데이터베이스와 자바 객체 간의 매핑을 쉽게 처리 할 수 있도록 도와주며, SQL쿼리를 XML 파일이나 어노테이션을 통해 작성하고 실행 가능한 데이터 매핑 프레임워크
   - mysql-connector-j : MySQL 데이터베이스와 Java언어 간의 연결을 제공하는 공식 JDBC 드라이버

```bash
# build.gradle에 추가
// Spring boot의 기본적인 의존성
implementation 'org.springframework.boot:spring-boot-starter'

// Mybatis 사용
implementation 'org.mybatis.spring.boot:mybatis-spring-boot-starter:3.0.3'
implementation 'org.mybatis.spring.boot:mybatis-spring-boot-starter-test:3.0.3'

// Mysql connect
runtimeOnly 'com.mysql:mysql-connector-j'
```

## 2.2-Database 연결 설정
- application.properties의 Database 정보, Mybatis 설정 추가


```bash
# Database Connect
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver # Driver name
spring.datasource.url=jdbc:mysql://localhost:3306/my_database?serverTimezone=UTC&characterEncoding=UTF-8 # DB URL
spring.datasource.username=root # DB 유저 ID
spring.datasource.password=1234 # DB 유저 PWD


# Mybatis
mybatis.mapper-locations: classpath:mappers/*.xml # mapper.xml 위치
mybatis.configuration.map-underscore-to-camel-case: true # 언더바를 camel case로 변환하는 옵션
```


# 4-결과 확인



https://github.com/leeyeoninha/inProg/assets/30648191/da5c1697-a0ee-4d06-8984-b9fe17f02194



