# 1. 전기 전자 이론
## (1) 전류, 전압, 저항의 개념
### 전류(Current, I)
전류란 전하(전기를 띠는 입자)의 흐름이고, 이는 전선과 같은 도체를 통해 흐르는 전하의 양을 의미한다. 전류는 양극(+)에서 음극(-)으로 흐른다고 정의되어 있지만, 실제로 전류의 근원인 **전자**는 음극에서 양극으로 흐른다. 이는 과학자들이 최초로 전류의 방향을 정의할 때 전자의 존재를 모른채로 양극에서 음극으로 흐를꺼라 착각하고, 이를 기준으로 공식을 이미 새워두었기에 그대로 두었던 것이다. 전류는 기호 I로 표기하고, 단위는 암페어(A)이다. 

### 전압(Voltage, V)
전압이란 전위차(전기적인 위치의 차이)를 의미하고, 전하를 밀어주는 힘이다. 전압이 있어야 전류가 흐를 수 있고, 전압이 강할수록 전류가 강해진다. 전압은 기호 V로 표기하고, 단위는 역시 볼트(V)이다.

### 저항(Resistance, R)
저항이란 전류의 흐름을 방해하는 정도이다. 저항이 강할수록 전류가 적게 흐른다. 저항은 기호 R로 표기하고, 단위는 옴(Ω)이다.

<img width="580" height="325" alt="image" src="https://github.com/user-attachments/assets/ce710050-45d2-4e16-aac4-09ed77503b8a" />

* 전류, 전압, 저항의 개념은 물의 흐름에 비유하면 이해하기 편해진다.

## (2) 옴의 법칙(Ohm's law)

<img width="600" height="314" alt="image" src="https://github.com/user-attachments/assets/82d6af7c-7e0b-4c31-9bed-bde89273f685" />

**전기 회로에서 전류, 전압, 저항의 관계는 옴의 법칙으로 표현된다.**
* 전압은 전류와 저항의 곱이다. 전류가 증가하면 전압도 같이 증가한다. (V = I*R)
* 전류는 전압과 비례하고 저항과 반비례한다. 저항이 증가하면 전류도 같이 감소한다. (I = V/R)
* 저항은 전압과 비례하고 전류과 반비례한다. 저항이 증가하면 전압도 같이 증가한다. (R = V/I)

## (3) 직류와 교류의 개념

<img width="702" height="249" alt="image" src="https://github.com/user-attachments/assets/79bd0df5-837c-491f-abf2-f966dc5e62e8" />

### 직류(Direct Current, DC)

* 직류:

    * 한쪽 방향으로만 흐르는 전류의 형태로, 전류의 방향이 변하지 않는다.
    * 전압의 크기와 방향이 변하지 않는다.
    * 건전지 및 배터리, 태양광 패널 등에 이용된다.

### 교류(Alternating Current, AC)

* 교류:

    * 흐르는 방향이 주기적으로 바뀌는 전류의 형태이다.
    * 교류 전류는 방향이 계속 바뀌므로 (+) 단자의 (-) 단자를 구분하지 않는다.
    * 가정에서 흔히 사용하는 전기가 교류이다. (단상 220V 60Hz)

## (4) 직류와 교류의 장단점
### 직류
* 장점:
    * 전압과 전류가 일정하여 안정적으로 전원을 제공한다. 이에따라 전자 제품이 쉽게 손상되지 않는다.
    * 직류 회로는 교류 회로보다 간단하여 쉽게 설계하고 유지보수할 수 있다.
* 단점:
    * 장거리 송전 시 전력 손실이 커서 비효율적이다.
    * 직류 전압은 변압기로 쉽게 변압을 할 수 없어서 전력 변환 장치가 필요하다.

### 교류
* 장점:
    * 장거리 전송 시 전력 손실이 적어 효율적이다. 이에 따라 발전소에서 생산된 전기가 주로 교류 전류로 전송된다.
    * 변압기를 이용하여 전압을 쉽게 전환할 수 있다.
    * 직류에 비해 생산 비용이 저렴하다.
* 단점:
    * 강한 전자파가 발생할 수 있다.
    * 교류 회로는 직류 회로보다 복잡하여 설계와 유지보수가 어렵다.

# 2. 실습 부품

* 실습에 사용할 부품들

### GPIO (General Purpose Input/Output) PIN MAP

<img width="716" height="440" alt="image" src="https://github.com/user-attachments/assets/1dc7f9e8-3f7c-49fe-ae9b-f98c51c817ef" />

