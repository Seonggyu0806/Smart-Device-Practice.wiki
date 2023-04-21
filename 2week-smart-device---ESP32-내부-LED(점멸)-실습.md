# ESP32 내부 LED(점멸) 실습

## 1.임베디드 시스템이 무엇이냐?

### 임베디드 시스템(Embedded System)
은 특정한 기능을 수행하기 위해 설계된 컴퓨터 시스템입니다. 대부분의 임베디드 시스템은 작고 경량화되어 있으며, 일반적으로 일반적인 컴퓨터와는 다른 운영 체제를 사용합니다. 임베디드 시스템은 제한된 리소스(메모리, 처리 속도, 전력 등)를 가지고 있기 때문에, 일반적인 컴퓨터와는 다르게 하나의 기능에 최적화되어 있습니다. 

### 임베디드 시스템
은 다양한 분야에서 사용됩니다. 예를 들어, 자동차, 가전 제품, 의료 기기, 산업 제어 시스템, 통신 기기 등에서 사용됩니다. 이러한 임베디드 시스템들은 각각의 특수한 요구 사항을 충족시키기 위해 설계되며, 대부분의 경우에는 사용자와 직접적으로 상호작용하지 않습니다.

## 1-1. ESP32 내부 LED는 어떤 구조로 이루어져있나.

### 1. GPIO2 핀에 연결된 내부 LED:
이 LED는 기본적으로 ESP32의 전원 상태를 나타내는 역할을 합니다. 즉, ESP32가 켜져 있으면 이 LED는 항상 켜져 있습니다.

### 2. GPIO4 핀에 연결된 내부 LED:
 이 LED는 사용자가 직접 제어할 수 있는 LED입니다. 따라서 이 LED를 켜고 끄기 위해서는 GPIO4 핀을 사용하여 제어해야 합니다.

이러한 내부 LED를 사용하려면 Arduino IDE와 같은 개발 도구를 사용하여 ESP32를 프로그래밍해야 합니다. 프로그램에서 GPIO2 핀 및 GPIO4 핀을 사용하여 내부 LED를 제어할 수 있습니다. 

## 2. 아두이노 IDE 설치

https://www.arduino.cc/en/software
위에 링크에 접속하여 Arduino IDE 설치 가능

## 3.URL 추가  
![223050090-c122f353-8abe-4ee9-aaf8-4635e95a79b1](https://user-images.githubusercontent.com/100738632/224299002-b569a0f9-8d9d-4172-b5c2-d6cbb4bf8105.png)
위 사진 URL 입력
 https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_dev_index.json

## 4. 툴>보드>보드매니저 클릭
![223050098-b0c9a4f6-189d-4c3d-ae66-1dc9ddc318a5](https://user-images.githubusercontent.com/100738632/224298650-6eba23e6-7497-4fb1-afe9-980c73327f15.png)

## 5. esp32 검색후 설치

## 6. esp32 종류 확인 
![image](https://user-images.githubusercontent.com/100738632/224299528-06f3ad69-aeba-4292-8952-781affa4feef.png)

# 작성자는 7번 에서 문제가 생겼었다. 참고하여 주의하시면 좋겠다.

## 7.포트 연결 

![image](https://user-images.githubusercontent.com/100738632/224299784-24c64bd5-5406-4859-8c6c-686b94996a16.png)
### 여기서 포트연결을 추가할려면 CP210x USB to UART Bridge VCP Drivers 포트를 설치후 해결을 하였다. 설치하지 않을 시 내부 LED 점멸을 업로드 시 에러가 발생함

## 8. 코드 입력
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

### 수업을 하면서 학습한 내용

º임베디드 시스템에 대해 전반적인 개념들을 알게 되었다.

°ESP32에 내부 LED구조가 어떤 구조로 이루어진지 알게되었다.

### 수업을 하면서 느낀점 

º우리가 일상생활을 하면서 접하기 쉬운 자동차, 가전제품에는 임베디드 시스템이 많이 사용되고 있다는 것에 흥미로웠고, 앞으로 임베디드 시스템은 계속 사용량이 늘어날 것 같다고 생각이 든다. 그리하여 임베디드 시스템에대해 더 학습해 나아가야겠다.

