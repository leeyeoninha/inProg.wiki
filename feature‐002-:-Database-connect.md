# 0-참고
# 1-Database install 
[Database_connect.pptx](https://github.com/leeyeoninha/inProg/files/13920729/Database_connect.pptx)

Mysql은 설치 방법은
- 로컬 환경에 직접설치 -> 1.1 참고
- Docker Container를 이용한 설치 -> 1.2 참고

2가지 방법 중 선택하여 설치

## 1.1-MYSQL 직접 설치
[https://dev.mysql.com/downloads/installer/](https://dev.mysql.com/downloads/installer/)에서 버전에 맞는 Mysql을 직접 설치 한다.


## 1.2-Docker 를 사용하여  Mysql 설치
Docker는 컨테이너를 사용해 어플리케이션을 신속하게 구축, 테스트 및 배포할수 있는 소프트웨어 플랫폼이다.

[Docker](https://www.docker.com/products/docker-desktop/)에서 os에 맞는 버전 설치한다.

```bash
# Docker version 확인
$ docker -v
```

## 1.2.1- Mysql 이미지 pull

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



## 1.2.2-Mysql Docker 컨테이너 중지/시작/재시작
```bash
# MySQL Docker 컨테이너 중지
$ docker stop mysql-container

# MySQL Docker 컨테이너 시작
$ docker start mysql-container

# MySQL Docker 컨테이너 재시작
$ docker restart mysql-container
```

## 1.2.3-Mysql Docker 컨테이너 접속
```bash
$ docker exec -it mysql-container bash
root@dc557b92f573:/# mysql -u root -p
Enter password: 
```

## 1.3-Database, User, Sample Table 생성

### 1.3.1-Mysql database, user 생성 및 접속
```bash
# database 생성
CREATE DATABASE my_database default CHARACTER SET UTF8; 

# database 확인
SHOW DATABASES; # > #은 mysql에서 주석 입니다.
USE my_database
```

## 1.3.2-Sampel Table 생성& 확인
```bash
#Sample Table
CREATE TABLE IF NOT EXISTS member (
    id VARCHAR(20) PRIMARY KEY,
    passwd VARCHAR(20),
    name VARCHAR(30),
    age INT,
    email VARCHAR(50),
    signuptime TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
INSERT INTO member(id,passwd,name,age,email) values('id93','pwd1234','lee',24,'lee93@naver.com');

# 확인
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


## 2.3-dto 작성

DTO : DTO(Data Transfer Object)란 계층간 데이터 교환을 위해 사용하는 객체(Java Beans)이다

```java

public class Member {
    private String id;
    private String passwd;
    private String name;
    private int age;
    private String email;
    private LocalDateTime signuptime;
    
    public String getId() {
        return id;
    }
    public void setId(String id) {
        this.id = id;
    }
    public String getPasswd() {
        return passwd;
    }
    public void setPasswd(String passwd) {
        this.passwd = passwd;
    }
    public String getName() {
        return name;
    }
    public void setName(String name) {
        this.name = name;
    }
    public int getAge() {
        return age;
    }
    public void setAge(int age) {
        this.age = age;
    }
    public String getEmail() {
        return email;
    }
    public void setEmail(String email) {
        this.email = email;
    }
    public LocalDateTime getSignuptime() {
        return signuptime;
    }
    public void setSignuptime(LocalDateTime signuptime) {
        this.signuptime = signuptime;
    }
}

```
- Getter : 클래스의 특정 필드의 값을 가져오는 역할을 하는 메서드
- Setter : 클래스의 특정 필드의 값을 설정하는 역할을 하는 메서드
- VSCODE에서는 Getter,Setter를 **자동으로 생성 기능**을 제공한다.
   - 마우스 오른족 클릭 -> source action...선택 -> Generate Getter, Setter 선택



## 2.4-DAO 작성
DAO : DAO는 데이터 액세스 객체(Data Access Object)를 의미하며, DAO는 데이터베이스나 다른 영속성 저장소와의 상호작용을 담당하는 계층이다.

```java
@Mapper // Mybatis의 데이터 베이스와의 연동을 위한 인터페이스에 지정하며 SQL 매핑파일(XML)과 매핑 작업을 처리한다.
public interface MemberMapper {
    public Member getMemberByName(String name);
}

```


## 2.5-Mapper 작성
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




## 2.6-service 작성
스프링에서 service는 주로 비즈니스 로직을 처리하는 계층이다.

```java
@Service // 비즈니스 로직을 처리(Service)를 처리하기 위한 클래스에 설정합니다.
public class MemberService{

    @Autowired //MemberMapper 인스턴스를 주입받기 위해 사용됩니다.
    private MemberMapper memberMapper;

    /**
     * 주어진 이름으로 회원 정보를 조회합니다.
     * @param name 회원 이름
     * @return 조회된 회원 정보
     * @throws NoSuchElementException 회원 정보가 없을 경우 예외 발생
     */
    public Member getMember(String name) throws NoSuchElementException{
        Member member = memberMapper.getMemberByName(name);

        if( member == null ){
            // 조회된 member가 없을 경우 NoSuchElementException 예외를 던집니다.
            throw new NoSuchElementException("Not Found Member");
        }
        return member;
    }
    
}

```


## 2.7-controller 작성
스프링에서 컨트롤러(Controller)는 사용자의 요청을 처리하고, 응답을 반환하는 역할을 담당한다.
```java
@RestController //이 클래스가 RESTful API를 처리하는 컨트롤러임을 나타냅니다.
public class MainController {

    @Autowired //MemberService 인스턴스를 주입받기 위해 사용됩니다.
    private MemberService memberService;
    
    // API 호출 방법 : 브라우저 주소창에 http://localhost:8080/hello?name=홍길동
    @GetMapping("/hello")
    public String sayHellow(@RequestParam("name") String name){
        // @RequestParam("name") : 요청 파라미터 중 name 값을 가져오는 어노테이션입니다.
        Member member;
        String result;
        try{
            member = memberService.getMember(name);
            result = "Hellow! 저는 " + member.getName() + "입니다. " + member.getAge()+"살 입니다.";
        }catch(NoSuchElementException e){
            // Member 정보가 없을경우 에러 메세지 정의
            result = "Member Data가 없습니다.";
        }
        return result;
    }
}
```

# 3-기타 코드 설명
## 3.1-Backend

### 3.1.1-Spring MVC
Model-View-Controller의 약자로, 어플리케이션의 구조를 세 가지 주요 컴포넌트로 분리하여 개발 하는 패턴
* Model : 비즈니스 로직과 데이터를 담당하는 부분
  * Service : 비지니스 로직을 처리하는 역할 수행
  * DTO (Data Transfer Object) : 데이터 전송을 위한 객체로, 데이터를 담고 전송하는 역할이다. DTO는 주로 데이터의 구조를 정의하고, 데이터의 읽기 접근자(getter), 쓰기 접근자(setter)를 가지고 있다.
  * DAO (Data Access Object) : 데이터베이스와 직접적으로 상호작용 하는 역할을 담당하는 객체로 필요 쿼리를 실행하고 결과 데이터를 변환을 처리한다.

* View : 사용자에게 보여지는 화면을 담당하는 부분
* Controller : 사용자의 요청을 처리하고, 비즈니스 로직을 호출하며 Model과 View를 연결하는 역할
<img width="1082" alt="스크린샷 2023-12-17 오전 2 50 52" src="https://github.com/leeyeoninha/inProg/assets/30648191/f83635c5-5459-4e8f-bd46-5bee02d244d3">

### 3.1.2-Bean
- Bean(빈) :스프링 프레임워크에서 관리되는 객체, @Service, @Mapper, @RestController등의 어노테이션을 선언하면 해당 클래스,메서드는 빈으로 등록되며 스프링의 컨테이너로부터 생성,관리 된다.

### 3.1.3-기타 어노테이션
* @Service : 비즈니스 로직을 처리(Service)를 처리하기 위한 클래스에 지정되며, 해당 어노테이션 선언시 해당 클래스는 스프링의 빈(Bean)으로 등록되어, 스프링 컨테이너에서 관리된다.
* @Mapper : Mybatis의 데이터 베이스와의 연동을 위한 인터페이스에 지정하며 SQL 매핑파일(XML)과 매핑 작업을 처리한다.
* @Autowired : 스프링 컨테이너에서 관리되는 빈(Bean) 객체를 자동으로 주입한다.

# 4-결과 확인



https://github.com/leeyeoninha/inProg/assets/30648191/da5c1697-a0ee-4d06-8984-b9fe17f02194



