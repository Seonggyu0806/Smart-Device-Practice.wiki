# AWS

![image](https://github.com/Seonggyu0806/Smart-Device-Practice/assets/100738632/eb42adad-7ffb-427c-be19-eff778221ce8)

### AWS를 통한 클라우드 컴퓨팅

Amazon Web Services(AWS)는 전 세계적으로 분포한 데이터 센터에서 200개가 넘는 완벽한 기능의 서비스를 제공하는, 세계적으로 가장 포괄적이며, 널리 채택되고 있는 클라우드입니다. 빠르게 성장하는 스타트업, 가장 큰 규모의 엔터프라이즈, 주요 정부 기관을 포함하여 수백만 명의 고객이 AWS를 사용하여 비용을 절감하고, 민첩성을 향상시키고 더 빠르게 혁신하고 있습니다.

# 클라우드컴퓨팅

**클라우드 컴퓨팅은 컴퓨팅 리소스를 인터넷을 통해 서비스로 사용할 수 있는 주문형 서비스입니다. 기업에서 직접 리소스를 조달하거나 구성, 관리할 필요가 없으며 사용할 만큼만 비용을 지불할 수 있다.**

### 클라우드 컴퓨팅의 특징 

하드웨어나 소프트웨어 등의 자원을 소유하지 않고 사용한 만큼만 지불하기 때문에 비용 측면에서 경제적이다. 또한 필요할 때 필요한 만큼 확장할 수 있는 유연성을 가지며, 일부 서비스에 장애가 생기더라도 나머지 방대한 규모의 서버를 통해 계속해서 서비스의 연속성을 유지시킬 수 있다는 츶면에서 높은 가용성을 보장한다. 서비스 구축 측면에서는 클라우드 사업자가 이미 구축해 놓은 시스템을 통해 신속하고 빠르게 서비스의 도입이 가능하다는 장점이 있습니다.


### 클라우드 컴퓨팅 주요 기술

클라우드 컴퓨팅을 구현하기 위해서는 여러가지 기술이 필요하지만 특히 **가상화** 기술과 **분산처리** 기술이 핵심입니다.

* 가상화 : 물리적인 IT 자원을 논리적으로 구성해서 사용하기 위한 가상 객체 기반 기술로, 하이퍼바이저, 컨테이너 등을 기반으로 하는 서버 가상화와, 저장영역을 제어하기 위한 파티션 컨트롤러 기반의 스토리지 가상화, 물리적 네트워크 자원에 대한 논리적 분할 병합을 통한 전송 환경을 제공하는 네트워크 가상화 등이 있다.

* 분산처리 : 대량의 데이터 및 요청을 여러 대의 서버에 나누어서 처리하는 분산 컴퓨팅 기반 기술로, 동시에 여러 개의 연산 등을 수행하는 병렬 컴퓨팅과는 달리 복수의 컴퓨터에서 나누어 처리한다는 특징이 있으며, 대용량 웹서비스와 같이 한꺼번에 많은 양의 요청을 처리하거나, 다수의 사업자가 필요로 하는 서비스를 효율적으로 나누어 처리할 수 있다. 대표적으로 아파치 하둡이 있으며, 대용량의 데이터를 빠르고 효율적으로 처리하는데 사용된다.


### 클라우드 컴퓨팅 구현 방식

보안 및 운영 방식 등을 고려하여 크게 3가지 방식으로 구현이 가능합니다.

* 퍼블릭 클라우드(Public Cloud) : 클라우드 사업자가 구축해 놓은 시스템에 다수의 기업 혹은 개인이 서비스를 제공받는 형태이다.
* 프라이빗 클라우드(Private Cloud) : 기업 전용 환경을 구축하여 컴퓨팅 리소스를 기업이 원하는 대로 유연하게 이용할 수 있는 형태이다.
* 하이브리드 클라우드(Hybrid Cloud) : 퍼블릭 클라우드와 프라이빗 클라우드를 적절하게 혼합, 연계시켜 활용하는 형태이다.

이밖에, 기업 공동으로 클라우드 시스템을 형성하여 운영하는 형태인 커뮤니티 클라우드(Community Cloud)가 있다.



## 실습 

### 실습 과정

**AWS**

1.  AWS 회원가입 ->IOT CORE 접속

2. 사물생성

2-1) 단일 사물 생성

2-2) 사물 이름 지정

2-3) 인증서 및 키 다운로드

3. 생성된 사물에서 arn 복사

4. 정책 생성 

_정책생성 _
iot:Connect -> client/사물이름

iot:Publish -> topic/토픽이름/pub

iot:Receive -> topic/토픽이름/sub

iot:Subscribe -> topicfilter/토픽이름/sub

5. 정책에 연결

5-1) 사물 ESP32 선택 후 하단에 인증서 클릭

5-2) 인증서 작업에서 정책 연결 클릭

5-3) 생성한 ESP32 연결


**ESP32 코드 업로드**


1. ArduinoJson 과 lwmqtt 라이브러리 설치

![image](https://github.com/Seonggyu0806/Smart-Device-Practice/assets/100738632/e86d5a7a-1b72-4957-89b0-29e296936bd6)


![image](https://github.com/Seonggyu0806/Smart-Device-Practice/assets/100738632/3a0fdbf6-b6c0-450b-b8c2-c95a4777e172)


## 코드

``` arduino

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

**secret.h 코드**

## 코드

``` arduino

#include <pgmspace.h>

#define SECRET
#define THINGNAME ""

const char WIFI_SSID[] = "yourwifi";
const char WIFI_PASSWORD[] = "your password";
const char AWS_IOT_ENDPOINT[] = "xxxxx.amazonaws.com";  //amazon endpoint

// Amazon Root CA 1
static const char AWS_CERT_CA[] PROGMEM = R"EOF(
-----BEGIN CERTIFICATE-----
-----END CERTIFICATE-----
)EOF";

// Device Certificate
static const char AWS_CERT_CRT[] PROGMEM = R"KEY(
-----BEGIN CERTIFICATE-----
-----END CERTIFICATE-----
)KEY";

// Device Private Key
static const char AWS_CERT_PRIVATE[] PROGMEM = R"KEY(
-----BEGIN RSA PRIVATE KEY-----
-----END RSA PRIVATE KEY-----
)KEY";

```

KEY 입력후 -> endPoint 확인 후 입력

## 실습 결과 

![image](https://github.com/Seonggyu0806/Smart-Device-Practice/assets/100738632/07edf016-e3de-4534-bb29-860411ef52d5)

연결에 성공 한 것을 볼 수 있다.




## 실습 통해 공부한 내용

* 클라우드 컴퓨팅의 특징 등을 배웠다.

* 클라우드 컴퓨팅의 주요 기술에는 크게 가상화와 분산처리에 대해 알게되었다.

* 클라우드 컴퓨팅 구현 방식 등이 무엇이 있는지 알게되었다. 


## 느낀점 

AWS라는 클라우드 컴퓨팅은 정말로 대단한 것 같다.