* GPIO는 Raspberry Pi의 핵심 기능으로 범용 입출력을 의미한다. 다양한 전자 장치와의 상호작용을 가능하게 한다.
* GPIO 핀은 디지털 출력으로 많이 사용된다.
* GPIO 핀은 주로 Python의 RPi.GPIO 라이브러리를 사용해 제어한다.
* 파이썬 이외에도 C/C++, Scratch, Node.js 등 다양한 언어로 제어할 수 있다.

### 브레드 보드와 기타 부품들

<img width="604" height="511" alt="image" src="https://github.com/user-attachments/assets/99fe0100-c156-4694-984c-b464ac65192c" />

* 브레드 보드와 LED, 저항 등이 있다.


# 3. 실습
## LED 실습 1: GPIO 라이브러리 사용
* 실습 전: 파이썬3 최신 버전이 설치되어있는지 확인한다.

<img width="610" height="434" alt="image" src="https://github.com/user-attachments/assets/494cc6c8-bc23-4699-944a-eb5a46cc0fa4" />


* 아래 이미지에 Thonny를 이용한다.

<img width="491" height="410" alt="image" src="https://github.com/user-attachments/assets/5a7d300f-d2fa-4185-ae16-b52a6cf0dcdd" />

* 연결 구조

<img width="414" height="319" alt="image" src="https://github.com/user-attachments/assets/05b8d6a4-849e-41b6-871f-3f0d81b3e235" />


