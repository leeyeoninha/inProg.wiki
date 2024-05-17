
- [샘플코드](https://github.com/leeyeoninha/inProg/tree/feature-008)


# 1-MVC 패턴 
## 1.1-MVC 패턴

### 1.1.1-Spring MVC
Model-View-Controller의 약자로, 어플리케이션의 구조를 세 가지 주요 컴포넌트로 분리하여 개발 하는 패턴
* Model : 비즈니스 로직과 데이터를 담당하는 부분
  * Service : 비지니스 로직을 처리하는 역할 수행
  * DTO (Data Transfer Object) : 데이터 전송을 위한 객체로, 데이터를 담고 전송하는 역할이다. DTO는 주로 데이터의 구조를 정의하고, 데이터의 읽기 접근자(getter), 쓰기 접근자(setter)를 가지고 있다.
  * DAO (Data Access Object) : 데이터베이스와 직접적으로 상호작용 하는 역할을 담당하는 객체로 필요 쿼리를 실행하고 결과 데이터를 변환을 처리한다.

* View : 사용자에게 보여지는 화면을 담당하는 부분
* Controller : 사용자의 요청을 처리하고, 비즈니스 로직을 호출하며 Model과 View를 연결하는 역할
<img width="1082" alt="스크린샷 2023-12-17 오전 2 50 52" src="https://github.com/leeyeoninha/inProg/assets/30648191/f83635c5-5459-4e8f-bd46-5bee02d244d3">

### 1.1.2-Bean
- Bean(빈) :스프링 프레임워크에서 관리되는 객체, @Service, @Mapper, @RestController등의 어노테이션을 선언하면 해당 클래스,메서드는 빈으로 등록되며 스프링의 컨테이너로부터 생성,관리 된다.

### 1.1.3-기타 어노테이션
* @Service : 비즈니스 로직을 처리(Service)를 처리하기 위한 클래스에 지정되며, 해당 어노테이션 선언시 해당 클래스는 스프링의 빈(Bean)으로 등록되어, 스프링 컨테이너에서 관리된다.
* @Autowired : 스프링 컨테이너에서 관리되는 빈(Bean) 객체를 자동으로 주입한다.


# 2-MVC 코드
## 2.1-dto 작성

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



## 2.2-dao 작성
DAO : DAO는 데이터 액세스 객체(Data Access Object)를 의미하며, DAO는 데이터베이스나 다른 영속성 저장소와의 상호작용을 담당하는 계층이다.

* 지금은 Database를 연결하지 않고, 입력값에 대한 결과값을 리턴한다.

```java

@Component
public class MemberMapper {
    public Member getMemberByName(String name){
        int age;
        if(name.equals("홍길동")){
            age = 12;
        }else if(name.equals("이순신")){
            age = 40;
        }else if(name.equals("강조")){
            age = 10;
        }else if(name.equals("소배압")){
            age = 20;
        }else{
            return null;
        }
        Member member = new Member();
        member.setName(name);
        member.setAge(age);
        return member;
    };
}

```

## 2.3-service 작성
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


## 2.4-controller 작성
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


# 3-결과

- http://localhost:8080/hello?name=홍길동 

![스크린샷 2024-05-17 오후 9 37 04](https://github.com/leeyeoninha/inProg/assets/30648191/304b5e78-b8ab-4633-84be-127f75eb4b82)

- http://localhost:8080/hello?name=이순신 

![스크린샷 2024-05-17 오후 9 38 11](https://github.com/leeyeoninha/inProg/assets/30648191/1e785009-e838-40be-91f9-ad2088f91c59)

- http://localhost:8080/hello?name=손석구

![스크린샷 2024-05-17 오후 9 38 44](https://github.com/leeyeoninha/inProg/assets/30648191/94f92afc-6302-4584-85c2-30061f72b85d)

