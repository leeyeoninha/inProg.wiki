# 0-참고 PPT
- [feature.003.pptx](https://github.com/leeyeoninha/inProg/files/14001765/feature.003.pptx)

- [샘플코드](https://github.com/leeyeoninha/inProg/tree/feature-003)

# 1-Front
## 1.1-라우터 설정
- 라우터(Router)는 Vue.js 애플리케이션에서 페이지 간의 전환과 관련된 기능을 제공한다.
- Vue.JS에는 Vue Router라는 공식 라이브러리가 존재한다.

### 1.1.1-라우터 설치
vue-router 패키지를 설치 한다.
```bash
npm install --save vue-router
```

### 1.1.2-router.js
main.js와 같은 위치에 router.js를 생성&구현 한다.
```js
import { createRouter, createWebHistory } from 'vue-router';
import Home from './components/Home.vue';
import SignUp from './components/SignUp.vue';

const routes = [
  {
    path: '/',
    name: 'Home',
    component: Home
  },
  {
    path: '/signup',
    name: 'SignUp',
    component: SignUp
  },
];

const router = createRouter({
  history: createWebHistory(),
  routes
});


export default router;
```
- '/' URL은 Home 컴포넌트가 랜더링된다.
- '/signup' URL은 SignUP 컴포넌트가 랜더링된다.

### 1.1.3-main.js 수정
앞서 생성한 router.js를 import하여 등록한다.
```js

import App from "./App.vue";
import { createApp } from 'vue'
import router from "./router"; //추가

const app = createApp(App)
app.use(router);
app.mount('#app')
```
### 1.1.4-App.vue 수정
- router-view는 Vue Router에서 사용되는 특별한 컴포넌트다. 컴포넌트는 라우터가 현재 URL에 해당하는 컴포넌트를 렌더링할 때 해당 위치에 컴포넌트를 표시하는 역할을 한다.
```js
<template>
  <div id="app">
    <router-view></router-view>
  </div>
</template>


<script>
export default {
  name: "App",
  components: {},
};
</script>

<style>
#app {
  display: flex;
  justify-content: center;
  align-items: center;
}
h2 {
  text-align: center;
}
table {
  border-collapse: collapse;
  width: 100%;
}

th,
td {
  border: 1px solid #ccc;
  padding: 8px;
  text-align: left;
}
button{
  width: 100%;
}
</style>


```
## 1.2-컴포넌트 생성
### 1.2.1-Home.vue 생성
- '/' Path가 호출될때 랜더링 될 페이지
```js
<template>
  <div>
    <h2>메인 페이지</h2>
    <table>
      <tr>
        <th>아이디</th>
        <th>
          <input type="text">
        </th>
      </tr>
      <tr>
        <th>패스워드</th>
        <th>
          <input type="text">
        </th>
      </tr>
    </table>
    <button>로그인</button>
    <button @click="goSignUp">회원가입</button>
  </div>
</template>


<script>

export default {
  name: 'HomePage',
  data() {
    return {
      name : null,
    };
  },
  
  methods: {
    goSignUp() {
      this.$router.push('/signup');
    }
  },
}
</script>

```

### 1.2.2-SignUp.vue 생성
- '/signup' Path가 호출될때 랜더링 될 페이지
```js
<template>
  <div>
    <h2>회원가입</h2>
    <table>
      <tr>
        <th>아이디</th>
        <th><input type="text"></th>
      </tr>
      <tr>
        <th>패스워드</th>
        <th><input type="text"></th>
      </tr>
    </table>
    <button>회원가입</button>
    <button @click="goHome">홈으로</button>
  </div>
</template>


<script>

export default {
  name: 'SignUp',
  data() {
    return {
      name : null
    };
  },
  
  methods: {
    goHome() {
      this.$router.push('/');
    }
  },
}
</script>

```

### 1.2.3-라우터 설정 테스트 결과
https://github.com/leeyeoninha/inProg/assets/30648191/fa7e5cc6-fb6f-44ea-95db-5889eefdeb02



## 2.1-SignUp.vue
SignUp.vue 에서는 아래와 기능을 구현한다.
- 회원가입 데이터 입력
- 회원가입 버튼 클릭시 데이터 유효성 검증 처리
- 회원가입 결과 표현
```js
<template>
  <div>
    <h2>회원가입</h2>
    <table>
      <!-- 각 필드에 v-model을 사용하여 양방향 데이터 바인딩을 설정합니다. 이를 통해 사용자가 입력한 값이 Vue 인스턴스의 데이터와 동기화됩니다. -->
      <tr>
        <th>아이디</th>
        <th><input type="text" v-model="id"></th>
      </tr>
      <tr>
        <th>패스워드</th>
        <th><input type="password" v-model="passwd"></th>
      </tr>
      <tr>
        <th>패스워드 확인</th>
        <th><input type="password" v-model="passwd_chk"></th>
      </tr>
      <tr>
        <th>이름</th>
        <th><input type="text" v-model="name"></th>
      </tr>
      <tr>
        <th>나이</th>
        <th><input type="number" v-model="age"></th>
      </tr>
      <tr>
        <th>이메일</th>
        <th><input type="email" v-model="email"></th>
      </tr>
    </table>
    <!-- @click 디렉티브를 사용하여 클릭 이벤트 핸들러를 등록합니다. -->
    <button @click="signUp">회원가입</button>
    <button @click="goHome">홈으로</button>
  </div>
</template>

<script>
import axios from 'axios';

export default {
  name: 'SignUp',
  data() {
    // vue 인스턴스에서 사용할 데이터를 정의합니다.
    return {
      id: '',
      passwd: '',
      passwd_chk:'',
      name: '',
      age: null,
      email: ''
    };
  },
  methods: {
    async signUp() {
      // 패스워드 일치 여부를 검증합니다.
      if( this.passwd != this.passwd_chk){
        alert("패스워드가 일치하지 않습니다.");
        return false;
      }
      // 나이의 유효성을 검증합니다.
      if( this.age <= 0){
        alert("나이를 확인해주세요");
        return false;
      }

      // 사용자가 입력한 데이터를 객체로 만듭니다.
      const userData = {
        id: this.id,
        passwd: this.passwd,
        name: this.name,
        age: this.age,
        email: this.email
      };
      
      try {
        // axios를 사용하여 백엔드 서버로 회원가입 요청을 보냅니다.
        const response = await axios.post('http://localhost:8080/signup', userData );

        // 요청이 성공하면, 결과를 alert로 사용자에게 알립니다.
        alert(response.data);
        // 성공하면 홈 화면으로 이동합니다.
        this.goHome();
        
      }catch (error){
        // 요청이 실패하면, 에러 메시지를 alert로 사용자에게 알립니다.
        alert( error.response.data );
      }
    },
    // 홈 화면으로 이동하는 메소드입니다.
    goHome() {
      this.$router.push('/');
    }
  },
};
</script>


```

# 2-Backend

## 2.1-MemberController.java 생성
- 컨트롤러는 사용자의 요청을 받아 처리한다.
- 클라이언트에서 들어오는 요청을 알맞은 서비스 메소드에 연결한다.
- 서비스에서 처리된 결과를 클라이언트에게 반환한다.

- 기타 코드 설명
  - @RequestBody : 클라이언트가 보낸 HTTP 요청 본문(body)를 객체로 변환해주는 어노테이션
  - ResponseEntity : Spring 프레임워크에서 HTTP Response의 본문(body), 상태 코드(status code), 헤더(header)등을 포함하는 클래스     
```java
// @RestController 어노테이션을 사용하여 이 클래스가 RESTful 웹 서비스의 컨트롤러임을 지정합니다.
@RestController
public class MemberController {

    // @Autowired 어노테이션을 사용하여 MemberService 타입의 빈(Bean)을 자동으로 주입(inject) 받습니다.
    @Autowired
    private MemberService memberService;
        
    // HTTP POST 요청을 "/signup" URL로 받아들이는 메소드를 정의합니다.
    @PostMapping("/signup")
    public ResponseEntity<String>  signup(
        // @RequestBody 어노테이션을 사용하여 클라이언트가 보낸 HTTP 요청 본문을 Member 객체로 변환합니다.
        @RequestBody Member member
    ){
        try{
            // memberService의 signUp 메소드를 호출하여 회원가입 로직을 수행합니다.
            // 만약 회원가입 과정에서 문제가 발생하면 Exception을 던집니다.
            memberService.signUp(member);
        }catch(DuplicateKeyException e){
            // 회원가입 과정에서 DuplicateKeyException이 발생하면, HTTP 상태 코드 400(Bad Request)와 함께
            // Exception 메시지를 본문으로 하는 응답을 반환합니다.
            return ResponseEntity.badRequest().body(e.getMessage());
        }
        // 회원가입이 성공적으로 이루어지면, HTTP 상태 코드 200(OK)와 함께 "회원가입 성공" 메시지를 본문으로 하는 응답을 반환합니다.
        return ResponseEntity.ok("회원가입 성공");
    }
}
```
## 2.2 MemberService 수정
- 서비스는 비즈니스 로직을 수행하는 역할을 한다.
 - ID 중복 체크
 - 회원 정보 등록
```java
    public Member signUp(Member member) throws DuplicateKeyException{
        // member.getId()을 통해 받아온 ID로 기존 멤버를 검색합니다. 이를 통해 ID의 중복 여부를 확인합니다.
        Member searchMember = memberMapper.getMemberById(member.getId());
    
        // 만약 검색한 멤버가 이미 존재한다면, 중복된 ID가 있다는 의미이므로 DuplicateKeyException을 던집니다.
        if( searchMember != null ){
            throw new DuplicateKeyException("중복된 ID가 존재합니다.");
        }
        // ID가 중복되지 않은 경우, memberMapper의 insert 메소드를 호출하여 새 멤버를 데이터베이스에 추가합니다.
        memberMapper.insert(member);
        // 새로 회원가입된 멤버 정보를 반환합니다.
        return member;
    }
```
## 3.2 MemberMapper.java, memberMapper.xml
- memberMapper.xml의 SQL와 연결
```java
// MemberMapper.java
public Member getMemberById(String id);
public int insert(Member member);
```

- getMemberById : ID로 member 조회
- insert : member insert 쿼리
```java
<select id="getMemberById" resultType="com.inha.demo.member.dto.Member">
        select * from member where id = #{id}
    </select>
    <insert id="insert">
        INSERT INTO member(
            id,passwd,name,age,email
        ) 
        values(
            #{id},#{passwd},#{name},#{age},#{email}
        )
    </insert>
```

# 3-결과

https://github.com/leeyeoninha/inProg/assets/30648191/30830df7-e52f-41c6-8ceb-bea0c766afc1


