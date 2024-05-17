[샘플코드](https://github.com/leeyeoninha/inProg/tree/feature-006)

# 1-프로젝트 생성
## 1.1-vue/cli 설치
- 만약 이미 vue/cli가 설치되어 있다면, 다시 설치하실 필요는 없습니다
```bash
npm install -g @vue/cli
```

## 1.2-프로젝트 생성
- my-app 프로젝트를 생성합니다.
- 프로젝트 생성 시 vue3를 버전으로 선택합니다.
```bash
vue create my-app
```

## 1.3-프로젝트 실행
- 생성된 my-app 프로젝트 폴더에서 npm run serve를 실행하여 서버를 시작합니다.

```bash
cd my-app
npm run serve
```


# 2-레이아웃 구현하기
- 레이아웃은 웹 페이지 또는 애플리케이션의 시각적 구조를 정의하는 방식입니다. 이는 콘텐츠가 화면에 어떻게 배치되고, 서로 어떻게 상호작용하며, 사용자가 이를 어떻게 경험하는지를 결정
- 일반적으로 웹 애플리케이션의 레이아웃은 크게 헤더, 컨텐츠, 푸터 세 부분으로 나눌 수 있습니다.


## 2.1-layout 구현
- src/layout/PageLayout.vue 구현합니다

```javascript
   <template>
    <PageHeader/> <!-- 헤더 컴포넌트 -->
      <router-view/>  <!-- 페이지 이동이 표시될 곳 -->
    <PageFooter/> <!-- 푸터 컴포넌트 -->
  </template>
  
  <script>
  import PageHeader from '@/layout/PageHeader'
  import PageFooter from '@/layout/PageFooter'
  
  export default {
    name: 'App',
    components: {
      PageFooter,
      PageHeader
    }
  }
  </script>
```
## 2.2-Header 구현
- src/layout/PageHeader.vue 구현합니다
```javascript
<!-- PageHeader.vue -->
<template>
  <header>
    <h2>
      안녕하세요 홍길동입니다.
    </h2>
    <div id="nav">
      <router-link to="/">Home</router-link> |
      <router-link to="/AboutMe">About Me</router-link> |
      <router-link to="/Info">Info</router-link>
    </div>
  </header>
  <hr/>
</template>

<script>
export default {

}
</script>

<style scoped>
    header{
      text-align: center;
    }
</style>

```
## 2.3-Footer 구현
- src/layout/PageFooter.vue 구현합니다
```javascript

<!-- PageFooter.vue -->
<template>
    <hr/>
    <footer>
      made by HONG
    </footer>
  </template>
  
  <script>
  export default {}
  </script>
  
  <style scoped>
    footer{
      text-align: center;
    }
  </style>


```

## 2.4-구현한 Layout 적용 
- App.vue에 layout 적용하기
```javascript

<template>
    <div id="app">
      <PageLayout/>
    </div>
</template>

<script>
import PageLayout from "@/layout/PageLayout"

export default {
  name: 'App',
  components: {
    PageLayout
  }
}
</script>


```
## 2.5-결과 확인


```
npm run serve
```
![스크린샷 2024-05-12 오후 11 12 29](https://github.com/leeyeoninha/inProg/assets/30648191/202f35a7-6d28-4832-9201-bd11deffe735)




# 3-페이지 이동, 라우터 구현

## 3.1-페이지 이동을 지원하는 패키지 설치
- Vue Router는 Vue.js 어플리케이션에서 페이지 간의 이동(라우팅)을 관리하는 공식 라우터 라이브러리
- SPA(Single Page Application)에서 페이지 간의 전환을 매끄럽게 처리

```
npm install --save vue-router
```

## 3.2-라우터 파일 생성
- src/router/index.js 구현

```javascript
// vue-router 라이브러리에서 createRouter와 createWebHistory 함수를 가져옵니다.
import { createRouter, createWebHistory } from 'vue-router';
// 페이지 컴포넌트를 가져옵니다.
import Home from '@/components/Home.vue';
import AboutMe from '@/components/AboutMe.vue';
import Info from '@/components/Info.vue';

// 라우팅을 위한 경로를 정의합니다. 각 경로는 이름과 해당 경로에 연결될 컴포넌트를 지정합니다.
const routes = [
  // 루트 URL ("/")에 접근하면 Home 컴포넌트가 로드됩니다.
  { path: '/', name: 'Home', component: Home },
  // "/AboutMe" URL에 접근하면 AboutMe 컴포넌트가 로드됩니다.
  { path: '/AboutMe', name: 'AboutMe', component: AboutMe },
  // "/Info" URL에 접근하면 Info 컴포넌트가 로드됩니다.
  { path: '/Info', name: 'Info', component: Info },
];

// createRouter 함수를 사용하여 라우터 인스턴스를 생성합니다. 이 인스턴스는 위에서 정의한 경로(routes)와
// 웹 히스토리 모드(createWebHistory)를 사용합니다.
const router = createRouter({
  history: createWebHistory(), // 브라우저의 히스토리 API를 사용하여 페이지를 전환합니다.
  routes // 위에서 정의한 라우트 설정을 사용합니다.
});

// 설정된 라우터를 내보냅니다. 이 라우터는 main.js에서 Vue 애플리케이션에 플러그인으로 추가됩니다.
export default router;


```
## 3.3-라우터 적용
- main.js에서 라우터 적용
```javascript

// Vue 프레임워크의 createApp 함수를 가져옵니다.
import { createApp } from 'vue'
// App.vue 파일에서 기본 앱 컴포넌트를 가져옵니다.
import App from './App.vue'
// router/index.js에서 정의한 라우터 설정을 가져옵니다.
import router from "./router"; // 라우터 추가

// App 컴포넌트를 사용하여 Vue 애플리케이션 인스턴스를 생성합니다.
const app = createApp(App)
// 생성된 애플리케이션 인스턴스에 라우터 플러그인을 추가합니다. 이를 통해 라우팅 기능이 활성화됩니다.
app.use(router);
// 애플리케이션 인스턴스를 페이지의 '#app' 요소에 마운트합니다. 이는 HTML 내에 지정된 요소에 Vue 앱을 연결합니다.
app.mount('#app')


```

## 3.4-라우터 대상 컴포넌트 생성

- src/components/AboutMe.vue 구현

```javascript


<template>
  <div>
    <h2>About Me</h2>
    <p>항상 최선을 다하는 홍길동입니다.</p>
    <p>현재 인하대학교에서 컴퓨터공학을 전공 하고 있으며</p>
    <p>팀원과 협력을 하며 문제를 해결합니다.</p>
  </div>
</template>

<script>
export default {
  name: 'AboutMe',
}
</script>

<style scoped>
div {
  text-align: center;
}

</style>

```

- src/components/Info.vue 구현
```javascript

<template>
  <div id="info">
    <h2>Info</h2>
    <p>이름 : 홍길동</p>
    <p>생년 월일 : 19930707</p>
  </div>

  <div id="skill">
    <h2>Skill</h2>
    <p>Java, PHP, C, C++</p>
    <p>Javascript, Vue</p>
    <p>AWS, GIT, WIKI, JIRA</p>

  </div>
</template>

<script>

// Vue.js 컴포넌트를 export합니다. 이 컴포넌트의 이름은 'ContactMe'입니다.
export default {
  name: 'ContactMe',

}
</script>

<style scoped>
div {
  text-align: center;
  margin-bottom: 10px;
  height: 180px;
}
#info{
  width: 50%;
  /* 'info' id를 가진 'div' 태그를 왼쪽으로 정렬합니다. */
  float: left;
}
#skill{
  width: 50%;
    /* 'skill' id를 가진 'div' 태그를 오른쪽으로 정렬합니다. */
  float: right;
}
a{
  text-decoration: none;
}

</style>


```


- src/components/Home.vue 구현
```javascript

<template>
  <div>
    <img id="logo" alt="Vue logo" src="@/assets/hong.jpg">
  </div>
</template>

<script>
export default {
  name: 'HomeMain',
}
</script>

<style scoped>
div {
  text-align: center;
}
</style>


```

## 3.4-결과 확인
https://github.com/leeyeoninha/inProg/assets/30648191/1e7504c2-0ba8-45f1-be49-16c01570b8fa


