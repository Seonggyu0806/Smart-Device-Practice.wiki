### Node-RED 사용해보기

## Node- RED 개요

•흐름 기반 프로그래밍 도구

•웹브라우저 기반 플로우 편집기

•IBM에서 개발하여 2013년에 오픈소스 화

## Node-RED 장점

•가볍다(라즈베리파이와 같은 작은 컴퓨터에서도 운영가능)

•이해하기 쉬운 흐름기반 프로그래밍 도구

•이벤트 기반 및 Non-blocking 모델을 지원한다.

•JavaScript로 프로그래밍 가능

•Node-RED 대시보드 (UI) 제공한다.

•자신만의 UI를 제작할 수 있다.(커스터 마이징)

•잘 정리된 개발 가이드 제공

•필요한 노드를 직접 제작할 수 있다.

### Node - RED 설치
![image](https://user-images.githubusercontent.com/100738632/233629260-c0a6f2ac-8921-4735-8da2-102c6d5ff525.png)
아래 코드를 누르면 설치 창이 뜬다.

https://nodejs.org/ko

### 관리자 모드 cmd 시작

![image](https://user-images.githubusercontent.com/100738632/233629490-3fa44d9e-4a89-4553-ba22-24f4cc4305d5.png)


### Node-RED 설치

명령어 ``` npm install -g --unsafe-perm node-red ```

### windows용 파이썬, 비주얼스튜디오관련 의존성 처리

명령어 ``` npm install --global --production windows-build-tools ```

### 웹에디터의 관리자 비밀번호 설정

명령어 ``` npm install -g node-red-admin ```

### Node-RED 실행 
![image](https://user-images.githubusercontent.com/100738632/233630136-af7a3a3b-9197-4778-ad13-0b5cbff999a0.png)

실행하여 파일을 만들기 위함임


### 비밀번호등록-해시값 복사

![image](https://user-images.githubusercontent.com/100738632/233630413-a9356094-8e57-4bd9-991d-4377b0d9ac2c.png)

settings.js 파일에 들어가 

![image](https://user-images.githubusercontent.com/100738632/233630557-06338121-5ec0-4d84-b75b-5931a6519b32.png)

이부분의 주석처리를 풀어주고 자신이 하고 싶은 비밀번호를 설정한다.


https://www.devglan.com/online-tools/bcrypt-hash-generator 이 사이트로 이동후 원하는 비밀번호 입력후 
hash 값을 받아온다. 받은 해쉬값은  password:에 집어넣으면 된다.

```
adminAuth: {

   type: "credentials",

   users: [{

       username: "admin",

       password: "해쉬값 대입",

       permissions: "*"

   }]

},

```
### Node-RED 실행

명령어``` node-red ```

![image](https://user-images.githubusercontent.com/100738632/233631070-66c7f7cc-a513-4cc9-8086-2ff6f6f05a0b.png)

브라우저에 http://127.0.0.1:1880/ 입력하면

![image](https://user-images.githubusercontent.com/100738632/233631265-47328c3b-a324-489d-a027-7789aefe5da6.png)

이제 사용자명: admin 비밀번호: 자신이 입력했던 비밀번호를 입력하면 된다.

![image](https://user-images.githubusercontent.com/100738632/233631928-c79b78eb-a9eb-4cdd-b44a-11edafe99fc4.png)
Node - RED를 입성했다.

### 간단한 실습

coomon 창에서 inject와 debug를 플로우 1에 놓는
![image](https://user-images.githubusercontent.com/100738632/233632316-bed82cc6-c828-4cc1-b6c1-0e553cea6b01.png)

![image](https://user-images.githubusercontent.com/100738632/233632443-244b5e23-353d-432c-ab88-9efefaa03f2b.png)

그 후 두개를 연결하면 하고 배포하기를 누른다 

![image](https://user-images.githubusercontent.com/100738632/233632553-94a880f6-2f4e-425c-9e86-b5d0a81051d7.png)

![스크린샷 2023-04-21 211355](https://user-images.githubusercontent.com/100738632/233632770-b1cb0794-79b7-4e1f-8129-1564d8f4c979.png)

그림에 표시된 부분을 누르게 되면 

![image](https://user-images.githubusercontent.com/100738632/233632866-7d563520-1b06-4aed-a3b8-57cce9d91f8e.png)

디버그 창에 디버깅이 된 것을 확인할 수 있다.

inject를 수정해 Helloworld 출력 하기

![image](https://user-images.githubusercontent.com/100738632/233633023-214f118a-5fa9-4cd0-aa03-1a6e98242f1a.png)
![image](https://user-images.githubusercontent.com/100738632/233633120-6825efc4-4429-4bb4-8eec-75dde33173d4.png)
 
출력이 되는 것을 확인 할 수 있다.
![image](https://user-images.githubusercontent.com/100738632/233633215-ea23c179-01f5-4435-b60b-1d129267da5e.png)

![image](https://user-images.githubusercontent.com/100738632/233633255-6e3c9bcf-a1c8-4faf-8b62-8d3e167d577a.png)

여기서 팔렛트 관리 에서 
![image](https://user-images.githubusercontent.com/100738632/233634029-ecbd1984-5c18-4451-b1ca-16d43e72fa09.png)
를 설치하면

대쉬보드를 사용할 수 있다.
![image](https://user-images.githubusercontent.com/100738632/233634163-0c14b271-ac99-47ba-b499-8da3a8f1c876.png)


## 해시함수를 사용하는 목적

비밀번호를 해시를 사용하는 이유

### 1. 데이터 무결성
메세지의 오류나 변조를 탐지할 수 있도록 데이터 무결성을 제공하기 위해서 사용한다.
입력값의 극히 작은 부분만 바꿔도 최종 결과값은 큰 차이를 보이게 된다. 그렇기 때문에 위조나 변조가 불가능 한 것이다.
이러한 무결성은 암호학적 해시함수를 사용한다.

### 2.빠른 데이터 검색 
해시함수는  큰 파일에서 중복되는 레코드를 찾을 수 있기 때문에 데이터베이스 검색이나 테이블 검색의 속도를 가속할 수 있다.
이러한 해시함수는 암호학적 해시함수와 비암호학적 해시함수로 구분된다.


## 실습을 사용하면서 후기
Node-RED에 장점처럼 이해하기 쉬운 흐름기반 프로그래밍 도구 이며 다양한 대쉬보드를 제공 받을 수 있다. 
스크래치처럼 끌어서 사용하는 이벤트 기반 및 Non-blocking 모델을 지원하여 정말 사용하기 편했던 것 같았다. 
Node-RED에서 서버 구축 후  사용하면 정말 편리 할 것 같다고 생각이 들었다.


## 실습을 하면서 학습한 내용 
비밀번호를 왜 해시로 바꾸어서 사용하나 궁금증이 생겼는데 보안상에 문제나 속도간의 문제로 사용하는 것을 알게되었다.
아마 서버를 구축하는 프로그래밍 도구이기에 보안에 더욱 신경을 써야 하기에 해시를 사용했다고 알 수 있었다.


