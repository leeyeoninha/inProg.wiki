# 0-참고

- VueJs(Front)만을 사용한 포트폴리오 앱
- [샘플 코드](https://github.com/leeyeoninha/inProg/tree/feature-000)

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
<img src="https://github.com/leeyeoninha/inProg/assets/30648191/b30a438a-3219-4fb2-a722-ba81714d817b" width="60%">

# 2-포트폴리오 앱 구현
## 2.0-결과 미리보기
<img src="https://github.com/leeyeoninha/inProg/assets/30648191/c1fa338e-be9b-49cd-a090-d6792cc26a6b" width="60%">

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
// 포트폴리오 제목 컴포넌트
import NameCard from './NameCard.vue'
// 자기 소개 컴포넌트
import AboutMe from './AboutMe.vue'
// 정보 컴포넌트
import Info from './Info.vue'
// 연락처 컴포넌트
import Contact from './Contact.vue'
// 학교 정보 컴포넌트
import Education from './Education.vue'
// 프로젝트 컴포넌트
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

## 2.3-포트폴리오 제목 컴포넌트 생성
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

## 2.4-자기소개 컴포넌트 생성
- AboutMe.vue 생성
- 데이터 바인딩이란 Vue 인스턴스의 데이터와 DOM 요소 간의 연결을 의미, 보간법, 디렉티브 방식 존재
- 보간법(Interpolation) : HTML 태그 안에 이중 중괄호 {{ }}를 이용하여 데이터를 바인딩
```js
<p>{{ message }}</p>

```
- 디렉티브(Directives) : HTML 태그의 속성을 Vue 인스턴스의 데이터와 바인딩
```
<img v-bind:src="imageSrc">
```

```js
<template>
  <div>
    <h2>About Me</h2>
    <p>항상 최선을 다하는 {{name}}입니다.</p>
    <p>현재 {{school}}에서 {{major}}을 전공 하고 있으며</p>
    <p>팀원과 협력을 하며 문제를 해결합니다.</p>
  </div>
</template>

<script>
export default {
  name: 'AboutMe',
  // data 함수를 사용하여 컴포넌트의 초기 데이터를 정의합니다.
  data(){
    return {
      name : "홍길동",
      school : "인하대학교",
      major : "컴퓨터공학"
    }
  }
}
</script>

<style scoped>
div {
  text-align: left;
  border-bottom: 1px solid gray;
}
</style>

```

## 2.5-정보 컴포넌트 생성
- info.vue 생성
- v-if :  조건부 렌더링을 위해 사용하는 디렉티브
- 생명주기 :  생성될 때부터 소멸될 때까지의 단계

<img src="https://github.com/leeyeoninha/inProg/assets/30648191/50e01907-1e0d-4408-8724-cf4ca17e518c" width="60%">


```js
<template>
  <div id="info">
    <h2>Info</h2>
    <!-- {{name}}은 아래 script에서 정의한 데이터를 바인딩-->
    <p>이름 : {{name}}</p>
    <!-- {{birthday}}은 아래 script에서 정의한 데이터를 바인딩-->
    <p>생년 월일 : {{birthday}}</p>
    <!-- v-if 디렉티브를 사용하여 army.isMilitaryServicㄷ가 true인 경우 랜더링-->
    <p v-if="army.isMilitaryService">
      군 복무 : {{army.branch}} - {{army.role}}({{army.period.start}} ~ {{army.period.end}})
    </p>
  </div>

  <div id="skill">
    <h2>Skill</h2>
    <!-- {{backend}}은 아래 script에서 정의한 데이터를 바인딩-->
    <p>{{backend}}</p>
    <!-- {{front}}은 아래 script에서 정의한 데이터를 바인딩-->
    <p>{{front}}</p>
    <!-- {{devOps}}은 아래 script에서 정의한 데이터를 바인딩-->
    <p>{{devOps}}</p>

  </div>
</template>

<script>

// Vue.js 컴포넌트를 export합니다. 이 컴포넌트의 이름은 'ContactMe'입니다.
export default {
  name: 'ContactMe',

  // data 함수를 사용하여 컴포넌트의 초기 데이터를 정의합니다.
  data(){
    return {
      name : "홍길동",
      birthday : "1999.07.07",
      army : {
        isMilitaryService : true,
        branch : "해군",
        role : "UDT",
        period : {
          start : "2017.03",
          end : "2019.03"
        }
      },
      backend : ["SpringBoot(Java)", "Spring(Java)", "PHP"].join(","),
      front : null,
      devOps : null

    }
  },

  // created 라이프사이클 훅에서 프론트엔드 스킬을 설정합니다.
  created() {
    this.front = ["VueJs", "React", "Git", "WIKI", "Jira"].join(",");
  },

  // mounted 라이프사이클 훅에서 DevOps 스킬을 설정합니다.
  mounted(){
    this.devOps = ["Git", "WIKI", "Jira"].join(",");
  }
}
</script>

<style scoped>
div {
  text-align: left;
  border-bottom: 1px solid gray;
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
## 2.6-연락처 컴포넌트 생성
- Contact.vue 생성
- computed : 계산형 속성이라고도 하며, Vue 인스턴스의 다른 속성에 의존하는 값이며, 이 값이 변경되면 자동으로 다시 계산됩니다. computed 속성은 캐싱 기능을 가지고 있어, 의존하는 속성이 변경되지 않은 경우 이전에 계산된 결과를 재사용합니다. 이는 계산 비용이 큰 연산을 수행하는 경우 효율적입니다. 
- methods : Vue 인스턴스에서 사용할 수 있는 함수를 정의하는 곳입니다. methods에서 정의된 함수는 캐싱되지 않으며, 호출할 때마다 함수 내의 연산이 수행됩니다. methods는 이벤트 핸들러나 복잡한 로직을 처리하는 데 주로 사용됩니다.



```js
<template>
  <div id="contant">
    <h2>Contact</h2>
    <p>Tel : {{formattedPhone}}</p>
    <p>Email : {{email}}</p>
    
  </div>

  <div id="gitHub">
    <h2>GitHub</h2>
    <!-- 'a' 태그를 사용하여 GitHub 링크를 생성하고, 클릭 시 gitClicks 메서드를 호출합니다. -->
    <p><a :href="gitUrl" target="_blank" @click="gitClicks">Git 으로 이동</a> (총 방문자 수: {{visitCounter}})</p>
  </div>
</template>

<script>
export default {
  name: 'ContactMe',
  // data 함수를 사용하여 컴포넌트의 초기 데이터를 정의합니다.
  data(){
    return {
      phone : "01012345678",
      email : "hongMan@inga.edu",
      gitUrl : "https://github.com/leeyeoninha/inProg",
      visitCounter : 0,
    }
  },
  // computed 속성을 사용하여 전화번호 형식을 계산합니다.
  computed:{
    formattedPhone() {
      let phoneNumber = null;
      if (this.phone.length === 11) {
        // 전화번호가 11자리일 경우, 3-4-4 형식으로 바꿉니다.
        phoneNumber = this.phone.replace(/(\d{3})(\d{4})(\d{4})/, '$1-$2-$3');
      } else if (this.phone.length === 10) {
        // 전화번호가 10자리일 경우, 3-3-4 형식으로 바꿉니다.
        phoneNumber = this.phone.replace(/(\d{3})(\d{3})(\d{4})/, '$1-$2-$3');
      } else {
        phoneNumber = this.phone;
      }
      return phoneNumber;
    }
  },
  methods: {
     // methods 속성을 사용하여 방문자 수를 증가시키는 메서드를 정의합니다.
    gitClicks() {
      this.visitCounter++;
    }
  }
}
</script>

<style scoped>
div {
  text-align: left;
  border-bottom: 1px solid gray;
  margin-bottom: 10px;
  height: 180px;
}
#contant{
  width: 50%;
  float: left;
}
#gitHub{
  width: 50%;
  float: right;
}
a{
  text-decoration: none;
}

