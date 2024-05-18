# 0-참고 PPT
- [feature.002.pptx](https://github.com/leeyeoninha/inProg/files/14001687/feature.002.pptx)
- [샘플코드](https://github.com/leeyeoninha/inProg/tree/feature-002)
- [MVC 샘플코드](https://github.com/leeyeoninha/inProg/wiki/080-%E2%80%90-MVC-%ED%8C%A8%ED%84%B4(feature%E2%80%90008))에 이어서 구현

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


## 2.3-Mapper 작성
- SQL 쿼리를 사용하여 데이터베이스와 어플리케이션 사이의 데이터를 매핑한다.
- /resources/mappers/memberMapper.xml의 필요 SQL 작성
```bash

<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
        "http://mybatis.org/dtd/mybatis-3-mapper.dtd">


<!-- namespace 는 @Mapper 어노테이션이 붙은 클래스로 매핑합니다.-->
<mapper namespace="com.inha.demo.member.dao.MemberMapper">
    <!-- 
        id 는 Mapper 클래스의 메서드의 명으로 매핑합니다.
        resultType는 return Type을 의미하며 Member 객체와 매핑합니다.
    -->
    <select id="getMemberByName" resultType="com.inha.demo.member.dto.Member">
        select * from member where name = #{name}
    </select>
</mapper>
```
- namespace는 추후 작성할 DAO의 경로와 파일명
- select 태그의 id는 추후 작성할 DAO의 메서드명
- select 태그의 resultType은 DTO로 정의하며 해당 SQL의 리턴 타입을 의미한다.

## 2.4-dao 작성
- [기존의 작성한 dao](https://github.com/leeyeoninha/inProg/wiki/080-%E2%80%90-MVC-%ED%8C%A8%ED%84%B4(feature%E2%80%90008)#21-dto-%EC%9E%91%EC%84%B1) 코드 수정 필요
- /resources/mappers/memberMapper.xml에 작성한 SQL과 매핑 작업을 처리하는 역할

```java
@Mapper // Mybatis의 데이터 베이스와의 연동을 위한 인터페이스에 지정하며 SQL 매핑파일(XML)과 매핑 작업을 처리한다.
public interface MemberMapper {
    public Member getMemberByName(String name);
}

```

# 3-결과 확인
- 브라우저에서 확인

![스크린샷 2024-05-17 오후 10 09 03](https://github.com/leeyeoninha/inProg/assets/30648191/d41b2426-c66c-4ff5-b3f7-b8d89809ba57)


- Vue 프로젝트로 확인

https://github.com/leeyeoninha/inProg/assets/30648191/da5c1697-a0ee-4d06-8984-b9fe17f02194



