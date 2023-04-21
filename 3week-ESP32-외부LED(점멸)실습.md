# ESP32 외부LED(점멸)실습

## 1. ESP32가 무엇이냐?
### ESP32
는 Espressif Systems에서 개발한 Wi-Fi 및 블루투스 모듈입니다. ESP32 모듈은 소형 컴퓨터 보드로, Wi-Fi 및 블루투스 기능을 갖춘 무선 통신 기술을 지원합니다. 또한, ESP32 모듈은 저전력 모드에서도 작동이 가능하며, 다양한 주변기기를 연결할 수 있는 GPIO 핀과 시리얼 통신을 지원합니다. 이러한 ESP32 모듈은 IoT(Internet of Things) 응용 분야에서 매우 인기가 있으며, 다양한 프로젝트에서 사용됩니다.

## 2. ESP32 핀맵 사진
![KakaoTalk_20230317_164253668](https://user-images.githubusercontent.com/100738632/227123341-b7bbe19a-aac2-496c-a839-8ea2a859a0d4.jpg)
여기서 핀맵에 GND란?

### GND:
 'Ground'의 약자로, 전기 회로에서 0V(영점)을 의미합니다. 아두이노 보드에서는 GND 핀이 제공되며, 이는 전기 회로에서 0V를 제공하는 핀입니다.

아두이노에서 GND 핀은 전기적으로 중요한 역할을 합니다. 따라서 전원 공급 및 데이터 전송 시에는 이 GND 핀을 잘 활용해야 합니다. 예를 들어, 외부 전원을 사용할 경우 GND 핀이 전원 공급의 음극(ground)으로 사용됩니다.


ESP32 선 연결 할 때 참고 할 수 있습니다.

## 3. 다양한 종류의 외부 LED(ESP32에 연결가능한 LED)

 ### 일반적인 LED:
 가장 일반적인 LED는 단일 색상 LED입니다. 이러한 LED는 ESP32의 GPIO 핀과 연결할 수 있으며, 예를 들어 빨간색, 녹색, 파란색 또는 황색 등의 단일 색상을 가질 수 있습니다.

 ### RGB LED:
 RGB LED는 세 가지 색상 (빨강, 녹색, 파랑)의 LED가 결합된 것으로, ESP32의 GPIO 핀으로 각 색상을 제어할 수 있습니다. RGB LED는 다양한 색상과 효과를 제공하기 때문에 인기가 있습니다.
 
 ### WS2812 LED:

 WS2812 LED는 주로 NeoPixel이라고도 불리며, ESP32와 함께 사용하기 쉬운 스마트 LED입니다. 이러한 LED는 단일 디지털 핀에서 다수의 WS2812 LED를 제어할 수 있습니다. 이러한 LED는 다양한 색상과 효과를 제공하여 LED 매트릭스 및 LED 스트립 등의 응용 프로그램에 많이 사용됩니다.

처음 듣는 LED라 신기해서 이미지를 보니 대략 이런 LED이다.
![image](https://user-images.githubusercontent.com/100738632/233590045-a6ea37cf-75d0-4345-bd9e-e60dcfb717e5.png)


 ### 고출력 LED:

ESP32는 고출력 LED와 함께 사용할 수 있습니다. 이러한 LED는 더 밝은 빛을 제공하고, 장거리에서도 볼 수 있습니다. 고출력 LED는 백열등이나 수은등과 같은 전통적인 조명 장치를 대체하는 데 사용됩니다.

고출력 LED
![image](https://user-images.githubusercontent.com/100738632/233590303-adb01694-ddac-41eb-85b6-a38e24232e2a.png)
![image](https://user-images.githubusercontent.com/100738632/233590354-86b7947c-2f8b-43ee-baba-23321bdae275.png)



## 4. ESP 모듈에서 외부 LED를 제어하는 방법

1.ESP32 모듈과 외부 LED를 연결합니다. 보통 LED는 ESP32의 GPIO 핀에 연결됩니다. 예를 들어, LED를 GPIO 22 핀에 연결할 경우, LED의 양쪽 단자 중 하나를 GPIO 22 핀에 연결하고, 다른 단자를 ESP32 모듈의 GND 핀에 연결합니다.

2.Arduino IDE와 같은 개발환경에서 ESP32 모듈의 코드를 작성합니다. 이때, LED를 켜고 끄기 위한 코드를 작성해야 합니다. 아래는 예시 코드입니다.


## 4-1. 코드 입력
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

## 오늘 수업을 듣고 학습한 내용

° 실습을 하는 ESP32가 무엇인지 알게되었고, 실습을 도울 수 있는 ESP32 핀맵에서 GND에 대한 내용을 자세하게 알게 되었다.
° ESP32에 사용할 수 있는 외부LED에 종류에 대해 학습하였다. 




