# AWS

![image](https://github.com/Seonggyu0806/Smart-Device-Practice/assets/100738632/eb42adad-7ffb-427c-be19-eff778221ce8)

### AWS를 통한 클라우드 컴퓨팅

Amazon Web Services(AWS)는 전 세계적으로 분포한 데이터 센터에서 200개가 넘는 완벽한 기능의 서비스를 제공하는, 세계적으로 가장 포괄적이며, 널리 채택되고 있는 클라우드입니다. 빠르게 성장하는 스타트업, 가장 큰 규모의 엔터프라이즈, 주요 정부 기관을 포함하여 수백만 명의 고객이 AWS를 사용하여 비용을 절감하고, 민첩성을 향상시키고 더 빠르게 혁신하고 있습니다.


## 실습 

## 코드

```arduino

#include "secrets.h" 

#include <WiFiClientSecure.h>

#include <MQTTClient.h>

#include <ArduinoJson.h>

#include "WiFi.h"

// The MQTT topics that this device should publish/subscribe

#define AWS_IOT_PUBLISH_TOPIC   "esp32/pub"

#define AWS_IOT_SUBSCRIBE_TOPIC "esp32/sub"

WiFiClientSecure net = WiFiClientSecure();

MQTTClient client = MQTTClient(256);

void connectAWS()

{

WiFi.mode(WIFI_STA);

WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

Serial.println("Connecting to Wi-Fi");

while (WiFi.status() != WL_CONNECTED){

delay(500);

Serial.print(".");

}

// Configure WiFiClientSecure to use the AWS IoT device credentials

net.setCACert(AWS_CERT_CA);

net.setCertificate(AWS_CERT_CRT);

net.setPrivateKey(AWS_CERT_PRIVATE);

// Connect to the MQTT broker on the AWS endpoint we defined earlier

client.begin(AWS_IOT_ENDPOINT, 8883, net);

// Create a message handler

client.onMessage(messageHandler);

Serial.print("Connecting to AWS IOT");

while (!client.connect(THINGNAME)) {

Serial.print(".");

delay(100);

}

if(!client.connected()){

Serial.println("AWS IoT Timeout!");

return;

}

// Subscribe to a topic

client.subscribe(AWS_IOT_SUBSCRIBE_TOPIC);

Serial.println("AWS IoT Connected!");

}

void publishMessage()

{

StaticJsonDocument<200> doc;

doc["time"] = millis();

doc["sensor_a0"] = analogRead(0);

char jsonBuffer[512];

serializeJson(doc, jsonBuffer); // print to client

client.publish(AWS_IOT_PUBLISH_TOPIC, jsonBuffer);

}

void messageHandler(String &topic, String &payload) {

Serial.println("incoming: " + topic + " - " + payload);

//  StaticJsonDocument<200> doc;

//  deserializeJson(doc, payload);

//  const char* message = doc["message"];

}

void setup() {

Serial.begin(9600);

connectAWS();

}

void loop() {

publishMessage();

client.loop();

delay(1000);

}

```

## 실습 통해 배운점

**클라우드 컴퓨팅**

클라우드 컴퓨팅은 컴퓨팅 리소스를 인터넷을 통해 서비스로 사용할 수 있는 주문형 서비스입니다. 기업에서 직접 리소스를 조달하거나 구성, 관리할 필요가 없으며 사용할 만큼만 비용을 지불할 수 있다.
 

