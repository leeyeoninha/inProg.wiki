
# 1-Spring Boot 프로젝트 생성

## 1.1-Create Spring Boot Project
### 1.1.1-spring initializr으로 생성하기
- [https://start.spring.io/](https://start.spring.io/) 에서 스프링부트 프로젝트를 생성한다.
- Spring Boot version : 3.2.5 -> 해당 버전이 없다면 default로 선택되어있는 버전 선택
- Java vsersion : 17
- ADD DEPENDENCIES에서 필요한 의존성을 추가한다.
   * DEPENDENCIES : Spring Web 추가
- GENERATE


<img width="1279" alt="스크린샷 2024-05-18 오후 8 36 29" src="https://github.com/leeyeoninha/inProg/assets/30648191/192f90b6-957a-4890-a44b-c031b960e5d1">


### 1.1.1-vscode에서 생성하기
1. 1.2의 플러그인 Spring Boot Extension Pack이게 먼저 설치 되어야 한다.
2. CTRL + SHIFT + P를 누른다.
3. Spring Boot 선택
5. 필요 설정 입력 (gradle, java, spring 버전, 자바 버전, 패키지등)
6. 의존성은 Spring MVC 선택


https://github.com/leeyeoninha/inProg/assets/30648191/dcb9905e-4772-4d63-81dd-4ffbbd26004e



## 1.2-플러그인 설치
vscode에서 실행 가능하도록 플러그인을 설치한다.

Side Menu Bar에서 Extensions 선택 -> 플러그인 검색으로 아래의 플러그인을 설치한다.

- Spring Boot Extension Pack
- Extension Pack For Java

<img width="335" alt="스크린샷 2024-01-13 오후 4 17 30" src="https://github.com/leeyeoninha/inProg/assets/30648191/52268fcb-b094-4c40-bc8e-d038f51e72be">



## 1.3-Java 설치
```bash
# 자바 버전 확인
java -version
```
- 이미 자바가 설치되어 있다면 재설치 불필요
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

## 1.4-Project Run

- Create Spring Boot Project에서 GENERATE 한 결과물을 VSCODE로 OPEN

- DemoApplication의 run 버튼으로 실행
![image](https://github.com/leeyeoninha/inProg/assets/30648191/ef2a6359-0091-43ee-a70a-812bcd137606)

* 만약 소스코드를 변경하여도 반영이 되지 않을 경우 해결 방법
- 방법 1.  : ctrl+shift+p -> >clean java Language Server Workspace 실행 후 Run
- 방법 2.  : Project EXPLORER의 build 폴더 삭제 후 Run

<img width="332" alt="스크린샷 2024-01-13 오후 4 25 07 1" src="https://github.com/leeyeoninha/inProg/assets/30648191/e0c50ef0-ce9c-4c57-bdd3-609ed4530f69">



## 1.5-실행 확인

- 콘솔창에 이렇게 뜨면 성공
<img width="1394" alt="스크린샷 2024-05-17 오후 8 33 19" src="https://github.com/leeyeoninha/inProg/assets/30648191/be01884b-c78c-4cf5-a8fe-217e772e01fe">

- 브라우저에 이렇게 뜨면 성공
<img width="692" alt="스크린샷 2024-05-17 오후 8 33 07" src="https://github.com/leeyeoninha/inProg/assets/30648191/a3748753-39bd-4831-8cfc-83cc61f836df">


## 1.6-포트 변경
- 뷰 프로젝트와 포트가 충돌될때 포트를 변경해야 함
- application.properties 파일을 열고 server.port = 8090를 입력
```
server.port=8090
```