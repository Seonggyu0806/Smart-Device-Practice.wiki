# 스마트 디바이스 실습 3주차



## 1. esp32 핀맵 사진
![KakaoTalk_20230317_164253668](https://user-images.githubusercontent.com/100738632/227123341-b7bbe19a-aac2-496c-a839-8ea2a859a0d4.jpg)

esp32 선 연결 할 때 참고 할 수 있습니다.

## 2. 코드 입력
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




## 실험영상


https://user-images.githubusercontent.com/100738632/225844777-b56a0351-23f8-4881-8f44-b945f458490e.mp4


