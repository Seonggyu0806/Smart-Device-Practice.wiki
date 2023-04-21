# ESP32 DHT11 과 LCD

### 1.DHT11-온습도 센서

![image](https://user-images.githubusercontent.com/100738632/233615180-762504fc-fb8c-4e9c-b209-a830b05febfc.png)

### 온습도 센서: 
정전식 습도 센서와 써미스트를 사용하여 대기온도를 측정하고 측정값을 디지털 센서 신호로 출력한다. 정전식 습도 센서는 습도에 따라 저항 값이 변하며, 써미스트는 온도에 따라 저항값이 변하는 소자입니다.

### 1-1. LCD
![image](https://user-images.githubusercontent.com/100738632/233616652-262b0ce8-3409-4d86-8ff2-b1bdf6c648bf.png)

### LCD
는 액정 디스플레이 또는 액정 표시장치를 의미하며 뒷면에 빛을 내는 백라이트(backlight)를 배치하고 앞면에 액정을 두어 전기신호에 따라 빛을 차단하거나 통과시키는 방식으로 문자나 숫자 등을 표시하는 장치입니다.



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

실습을 하며 온습도 센서를 통해 실생활에 도움되는 사례

수분량에 따라 색상이 변하는 화분
![image](https://user-images.githubusercontent.com/100738632/233617216-011c0f1d-d153-4e33-b297-b5d8b102b0c3.png)

[이미지 출처: [www.ideegreen.it](http://www.ideegreen.it/)]

아두이노를 활용하여 수분량을 측정하고, 실내 온도 및 습도를 디스플레이할 수 있는 디자인입니다. 
수분량에 따라서 빛의 밝기를 변화시켜서 적절한 타이밍에 식물의 생육에 필요한 영양분 및 수분을 공급할 수 있으며, 감성조명이라는 테마를 통해서 분위기도 연출할 수 있습니다.



### 오늘 강의를 듣고 학습한 내용

° DHT11-온습도 센서에 대해 학습하였고, 어떤 원리로 온습도가 측정되는지 알 수 있었다.

° LCD에 개념과 원리를 알게 되었다.

### 실습과 활용사례를 보며 느낀점 

° 우리는 실생활에 온습도에 영향을 많이 받는다. 그리하여 우리는 온습도 센서를 이용하여 다양한 것을 개발하고 실용적으로 활용할 수 있을 것 이기에 임베디드 시스템에 온습도 센서가 많이 사용될 것 같기에 학습해야겠다 생각했다.

