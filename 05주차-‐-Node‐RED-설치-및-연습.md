# 1. Node-RED
## (1) Node-RED란?
Node-RED는 IBM에서 개발한 로우 코드(Low-Code) 프로그래밍 환경으로 주로 사물인터넷(IoT) 장치나 API, 온라인 서비스 등을 연결하는 데 사용되는 시각적 프로그래밍 도구이다. 
## (2) Node-RED의 특징
1. **시각적 프로그래밍**
    1. 노드(Node)블록과 와이어를 드래그로 연결하여 프로그램을 만든다.
    2. 명령어를 입력할 필요 없이 시각적인 흐름을 통해 논리를 구현한다. 
2. **플로우 기반 프로그래밍(Flow-Based Programming)**
    1. 데이터 메시지가 노드를 통해 전달되면서 처리된다.
3. **로우 코드 개발**
    1. 최소한의 코딩으로 복잡한 애플리케이션을 빠르게 개발할 수 있다.
    2. 전문적인 프로그래밍 지식이 없어도 간단한 모니터링 및 제어 대시 보드를 구축할 수 있다.
4. **웹 기반 UI(사용자 인터페이스)**
    1. 웹 브라우저를 통해 개발 환경에 접속하여 언제 어디서든 쉽게 편집하고 수정할 수 있다.
    2. UI를 통해 모바일에서 접근하고 제어할 수 있다.
5. **높은 확장성**
    1. 기본적으로 다양한 노드가 제공되고 이외에도 다른 기능이나 노드가 필요하면 추가로 설치하여 사용할 수 있다. 
    2. 다양한 하드웨어 장치, API, 온라인 서비스를 연결할 수 있다.
6. **Node.js 기반**
    1. 런타임이 Node.js에서 실행된다. 
    2. 클라우드부터 라즈베리파이 같은 경량 하드웨어까지 다양한 환경에서 실행할 수 있다.

# 2. 라즈베리파이에 Node-RED 설치
### 설치 과정

<img width="1312" height="831" alt="image" src="https://github.com/user-attachments/assets/5a9c7611-1251-4466-92f5-3e2fb750e08b" />

<img width="1154" height="698" alt="image" src="https://github.com/user-attachments/assets/b6cd7b13-587a-4943-8145-11f0916ef3be" />

