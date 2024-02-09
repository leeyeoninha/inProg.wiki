# 0-참고
브랜치 명 : feature-000
info : VueJs(Front)만을 사용한 포트폴리오 앱

# 1-프로젝트 생성

## 1.1-프로젝트 생성
```bash
vue create portfolio
```
- Version 3 선택

## 1.2-프로젝트 실행
```bash
# portolio 경로 이동
cd portolio 

# server 실행
npm run serve
```



## 1.3-브라우저로 접근
- 브라우저에서 http://localhost:8080 접근
![스크린샷 2024-02-04 오후 11 14 57](https://github.com/leeyeoninha/inProg/assets/30648191/b30a438a-3219-4fb2-a722-ba81714d817b)

# 2-포트폴리오 앱 구현
## 2.0-결과 미리보기
https://github.com/leeyeoninha/inProg/assets/30648191/46a399ee-94ad-44b3-8841-6cc82fc993e2

## 2.1-사진 추가 

- ./assets/사진.jpg 추가
- App.vue 수정
```js
<template>
  <!-- /assets폴더 및의 hong.jpg 이미지 표현 -->
  <img id="logo" alt="Vue logo" src="./assets/hong.jpg">
  <HelloWorld msg="Welcome to Your Vue.js App"/>
</template>
```

## 2.2-컴포넌트 추가
- HelloWorld.vue에서 앞으로 생성할 컴포넌트를 추가한다.
```js
<template>
  <div id="app">
    <NameCard></NameCard>
    <AboutMe></AboutMe>
    <Info></Info>
    <Contact></Contact>
    <Education></Education>
    <Project></Project>
  </div>
</template>

<script>
import NameCard from './NameCard.vue'
import AboutMe from './AboutMe.vue'
import Info from './Info.vue'
import Contact from './Contact.vue'
import Education from './Education.vue'
import Project from './Project.vue'

export default {
  name: 'App',
  components: {
    NameCard,
    Info,
    Contact,
    AboutMe,
    Education,
    Project
  }
}
</script>
```

## 2.3-네임 카드 컴포넌트 생성
- NameCard.vue를 생성한다.
- 포트폴리오 제목을 입력한다.
```js
<template>
  <div>
    <h1>홍길동의 Portfolio</h1>
  </div>
</template>

<script>
//Vue.js 컴포넌트를 export합니다. 
export default {
  name: 'NameCard'
}
</script>

<style scoped>
div {
  text-align: left;
  border-bottom: 1px solid gray;
}

</style>

```



