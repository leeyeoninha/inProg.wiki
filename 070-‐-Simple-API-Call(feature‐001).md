

# 0-참고 PPT. 
- [feature‐001.pptx](https://github.com/leeyeoninha/inProg/files/13946032/feature.001.pptx)

- [샘플코드](https://github.com/leeyeoninha/inProg/tree/feature-001)

--------------------------------------------------------

# 1-Code description
## 1.1-Backend
### 1.1.1-WebConfig.java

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
* Vue.js 서버 주소를 확인한 후 allowedOrigins()에 입력해주세요.

### 1.1.2-MainController.java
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

#### 템플릿 자동완성
- @G 까지만 작성하여도 자동완성 추천이 뜬다.
<img width="1250" alt="스크린샷 2024-05-17 오후 8 35 44" src="https://github.com/leeyeoninha/inProg/assets/30648191/3dc748ef-b398-4cd1-b21c-9369ec70535d">

- 자동완성시 아래와 같이 기본 템플릿 메서드가 생성된다.
<img width="815" alt="스크린샷 2024-05-17 오후 8 36 51" src="https://github.com/leeyeoninha/inProg/assets/30648191/34886f58-f6a2-4bfa-aecd-608e3e1a1069">

#### @RequestParam 사용법 
```java
@GetMapping("/hello")
public String sayHello(@RequestParam String name) {
    return "Hello " + name;
}
```

- 여기서 @RequestParam 어노테이션이 파라미터 이름을 명시적으로 지정하지 않습니다. 이 경우, Spring은 자동으로 메소드 파라미터의 이름(name)을 쿼리 파라미터의 이름으로 사용합니다. 즉, 요청 URL에서 name이라는 쿼리 파라미터를 찾아서 이 메소드의 name 파라미터에 바인딩합니다. 따라서, 요청 URL은 http://example.com/hello?name=value 형태가 됩니다.
```java
@GetMapping("/hello")
public String sayHello(@RequestParam("name") String name) {
    return "Hello " + name;
}
```

- 이 메소드에서는 @RequestParam("name")을 사용하여 쿼리 파라미터의 이름을 명시적으로 name으로 지정합니다. 이 방식은 첫 번째 방식과 결과적으로 같은 기능을 수행하며, URL에서 name 쿼리 파라미터를 찾아 메소드의 name 파라미터에 바인딩합니다. 명시적으로 이름을 지정하는 것은 코드의 명확성과 가독성을 높이는 데 도움이 됩니다.

### 1.1.3-백앤드 통신 테스트

- 브라우저에 http://localhost:8080/hello?name=crlee 요청 결과 확인

![스크린샷 2024-05-17 오후 8 46 07](https://github.com/leeyeoninha/inProg/assets/30648191/f8f4a381-a655-4833-9645-922b1b3b80c3)


## 1.2-FrontEnd

- 진행중인 Vue 프로젝트가 없다면 프로젝트 생성을 진행해주세요.
```
vue create my-app
```

### 1.2.1-axios 패키지 설치

- axios는 자바스크립트에서 사용되는 HTTP 클라이언트 라이브러리입니다. 이 라이브러리를 사용하면 서버에 HTTP 요청을 보내고 응답을 받을 수 있습니다.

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
### 1.2.2-HTML Sample Code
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

### 1.2.3- 전체 코드

```javascript

<template>
  <!-- Vue 컴포넌트의 템플릿 부분, HTML 마크업 포함 -->
  <div class="hello">
    <!-- 입력 필드에 name 데이터 바인딩, 사용자 이름 입력 받음 -->
    <input v-model="name" type="text" placeholder="Input Your Name">
    <!-- 클릭 이벤트 리스너를 통해 fetchHello 메소드 실행 -->
    <button v-on:click="fetchHello">Send</button>
    <!-- msg 데이터를 화면에 표시, API 호출 결과로 설정 -->
    <h1>{{ msg }}</h1>
  </div>
</template>

<script>
// 필요한 라이브러리나 모듈을 임포트
import axios from 'axios';

export default {
  name: 'HelloWorld', // 컴포넌트의 이름 설정
  data() {
    // 컴포넌트의 반응형 데이터 정의
    return {
      name: null, // 사용자 이름을 저장할 변수
      msg: null,  // API로부터 받은 메시지를 저장할 변수
    };
  },
  
  methods: {
    // 서버로부터 인사말을 받아오는 메소드
    fetchHello() {
      // axios 라이브러리를 사용해 서버에 GET 요청, 쿼리 파라미터로 name 전달
      axios.get(`http://localhost:8080/hello?name=${this.name}`)
        .then(response => {
          // 응답 성공 시, msg 데이터를 응답으로 설정
          this.msg = response.data;
        })
        .catch(error => {
          // 에러 발생 시 콘솔에 에러 출력
          console.error(error);
        });
    },
  },
}
</script>

<!-- 이 컴포넌트에 한정된 스타일을 정의 -->
<style scoped>
h3 {
  margin: 40px 0 0; 
  /* h3 태그의 상단 마진 설정 */
}
ul {
  list-style-type: none;  
  /* ul 태그의 리스트 스타일 제거 */
  padding: 0; 
  /* ul 태그의 패딩 제거 */
}
li {
  display: inline-block; 
  /* li 태그를 인라인 블록으로 표시 */
  margin: 0 10px; 
  /* li 태그의 마진 설정 */
}
a {
  color: #42b983; 
  /* a 태그의 색상 설정 */
}
</style>

```

# 2-결과

https://github.com/leeyeoninha/inProg/assets/30648191/e50bf0ec-3e9b-4052-b0ad-23530b1126c2




