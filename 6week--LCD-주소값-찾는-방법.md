# LCD 주소값 찾는 방법


## 1. LCD 주소값
![image](https://user-images.githubusercontent.com/100738632/233619623-f306f9af-a67f-4982-8208-49ff6ca30e63.png)
 
모듈 뒷면에 A0, A1, A2 라고 표시된 단자에 점퍼 연결여부에 따라서 주소값이 다른거 같습니다.

![image](https://user-images.githubusercontent.com/100738632/233619697-7f3f4287-e96f-46bb-bd44-5545476ebf9c.png)

칩 모델이 PCF8574T 이고 점퍼는 하나도 연결이 되어 있지 않으니 표에서 첫번째 줄 오른쪽 주소인 "0x27"이 되겠네요. 결론적으로 이 주소를 사용해서 잘 작동하는 걸 확인했으니 맞겠지만 스캐너 결과도 동일한지 확인해 보겠습니다.

이렇게 제품을 확인해서 주소값을 확인할 수 있고, 아래와 같이 IDE를 이용해서 주소값을 알 수도 있다.


## 2. LCD 주소 확인하기

2-1. 오류)시리얼 모니터에 글씨 깨짐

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


### 이번 실습을 통해 알게 된 점

°LCD에 주소 값이 여러가지 종류가 있으며 주소 값을 알아야 LCD를 사용할 수 있어 주소 값을 찾는 법을 배웠다.