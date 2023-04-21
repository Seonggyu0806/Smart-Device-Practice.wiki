# 스마트 디바이스 실습 2주차

## 1. 아두이노 IDE 설치

https://www.arduino.cc/en/software
위에 링크에 접속하여 Arduino IDE 설치 가능

## 2.URL 추가  
![223050090-c122f353-8abe-4ee9-aaf8-4635e95a79b1](https://user-images.githubusercontent.com/100738632/224299002-b569a0f9-8d9d-4172-b5c2-d6cbb4bf8105.png)
위 사진 URL 입력
 https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_dev_index.json

## 3. 툴>보드>보드매니저 클릭
![223050098-b0c9a4f6-189d-4c3d-ae66-1dc9ddc318a5](https://user-images.githubusercontent.com/100738632/224298650-6eba23e6-7497-4fb1-afe9-980c73327f15.png)

## 4. esp32 검색후 설치

## 5. esp32 종류 확인 
![image](https://user-images.githubusercontent.com/100738632/224299528-06f3ad69-aeba-4292-8952-781affa4feef.png)

# 작성자는 6번 에서 문제가 생겼었음

## 6.포트 연결 

![image](https://user-images.githubusercontent.com/100738632/224299784-24c64bd5-5406-4859-8c6c-686b94996a16.png)
### 여기서 포트연결을 추가할려면 CP210x USB to UART Bridge VCP Drivers 포트를 설치후 해결을 하였다. 설치하지 않을 시 내부 LED 점멸을 업로드 시 에러가 발생함

## 7. 코드 입력
![image](https://user-images.githubusercontent.com/100738632/224300181-5e4fad9c-72ec-4504-8d90-8137f6695ac3.png)



## 코드

```arduino

int LED_BUILTIN = 2; // 내부LED에 해당하는 핀번호

void setup() {

  pinMode(LED_BUILTIN, OUTPUT);// LED 핀을 출력 모드로 설정
}

void loop() {
  digitalWrite(LED_BUILTIN, HIGH); // LED 켜기
  delay(500); // 0.5초 대기                    
  digitalWrite(LED_BUILTIN, LOW);//LED 끄기  
  delay(500);//0.5초 대기                     
}
```


## 성공영상
https://user-images.githubusercontent.com/100738632/224249067-d4b625dd-3eae-4c4f-8465-b228064dafc4.mp4

