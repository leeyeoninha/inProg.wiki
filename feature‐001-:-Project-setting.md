# Spring Boot 프로젝트 생성

## Create Spring Boot Project
- [https://start.spring.io/](https://start.spring.io/) 에서 스프링부트 프로젝트를 생성한다.
- ADD DEPENDENCIES에서 필요한 의존성을 주가한다.
   * DEPENDENCIES : Spring Web 추가
- GENERATE

## 플러그인 설치
vscode에서 실행 가능하도록 플러그인을 설치한다.

- Spring Boot Extension Pack
- Extension Pack For Java

## Java 설치
- ctrl + shift + p
- Install New JDK 입력
- 17(LTS) 선택 및 Download
- 설치된 파일 실행
- vscode reload


## Project Run
- DemoApplication의 run 버튼으로 실행



--------------------------------------------------------
# Vue 프로젝트 생성

## Node 설치
[https://nodejs.org/en](https://nodejs.org/en) 에서 Node 설치

NodeJS는 javascript 런타임 엔진이며

NodeJS를 설치하면 NPM(Node Package Manager)라는 패키지 관리자도 함께 설치 됩니다.

NPM을 통해 Vue.js, Vue CLI등 필요한 라이브러리, 패키지 를 쉽게 설치 가능합니다.

## vue/cli 설치
Vue.js를 생성하고 관리하는 명령행 도구
```bash
npm install -g @vue/cli
```
## Vue Project 생성
vue project 생성후 버전 2 선택

```bash
vue create my-app
```
Vue version : Vue 2

* vue: 이 시스템에서 스크립트를 실행 할 수 없으므로... 오류 발생시 cmd를 관리자 모드로 실행 후 명령어 입력


## 플러그인 설치
- Vue Language Features (Volar) 




## Run Vue Project
```bash
# 생성된 Project 내부로 이동
cd my-app
# Project 실행
npm run serve



```

## 스프링부트 서버와 포트 충돌로 인해 서버 포트 변경이 필요 한 경우
package.json의 코드 수정
```bash
# "serve": "vue-cli-service serve",
"serve": "vue-cli-service serve --port 3000",
```


### Package install

- 샘플 코드를 checkout 했을 경우
- package가 없을 경우

```bash
npm install
```
