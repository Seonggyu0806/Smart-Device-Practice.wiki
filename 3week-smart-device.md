# 스마트 디바이스 실습 3주차

## 1. ESP32가 무엇이냐?
ESP32는 Espressif Systems에서 개발한 Wi-Fi 및 블루투스 모듈입니다. ESP32 모듈은 소형 컴퓨터 보드로, Wi-Fi 및 블루투스 기능을 갖춘 무선 통신 기술을 지원합니다. 또한, ESP32 모듈은 저전력 모드에서도 작동이 가능하며, 다양한 주변기기를 연결할 수 있는 GPIO 핀과 시리얼 통신을 지원합니다. 이러한 ESP32 모듈은 IoT(Internet of Things) 응용 분야에서 매우 인기가 있으며, 다양한 프로젝트에서 사용됩니다.

## 2. ESP32 핀맵 사진
![KakaoTalk_20230317_164253668](https://user-images.githubusercontent.com/100738632/227123341-b7bbe19a-aac2-496c-a839-8ea2a859a0d4.jpg)

ESP32 선 연결 할 때 참고 할 수 있습니다.

## 3. ESP 모듈에서 외부 LED를 제어하는 방법

1.ESP32 모듈과 외부 LED를 연결합니다. 보통 LED는 ESP32의 GPIO 핀에 연결됩니다. 예를 들어, LED를 GPIO 22 핀에 연결할 경우, LED의 양쪽 단자 중 하나를 GPIO 22 핀에 연결하고, 다른 단자를 ESP32 모듈의 GND 핀에 연결합니다.

2.Arduino IDE와 같은 개발환경에서 ESP32 모듈의 코드를 작성합니다. 이때, LED를 켜고 끄기 위한 코드를 작성해야 합니다. 아래는 예시 코드입니다.


## 3-1. 코드 입력
![image](https://user-images.githubusercontent.com/100738632/227430498-b052d205-b58f-427e-a045-f999835ac508.png)




## 코드

```arduino

// LED를 연결할 핀 번호를 정의합니다. 이 부분이 중요한 부분이다.
const int ledPin = 22;

void setup() {
  // LED 핀을 출력으로 설정합니다.
  pinMode(ledPin, OUTPUT);
}

void loop() {
  // LED를 켭니다.
  digitalWrite(ledPin, HIGH);
  
  // 1초간 기다립니다.
  delay(1000);
  
  // LED를 끕니다.
  digitalWrite(ledPin, LOW);
  
  // 1초간 기다립니다.
  delay(1000);
}
```

위 코드에서는 GPIO 2 핀에 연결된 LED를 1초간 켜고 끄는 코드를 작성하였습니다.

4.코드를 ESP32 모듈에 업로드하여 LED를 제어합니다. 코드를 업로드한 후, LED가 켜졌다가 꺼졌다가 하는 것을 확인할 수 있습니다.


위와 같이 ESP32 모듈에서 외부 LED를 제어하는 방법을 쉽게 구현할 수 있습니다. 하지만 실제로는 더 복잡한 제어가 필요한 경우가 많으므로, 상황에 따라 코드를 수정하거나 다른 라이브러리를 활용해야 할 수도 있습니다.



## 실험영상


https://user-images.githubusercontent.com/100738632/225844777-b56a0351-23f8-4881-8f44-b945f458490e.mp4


