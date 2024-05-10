# 1-Vue 프로젝트 생성

## 1.1-Node 설치
[https://nodejs.org/en](https://nodejs.org/en) 에서 Node 설치

NodeJS는 javascript 런타임 엔진이며

NodeJS를 설치하면 NPM(Node Package Manager)라는 패키지 관리자도 함께 설치 됩니다.

NPM을 통해 Vue.js, Vue CLI등 필요한 라이브러리, 패키지 를 쉽게 설치 가능합니다.

<img width="499" alt="스크린샷 2024-01-13 오후 4 33 11" src="https://github.com/leeyeoninha/inProg/assets/30648191/6b15092e-a0de-4df6-a194-002a353b5fe9">


## 1.2-vue/cli 설치
Vue.js를 생성하고 관리하는 명령형 도구
```bash
npm install -g @vue/cli
```
## 1.3-Vue Project 생성
vue project 생성후 버전 3 선택

```bash
vue create my-app
```
Vue version : Vue 3

* vue: 이 시스템에서 스크립트를 실행 할 수 없으므로... 오류 발생시 cmd를 관리자 모드로 실행 후 명령어 입력


## 1.4-플러그인 설치

- vscode로 프로젝트를 오픈하면 vscode가 해당 프로젝트를 분석하여 필요한 플러그인을 추천한다.

![스크린샷 2024-05-10 오후 3 19 39](https://github.com/leeyeoninha/inProg/assets/30648191/d00d9e32-d047-44a8-8d50-56dbca207e70)

- 추천하는 팝업이 뜨지 않을 경우 VSCODE 마켓 플레이스 설치도 가능하다.
- Vue - Official을 설치한다.

![스크린샷 2024-05-10 오후 3 19 56](https://github.com/leeyeoninha/inProg/assets/30648191/a4877c88-ffa6-4fe5-b6f2-cd367438ab91)

## 1.5-Run Vue Project
```bash
# 생성된 Project 내부로 이동
cd my-app
# Project 실행
npm run serve



```

## 1.6-포트 변경
package.json의 코드 수정
```bash
# "serve": "vue-cli-service serve",
"serve": "vue-cli-service serve --port 3000",
```
