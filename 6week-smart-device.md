# 스마트 디바이스 실습 6주차


## 1. ESP32 핀맵 사진
![KakaoTalk_20230317_164253668](https://user-images.githubusercontent.com/100738632/227123341-b7bbe19a-aac2-496c-a839-8ea2a859a0d4.jpg)

ESP32 선 연결 할 때 참고 할 수 있습니다.

## 2. LCD 주소 확인하기

2-1. 처음 작성자는 오류가 발생하였음
![image](https://user-images.githubusercontent.com/100738632/230555713-4143b222-4845-4434-85d5-eb24c349f19c.png)

2-1-1 코드 

```
arduino

#include <Wire.h>
 
void setup() {
  Wire.begin();
  Serial.begin(115200);
  Serial.println("\nI2C Scanner");
}
 
void loop() {
  byte error, address;
  int nDevices;
  Serial.println("Scanning...");
  nDevices = 0;
  for(address = 1; address < 127; address++ ) {
    Wire.beginTransmission(address);
    error = Wire.endTransmission();
    if (error == 0) {
      Serial.print("I2C device found at address 0x");
      if (address<16) {
        Serial.print("0");
      }
      Serial.println(address,HEX);
      nDevices++;
    }
    else if (error==4) {
      Serial.print("Unknow error at address 0x");
      if (address<16) {
        Serial.print("0");
      }
      Serial.println(address,HEX);
    }    
  }
  if (nDevices == 0) {
    Serial.println("No I2C devices found\n");
  }
  else {
    Serial.println("done\n");
  }
  delay(5000);

```

아두이노 IDE에 코드 작성후 업로드 하여 시리얼 모니터를 확인했을 때 글씨가 깨지는 오류가 발생

2-1-2 글씨 깨짐 
![image](https://user-images.githubusercontent.com/100738632/230556335-35b5e43a-03bd-45e5-a67a-6e4d7d2f98f3.png)


2-1-3 그 후 chat GPT를 이용해 오류 해결

![image](https://user-images.githubusercontent.com/100738632/230556474-d77fe53d-0781-494a-a98b-09f298a45361.png)

작성자는 송신속도가 시리얼 모니터 송신속도와 다르기 때문에 글씨 깨짐에 오류가 발생하였음

2-2 정상적 작동하는 코드

```
arduino
 
#include <Wire.h>
 
void setup() {
  Wire.begin();
  Serial.begin(9600);
  Serial.println("\nI2C Scanner");
}
 
void loop() {
  byte error, address;
  int nDevices;
  Serial.println("Scanning...");
  nDevices = 0;
  for(address = 1; address < 127; address++ ) {
    Wire.beginTransmission(address);
    error = Wire.endTransmission();
    if (error == 0) {
      Serial.print("I2C device found at address 0x");
      if (address<16) {
        Serial.print("0");
      }
      Serial.println(address,HEX);
      nDevices++;
    }
    else if (error==4) {
      Serial.print("Unknow error at address 0x");
      if (address<16) {
        Serial.print("0");
      }
      Serial.println(address,HEX);
    }    
  }
  if (nDevices == 0) {
    Serial.println("No I2C devices found\n");
  }
  else {
    Serial.println("done\n");
  }
  delay(5000);          
}
```

2-2-1 정상적으로 작동하여 주소 확인 
![image](https://user-images.githubusercontent.com/100738632/230557128-b99cc8a8-152d-48bf-97aa-5c7a1dc8eba9.png)




## 3.LCD "Hello World" 위 아래 출력

3-1. esp32와 LCE 선 연결 사진
![KakaoTalk_20230407_150425617](https://user-images.githubusercontent.com/100738632/230551387-eb866846-a529-4d14-a461-f55e3824ca3e.jpg)

3-2. 코드 입력

![image](https://user-images.githubusercontent.com/100738632/230551634-14827b72-9a85-4b26-b3ca-97fccfc25988.png)


## 코드

```arduino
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


3-3. Hello, World 출력영상

https://user-images.githubusercontent.com/100738632/230551812-1bbaadf9-f866-4a00-a7c3-1c9815af9879.mp4