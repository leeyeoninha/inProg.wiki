# 프로젝트 생성
## vue/cli 설치
- 만약 이미 vue/cli가 설치되어 있다면, 다시 설치하실 필요는 없습니다
```bash
npm install -g @vue/cli
```

## 프로젝트 생성
- my-app 프로젝트를 생성합니다.
- 프로젝트 생성 시 vue3를 버전으로 선택합니다.
```bash
vue create my-app
```

## 프로젝트 실행
- 생성된 my-app 프로젝트 폴더에서 npm run serve를 실행하여 서버를 시작합니다.

```bash
cd my-app
npm run serve
```


# 레이아웃 구현하기
- 프로젝트의 레이아웃을 헤더, 컨텐츠, 푸터로 분할하여 구현합니다.

## layout 구현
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
```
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
  
  </style>
```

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
## 결과 확인


```
npm run serve
```
![스크린샷 2024-05-12 오후 11 12 29](https://github.com/leeyeoninha/inProg/assets/30648191/202f35a7-6d28-4832-9201-bd11deffe735)




# 페이지 이동, 라우터 구현

## 페이지 이동을 지원하는 패키지 설치
```
npm install --save vue-router
```

## 라우터 파일 생성
- src/router/index.js 구현

```javascript
import { createRouter, createWebHistory } from 'vue-router';
import Home from '@/components/Home.vue'
import AboutMe from '@/components/AboutMe.vue';
import Info from '@/components/Info.vue'

const routes = [
  // "/"으로 요청시 Home 컴포넌트 라우팅
  { path: '/', name: 'Home', component: Home },
  // "/AboutMe"으로 요청시 AboutME 컴포넌트 라우팅
  { path: '/AboutMe', name: 'AboutMe', component: AboutMe },
  { path: '/Info', name: 'Info', component: Info },
];

const router = createRouter({
  history: createWebHistory(),
  routes
});


export default router;
```

- main.js에서 라우터 적용
```javascript
import { createApp } from 'vue'
import App from './App.vue'
import router from "./router"; //추가

const app = createApp(App)
app.use(router);
app.mount('#app')
```


## 라우터 컴포넌트 생성
- src/components/AboutMe.vue 구현

```javascript
// AboutMe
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
```

- src/components/Info.vue 구현
```javascript
// info.vue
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
export default {
  name: 'MyInfo',

}
</script>

<style scoped>
div {
  text-align: left;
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

## 결과 확인
https://github.com/leeyeoninha/inProg/assets/30648191/51ecfb47-b016-446a-ae75-18376b99e002