1. Node-RED 사이트(공식 사이트 주소: https://nodered.org/) 접속하여 'Get Started'를 누르고 'On a device' 목록에 있는 'Raspberry Pi' 클릭

<img width="1283" height="660" alt="image" src="https://github.com/user-attachments/assets/738d43bd-d730-49cb-8945-d677757a9fae" />

2. 해당 Node-RED 설치 페이지에서 설치 명령어를 복사(페이지 주소: https://nodered.org/docs/getting-started/raspberrypi)
    * 설치 명령어: ```bash <(curl -sL https://github.com/node-red/linux-installers/releases/latest/download/update-nodejs-and-nodered-deb)```

<img width="610" height="594" alt="image" src="https://github.com/user-attachments/assets/d504620e-e080-4abc-af73-962ec1069cec" />

<img width="611" height="962" alt="image" src="https://github.com/user-attachments/assets/dfd23a7d-79a0-44ff-a11c-86d7cbdd401a" />


3. 복사했던 명령어를 RealVNC Viewer에 접속하여 터미널에 입력(이후에 질문 두 개가 나오는데 둘 다 'y' 입력)

4. (선택 사항) ```sudo systemctl enable nodered.service```를 입력하면 다음 부팅부터 Node-RED가 자동으로 시작됨.

<img width="513" height="433" alt="image" src="https://github.com/user-attachments/assets/d98c6842-1f3c-4c1f-9c97-1fa708ce9b77" />

* Node-RED가 설치된 모습

### Node-RED 시작하기

* Node-RED를 수동으로 시작, 중지, 재시작 시키는 명령어
    * 시작: ```node-red-start```
    * 중지: ```node-red-stop```
    * 재시작: ```node-red-restart```
> * ```node-red-start```를 입력하면 Node-RED가 시작되며 웹 브라우저에 접속할 수 있는 주소를 얻어 Node-RED 편집기 웹 브라우저에 접속할 수 있게 된다.
> * ```node-red-stop```를 입력하면 Node-RED가 중지되며 얻은 주소로 웹 브라우저에 접속할 수 없다.
> * ```node-red-restart```를 입력하면 Node-RED가 다시 시작되며 ```node-red-start```를 입력해서 얻었던 주소로 다시 웹 브라우저에 접속할 수 있다.

1. 라즈베리파이 터미널에 ```node-red-start``` 입력

<img width="608" height="437" alt="image" src="https://github.com/user-attachments/assets/6a5ff99b-2e7c-4686-b791-c9ab6c6da75f" />


2. 입력 시 나오는 주소를 이용하여 웹 페이지 접속

<img width="1720" height="1007" alt="image" src="https://github.com/user-attachments/assets/3762d7e4-0c72-4578-9416-752dfd6aef8c" />

> 웹 페이지에 접속하여 Node-RED 실습을 할 수 있는 상태가 된다.

### 참고

<img width="512" height="373" alt="image" src="https://github.com/user-attachments/assets/e6a1c752-f2df-40c0-84a9-7d4d74c6d31e" />

<img width="611" height="435" alt="image" src="https://github.com/user-attachments/assets/d2b22141-3627-4ff7-8255-0233419c9f54" />

* 라즈베리파이 메뉴에서 설치된 'Node-RED'를 클릭하면 터미널에 ```node-red-start```를 입력하지 않고도 바로 Node-RED를 실행할 수 있다.

### 대시보드 (Dashboard) 설치

1. 우측 상단 메뉴에서 팔레트 관리 클릭

<img width="651" height="638" alt="image" src="https://github.com/user-attachments/assets/383294b7-0d12-4669-89a8-eaa96d6658a8" />

2. 노드 설치 탭에서 'node-red-dashboard' 검색하여 대시보드 노드를 설치

<img width="772" height="740" alt="image" src="https://github.com/user-attachments/assets/7cd57b9e-8d55-4746-b070-cab5b928cecd" />

* 대시보드가 설치된 모습

<img width="174" height="535" alt="image" src="https://github.com/user-attachments/assets/0da6516e-1ffc-4b80-8be1-9731f4a7af0a" />





# 3. Node-RED 기본 실습과 실습 과제

## Node-RED 연습 및 예제

### 1. 기본 실습: Hello World 출력 (Debug Node 활용)

* 본 실습에 들어가기에 앞서 진행하는 기본 연습

1. 팔레트에서 inject 노드, function 노드, debug 노드를 드래그 해서 중앙 편집 영역에 놓기

<img width="1371" height="794" alt="image" src="https://github.com/user-attachments/assets/b3d49877-d5d5-41b8-a356-204b8bf2bee2" />

2. 마우스로 드래그하여 노드들을 연결

<img width="1021" height="379" alt="image" src="https://github.com/user-attachments/assets/aa09a209-95d7-444b-be72-c838573cfbb8" />

3. function 노드를 더블 클릭하여 설정창을 열고 "Hello, World!" 메시지를 출력하는 코드를 입력

<img width="708" height="735" alt="image" src="https://github.com/user-attachments/assets/9502f2e0-9730-485d-bc41-e9f14c78d2c4" />

4. inject 노드의 기본 설정에서 topic 삭제 후 타입을 문자열 string으로 변경
 
<img width="631" height="334" alt="image" src="https://github.com/user-attachments/assets/8ea19b82-080b-402e-9820-68cb439eb71f" />

<img width="631" height="296" alt="image" src="https://github.com/user-attachments/assets/f17ac75c-9caa-4b6f-ae95-09b5cde8de95" />

5. '배포하기' 버튼을 눌러 플로우를 배포

6. inject 노드 왼쪽에 있는 버튼을 눌러 메시지가 디버그 출력되는지 확인

<img width="1718" height="1011" alt="image" src="https://github.com/user-attachments/assets/20fd416c-4158-46b9-a058-1586b5c460b6" />




### 2. 함수 노드 활용: 간단한 데이터 처리

1. 팔레트에서 inject 노드 - function 노드 - debug 노드 연결

<img width="831" height="220" alt="image" src="https://github.com/user-attachments/assets/d5d85056-2cbb-4650-a71d-c538a4b59b88" />

2. Function 노드 설정에서 JavaScript 코드를 작성하여 현재 시간을 읽기 쉬운 형태로 변환

<img width="700" height="470" alt="image" src="https://github.com/user-attachments/assets/083e3a96-d141-4237-bec1-b7eabc8c18d3" />

> 입력한 코드
```
var now = new Date(msg.payload);
msg.payload = "현재 시간: " + now.toLocaleTimeString();
return msg;
```

3. 배포 및 확인

<img width="1515" height="748" alt="image" src="https://github.com/user-attachments/assets/421a858c-9407-41b8-b58c-3f1308b2257e" />



### 3. 대시보드 (Dashboard) 예제: 버튼으로 LED 상태 시뮬레이션

1. button 노드 - change 노드 - ui_text 노드를 연결하여 플로우 구성

<img width="772" height="173" alt="image" src="https://github.com/user-attachments/assets/6e597613-05c9-48d5-8dc2-8940f831b7ed" />

2. change 노드 설정에서 msg.payload의 값에 'LED ON'을 입력

<img width="561" height="795" alt="image" src="https://github.com/user-attachments/assets/8cc6e904-b0d7-4f46-a90d-096b72762a5d" />

3. ui_text 노드의 설정에 들어가서 그룹과 탭 만들고 라벨에 이름 입력
    * 그룹 이름: [LED] Status
    * 탭 이름: LED
    * 라벨: LED Status

<img width="556" height="791" alt="image" src="https://github.com/user-attachments/assets/c6fa3c1e-4861-486e-b440-651c210b8745" />

<img width="557" height="797" alt="image" src="https://github.com/user-attachments/assets/5109f5b2-660f-4632-a409-ff402a607533" />

<img width="556" height="799" alt="image" src="https://github.com/user-attachments/assets/5217a63a-0d38-4e37-9f7c-31543d744e5e" />

<img width="568" height="795" alt="image" src="https://github.com/user-attachments/assets/96acd26a-d2c3-45cb-9953-a6ecc94a82a4" />

4. button 노드도 설정에서 change 노드와 같은 그룹과 탭 지정

<img width="565" height="800" alt="image" src="https://github.com/user-attachments/assets/336880c0-d274-40b4-9254-4541519bd2e9" />

5. 완성된 플로우 배포

<img width="760" height="141" alt="image" src="https://github.com/user-attachments/assets/bd399aa3-b7e7-4c46-9d99-96e5d9545104" />

6. 웹 브라우저에서 주소를 입력하여 대시보드 확인
    * 대시보드 주소: ` http://[라즈베리파이의_IP_주소]:1880/ui `

<img width="1169" height="902" alt="image" src="https://github.com/user-attachments/assets/2a25ae10-2800-4182-ac01-8ff82bfffea1" />

7. 대시보드에서 버튼을 클릭하여 `LED ON` 텍스트가 나타나는 것을 확인

<img width="1163" height="902" alt="image" src="https://github.com/user-attachments/assets/3b866117-6e8d-42a6-9e82-4d6755ec742a" />





## 과제 1: 웹 API를 활용한 실시간 날씨 정보 표시기
* 도시 이름을 입력하면 Node-RED가 외부 날씨 API에서 데이터를 가져와 가공하여 대시 보드에 현재 날씨 상태(온도, 습도)를 출력하는 과제.
* OpenWeatherMap에 회원 가입하여 나의 api key를 받아 와야 함.
* 사용 노드: inject 노드(테스트용), ui_text 노드(또는 ui_template 노드), http request 노드, function 노드
* 날씨는 서울 날씨로 정함.

1. OpenWeatherMap 회원 가입한 후 홈페이지에서 'My API Keys'에 들어가 나의 api key를 받기

<img width="1688" height="815" alt="image" src="https://github.com/user-attachments/assets/d5b9148c-4256-4576-9863-6778ae006c5c" />

2. inject - function - http request - function - ui_text 순서로 노드를 연결

<img width="1087" height="181" alt="image" src="https://github.com/user-attachments/assets/6bf08fbf-1d54-437d-b780-604fda8db6cf" />

<img width="1127" height="198" alt="image" src="https://github.com/user-attachments/assets/a8f1dceb-9207-4c70-ad06-0c0c907a8c20" />

3. '도시 이름' 노드(inject 노드)에 도시 이름으로 Seoul 입력

<img width="617" height="401" alt="image" src="https://github.com/user-attachments/assets/4ecee2d3-5d6d-424b-8467-75979962f429" />

4. 'API URL' 노드(function 노드) 설정('https://openweathermap.org/current'을 통해 URl 만들기)

<img width="696" height="701" alt="image" src="https://github.com/user-attachments/assets/103a7437-a2a7-4b63-97fc-db5b88c54d0c" />

> 입력한 코드
```
const API_KEY = 'MY_API_KEY';   // 사용자의 API 키를 입력

const city = msg.payload;   // 입력 받은 도시 이름 가져오기

// OpenWeatherMap API URL 만들기
// 'units=metric': 섭씨 온도, 'lang=kr': 한국어 설명
msg.url = `https://api.openweathermap.org/data/2.5/weather?q=${city}&appid=${API_KEY}&units=metric&lang=kr`;

return msg;
```
    * 정보를 얻고자 하는 도시는 서울이므로 '${city'}에 'Seoul' 입력, '${API_KEY}'에는 사용자의 API 키 입력.
    * 주의: msg.url에 api url을 입력할 때 따옴표('')가 아닌 백틱(``)을 사용해야 함.

5. '날씨 데이터 호출' 노드(http request 노드) 설정

    <img width="559" height="747" alt="image" src="https://github.com/user-attachments/assets/6a4d4789-019a-4d73-acbf-7726d6ffeb0c" />

    * 'https://api.openweathermap.org/data/2.5/weather?q=${city}&amp;appid=${API_KEY}&amp;units=metric&amp;lang=kr'에 'Seoul'과 'api 키'를 입력
    * 출력 형식은 'JSON 오브젝트'

6. '데이터 추출' 노드(function 노드) 설정

<img width="695" height="764" alt="image" src="https://github.com/user-attachments/assets/797dc608-2696-4e23-9fb5-0626e897bb0a" />

> 입력한 코드
```
const data = msg.payload;

// API 응답에 오류가 있는 경우 대비
if (!data.main) {
    msg.payload = "데이터를 불러올 수 없습니다. 도시 이름을 확인하세요.";
    return msg;
}

msg.payload = `현재 ${data.name}의 날씨: ${data.weather[0].description}, 온도: ${data.main.temp}°C, 습도: ${data.main.humidity}%`;
return msg;
```

7. '날씨 정보' 노드(text 노드) 설정

    * 'Value format'을 '{{msg.payload}}'로 설정

    <img width="539" height="672" alt="image" src="https://github.com/user-attachments/assets/653b7efb-01bf-4a24-a0a9-7605f59df34a" />

    <img width="551" height="742" alt="image" src="https://github.com/user-attachments/assets/2f94e56c-99c8-4988-ac37-343b0d67b2e9" />

    * 이 text 노드의 경우 배포를 하려면 위와 같이 그룹을 지정해줘야 함.

8. 플로우 배포 후에 도시 이름 노드의 버튼을 누르기

<img width="1360" height="666" alt="image" src="https://github.com/user-attachments/assets/59b84355-d044-4493-8526-8b2e7016b11b" />

9. 구글 주소 창에 ['http://<본인의 라즈베리파이 ip>:1880/ui']를 입력하여 웹사이트에 들어가 날씨 정보 확인

### 실행 결과

<img width="1261" height="902" alt="image" src="https://github.com/user-attachments/assets/cc4da3f5-5a1a-471b-a5d7-08ce7d5bcf51" />



## 과제 2: 사용자 지정 타이머 및 카운트다운 알림 시스템
* 목표: 웹 대시보드에서 시간을 설정하고 시작 버튼을 누르면 설정된 시간 후에 알림 메시지가 출력 되는 타이머 시스템을 구현하기. 
* 사용 노드: ui_numeric(시간 입력) 노드, ui_button(타이머 시작) 노드, delay(또는 trigger) 노드, debug 노드, ui_notification(알림 출력) 노드

1. 다음과 같이 노드를 배치하여 플로우 구성

<img width="1093" height="319" alt="image" src="https://github.com/user-attachments/assets/730ad8fc-a1a3-491d-9d35-cb046d5dd0b3" />

<img width="1143" height="472" alt="image" src="https://github.com/user-attachments/assets/e8fa06e2-82a4-40e9-b069-1c0eebe05884" />

2. '시간 설정' 노드(ui_numeric 노드) 설정

<img width="557" height="785" alt="image" src="https://github.com/user-attachments/assets/a32f398d-879d-4fd4-80f7-cb5fa8775bb5" />

3. '시간 저장' 노드(change 노드) 설정

<img width="554" height="581" alt="image" src="https://github.com/user-attachments/assets/5bfd0798-84b5-45a0-9dfa-b3d198dfb181" />

* 지연 시킬 시간의 값을 넣을 변수를 delaytime으로 설정

4. '시작 버튼' 노드(ui_button 노드) 설정

<img width="545" height="787" alt="image" src="https://github.com/user-attachments/assets/fb991308-839b-494c-8cd0-3e1e7de3b6e4" />

5. '지연 시간 설정' 노드(function 노드) 설정

<img width="697" height="777" alt="image" src="https://github.com/user-attachments/assets/5834bfde-4b85-40bc-a6db-7454e43a3b79" />


> 입력한 코드

```
const seconds = Number(flow.get("delaytime")) || 0;

if (seconds <= 0) {
    node.warn("타이머 시간을 설정해주십시오."); 
    return null;
}

msg.delay = seconds * 1000;
msg.payload = seconds;

return msg;
```
    * 지연 시킬 시간을 0으로 설정하고 버튼을 누르면 디버그 창에서 경고가 나옴.


6. '메시지 지연 시간' 노드(delay 노드) 설정

<img width="548" height="447" alt="image" src="https://github.com/user-attachments/assets/a5b6e4b2-7a56-4bca-a8c7-37df0997f6eb" />

* '지정한 시간 지연'이 아닌 'msg.delay에 지연을 설정' 선택

<img width="543" height="509" alt="image" src="https://github.com/user-attachments/assets/c5b8383b-bd82-4bad-b0ba-f8c7bd9a4209" />

* **타이머가 카운트 다운을 마친 후 알림 메시지가 뜰 때까지 걸리는 시간**을 1밀리초로 설정

7. '알림 메시지 생성' 노드(change 노드) 설정

<img width="552" height="654" alt="image" src="https://github.com/user-attachments/assets/3081fd51-575c-4515-a6be-5d7b66365b5e" />

* 타이머가 종료되면 '타이머 종료' 라는 알림 메시지 출력

8. '타이머 종료 알림' 노드(ui_notification 노드) 설정

<img width="559" height="677" alt="image" src="https://github.com/user-attachments/assets/9e1de6a5-67be-40eb-9a4b-7328f8b99d55" />

* 타이머 종료 알림 메시지가 지속되는 시간을 2초로 설정

9. 플로우 배포 후 웹사이트 들어가기
    * 과제 1에서 들어갔던 웹사이트랑 동일한 주소로 들어가면 항목에 타이머가 있음)
    
    <img width="1152" height="334" alt="image" src="https://github.com/user-attachments/assets/97543498-dd59-4887-bb75-83650c59c1dc" />
  
    <img width="1164" height="892" alt="image" src="https://github.com/user-attachments/assets/a4ffbd23-07ba-4cf0-8115-b65d339aec25" />

### 실행 결과
* 타이머 작동 영상

https://github.com/user-attachments/assets/aaafd203-98a3-4868-8401-8d183747dd99


* 타이머 작동 시 디버그 창

    <img width="334" height="824" alt="image" src="https://github.com/user-attachments/assets/5987c159-4cfa-4c08-9974-3ff2f02543cb" />

    * 웹사이트에서 시간을 설정할 때마다 디버그 창에 출력. 
    * 설정된 시간이 0일시 "타이머 시간을 설정해주십시오."라는 경고문 출력.
    * 웹사이트에서 타이머 종료 알림이 올 때 디버그 창에서도 알림 메시지 출력.


## 과제 3: 텍스트 문장 자동 대문자 변환 및 문자열 필터링

* 대시보드 입력 필드에 문장을 입력하면 Node-RED가 해당 문장을 모두 대문자로 변환하고 특정 금지어(예: "error")가 포함되어 있는지 필터링하여 그 결과와 함께 출력하는 과제
* 이 과제를 통해 함수 노드를 이용한 데이터 가공 및 스위치 노드를 이용한 조건 분기 연습
* 사용 노드: ui_text input 노드(문장 입력), function 노드(대문자 변환), switch 노드(필터링), debug 노드, ui_text 노드(결과 출력)
    * 강의 자료에 debug 노드도 필수 노드로 나와 있다. debug 노드와 ui_text 노드 둘 다 출력 포트 부분이 없어서 서로를 연결하기 어려워 동시에 사용하기 어렵다.
    * debug 노드와 ui_text 노드 둘 중 하나를 사용해야 하므로 이 실습에서는 ui_text 노드를 사용하기로 한다.

1. 우선 이미지와 같이 ` ui_text input 노드 - function 노드 - switch 노드 - ui_text 노드(두 개 병렬 연결) `로 플로우를 구성

<img width="825" height="250" alt="image" src="https://github.com/user-attachments/assets/19a93378-ccde-458e-be70-207da3b70df7" />

2. ui_text input 노드의 그룹과 탭 지정 후 설정 완료
    * 그룹 이름: [문자 변환] 대문자와 금지어
    * 탭 이름: 문자 변환

<img width="565" height="728" alt="image" src="https://github.com/user-attachments/assets/091a25b3-dcec-4e40-a987-67fbc2f08efa" />

<img width="564" height="726" alt="image" src="https://github.com/user-attachments/assets/c46f427c-85bd-4f21-985d-073812baf91a" />

<img width="562" height="730" alt="image" src="https://github.com/user-attachments/assets/2462582c-cc90-4423-bb87-a53da78f1892" />

3. '대문자 변환' 노드(function 노드)에 강의 자료를 따라 자바스크립트 코드 입력 후 설정

<img width="911" height="51" alt="image" src="https://github.com/user-attachments/assets/73c60b2b-2be0-4e34-b6d2-fb6a1bf9dc5d" />

<img width="719" height="730" alt="image" src="https://github.com/user-attachments/assets/ce04386a-7082-4770-8e86-9a57966c5524" />

> 입력한 코드
```
msg.payload = msg.payload.toUpperCase();
return msg;
```

4. '금지어 판별' 노드(switch 노드) 설정
    * `+추가` 버튼을 누르면 노드 2개에 각각 다른 정보를 보낼 수 있다.
    * 1번 항목에 `contains` 선택 후 `ERROR` 입력하여 금지어를 설정하고 2번 항목은 `그 외`로 선택한다.
    * function 노드에서 이미 문자가 전부 대문자로 변환되었기에 'error' 대신 'ERROR'을 감지해야 한다.

<img width="567" height="727" alt="image" src="https://github.com/user-attachments/assets/4154b5e9-0900-498b-bb1a-f5fc1dcecc45" />

<img width="567" height="729" alt="image" src="https://github.com/user-attachments/assets/fb87165f-4900-43be-b862-52771c2a0727" />

5. '금지어' 노드(ui_text 노드) 설정에서 ui_text input 노드와 같은 그룹과 탭 지정 후 라벨 입력
    * 라벨 이름: 금지어

<img width="560" height="727" alt="image" src="https://github.com/user-attachments/assets/ca37bada-2e3f-4513-ab42-df0628111a2b" />


6. '대문자' 노드(ui_text 노드) 설정에서도 ui_text input 노드와 같은 그룹과 탭 지정 후 라벨 입력
    * 라벨 이름: 대문자

<img width="562" height="731" alt="image" src="https://github.com/user-attachments/assets/7e0fcc14-868b-4fcd-b3da-fbfd152d0185" />

7. 이 후 switch 노드의 출력 포트를 각각 알맞은 ui_text 노드에 연결하기
    * 출력 포트 한 개 두 개의 노드를 연결하면 안 됨.
    * 아래 이미지는 노드의 출력 포트를 잘 못 연결한 예시

<img width="977" height="257" alt="image" src="https://github.com/user-attachments/assets/603046d5-47a5-4bf9-98e0-2cddab2dafcd" />

8. 올바르게 연결되어 완성 된 플로우를 배포

<img width="991" height="267" alt="image" src="https://github.com/user-attachments/assets/c46ccc13-5cd1-4cef-8e93-72ef2e3740d9" />

9. 배포 후 Node-RED 대시보드에 접속하여 확인 후 값 입력해보기
    * 대시보드 주소: `http://[라즈베리파이의_IP_주소]:1880/ui`

<img width="1352" height="772" alt="image" src="https://github.com/user-attachments/assets/8ed58982-2c06-4341-a3fd-3516f35410c6" />


### 실행 결과

* 'error'을 입력하면 금지어 항목에 'ERROR'가 출력 된다.

<img width="1279" height="698" alt="image" src="https://github.com/user-attachments/assets/f9f140a0-82f6-4fe2-a689-062dc95c6778" />


* 'err'를 입력하니 대문자 항목에 'ERR'로 출력 된다.
    * 그런데 금지어 항목에 출력 된 'ERROR'는 안 사라지는 듯 하다.
    
<img width="1274" height="672" alt="image" src="https://github.com/user-attachments/assets/bf5fe3f8-263a-47f8-8785-fc8cc409fd7c" />


* 'hello'를 입력하니 예상대로 'HELLO'가 출력 된다.

<img width="1277" height="744" alt="image" src="https://github.com/user-attachments/assets/bf1d8436-c81d-4cd9-897e-07971b279677" />


* 'errorhelloerror,hello'라고 입력하니 error만 걸러지지 않고 쉼표를 포함한 문자열 전체가 대문자 금지어 항목에 출력된다.

<img width="1272" height="653" alt="image" src="https://github.com/user-attachments/assets/051f5e08-877e-4661-9356-bd31941caeb3" />


* 그 뒤에 다시 'error'를 입력하면 금지어 항목에 출력 되는 결과가 다시 'ERROR'로 바뀐다.
    * 금지어를 새로 입력할 때만 금지어 항목의 출력 결과가 바뀌는 것으로 보인다.

<img width="1272" height="575" alt="image" src="https://github.com/user-attachments/assets/e0d836ec-9974-4b9e-848c-b66093528176" />


* 여담으로 한글로 문장을 입력해 보니까 물음표를 포함한 문자열 전체가 대문자 항목에 그대로 출력 되었다.

<img width="1273" height="641" alt="image" src="https://github.com/user-attachments/assets/8476c128-e3b8-4914-940f-5b36cd8e4142" />


















