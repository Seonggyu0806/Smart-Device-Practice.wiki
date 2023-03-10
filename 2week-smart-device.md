## 스마트 디바이스 실습 2주차

# 아두이노 IDE 설치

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

에러 발생이 되어 해결하기 위해 
CP210x USB to UART Bridge VCP Drivers 포트를 설치후 해결을 하였다.

## 성공영상
https://user-images.githubusercontent.com/100738632/224249067-d4b625dd-3eae-4c4f-8465-b228064dafc4.mp4

