# 9주차 ThingSpeak 실습

## ThingSpeak은
사용자가 인터넷 지원 장치와 통신할 수 있도록 하는 Ruby로 작성된 오픈 소스 소프트웨어입니다. 장치와 소셜 네트워크 웹 사이트 모두에 API를 제공하여 데이터 엑세스, 검색 및 기록을 용이하게 합니다.

그리고 MathWorks의 수치 컴퓨팅 소프트웨어 MATLAB의 지원을 통합하여 ThingSpeak 사용자가 MathWorks에서 MATLAB 라이센스를 구입하지 않고도 MATLAB을 사용하여 업로드된 데이터를 분석하고 시각화할 수 있도록 지원합니다.

## protocol이란
컴퓨터와 컴퓨터 사이, 또는 한 장치와 다른 장치 사이에서 데이터를 원활히 주고받기 위하여 약속한 여러 가지 규약. 이 규약에는 신호 송신의 순서, 데이터의 표현법, 오류 검출법이 있다.

## 인터넷 프로토콜 종류 

• HTTPS

• HTTP

• feed

• tel

• mailto

• IPFS 

여기서 HTTP는 (HyperText Transfer Protocol) 이라는 것이 규정되어 있고, 웹 서버와 웹 브라우저가 이를 따르기 때문에 가능한 것이다.


## ESP32와 ThingSpeak 실습

![image](https://github.com/Seonggyu0806/Smart-Device-Practice/assets/100738632/4104867f-6812-46b4-8296-65c60913ec37)
계정을 만든후 Channels를 누른다.

![image](https://github.com/Seonggyu0806/Smart-Device-Practice/assets/100738632/258fc1e1-6e1c-41c6-9c83-26e43c9ab4b2)
New Channel을 누르면 새로운 채널을 생성하게 된다.

![image](https://github.com/Seonggyu0806/Smart-Device-Practice/assets/100738632/60d40b9b-024e-40b2-9d76-e603f0f307c2)
이름과 사용할 필드를 설정하고 다음창으로 넘어간다.
![image](https://github.com/Seonggyu0806/Smart-Device-Practice/assets/100738632/3d912119-ce7f-4ee6-8e3b-561dc0118e2e)

그 이후 Channel Id와 API키를 복사한 후 아두이노 IDE로 넘어간다.
![image](https://github.com/Seonggyu0806/Smart-Device-Practice/assets/100738632/8c8d54ec-57f5-4a55-8a04-ec05f3944bfb)


## 아두이노 IDE 라이브러리 추가
![image](https://github.com/Seonggyu0806/Smart-Device-Practice/assets/100738632/8d353ea4-e8a7-477e-817a-e854936d07c1)

라이브러리를 추가해준다

## 코드

```arduino

#include <ThingSpeak.h>
#include <WiFi.h>
const char* ssid= "WIFI 이름 ";
const char* password = "WIFI비밀번호";
WifiClient client;
unsigned long ch1_ID = 채널 ID;
const char* ch1_WriteKey = "APIkey";
void setup() {
Serial.begin(115200);
delay(10);
initWiFi();
ThingSpeak.begin(client);
}
void loop() {
  int i;
  for (i = 0; i < 4; ++i) {
    delay(15000);
  }
}
void initWiFi() {
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.println("연결 대기 중");
  }
}
```
![image](https://github.com/Seonggyu0806/Smart-Device-Practice/assets/100738632/80e8f701-6559-4d35-b2f2-a0472443b8f7)

## 결과

![KakaoTalk_20230428_162455772](https://github.com/Seonggyu0806/Smart-Device-Practice/assets/100738632/84c639c3-6a9a-4732-9f4b-ce61b692c365)

서버에서 5초마다 통신하여 그래프를 그리게 된다.

## 수업을 하면서 학습한 내용

Node-RED 와 같이 서버와 통신하여 ESP를 사용할 수 있는 ThingSpeak에 대해 배웠다.

## 수업을 듣고 학습한 내용
ThingSpeak의 대한 정보와 프로토콜에 대한 정보를 학습하였다.





