# 웹 서버 

![PIC5F](https://github.com/Seonggyu0806/Smart-Device-Practice/assets/100738632/916c0459-05d1-434e-82ec-9a478b889ac6)

* **웹 서버(Web server)는 HTTP 또는 HTTPS를 통해 웹 브라우저에서 요청하는 HTML 문서나 오브젝트(이미지 파일 등)을 전송해주는 서비스 프로그램을 말한다. 웹 서버 소프트웨어를 구동하는 하드웨어도 웹 서버라고 해서 혼동하는 경우가 간혹 있다.**


## 데이터 처리 모델

 데이터 처리 모델을 쉽게 표현하자면 데이터를 받는 방식이라고 할 수 있습니다.

 이 방식에는 동기식 처리와 비동기식 처리 모델이 존재합니다.

![image](https://github.com/Seonggyu0806/Smart-Device-Practice/assets/100738632/27516f57-c939-488a-b947-016e56f5d655)


## 💡동기(synchronous)

* 동기는 데이터의 요청과 결과가 한 자리에서 동시에 일어나는 것을 말합니다.

 **요청을 하면 시간이 얼마나 걸리던지 요청한 자리에서 결과가 주어져야 합니다.**

사용자가 데이터를 서버에게 요청한다면 그 서버가 데이터 요청에 따른 응답을 사용자에게 다시 리턴해주기 전까지 사용자는 다른 활동을 할 수 없으며 기다려야만합니다.


## 🕯 비동기(Asynchronous)

* 비동기는 동시에 일어나지 않는다는 의미입니다.

 **요청한 결과는 동시에 일어나지 않을 것입니다.**

서버에게 데이터를 요청한 후 요청에 따른 응답을 계속 기다리지 않아도되며 다른 외부 활동을 수행하여도되고 서버에게 다른 요청사항을 보내도 상관없습니다.

## 동기와 비동기의 장단점


💡 동기

장점 : 설계가 매우 간단하고 직관적이다.

**단점 : 결과가 주어질 때까지 아무것도 못하고 대기해야 합니다.**

🕯 비동기

장점 : 요청에 따른 결과가 반환되는 시간 동안 다른 작업을 수행할 수 있습니다.

단점 : 동기식보다 설계가 복잡합니다.

## ESP32에서 작동 WIFI모드

ESP32 모듈은 자체적으로 WIFI 접속을 지원하기 때문에 인터넷 접속이 필요한 경우 많이 사용하는 모듈입니다.

WIFI를 연결하기 위해서 보통은 STATION모드를 사용하게 되며 

이는 ESP32를 이용하여 공유기에 접속하여 인터넷에 접속하는 방법입니다.

![image](https://github.com/Seonggyu0806/Smart-Device-Practice/assets/100738632/97c01bd7-e3d6-42eb-85a5-118f3939e484)

그리고 다른 방법은 APMODE로 ESP32를 공유기와 같이 AP모드로 동작하고 

스마트폰과 같은 외부의 장치를 ESP32에 연결하는 방법입니다.

이 경우로 연결을 할 경우 ESP32와 스마트폰간의 통신은 가능하지만 인터넷은 불가하게 됩니다.

즉 인터넷이 불가한 내부 통신만 가능하게 됩니다.

![image](https://github.com/Seonggyu0806/Smart-Device-Practice/assets/100738632/764b0866-304e-46a5-8d05-b6c2cdbf2a18)


보통의 경우 ESP32를 이용하여 인터넷에 접속을 하여야 하므로 STATION 모드로 사용을 많이 하지만

인터넷이 없는 상황에서 ESP32에 저장한 데이타나 센서값들을 전달 받기 위하여 AP MODE도 사용을 하게 됩니다.

## DHT 센서에서 온도 및 습도를 웹 서버로 구축하기

1. [ESPAsyncWebServer](https://github.com/me-no-dev/ESPAsyncWebServer) AsyncTCP 라이브러리를 다운로드 한 후 압축을 푼다.

2. Arduino 라이브러리에 붙여넣는다. 경로) \Documents\Arduino\libraries

3. 실습 시작

![image](https://github.com/Seonggyu0806/Smart-Device-Practice/assets/100738632/fbefb658-2571-4b5e-a396-55602ca5be65)
 

## 실습 1. HTTP Server 생성 및 DHT 11 값  불러오기


### 코드

```

#include <WiFi.h> 

#include <Wire.h>

#include "DHT.h"

// Uncomment one of the lines below for whatever DHT sensor type you're using!

#define DHTTYPE DHT11 // DHT 11

//DHT Sensor;

uint8_t DHTPin = 13; 

DHT dht(DHTPin, DHTTYPE); 

float Temperature;

float Humidity;

const char* ssid = "ID"; 

const char* password = "PassWord";

WiFiServer server(80);

String header;

void setup() {

Serial.begin(115200);

pinMode(DHTPin, INPUT);

dht.begin();

Serial.print("Connecting to Wifi Network");

Serial.println(ssid);

WiFi.begin(ssid, password);

while (WiFi.status() != WL_CONNECTED) {

delay(500);

Serial.print(".");

}

Serial.println("");

Serial.println("Successfully connected to WiFi.");

Serial.println("IP address of ESP32 is : ");

Serial.println(WiFi.localIP());

server.begin();

Serial.println("Server started");

}

void loop()

{

Temperature = dht.readTemperature(); 

Humidity = dht.readHumidity(); 

WiFiClient client = server.available();

if (client) 

{ 

Serial.println("Web Client connected ");

String request = client.readStringUntil('\r'); 

client.println("HTTP/1.1 200 OK");

client.println("Content-type:text/html");

client.println("Connection: close");

client.println();

client.println("<!DOCTYPE html><html>");

client.println("<head><meta name=\"viewport\" content=\"width=device-width, initial-scale=1\">");

client.println("<link rel=\"icon\" href=\"data:,\">");

client.println("</style></head><body><h1>ESP32 Web Server Reading sensor values</h1>");

client.println("<h2>DHT11/DHT22</h2>");

client.println("<h2>ESP32 Webserver Practice</h2>");

client.println("<table><tr><th>MEASUREMENT</th><th>VALUE</th></tr>");

client.println("<tr><td>Temp. Celsius</td><td><span class=\"sensor\">");

client.println(dht.readTemperature());

client.println(" *C</span></td></tr>"); 

client.println("<tr><td>Temp. Fahrenheit</td><td><span class=\"sensor\">");

client.println(1.8 * dht.readTemperature() + 32);

client.println(" *F</span></td></tr>"); 

client.println("<tr><td>Humidity</td><td><span class=\"sensor\">");

client.println(dht.readHumidity());

client.println(" %</span></td></tr>"); 

client.println("</body></html>"); 

client.stop();

client.println();

Serial.println("Client disconnected.");

Serial.println("");

}

}

```
## 실습 결과 1

![KakaoTalk_20230610_204143578](https://github.com/Seonggyu0806/Smart-Device-Practice/assets/100738632/d25a536d-5b8b-4606-945e-a1295ffb4fa3)



## 실습 2. 디자인 추가하기

```

## 코드

/*********
  Rui Santos
  Complete project details at https://randomnerdtutorials.com  
*********/

// Import required libraries
#include "WiFi.h"
#include "ESPAsyncWebServer.h"
#include <Adafruit_Sensor.h>
#include <DHT.h>

// Replace with your network credentials
const char* ssid = "플립3";
const char* password = "a1234567";


#define DHTPIN 13    // ESP32의 13번 핀에 연결

// Uncomment the type of sensor in use:
#define DHTTYPE    DHT11     // DHT 11

DHT dht(DHTPIN, DHTTYPE);

// Create AsyncWebServer object on port 80
AsyncWebServer server(80);

String readDHTTemperature() {
  // Sensor readings may also be up to 2 seconds 'old' (its a very slow sensor)
  // Read temperature as Celsius (the default)
  float t = dht.readTemperature();
  // Read temperature as Fahrenheit (isFahrenheit = true)
  //float t = dht.readTemperature(true);
  // Check if any reads failed and exit early (to try again).
  if (isnan(t)) {    
    Serial.println("Failed to read from DHT sensor!");
    return "--";
  }
  else {
    Serial.println(t);
    return String(t);
  }
}

String readDHTHumidity() {
  // Sensor readings may also be up to 2 seconds 'old' (its a very slow sensor)
  float h = dht.readHumidity();
  if (isnan(h)) {
    Serial.println("Failed to read from DHT sensor!");
    return "--";
  }
  else {
    Serial.println(h);
    return String(h);
  }
}

const char index_html[] PROGMEM = R"rawliteral(

  <!DOCTYPE HTML><html>
<head>
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="stylesheet" href="https://use.fontawesome.com/releases/v5.7.2/css/all.css" integrity="sha384-fnmOCqbTlWIlj8LyTjo7mOUStjsKC4pOpQbqyi7RrhN7udi9RwhKkMHpvLbHG9Sr" crossorigin="anonymous">
  <style>
    html {
     font-family: Arial;
     display: inline-block;
     margin: 0px auto;
     text-align: center;
    }
    h2 { font-size: 3.0rem; }
    p { font-size: 3.0rem; }
    .units { font-size: 1.2rem; }
    .dht-labels{
      font-size: 1.5rem;
      vertical-align:middle;
      padding-bottom: 15px;
    }
  </style>
</head>
<body>
  <h2>ESP32 DHT Server</h2>
  <p>
    <i class="fas fa-thermometer-half" style="color:#059e8a;"></i> 
    <span class="dht-labels">Temperature</span> 
    <span id="temperature">%TEMPERATURE%</span>
    <sup class="units">&deg;C</sup>
  </p>
  <p>
    <i class="fas fa-tint" style="color:#00add6;"></i> 
    <span class="dht-labels">Humidity</span>
    <span id="humidity">%HUMIDITY%</span>
    <sup class="units">&percnt;</sup>
  </p>
</body>
<script>
setInterval(function ( ) {
  var xhttp = new XMLHttpRequest();
  xhttp.onreadystatechange = function() {
    if (this.readyState == 4 && this.status == 200) {
      document.getElementById("temperature").innerHTML = this.responseText;
    }
  };
  xhttp.open("GET", "/temperature", true);
  xhttp.send();
}, 10000 ) ;

setInterval(function ( ) {
  var xhttp = new XMLHttpRequest();
  xhttp.onreadystatechange = function() {
    if (this.readyState == 4 && this.status == 200) {
      document.getElementById("humidity").innerHTML = this.responseText;
    }
  };
  xhttp.open("GET", "/humidity", true);
  xhttp.send();
}, 10000 ) ;
</script>
</html>)rawliteral";

// Replaces placeholder with DHT values
String processor(const String& var){
  //Serial.println(var);
  if(var == "TEMPERATURE"){
    return readDHTTemperature();
  }
  else if(var == "HUMIDITY"){
    return readDHTHumidity();
  }
  return String();
}

void setup(){
  // Serial port for debugging purposes
  Serial.begin(115200);

  dht.begin();
  
  // Connect to Wi-Fi
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.println("Connecting to WiFi..");
  }

  // Print ESP32 Local IP Address
  Serial.println(WiFi.localIP());

  // Route for root / web page
  server.on("/", HTTP_GET, [](AsyncWebServerRequest *request){
    request->send_P(200, "text/html", index_html, processor);
  });
  server.on("/temperature", HTTP_GET, [](AsyncWebServerRequest *request){
    request->send_P(200, "text/plain", readDHTTemperature().c_str());
  });
  server.on("/humidity", HTTP_GET, [](AsyncWebServerRequest *request){
    request->send_P(200, "text/plain", readDHTHumidity().c_str());
  });

  // Start server
  server.begin();
}
 
void loop(){
  
}

```
## 실습 결과 2

![KakaoTalk_20230610_210320504](https://github.com/Seonggyu0806/Smart-Device-Practice/assets/100738632/bf073dfd-3ab4-4921-b9db-605af58fff12)


### 실습을 통해 알게 된 점

 * 웹 서버의 정확한 정의를 알게 되었다.
 * 데이터 처리 모델의 방식인 동기 방식과 비동기 방식에  장단점과 차이점을 알았다.
 * ESP32에서 작동 WIFI 모드로는 STATION모드와 APMODE모드의 차이점을 알게 되었다.




