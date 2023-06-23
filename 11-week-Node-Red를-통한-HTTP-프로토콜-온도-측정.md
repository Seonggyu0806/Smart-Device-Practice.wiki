## Node-Red를 이용한 HTTP 프로토콜 연결
Node-RED는 시각적 플로우 기반 프로그래밍 도구로서, 다양한 인텔리전트 디바이스와 서비스를 연결하고 제어하기 위한 용도로 사용됩니다.
 
HTTP 연결을 설정하고 관리하는 것도 Node-RED에서 쉽게 수행할 수 있습니다.

**연결 설정 단계** 

1. HTTP 요청 노드 추가

2. HTTP 요청 구성
 
3. HTTP 응답 처리

4. 플로우 실행

## Node Red HTTP 노드 사용 방법

Node Red에서 http  노드를 사용하는 방법

![image](https://github.com/Seonggyu0806/Smart-Device-Practice/assets/100738632/7b62b798-29f1-4ae7-958f-2dcc5f5c0f88)

기본적으로 노드레드 설치시 주어지는 http 노드는 3개가 있습니다.

## Node Red HTTP 실습 

![image](https://github.com/Seonggyu0806/Smart-Device-Practice/assets/100738632/0d7afe05-a553-429a-abac-0ba7ba8b90b5)

기본 세팅은 이렇게 한다.

![image](https://github.com/Seonggyu0806/Smart-Device-Practice/assets/100738632/a7355737-aeda-4289-8503-082f0449a92e)

처음에 http 노드를 플로우에 삽입한 후

![image](https://github.com/Seonggyu0806/Smart-Device-Practice/assets/100738632/60e59a8f-bc91-406d-9c3d-49b70538d698)

URL을 지정한다.

![image](https://github.com/Seonggyu0806/Smart-Device-Practice/assets/100738632/9ee7d6da-0f40-400f-b0ef-ab8df53c23a9)

function 노드를 플로우에 삽입 후 

![image](https://github.com/Seonggyu0806/Smart-Device-Practice/assets/100738632/daf9ea9f-67bc-4a42-8165-b6f1d4c0e931)

이름과 코드를 입력한다.

## 코드
```
 
msg.payload = msg.payload.temperature;
return msg;

``` 

![image](https://github.com/Seonggyu0806/Smart-Device-Practice/assets/100738632/95a24f25-15f0-4d19-9316-528964f5b739)

text 노드를 플로우에 삽입 후 

![image](https://github.com/Seonggyu0806/Smart-Device-Practice/assets/100738632/95554b2e-1623-48d5-865d-541b4e013b95)

dashboard에서 그룹을 지정한후 

![image](https://github.com/Seonggyu0806/Smart-Device-Practice/assets/100738632/3118846e-a89c-42e0-939b-02411b8c203b)

설정을 해준다.

![image](https://github.com/Seonggyu0806/Smart-Device-Practice/assets/100738632/8c143fb6-cc9a-4d1a-b174-be0ef60df24b)

마지막으로 debug 노드를 사용후 모든 노드를 위 사진과 맞게 연결 후 배포를 해주면 온도를 측정해주는 Node Red 실습이 완료 된다.
 
## 실습 결과

![KakaoTalk_20230512_160843986](https://github.com/Seonggyu0806/Smart-Device-Practice/assets/100738632/d27e0240-7d28-4eca-952c-e2de20b022ee)

대쉬보드를 이용한 온도 측정방법

![KakaoTalk_20230512_160906287](https://github.com/Seonggyu0806/Smart-Device-Practice/assets/100738632/591f4e45-8ae4-4e3d-a5b0-c289ea28bc7e)

디버그 메세지를 이용하여 온도 측정방법이다.


http://127.0.0.1:1880/test?temperature=30

마지막으로 URL을 이용해서 http://127.0.0.1:1880/자신이 지정한 URL?자신이 지정한 이름 = 온도 

측정할 수 있다.

## 후기

### 학습한 내용 정리

•Node-Red는 시각적 프로그래밍 도구로서, IoT 및 웹 애플리케이션 개발을 위해 사용될 수 있다. 이러한 Node-RED를 사용하여 HTTP 통신을 구현하는 방법에 대해 알게 되었다.

간략히 정리 하자면 

1. HTTP입력 노드 추가

2. HTTP 출력 노드 추가

3. 페이로드 조작

4. 응답처리

5. 플로우 배포


