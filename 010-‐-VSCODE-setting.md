# vscode 설치
[https://code.visualstudio.com/](https://code.visualstudio.com/)에서 버전에 맞는 vscode 설치



# HTML 템플릿 생성

- HTML파일 생성 ex) index.html
- 첫번째 방법 : ! + tab
<img width="368" alt="스크린샷 2024-03-05 오후 3 23 48" src="https://github.com/leeyeoninha/inProg/assets/30648191/4af642dd-fa2d-4e74-bd14-f6dd2f9e1324">

- 두번째 방법 : html:5

<img width="461" alt="스크린샷 2024-03-05 오후 3 24 07" src="https://github.com/leeyeoninha/inProg/assets/30648191/24cbe204-8530-4db7-8786-b32fe49e4bc5">

- 언어 수정 : en -> ko
   - en으로 사용해도 문제는 없지만 ko으로 변경 권장
<img width="1036" alt="image" src="https://github.com/leeyeoninha/inProg/assets/30648191/6604beda-fd64-475b-90d3-ecd18600a9e6">



# VSCODE 인코딩
- 기본적으로 vscode 인코딩은 UTF-8이지만 변경이 필요한 경우 변경 가능
- 인코딩 설정 순서
   - 1.UTF-8(혹은 다른 인코딩) 클릭

<img width="220" alt="스크린샷 2024-03-05 오후 3 33 53" src="https://github.com/leeyeoninha/inProg/assets/30648191/61bdaa78-881e-420b-b977-a0aefff5ce44">

   - 2.Reopen with Encoding 선택

<img width="450" alt="스크린샷 2024-03-05 오후 3 35 07" src="https://github.com/leeyeoninha/inProg/assets/30648191/1fab4b81-8df0-4ffd-9353-8b5e088c9c1b">

   - 3.인코딩 선택

<img width="424" alt="스크린샷 2024-03-05 오후 3 35 37" src="https://github.com/leeyeoninha/inProg/assets/30648191/b0b17653-dbeb-4862-85d2-d48637a30a22">


# 코드 자동완성
- vscode는 기본적으로 변수명, 메서드등 자동완성을 지원한다.
- 참고 : [IntelliSense](https://code.visualstudio.com/docs/editor/intellisense)

<img width="380" alt="스크린샷 2024-03-05 오후 3 45 04" src="https://github.com/leeyeoninha/inProg/assets/30648191/87f961c7-3671-4ef8-8609-726148cdf616">

- 기본으로 제공하는 자동완성 이외 [커스텀](https://kamang-it.tistory.com/entry/VisualStudioCode%EC%BB%A4%EC%8A%A4%ED%85%80-%EC%9E%90%EB%8F%99%EC%99%84%EC%84%B1-%EB%A7%8C%EB%93%A4%EA%B8%B0Snippet-ex-LiveTemplate)도 가능하다




# VSCODE에서 Javascript 실행하기
- 자바스크립트는 기본적으로 웹 브라우저에서 실행되며, 돔객체를 수정하기 위한 언어지만 Node.js를 사용하면 브라우저 외의 환경에서도 자바스크립트를 실행 할 수 있다.

## Node 설치
[https://nodejs.org/en](https://nodejs.org/en) 에서 Node 설치

NodeJS는 javascript 런타임 엔진이며

NodeJS를 설치하면 NPM(Node Package Manager)라는 패키지 관리자도 함께 설치 됩니다.

NPM을 통해 Vue.js, Vue CLI등 필요한 라이브러리, 패키지 를 쉽게 설치 가능합니다.

<img width="499" alt="스크린샷 2024-01-13 오후 4 33 11" src="https://github.com/leeyeoninha/inProg/assets/30648191/6b15092e-a0de-4df6-a194-002a353b5fe9">


## 자바스크립트 실행
1. vscode 실행
2. .js 확장자를 갖는 자바스크립트 파일 생성
```js
let name = "홍길동";
let age = 30;
console.log(`안녕하세요. 저는 ${name} 입니다. ${age}살입니다.`);
```
3. View -> Terminal 선택
<img width="552" alt="스크린샷 2024-03-26 오후 3 23 28" src="https://github.com/leeyeoninha/inProg/assets/30648191/c7937b5f-6b8d-4429-b44e-ca6cae5345c8">

4. Terminal에서 node test.js 명령어 실행

```bash
node [파일명].js
# ex) node test.js
```

<img width="1413" alt="스크린샷 2024-03-26 오후 3 20 53" src="https://github.com/leeyeoninha/inProg/assets/30648191/5f7b230c-fa20-45f0-9c04-d30017e8aab9">

* 주의점
   - 노드는 자바스크립트로 서버측 어플리케이션을 개발할 때 사용하므로 노드 환경에서는 브라우저의 DOM의 직접 접근할 수 없다.
   - 같은 자바스크립트여도 클라이언트(브라우저), 서버측 언어가 다를 수 있다.