![KakaoTalk_20250928_220627296](https://github.com/user-attachments/assets/f5e121bd-15f6-4c3a-a027-97b46be1fbe3)


> 사용한 코드
```
from gpiozero import LED

led = LED(12)

while True:
   number_input = int(input("Enter 0 or 1: "))
   if number_input == 1:
       led.on()
       print('P1 on -> led1 on')
   elif number_input == 0:
       led.off()
       print('P1 off -> led1 off')
```

<img width="1044" height="670" alt="image" src="https://github.com/user-attachments/assets/c047713b-2fa0-413a-af13-708a3d1fbae7" />


### 실습 결과

https://github.com/user-attachments/assets/0db263bf-ab85-49b0-97d5-8dca15e27626

* LED 불빛이 출력 되긴 했으나 약하게 출력 되었다.

## LED 실습 2: Pull-up 저항 예시

* 연결 구조

<img width="453" height="615" alt="image" src="https://github.com/user-attachments/assets/52db5eec-dfba-4429-b06d-82dcfa43d0ad" />

![KakaoTalk_20250928_231421254](https://github.com/user-attachments/assets/28103ba3-30c7-45ba-905a-8c2f3a5e938a)


> 사용한 코드
```
from gpiozero import LED
from gpiozero import Button
from time import sleep

led = LED(21)
switch = Button(20)
pullup = LED(16)

while True:
    pullup.on()
    sleep(0.5)
    
    if switch.is_pressed:
        led.on()
        print("switch: on")
    else:
        led.off()
        print("switch: off")
```

<img width="1051" height="817" alt="image" src="https://github.com/user-attachments/assets/afe013b5-9fee-4962-a21c-c46d49756448" />


### 실습 결과

https://github.com/user-attachments/assets/ab559843-21c7-4567-8f8e-0501cfdf2284



## LED 실습 3: Pull-down 저항 예시

* 연결 구조

<img width="468" height="632" alt="image" src="https://github.com/user-attachments/assets/10283e4a-004e-45c2-8d9f-1ccd07059622" />


![KakaoTalk_20250928_232917491](https://github.com/user-attachments/assets/bb62c831-266e-4fe1-9672-08d8e506ed09)


> 사용한 코드
```
from gpiozero import LED 
from gpiozero import Button
from time import sleep

led = LED(21) 
switch = Button(20) 
pulldown = LED(16) 

while True:
    pulldown.off()
    sleep(0.5)

    if switch.is_pressed:
        led.off()
        print("switch : off")
    else:
        led.on()
        print("switch : on")
```

<img width="1041" height="815" alt="image" src="https://github.com/user-attachments/assets/b07716e1-e9c6-4043-a5e2-75b873cf2623" />


### 실습 결과

https://github.com/user-attachments/assets/dc5bb899-3ab0-4d66-ae03-4cb3177a75cc



## DHT11 실습

* DHT11 디지털 온습도 센서를 이용하는 실습

### 연결 구조

![KakaoTalk_20250928_234913615](https://github.com/user-attachments/assets/9d897119-dba8-440b-b4f7-2cf67b8becc4)

* 온습도 센서 VCC : 1번 핀 (3.3v) - 3.3v 전압 핀
* 온습도 센서 GND : 6번 핀 (Ground) - ground
* 온습도 센서 DAT : GPIO 4 (7번핀)


### 실습 과정

1. 'sudo apt-get update' 와 'sudo apt-get upgrade'로 운영체제 업그레이드

<img width="595" height="209" alt="image" src="https://github.com/user-attachments/assets/d38e90fa-ef79-4cc8-a0b9-77876d0eaf17" />

2. 'git clone https://github.com/adafruit/Adafruit_Python_DHT.git'으로 라이브러리 설치

```
git clone https://github.com/adafruit/Adafruit_Python_DHT.git
```

<img width="650" height="99" alt="image" src="https://github.com/user-attachments/assets/d9eece20-738a-4979-982e-0a176855ad92" />

3. 'ls' 입력 후 'cd Adafruit_Python_DHT' 입력

<img width="332" height="43" alt="image" src="https://github.com/user-attachments/assets/c6694656-486b-4b1b-ab8a-6600840f7197" />

4. 'sudo python setup.py install' 명령어 실행. 명령어 실행이 안될 경우 'sudo python setup.py install --force-pi'로 실행

<img width="725" height="159" alt="image" src="https://github.com/user-attachments/assets/8971174a-a002-4573-9945-5bad439b2b01" />

5. 홈으로 이동해서 'sudo apt-get install -y libgpiod-dev' 명령어로 libgpiod 설치

<img width="596" height="302" alt="image" src="https://github.com/user-attachments/assets/015634b8-9395-44b4-a3ea-08f5694a953e" />

6. 'git clone https://git.kernel.org/pub/scm/libs/libgpiod/libgpiod.git' 입력하여 libgpiod 소스 코드 다운로드

<img width="597" height="113" alt="image" src="https://github.com/user-attachments/assets/2118aa61-1169-4f39-b692-75183c9aa2a1" />

7. 다음 코드들을 입력
    * cd libgpiod
    * ./autogen.sh
    * ./configure
    * make
    * sudo make install

<img width="589" height="180" alt="image" src="https://github.com/user-attachments/assets/ef560341-df09-49ed-88ac-1c24f126b202" />

8. 'gpiodetect' 입력하여 libgpiod가 제대로 설치되었는지 확인

<img width="537" height="51" alt="image" src="https://github.com/user-attachments/assets/d77280c1-68ef-4cd5-80fa-debbd8324700" />

9. 'python3 -m venv ~/dht11_env' 입력하여 가상 환경 생성

<img width="517" height="40" alt="image" src="https://github.com/user-attachments/assets/263bf398-deec-46e2-84a0-1925f84af279" />

10. 'source ~/dht11_env/bin/activate' 입력하여 가상 환경 활성화

<img width="428" height="42" alt="image" src="https://github.com/user-attachments/assets/99179fb3-74bc-4067-a6d9-591ff52b6f90" />

11. 'pip3 install adafruit-circuitpython-dht' 입력하여 python 가상환경을 사용해서 가상환경 내에서 라이브러리를 다운.

<img width="614" height="302" alt="image" src="https://github.com/user-attachments/assets/38c76d0f-1876-4c95-9c9c-cf6235611eac" />

* 이제 adafruit를 import해서 파이썬에서 dht11 데이터 받기 가능

12. 코드 작성하여 저장

> 입력한 코드
```
import time
import board
import adafruit_dht

dhtDevice = adafruit_dht.DHT11(board.D4)
temperature_c = dhtDevice.temperature        
temperature_f = temperature_c * (9 / 5) + 32    
humidity = dhtDevice.humidity
print("Temp: {:.1f} F / {:.1f} C    Humidity: {}% ".format(temperature_f, temperature_c, humidity))
time.sleep(2.0)
```

<img width="1045" height="597" alt="image" src="https://github.com/user-attachments/assets/7b291780-5201-4f6b-895b-7eef592c04db" />

* 코드를 작성하고 'dht11test.py'라는 이름으로 저장

13. 'python3 dht11test.py' 입력하여 실행

### 오류 발생 및 문제 해결

* 아래와 같은 문제가 발생. Chat GPT를 토대로 문제 해결해보기

<img width="606" height="267" alt="image" src="https://github.com/user-attachments/assets/59fdf78a-dac7-407b-8386-f677ef1eb7aa" />

<img width="1043" height="813" alt="image" src="https://github.com/user-attachments/assets/4e869042-ee6c-4add-83eb-f46085a8a058" />


1. 가상 환경 비활성화 된 상태에서 'sudo apt install python3-rpi.gpio' 입력하여 설치

<img width="601" height="525" alt="image" src="https://github.com/user-attachments/assets/200fc4fd-ab65-4b14-9084-4cdde8db9394" />

2. `python3 -c "import RPi.GPIO as GPIO; print('RPi.GPIO OK')"` 입력하여 제대로 설치가 되었는지 확인

<img width="599" height="34" alt="image" src="https://github.com/user-attachments/assets/357a914e-bd2a-4de6-8171-8774782a4413" />

3. 가상 환경이 활성화 된 상태에서 'pip install adafruit-blinka adafruit-circuitpython-dht' 입력하여 설치

<img width="642" height="383" alt="image" src="https://github.com/user-attachments/assets/70dfdc0a-d88c-4146-b8c8-efec42ab9919" />

4. (가상 환경이 활성화 된 상태에서) 'pip install RPi.GPIO' 입력하여 설치

<img width="610" height="253" alt="image" src="https://github.com/user-attachments/assets/1c4459d0-557e-4de4-96cf-f6738bd0f6a2" />

5. (가상 환경에서) 'sudo apt install libgpiod3 python3-libgpiod -y' 입력하여 설치

<img width="602" height="147" alt="image" src="https://github.com/user-attachments/assets/b5082af5-15ed-41e3-b4de-025c7f7bc803" />

6. 'sudo ln -s /usr/lib/arm-linux-gnueabihf/libgpiod.so.3 /usr/lib/arm-linux-gnueabihf/libgpiod.so.2' 입력하여 libgpiod3을 libgpiod2로 심볼릭 링크 만들어주기

<img width="601" height="52" alt="image" src="https://github.com/user-attachments/assets/eb49cedb-86d3-419c-bd5e-74c5604383b7" />

7. (가상 환경에서) 'sudo apt install -y libgpiod-dev gpiod' 입력

<img width="605" height="146" alt="image" src="https://github.com/user-attachments/assets/f49b4c60-1024-48d4-9349-a0c1274575e6" />

8. 이어서 'pip install --upgrade adafruit-blinka' 입력하여 Adafruit Blinka 관련 패키지 재설치 / 업데이트

<img width="601" height="633" alt="image" src="https://github.com/user-attachments/assets/3f134f7d-e4fb-4279-a83b-823ddaf0589d" />

### (문제 해결 과정) Thonny 에디터에서 가상 환경 선택하기

1. Thonny에서 상단에 'Run'을 클릭 후 'Configure interpreter...' 클릭

<img width="1065" height="839" alt="image" src="https://github.com/user-attachments/assets/9ff0e64c-02bc-4157-8d5e-5655bacaab26" />

<img width="1066" height="838" alt="image" src="https://github.com/user-attachments/assets/0141bc7a-2066-492a-8ec4-703327ff36e9" />

2. Interpreter 탭에서 '...'으로 되어 있는 버튼 클릭하여 탐색기 창을 열기

<img width="629" height="533" alt="image" src="https://github.com/user-attachments/assets/24af0edc-5758-410a-a227-bfdd993df991" />

3. 탐색기 창에서 'dht11_env' 클릭하여 들어가고, 'bin' 클릭 후 'python3' 클릭한 후 OK 버튼 누르기

<img width="1216" height="934" alt="image" src="https://github.com/user-attachments/assets/7dc1a32b-56d7-482d-ab81-3a1483da2b78" />

<img width="1216" height="931" alt="image" src="https://github.com/user-attachments/assets/a5d190ee-f408-4109-a869-9c098ee46d7c" />

<img width="1212" height="926" alt="image" src="https://github.com/user-attachments/assets/6d81af93-e690-4400-ad7f-251526c04afc" />

<img width="630" height="530" alt="image" src="https://github.com/user-attachments/assets/714150f9-710a-4b46-90cd-6793672e68e0" />

4. OK를 누르면 Thonny 에디터창의 우측 아래에 경로가 바뀌어 있음.

<img width="1066" height="844" alt="image" src="https://github.com/user-attachments/assets/c5b1cc45-7de6-4c56-b02b-5f49fcc08546" />

* 이후에도 오류가 떠서 계속 진행하다가 막혔다.















