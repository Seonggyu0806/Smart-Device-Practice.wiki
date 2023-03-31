# 스마트 디바이스 실습 5주차


## 1. ESP32 핀맵 사진
![KakaoTalk_20230317_164253668](https://user-images.githubusercontent.com/100738632/227123341-b7bbe19a-aac2-496c-a839-8ea2a859a0d4.jpg)

ESP32 선 연결 할 때 참고 할 수 있습니다.

## 2.DHT11 출력

2-1. esp32 LED  선연결

![KakaoTalk_20230331_155146368](https://user-images.githubusercontent.com/100738632/229045285-7dcde8ec-9c05-4edd-82d7-e263d9f551e7.jpg)

2-2. 라이브러리에서 DHT 설치
![image](https://user-images.githubusercontent.com/100738632/229045556-88d6af1c-182f-4abd-ab56-a9d2086bdeef.png)

2-3. 코드 입력
![image](https://user-images.githubusercontent.com/100738632/229045680-122e6930-a34c-478b-84a5-541ce8485d9d.png)

```arduino

#include "DHT.h"
#define DHTPIN 13
#define DHTTYPE DHT11
DHT dht(DHTPIN, DHTTYPE);

void setup(){
  Serial.begin(9600);
  dht.begin();
}

void loop(){
  Serial.print(F("Hum: "));
  Serial.print(dht.readHumidity());
  Serial.print(F(" % "));
  Serial.print(F("Temp: "));
  Serial.print(dht.readTemperature());
  Serial.println(F(" *C "));
  delay(2000);
}

```

2-4 DHT 시리얼 모니터 및 시리얼 플로터 확인

시리얼 모니터 
![image](https://user-images.githubusercontent.com/100738632/229046017-9952df37-2e8c-4a25-8986-ad1c6a5d38d8.png)

시리얼 플로터(아래와 같이 코드 변경)

1)hum
![image](https://user-images.githubusercontent.com/100738632/229047461-906b01ab-b1dd-45ea-be6e-0dc430ad694a.png)

![image](https://user-images.githubusercontent.com/100738632/229047894-fc675ec1-9f01-4232-bd91-5389b3b7a357.png)

2)tem

![image](https://user-images.githubusercontent.com/100738632/229048393-1aa3d91f-f247-4e9b-adc9-58b98083507f.png)


![image](https://user-images.githubusercontent.com/100738632/229048343-18262691-1282-4046-ad3c-8ff2422e0ffe.png)




## 3.LCD "Hello World" 출력

3-1. esp32 연결 선 연결 사진
![KakaoTalk_20230331_152758296](https://user-images.githubusercontent.com/100738632/229040929-62618b4c-c769-45ca-81da-17853f059142.jpg)

3-2 라이브러리 LiquidCrystal_i2c 설치

![image](https://user-images.githubusercontent.com/100738632/229042295-15cd11e8-ab43-4632-9c2f-63349be12ca5.png)


3-3. 코드 입력

![image](https://user-images.githubusercontent.com/100738632/229041308-c973e057-590d-475b-89a1-5386ee246aae.png)

## 코드

```arduino
#include <LiquidCrystal_I2C.h>

int lcdColumns = 16;
int lcdRows =2;

LiquidCrystal_I2C lcd(0x27, lcdColumns,lcdRows);

void setup(){
  lcd.init();
  lcd.backlight();
}

void loop(){
  lcd.setCursor(0,0);
  lcd.print("Hello , World!");
  delay(1000);
  lcd.clear();
  lcd.setCursor(0,1);
  lcd.print("Hello, World!");
  delay(1000);
  lcd.clear();
}


```


3-4. Hello, World 출력영상

https://user-images.githubusercontent.com/100738632/229041540-98fcffd3-b987-4164-a63c-2190c85e282a.mp4

### 4. LCD 온습도 출력

![image](https://user-images.githubusercontent.com/100738632/229049805-761f8555-76f3-4610-bebc-d4c3342bcb03.png)
![image](https://user-images.githubusercontent.com/100738632/229049860-8cf4bc22-3a13-4cf2-a0ec-5ca4cfd8783e.png)


```arduino
#include "DHT.h"
#define DHTPIN 13
#define DHTTYPE DHT11
DHT dht(DHTPIN, DHTTYPE);

#include <LiquidCrystal_I2C.h>
#include <Wire.h>
unsigned long delayTime;

int lcdColumns = 16;
int lcdRows = 2;
LiquidCrystal_I2C lcd(0x27, lcdColumns, lcdRows);

void setup() {
  Serial.begin(9600);
  lcd.init();
  lcd.backlight();
  dht.begin();
}

void loop() {
  delay(1000);
  printValues();
}

void printValues() {
  lcd.setCursor(0,0);
  lcd.print(F("Hum: "));
  lcd.print(dht.readHumidity());
  lcd.print(F(" % "));
  lcd.setCursor(0, 1);
  lcd.print(F("Temp: "));
lcd.print(dht.readTemperature());
lcd.print(F(" *C "));
delay(2000);
lcd.clear();
}
```

실험 영상


https://user-images.githubusercontent.com/100738632/229050089-27e102ec-a62c-4a68-ae60-c63eebacafb4.mp4



