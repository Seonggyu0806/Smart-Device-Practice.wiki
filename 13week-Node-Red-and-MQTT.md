# Node-Red & MQTT 온습도 출력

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