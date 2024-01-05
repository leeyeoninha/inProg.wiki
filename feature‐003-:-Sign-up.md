# 1-Front

## 1.1-라우터 설정
라우터(Router)는 Vue.js 애플리케이션에서 페이지 간의 전환과 관련된 기능을 제공하는것으로 Vue.JS에는 Vue Router라는 공식 라이브러리가 존재한다.

### 1.1.1-라우터 설치
현재 Vue(v2.6.14)와 호환되는 vue-router(v3) 패키지를 설치한다.
```bash
npm install --save vue-router@3
```

### 1.1.2-router.js
main.js와 같은 위치에 router.js를 생성&구현 한다.
```js
import Vue from 'vue';
import VueRouter from 'vue-router';

import Home from './components/Home.vue';
import SignUp from './components/SignUp.vue';

// Vue Router 플러그인을 사용하도록 Vue에 알리기
Vue.use(VueRouter);

const routes = [
  {
    path: '/',
    component: Home
  },
  {
    path: '/signup',
    component: SignUp
  },
];

// 라우터 인스턴스 생성
const router = new VueRouter({
  mode: "history", 
  routes,
});

export default router;

```
- '/' URL은 Home 컴포넌트가 랜더링된다.
- '/signup' URL은 SignUP 컴포넌트가 랜더링된다.

### 1.1.3-main.js 수정
앞서 생성한 router.js를 import하여 등록한다.
```js
import Vue from "vue";
import App from "./App.vue";
import router from "./router"; //추가

Vue.config.productionTip = false;

new Vue({
  router, //추가
  render: (h) => h(App),
}).$mount("#app");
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
### 1.2.3-HelloWorld.vue 삭제
- 더 이상 필요 없는 파일

### 1.2.4-라우터 설정 테스트 결과
https://github.com/leeyeoninha/inProg/assets/30648191/fa7e5cc6-fb6f-44ea-95db-5889eefdeb02



## 2.1-회원가입 폼 생성

## 2.2-SignUp.vue

- 회원가입 페이지(SignUp.vue) 작성
- 회원가입 데이터 입력
- 회원가입 버튼 클릭시 데이터 유효성 검증 처리
- 회원가입 결과 표현
```js
<template>
  <div>
    <h2>회원가입</h2>
    <table>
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
    <button @click="signUp">회원가입</button>
    <button @click="goHome">홈으로</button>
  </div>
</template>

<script>
import axios from 'axios';

export default {
  name: 'SignUp',
  data() {
    // vue 인스턴스에서 사용할 데이터 정의한다.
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
      // 패스워드 검증
      if( this.passwd != this.passwd_chk){
        alert("패스워드가 일치하지 않습니다.");
        return false;
      }
      // 나이 검증
      if( this.age <= 0){
        alert("나이를 확인해주세요");
        return false;
      }

      const userData = {
        id: this.id,
        passwd: this.passwd,
        name: this.name,
        age: this.age,
        email: this.email
      };
      
      try {
        // 입력된 데이터 전송
        const response = await axios.post('http://localhost:8080/signup', userData );

        // 성공시 결과 표현
        alert(response.data);
        this.goHome();
        
      }catch (error){
        // 실패시 결과 표현
        alert( error.response.data );
      }
    },
    goHome() {
      this.$router.push('/');
    }
  },
};
</script>

```

# 2-Backend

## 2.1-MemberController.java 생성
- 컨트롤러는 사용자의 요청을 받아 처리
- 클라이언트에서 들어오는 요청을 알맞은 서비스 메소드에 연결
- 서비스에서 처리된 결과를 클라이언트에게 반환

- 기타 코드 설명
  - @RequestBody : 클라이언트가 보낸 HTTP 요청 본문(body)를 객체로 변환해주는 어노테이션
  - ResponseEntity : Spring 프레임워크에서 HTTP Response의 본문(body), 상태 코드(status code), 헤더(header)등을 포함하는 클래스     
```java
@RestController
public class MemberController {
    @Autowired
    private MemberService memberService;
        
    // POST , "/signup"의 요청을 처리
    @PostMapping("/signup")
    public ResponseEntity<String>  signup(
        @RequestBody Member member
    ){
        try{
            memberService.signUp(member);
        }catch(Exception e){
            return ResponseEntity.badRequest().body(e.getMessage());
        }
        return ResponseEntity.ok("회원가입 성공");
    }
}
```
## 2.2 MemberService 수정
- 서비스는 비즈니스 로직을 수행하는 역할을 합니다.
 - ID 중복 체크
 - 회원 정보 등록
```java
    public Member signUp(Member member) throws Exception{
        // ID 중복 확인
        Member searchMember = memberMapper.getMemberById(member.getId());

        if( searchMember != null ){
            throw new DuplicateKeyException("중복된 ID가 존재합니다.");
        }
        // Member insert Mapper와 연결
        memberMapper.insert(member);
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

3-테스트

https://github.com/leeyeoninha/inProg/assets/30648191/30830df7-e52f-41c6-8ceb-bea0c766afc1


