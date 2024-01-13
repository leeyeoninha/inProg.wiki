# 0-참고 PPT 

[Project.Setting.pptx](https://github.com/leeyeoninha/inProg/files/13903834/Project.Setting.pptx)

# 1-Spring Boot 프로젝트 생성

## 1.1-Create Spring Boot Project
- [https://start.spring.io/](https://start.spring.io/) 에서 스프링부트 프로젝트를 생성한다.
- Spring Boot version : 3.2.1
- Java vsersion : 17
- ADD DEPENDENCIES에서 필요한 의존성을 추가한다.
   * DEPENDENCIES : Spring Web 추가
- GENERATE

<img width="442" alt="스크린샷 2024-01-13 오후 4 30 42" src="https://github.com/leeyeoninha/inProg/assets/30648191/98b86d41-b539-48bf-9d1a-01c82a2a0579">



## 1.2-플러그인 설치
vscode에서 실행 가능하도록 플러그인을 설치한다.

Side Menu Bar에서 Extensions 선택 -> 플러그인 검색으로 아래의 플러그인을 설치한다.

- Spring Boot Extension Pack
- Extension Pack For Java

<img width="335" alt="스크린샷 2024-01-13 오후 4 17 30" src="https://github.com/leeyeoninha/inProg/assets/30648191/52268fcb-b094-4c40-bc8e-d038f51e72be">



## 1.3-Java 설치
- ctrl + shift + p
- Install New JDK 입력
- 17(LTS) 선택 및 Download
- 설치된 파일 실행
- vscode reload

- 설치 확인
```bash
# cmd에서 명령어 실행
java -version
```
![image](https://github.com/leeyeoninha/inProg/assets/30648191/e620f021-aa6f-4f85-98eb-5903d0eb9f02)


## 1.4-Project Run
- DemoApplication의 run 버튼으로 실행
![image](https://github.com/leeyeoninha/inProg/assets/30648191/ef2a6359-0091-43ee-a70a-812bcd137606)

* 만약 소스코드를 변경하여도 반영이 되지 않을 경우 해결 방법
- 방법 1.  : ctrl+shift+p -> >clean java Language Server Workspace 실행 후 Run
- 방법 2.  : Project EXPLORER의 build 폴더 삭제 후 Run

<img width="332" alt="스크린샷 2024-01-13 오후 4 25 07 1" src="https://github.com/leeyeoninha/inProg/assets/30648191/e0c50ef0-ce9c-4c57-bdd3-609ed4530f69">


--------------------------------------------------------
# 2-Vue 프로젝트 생성

## 2.1-Node 설치
[https://nodejs.org/en](https://nodejs.org/en) 에서 Node 설치

NodeJS는 javascript 런타임 엔진이며

NodeJS를 설치하면 NPM(Node Package Manager)라는 패키지 관리자도 함께 설치 됩니다.

NPM을 통해 Vue.js, Vue CLI등 필요한 라이브러리, 패키지 를 쉽게 설치 가능합니다.

<img width="499" alt="스크린샷 2024-01-13 오후 4 33 11" src="https://github.com/leeyeoninha/inProg/assets/30648191/6b15092e-a0de-4df6-a194-002a353b5fe9">


## 2.2-vue/cli 설치
Vue.js를 생성하고 관리하는 명령형 도구
```bash
npm install -g @vue/cli
```
## 2.3-Vue Project 생성
vue project 생성후 버전 3 선택

```bash
vue create my-app
```
Vue version : Vue 3

* vue: 이 시스템에서 스크립트를 실행 할 수 없으므로... 오류 발생시 cmd를 관리자 모드로 실행 후 명령어 입력


## 2.4-플러그인 설치
- Vue Language Features (Volar) 를 설치한다.

![스크린샷 2024-01-13 오후 4 37 37](https://github.com/leeyeoninha/inProg/assets/30648191/9d5a55e2-50e3-4bb3-9665-2e530e8c719d)


## 2.5-Run Vue Project
```bash
# 생성된 Project 내부로 이동
cd my-app
# Project 실행
npm run serve



```

## 2.6-스프링부트 서버와 포트 충돌로 인해 서버 포트 변경이 필요 한 경우
package.json의 코드 수정
```bash
# "serve": "vue-cli-service serve",
"serve": "vue-cli-service serve --port 3000",
```


## 2.7-Package install

- 샘플 코드를 checkout 했을 경우
- package가 없을 경우

```bash
npm install
```


--------------------------------------------------------

# 3-그외 추가된 Code description
## 3.1-Backend
### 3.1.1-WebConfig.java

CORS(Cross-Origin Resource Sharing) 설정을 위한 것입니다.

CORS 정책은 웹 페이지가 다른 도메인의 리소스에 접근하려 할 때, 

보안상의 이유로 이를 제한하는 웹 브라우저의 기능입니다. 

서로 다른 도메인 간에 리소스 공유를 허용하려면 서버에서 웹 브라우저에게 이를 허용한다는 정보를 전달해야 합니다.


```java
@Configuration
public class WebConfig implements WebMvcConfigurer {

    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/**")
                .allowedOrigins("http://localhost:3000") // Vue.js 서버 주소
                .allowedMethods("*") // 허용할 HTTP 메소드 (GET, POST, PUT, DELETE 등)
                .allowedHeaders("*") // 허용할 헤더
                .allowCredentials(true)
                .maxAge(3600); // 사전 전달 요청(Preflight request) 캐시 시간
    }
}
```

### 3.1.2-MainController.java
- GET /hello API 요청을 처리하는 컨트롤러
- Parameter로 name을 요청받아 Hello name으로 응답

```java
@RestController
public class MainController {

    @GetMapping("/hello")
    public String sayHellow(@RequestParam("name") String name){
        return "Hello "+name;
    }
}
```
- @RestController : Rest API 엔드 포인트를 처리하는 컨트롤러로 동작하도록 설정

- @GetMapping : HTTP Get 요청을 특정 메소드와 매핑하며 Post요청에는 @PostMapping,Put요청에는 @PutMapping를 사용한다.
- @RequestParam : 클라이언트로부터 전달받은 HTTP 요청 파라미터를 메소드의 인자로 사용하게 해준다.


## 3.2-FrontEnd

### 3.2.1-axios 패키지 설치
axios는 자바스크립트에서 사용되는 HTTP 클라이언트 라이브러리입니다. 이 라이브러리를 사용하면 서버에 HTTP 요청을 보내고 응답을 받을 수 있습니다.
```bash
# axios install
npm install axios
```

- axios 사용 방법
```javascript
// axios 라이브러리를 사용하여 HTTP GET 요청을 보내고 응답을 처리하는 코드
 axios.get(`http://localhost:8080/hello?name=${this.name}`)
        .then(response => {
          this.msg = response.data;
        })
        .catch(error => {
          console.error(error);
        });
```
### 3.2.2-HTML Sample Code
```javascript
<template>
  <div class="hello">
    <input v-model="name" type="text" placeholder="Input Your Name">
    // v-model 디렉티브는 양방향 데이터 바인딩을 구현하는데 사용됩니다
    <button v-on:click="fetchHello">Send</button>
    //v-on 디렉티브는 이벤트 처리를 위해 사용됩니다. 
    <h1>{{ msg }}</h1>
  </div>
</template>
```

### 3.2.3- 전체 코드
```
<template>
  <div class="hello">
    <input v-model="name" type="text" placeholder="Input Your Name">
    <button v-on:click="fetchHello">Send</button>
    <h1>{{ msg }}</h1>
  </div>
</template>


<script>

import axios from 'axios';

export default {
  name: 'HelloWorld',
  data() {
    return {
      name : null,
      msg: null,
    };
  },
  
  methods: {
    fetchHello() {
      axios.get(`http://localhost:8080/hello?name=${this.name}`)
        .then(response => {
          this.msg = response.data;
        })
        .catch(error => {
          console.error(error);
        });
    },
  },
}
</script>

<!-- Add "scoped" attribute to limit CSS to this component only -->
<style scoped>
h3 {
  margin: 40px 0 0;
}
ul {
  list-style-type: none;
  padding: 0;
}
li {
  display: inline-block;
  margin: 0 10px;
}
a {
  color: #42b983;
}
</style>
```

# 4-결과

https://github.com/leeyeoninha/inProg/assets/30648191/e50bf0ec-3e9b-4052-b0ad-23530b1126c2




