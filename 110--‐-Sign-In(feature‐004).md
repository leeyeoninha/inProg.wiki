- [샘플코드](https://github.com/leeyeoninha/inProg/tree/feature-004)

# 1-로그인 화면 구현
## 1.1-로그인 화면
- 앞에서 생성했던 Home.vue에 ID,비밀번호 입력 필드와 로그인 API 통신 함수를 구현한다.
   - ID,비밀번호를 입력 받는다.
   - ID,비밀번호 미입력시 경고 메세지를 표출한다.
   - 백앤드에게 로그인 요청/응답 받는다.
   - 로그인 성공시 ID를 로컬 스토리지에 저장한다.

```js
<template>
  <div>
    <h2>메인 페이지</h2>
    <table>
      <tr>
        <th>아이디</th>
        <th><input type="text" v-model="id"></th><!-- 사용자의 아이디를 입력받는 텍스트 필드입니다. -->
      </tr>
      <tr>
        <th>패스워드</th>
        <th><input type="password" v-model="passwd"></th><!-- 사용자의 비밀번호를 입력받는 텍스트 필드입니다. -->
      </tr>
    </table>
    <button @click="goSignIn">로그인</button> <!-- 로그인 버튼입니다. 클릭하면 goSignIn 함수가 실행됩니다. -->
    <button @click="goSignUp">회원가입</button> <!-- 회원가입 버튼입니다. 클릭하면 goSignUp 함수가 실행됩니다. -->
  </div>
</template>


<script>
import axios from 'axios';


export default {
  name: 'HomePage',
  data() {
    return {
      id: '', // 사용자의 아이디를 저장하는 변수입니다.
      passwd: '', // 사용자의 비밀번호를 저장하는 변수입니다.
    };
  },
  
  methods: {
    async goSignIn(){

      // id 미입력시 경고 메세지 출력
      if(!this.id){
        alert("ID를 입력해주세요");
        return false;
      }

      // 비밀번호 미입력시 경고 메세지 출력
      if(!this.passwd){
        alert("비밀번호를 입력해주세요");
        return false;
      }

      let userData = {
        id: this.id,
        passwd: this.passwd,
      }

      try {
        // axios를 사용하여 백엔드 서버로 로그인 요청을 보냅니다.
        const response = await axios.post('http://localhost:8080/signIn', userData );
        // 요청이 성공하면, 결과를 alert로 사용자에게 알립니다.
        alert(response.data);

        // 성공하면 사용자의 아이디를 로컬 스토리지에 저장합니다.
        localStorage.setItem('userId', this.id);

        // 성공하면 Main 화면으로 이동합니다.
        this.$router.push('/Main');
      }catch (error){
        // 요청이 실패하면, 에러 메시지를 alert로 사용자에게 알립니다.
        alert( error.response.data );
      }

    },
    goSignUp() {
      this.$router.push('/signup');
    },
  },
}
</script>

```

## 2.2-router.js의 Main 컴포넌트 추가
로그인 성공 후 이동하는 /main의 컴포넌트를 라우터에 추가한다.
```js
import Main from './components/Main.vue';

const routes = [
.......
  {
    path: '/main',
    name: 'Main',
    component: Main
  },
];

```

## 2.3-Main.vue
- 간단한 Main.vue를 생성한다.
   - 로컬스토리지에서 로그인한 ID를 가져와 보여준다.
```js
<template>
  <div class="hello">
    <!-- 사용자의 아이디를 화면에 표시합니다. -->
    <p>Hello, {{ name }}</p>
  </div>
</template>


<script>

export default {
  name: 'MainPage',
  data() {
    return {
      // 사용자 이름과 응답 메시지를 저장하는 변수
      name : null
    };
  },
  created() {
    // 컴포넌트가 생성될 때 로컬 스토리지에서 아이디를 불러와 name에 저장합니다.
    this.name = localStorage.getItem('userId');
  },
  methods: {},
}
</script>
```

## 2.4-생명주기
- Vue.js의 생명주기는 Vue 인스턴스의 생성부터 소멸까지의 단계를 나타냅니다. 
- Vue.js 컴포넌트는 다양한 생명주기 훅을 가지고 있어서 특정 시점에 코드를 실행할 수 있습니다. 

주요한 생명주기 훅은 다음과 같습니다:

1.beforeCreate: Vue 인스턴스가 생성되고 데이터 관찰 및 이벤트 초기화 이전에 호출됩니다.

2.created: Vue 인스턴스가 생성되고 데이터 관찰 및 이벤트 초기화 이후에 호출됩니다.

3.beforeMount: Vue 인스턴스가 DOM에 마운트되기 전에 호출됩니다.

4.mounted: Vue 인스턴스가 DOM에 마운트된 후에 호출됩니다.

5.beforeUpdate: 데이터가 변경되어 DOM을 업데이트하기 전에 호출됩니다.

6.updated: 데이터 변경으로 인해 DOM이 업데이트된 후에 호출됩니다.

7.beforeDestroy: Vue 인스턴스가 파괴되기 전에 호출됩니다.

8.destroyed: Vue 인스턴스가 파괴된 후에 호출됩니다.

![스크린샷 2024-01-13 오후 4 12 45](https://github.com/leeyeoninha/inProg/assets/30648191/50e01907-1e0d-4408-8724-cf4ca17e518c)

# 2-백앤드 로직 구현
## 2.1-MemberController.java의 signIn메서드 추가
MemberController.java의 '/signIn' API를 처리하는 메서드를 추가한다.
```java
    @PostMapping("/signIn")
    public ResponseEntity<String> signIn(
        @RequestBody Map<String,Object> param
    ) {
        String id = param.get("id").toString();  // 클라이언트에서 보낸 id를 문자열로 변환하여 저장합니다.
        String password = param.get("passwd").toString(); // 클라이언트에서 보낸 비밀번호를 문자열로 변환하여 저장합니다.

        try{
            // memberService의 signIn 메소드를 호출하여 로그인 로직을 수행합니다.
            // 만약 로그인 과정에서 문제가 발생하면 Exception을 던집니다.
            memberService.signIn(id,password);
        }catch(NoSuchElementException e){
            // 로그인 과정에서 DuplicateKeyException이 발생하면, HTTP 상태 코드 400(Bad Request)와 함께
            // Exception 메시지를 본문으로 하는 응답을 반환합니다.
            return ResponseEntity.badRequest().body(e.getMessage());
        }
        return ResponseEntity.ok("로그인 성공");
    }
```

## 2.2-MemberService.java의 로그인 비즈니스로직 구현
- MemberService.java의 로그인 비즈니스 로직을 구현한다.
   - ID를 가지고 회원을 조회
   - 존재하지 않는 아이디일 경우 예외 발생
   - 아이디가 존재하면 비밀번호 비교
   - 틀린 비밀번호시 예외 발생
   - 성공시 회원정보 return
```java
    /**
     * 주어진 id,password로 회원 정보를 조회합니다.
     * @param id,password
     * @return 로그인한 회원 객체
     * @throws NoSuchElementException 아이디가 존재하지 않을 경우, 패스워드가 틀릴 경우
     */
    public Member signIn(String id, String password) throws NoSuchElementException{

        Member member = memberMapper.getMemberById(id);
        if( member == null ){
            throw new NoSuchElementException("존재하지 않는 아이디입니다.");
        };
        if ( !(password).equals(member.getPasswd()) ) {
            throw new NoSuchElementException("비밀번호를 확인해주세요.");
        };
        return member;
    }
```


# 4-결과


https://github.com/leeyeoninha/inProg/assets/30648191/97cf9fdf-cf7e-403b-ba1e-63e77ee8421c