</style>
```

## 2.7-학교 정보 컴포넌트 생성
- Education.vue 생성
- v-for : 배열이나 객체의 각 항목에 대해 요소를 반복적으로 렌더링하기 위해 사용하는 디렉티브



```js
<template>
  <div>
    <h2>학교</h2>

    <!-- v-for 디렉티브를 사용하여 eduList의 각 항목에 대해 반복합니다. -->
    <p v-for="edu in eduList" :key="edu.name">
      {{ edu.name }} {{ edu.type }}({{ edu.start }} ~ {{ edu.end ? edu.end : '재학 중' }})
    </p>
  </div>
</template>

<script>
export default {
  name: 'EducationList',
  // data 함수를 사용하여 컴포넌트의 초기 데이터를 정의합니다.
  data(){
    return {
      // 사용자의 학교 정보 리스트를 저장합니다.
      eduList : [
        {name : '인하초등학교', type : '졸업', start : '1999.03', end : '2006.02'},
        {name : '인하중학교', type : '졸업', start : '2006.03', end : '2009.02'},
        {name : '인하고등학교', type : '졸업', start : '2009.03', end : '2012.02'},
        {name : '인하대학교', type : '재학', start : '2012.03', end : null}
      ]
    }
  }
}
</script>

<style scoped>
div {
  text-align: left;
  border-bottom: 1px solid gray;
}
</style>

