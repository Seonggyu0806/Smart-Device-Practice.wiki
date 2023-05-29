## MQTT란

MQTT는 머신대 머신 통신에 사용되는 표준 기반 메세징 프로토콜 또는 규칙 세트입니다. 스마트 센서, 웨어러블 및 기타 사물 인터넷(IoT) 디바이스는 일반적으로 리소스 제약이 있는 네트워크를 통해 제한된 대역폭으로 데이터를 전송하고 수신해야 합니다. 이러한 IoT 디바이스는 MQTT를 데이터 전송에 사용하는데, 구현이 쉽고 IoT 데이터를 효율적으로 전달할 수 있기 때문입니다. MQTT는 디바이스에서 클라우드로, 클라우드에서 디바이스로의 메세징을 지원합니다.

## MQTT 특징

![image](https://github.com/Seonggyu0806/Smart-Device-Practice/assets/100738632/2cb25809-78fc-4673-af81-996222360fdb)

1. 연결지향적이다

2. 브로커를 통한 통신

3. Qos 

## MQTT에 대한 사용 사례

1. ioT에 사용된다.

2. 실시간 통신

3. 센서 네트워크

4. 메세지 큐

5. 푸시 알림 

## MQTT 동작 구조

![image](https://github.com/Seonggyu0806/Smart-Device-Practice/assets/100738632/e4af30b0-86e5-4996-ae54-e766cd5fbb9d)

## 토픽

메세지를 발행-구독하는 행위는 채널 단위로 일어난다. 이를 MQTT에서는 토픽이라고 부르고, 토픽은 슬래시(/)로 구분되는 계층 구조를 갖는다.


## 실습

회원가입 후 

1. https://www.hivemq.com/demos/websocket-client/ 접속 

![image](https://github.com/Seonggyu0806/Smart-Device-Practice/assets/100738632/8c1c0d7f-330b-4056-8d5d-3ebd61f31b78)

Host와 Port ClientID를 확인한 후 Arduino IDE로 넘어간다.

2.EspMQTTClient 라이브러리 설치


![image](https://github.com/Seonggyu0806/Smart-Device-Practice/assets/100738632/372a3d31-ec5e-4272-857e-304be155a010)

3. 코드 작성, ESP32와 DHT11 연결후 -> MQTT connected 후 Arduino 업로드 

MQTT 와 Serial Monitor 온습도를 확인
 
![KakaoTalk_20230526_152232119](https://github.com/Seonggyu0806/Smart-Device-Practice/assets/100738632/f5bfaee3-23cd-4034-be9c-6e2a779c2b50)

![KakaoTalk_20230526_152211331](https://github.com/Seonggyu0806/Smart-Device-Practice/assets/100738632/65456d42-b7db-4c47-b2dc-354a70ec547d)

## 코드

``` arduino

#include <EspMQTTClient.h>
#include <DHT.h>
#define DHTTYPE DHT11
DHT dht(13, DHTTYPE);
float temp1,humid1;
char temp[10];
char humid[10];
EspMQTTClient client(
"플립3", // SSID
"a1234567", // PW
"broker.mqtt-dashboard.com", // MQTT Broker 서버 IP
"MQTT_TestClient", // 클라이언트 이름
1883// MQTT 포트번호
);
void setup()
{
Serial.begin(115200);dht.begin();
client.enableDebuggingMessages();
client.enableLastWillMessage("TestClient/lastwill", "I am going offline");
}
void onConnectionEstablished(){
}
void loop() {
client.loop();
temp1 = dht.readTemperature();
humid1 = dht.readHumidity();
sprintf(temp, "%.2f" ,dht.readTemperature());
sprintf(humid, "%.2f" ,dht.readHumidity());
Serial.print(F("Humidity : "));
Serial.println(humid1);
Serial.print(F("Temperature : "));
Serial.println(temp1);
client.publish("temp", temp);
client.publish("humid", humid);
delay(5000);
}

```

## 참고사항 

## MQTT 브로커 설정 기본값

``` arduino

EspMQTTClient client(
  "[wifi 이름]", // SSID
  "[wifi 비밀번호]", // PW
//바꾸지 말것!!
  "broker.mqtt-dashboard.com", // MQTT Broker 서버 IP
  "MQTT_TestClient", // 클라이언트 이름
  1883 // MQTT 포트번호
);

```

위 실습코드는 client객체 생성 후 MQTT  브로커에 연결하여 정보를 주고 있다.

클라이언트 ID와 포트 번호는 MQTT 브로커에 연결하기 위해 식별자와 포트정보를 나타내는데 

코드에서 주어진 값이 "MQTT_TestClient" 와 1833은 MQTT 브로커의 설정과 일치하는 경우가 많기에 기본값으로 사용됨.

그러므로 MQTT 브로커가 Client ID를 "MQTT_TestClient" 와 포트 번호를 1883을 기본값으로 설정하여 브로커의 기본 설정과 일치하게 하여 연결하였다. 

그러나 MQTT 브로커의 설정에 따라 Client ID와 포트 번호가 다른 값을 요구할 수 있음 그럴 때는 MQTT 브로커의 설정에 적절한 값을 대입하여야 한다.


## 실습을 하기 전 학습한 내용

MQTT에 대한 정의를 정리하고 특징과 사용 사례에 대한 내용을 정리하면서 MQTT에 대해 더 심화적으로 학습해야 할 것 같고, 다음 실습인 MQTT를 이용하여 Node-Red에 연결하는 실습이 기대된다.



