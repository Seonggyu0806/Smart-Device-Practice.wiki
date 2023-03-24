# 스마트 디바이스 실습 4주차


## 1. ESP32 핀맵 사진
![KakaoTalk_20230317_164253668](https://user-images.githubusercontent.com/100738632/227123341-b7bbe19a-aac2-496c-a839-8ea2a859a0d4.jpg)

ESP32 선 연결 할 때 참고 할 수 있습니다.

## 2. ESP 모듈에서 외부 LED를 제어하는 방법

1.ESP32 모듈과 외부 LED를 연결합니다. 보통 LED는 ESP32의 GPIO 핀에 연결됩니다. 예를 들어, LED를 GPIO 22 핀에 연결할 경우, LED의 양쪽 단자 중 하나를 GPIO 22 핀에 연결하고, 다른 단자를 ESP32 모듈의 GND 핀에 연결합니다. 다른 LED는 GPIO 14에 연결을 합니다.

2.Arduino IDE와 같은 개발환경에서 ESP32 모듈의 코드를 작성합니다. 이때, LED를 켜고 끄기 위한 코드를 작성해야 합니다. 아래는 예시 코드입니다.


## 3. 코드 입력
![image](https://user-images.githubusercontent.com/100738632/227454192-a06b1cc3-0c63-4cf6-82a2-ab3897ac6745.png)




## 코드

```arduino

const int ledPin1 = 22; // 첫 번째 LED에 연결된 핀 번호
const int ledPin2 = 14; // 두 번째 LED에 연결된 핀 번호

void setup() {
  pinMode(ledPin1, OUTPUT); // 출력으로 설정
  pinMode(ledPin2, OUTPUT); // 출력으로 설정
}

void loop() {
  digitalWrite(ledPin1, HIGH); // 첫 번째 LED 켜기
  digitalWrite(ledPin2, LOW); // 두 번째 LED 끄기
  delay(1000); // 1초 대기
  digitalWrite(ledPin1, LOW); // 첫 번째 LED 끄기
  digitalWrite(ledPin2, HIGH); // 두 번째 LED 켜기
  delay(1000); // 1초 대기
}
```

위 코드에서는 GPIO 2 핀에 연결된 LED를 1초간 켜고 끄는 코드를 작성하였습니다.

4.코드를 ESP32 모듈에 업로드하여 LED를 제어합니다. 코드를 업로드한 후, LED가 켜졌다가 꺼졌다가 하는 것을 확인할 수 있습니다.


위와 같이 ESP32 모듈에서 외부 LED를 제어하는 방법을 쉽게 구현할 수 있습니다. 하지만 실제로는 더 복잡한 제어가 필요한 경우가 많으므로, 상황에 따라 코드를 수정하거나 다른 라이브러리를 활용해야 할 수도 있습니다.

## 4. 오류 해결 

작성자는 외부 LED가 깜빡이지 않고 불이 켜진 상태를 유지하는 오류가 발생하였다. 선을 잘못 연결한 문제 였는데 
![KakaoTalk_20230324_163421817](https://user-images.githubusercontent.com/100738632/227454988-18ee26ef-f1a1-439f-ba74-208133ded048.jpg)
위 사진 처럼 연결을 하면 delay()가 제대로 작동되지 않은 문제가 생긴다.

바로 아래는 오류를 고치고 실험한 영상이다. 


## 실험영상


https://user-images.githubusercontent.com/100738632/227454883-ea12780f-c034-4044-8fb4-47e2594be95d.mp4





