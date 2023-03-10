스마트디바이스 실습을 하였다. 

2주차에는 내부 LED를 제어하는 코드를 사용하였다.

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
콘솔창에서 에러가 이렇게 생겼다.
Sketch uses 219061 bytes (16%) of program storage space. Maximum is 1310720 bytes.
Global variables use 16088 bytes (4%) of dynamic memory, leaving 311592 bytes for local variables. Maximum is 327680 bytes.
esptool.py v3.3
Serial port COM4
Connecting...Traceback (most recent call last):
  File "esptool.py", line 5387, in <module>
  File "esptool.py", line 5380, in _main
  File "esptool.py", line 4687, in main
  File "esptool.py", line 115, in get_default_connected_device
  File "esptool.py", line 664, in connect
  File "esptool.py", line 629, in _connect_attempt
  File "esptool.py", line 519, in sync
  File "esptool.py", line 458, in command
  File "esptool.py", line 421, in write
  File "serial\serialwin32.py", line 325, in write
serial.serialutil.SerialTimeoutException: Write timeout
[2092] Failed to execute script 'esptool' due to unhandled exception!

Failed uploading: uploading error: exit status 1

문제를 해결하기 위해 chat GPT를 이용하여 문제를 해결하며 문제를 해결하였다. 그 문제는 포트를 설치하여야 했다.
CP210x USB to UART Bridge VCP Drivers를 설치 후 에러를 해결하여 내부 LED 제어를 성공하였다