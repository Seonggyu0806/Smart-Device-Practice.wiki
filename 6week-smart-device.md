# 스마트 디바이스 실습 6주차


## 1. ESP32 핀맵 사진
![KakaoTalk_20230317_164253668](https://user-images.githubusercontent.com/100738632/227123341-b7bbe19a-aac2-496c-a839-8ea2a859a0d4.jpg)

ESP32 선 연결 할 때 참고 할 수 있습니다.

## 2.LCD "Hello World" 위 아래 출력

2-1. esp32와 LCE 선 연결 사진
![KakaoTalk_20230407_150425617](https://user-images.githubusercontent.com/100738632/230551387-eb866846-a529-4d14-a461-f55e3824ca3e.jpg)

2-2. 코드 입력

![image](https://user-images.githubusercontent.com/100738632/230551634-14827b72-9a85-4b26-b3ca-97fccfc25988.png)


## 코드

```arduino
/*********
  Rui Santos
  Complete project details at https://randomnerdtutorials.com  
*********/

#include <LiquidCrystal_I2C.h>

// set the LCD number of columns and rows
int lcdColumns = 16;
int lcdRows = 2;

// set LCD address, number of columns and rows
// if you don't know your display address, run an I2C scanner sketch
LiquidCrystal_I2C lcd(0x27, lcdColumns, lcdRows);  

void setup(){
  // initialize LCD
  lcd.init();
  // turn on LCD backlight                      
  lcd.backlight();
}

void loop(){
  // set cursor to first column, first row
  lcd.setCursor(0, 0);
  // print message
  lcd.print("Hello, World!");
  delay(1000);
  // clears the display to print new message
  lcd.clear();
  // set cursor to first column, second row
  lcd.setCursor(0,1);
  lcd.print("Hello, World!");
  delay(1000);
  lcd.clear(); 
}

```


2-3. Hello, World 출력영상

https://user-images.githubusercontent.com/100738632/230551812-1bbaadf9-f866-4a00-a7c3-1c9815af9879.mp4