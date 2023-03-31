# 스마트 디바이스 실습 5주차


## 1. ESP32 핀맵 사진
![KakaoTalk_20230317_164253668](https://user-images.githubusercontent.com/100738632/227123341-b7bbe19a-aac2-496c-a839-8ea2a859a0d4.jpg)

ESP32 선 연결 할 때 참고 할 수 있습니다.

## 2.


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