```
## 2.8-프로젝트컴포넌트 생성
- Project.vue 생성
- 컴포넌트는 재사용 가능한 Vue 인스턴스입니다. 각각의 컴포넌트는 독립적이며 재사용이 가능가능합니다.

```js
<template>
    <div>
      <h2>Project</h2>
      <!-- 
         ProjectItem 컴포넌트를 사용하여 프로젝트 항목을 표시합니다. 
        v-for 디렉티브를 사용하여 projects의 각 항목에 대해 반복하고,
         :key로 index를 부여합니다. 
         :project로 각 프로젝트 데이터를 전달합니다.
         -->
      <ProjectItem v-for="(item, index) in projects" :key="index" :project="item" />
    </div>

  </template>
  
  <script>
// ProjectItem.vue 컴포넌트를 import합니다.
import ProjectItem from './ProjectItem.vue';

  export default {
    name: 'ProjectList',
    // 사용하는 컴포넌트를 등록합니다. ProjectItem 컴포넌트를 사용합니다.
    components: {
      ProjectItem
    },  
    data(){
      return {
        // 사용자의 프로젝트 정보 리스트를 저장합니다.
        projects: [
          {
            title: 'XXX 배달 프로젝트',
            items: ['Spring, React 기반 배달 앱 프로젝트', '일평균 5000건 주문', '마이크로 서비스 아키텍처, 아파치 카프카를 통한 시스템 설계']
          },
          {
            title: 'XXX 배달 음식 추천 프로젝트',
            items: ['XXX 배달 앱에서 머신런닝을 활용한 배달 음식 추천', '사용자의 취향을 고려한 배달 음식 추천 알고리즘 설계']
          },
          {
            title: 'XXX 배달 라이더 매칭 프로젝트',
            items: ['위치기반 배달 라이더 매칭 시스템 개발', '음식 종류에 따라 오토바이, 뚜벅이 라이더 자동 매칭 알고리즘 설계']
          },
        ]
      }
    }
  }
  </script>
  
  <style scoped>
  div {
    text-align: left;
  }
  </style>
```

- ProjectItem.vue 생성
```js
<!-- ProjectItem.vue -->
<template>
    <div>
         <!-- {{ project.title }}는 아래 script에서 전달받은 props 데이터를 참조합니다. -->
 
      <h3>{{ project.title }}</h3>
      <ul>
        <!-- v-for 디렉티브를 사용하여 project.items의 각 항목에 대해 반복하고, :key로 index를 부여합니다. -->
        <li v-for="(item, index) in project.items" :key="index">{{ item }}</li>
      </ul>
    </div>
  </template>
  
  <script>
  export default {
    name: 'ProjectItem',
     // props 옵션을 사용하여 부모 컴포넌트로부터 데이터를 전달받습니다. project라는 이름의 props를 정의하고, 이 props는 Object 타입이며 필수로 제공되어야 합니다.
    props: {
      project: {
        type: Object,
        required: true
      }
    }
  }
  </script>
  
  <style scoped>
  
  </style>
  
```