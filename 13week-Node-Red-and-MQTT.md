# Node-Red & MQTT 온습도 출력

## Node-Red와 MQTT 차이

### Node-Red 특징

Node-RED는 시각적인 플로우 기반 프로그래밍 도구입니다. 사용자는 Node-RED를 사용하여 그래픽 인터페이스를 통해 다양한 노드를 연결하여 작업을 구성할 수 있습니다.

이러한 노드는 데이터 흐름을 제어하고 처리하며, 다양한 데이터 소스 및 대상과 상호 작용할 수 있습니다. 

### MQTT 특징

MQTT(MQ Telemetry Transport)는 경량의 인터넷 기반 메시징 프로토콜입니다.

 MQTT는 높은 대역폭 사용과 전력 소모에 제한된 네트워크 환경에서 동작하도록 설계되었습니다.

 MQTT는 publish-subscribe 모델을 기반으로 하며, 발행자(Publisher)와 구독자(Subscriber) 사이의 효율적인 메시지 전달을 지원합니다. 

### 차이점

 Node-RED는 시각적인 프로그래밍 도구로서 다양한 작업을 수행할 수 있는 반면, MQTT는 경량 메시징 프로토콜로서 IoT 장치 간의 효율적인 통신을 지원합니다.

 Node-RED와 MQTT는 상호 보완적인 도구로, Node-RED에서 MQTT를 사용하여 IoT 장치와 통신하거나, MQTT에서 Node-RED를 사용하여 수신한 데이터를 처리하고 제어할 수도 있습니다.


## Arduino IDE 
 
```코드 arduino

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

## Serial Monitor

![KakaoTalk_20230602_144519967](https://github.com/Seonggyu0806/Smart-Device-Practice/assets/100738632/93ce9603-0553-4a09-ab0d-b8b360506a80)


## MQTT 

![KakaoTalk_20230602_144542345](https://github.com/Seonggyu0806/Smart-Device-Practice/assets/100738632/c03c389a-0dcb-43b1-bcb0-4071fa626cae)

## Node-Red


플로우와 그룹 세팅을 한 상태

![KakaoTalk_20230602_144341852](https://github.com/Seonggyu0806/Smart-Device-Practice/assets/100738632/c29e47cb-97aa-4c88-a3a6-61c9cb335953)


### MQTT in  세팅


![KakaoTalk_20230602_144422440](https://github.com/Seonggyu0806/Smart-Device-Practice/assets/100738632/f3132715-ef6c-48e8-ad3d-863bd7e5d759)


![KakaoTalk_20230602_144356288](https://github.com/Seonggyu0806/Smart-Device-Practice/assets/100738632/c03849de-999b-42bb-b360-609b226fd58f)


## 실습 결과

![KakaoTalk_20230602_144319245](https://github.com/Seonggyu0806/Smart-Device-Practice/assets/100738632/73d4236d-8468-4539-9619-12134ad73d4b)

## 실습 후기

ESP32에서 "온습도" 라는 데이터를 보내서 MQTT와 Node-RED를 이용하여 받은 데이터를 시각화 하여 정보 전달력이 올라가서 편리하게 사용할 수 있을 것 같다.

## 학습한 내용

 Node-Red와 MQTT의 특징과 차이점을 알게되었다.