# 1. DB 설치 및 연동
* 라즈베리파이에 mariaDB를 설치
* 설치 후 Node-Red에서 DHT11 데이터 DB 연동
* mariaDB: mysql 기반 관계형 데이터베이스 

## (1) MariaDB 설치 진행
1. sudo apt-get install mariadb-server 입력해서 설치

<img width="605" height="435" alt="image" src="https://github.com/user-attachments/assets/b8dd8efd-1388-468c-9456-e80465135021" />

2. 'sudo service mysql start'와 'sudo service mysql start' 입력하여 mysql 서비스 시작

<img width="607" height="412" alt="image" src="https://github.com/user-attachments/assets/a6ee108a-9526-4a97-8f73-3cad60e8f59a" />

3. 'sudo mysql –u root –p' 입력해서 root로 로그인(초기에는 비밀번호 입력 안하고 접속)

<img width="605" height="193" alt="image" src="https://github.com/user-attachments/assets/0f7faff6-471c-49f9-b9d7-79df99af70c1" />

4. root에 로그인 한 상태에서 'set password for ‘root’@’localhost’=password(‘5228’);' 명령어 입력하여 root 비밀번호 설정

<img width="609" height="70" alt="image" src="https://github.com/user-attachments/assets/93a1877a-a64c-49e9-99d4-aa4547e7c062" />

5. 'CREATE user ‘raspi_user’@’%’ IDENTIFIED BY ‘5228’;' 명령어를 입력하여 유저 계정을 하나 만들기
* ‘%’ 는 everywhere에서 접속을 허용한다 의미. 로컬에서만 허용하려면 ‘localhost’로 입력.

<img width="559" height="45" alt="image" src="https://github.com/user-attachments/assets/ef1d9641-b206-46fa-b123-5d56c3dced22" />

6. 'CREATE DATABASE raspi_dht11 CHARACTER SET utf8 collate utf8_general_ci;' 명령어로 DHT11 데이터를 저장할 DB 생성

<img width="682" height="45" alt="image" src="https://github.com/user-attachments/assets/0f4d449c-b279-48a8-a601-e2cbfdef1789" />

7. 'GRANT ALL PRIVILEGES ON raspi_dht11.* to ‘raspi_user’@’%’;' 명령어로 유저 계정에 방금 root로 생성한 raspi_dht11 DB의 모든 권한을 설정 

<img width="608" height="54" alt="image" src="https://github.com/user-attachments/assets/0766a5ee-b3c5-4100-9e2b-b1adf633219c" />

8. 'flush privileges' 명령어 실행
* MYSQL의 환경 설정을 변경하는 경우(아이디, 비밀번호 등의 추가 및 수정) 재시작 없이 적용할 때 사용

<img width="528" height="52" alt="image" src="https://github.com/user-attachments/assets/91caf2a9-1a5e-4d76-ba57-aed6713e1fba" />

9. 'show databases;' 명령어 입력하여 데이터베이스에 raspi_dht11 가 보이는 것을 확인. 이제 raspi_user 에서 작업

<img width="577" height="190" alt="image" src="https://github.com/user-attachments/assets/3d0470d7-f4ed-404c-a46a-d28578b5caa8" />

10. 'use raspi_dht11;' 명령어 입력하여 raspi_dht11 DB 사용

<img width="327" height="56" alt="image" src="https://github.com/user-attachments/assets/8a341f62-8c2f-4711-b8ed-cfe8008c6296" />

11. `CREATE TABLE collect_data(sensor varchar(30) not null, collect_time datetime not null, temp_c float, temp_f float, humidity float);` 입력해서 테이블 생성

<img width="672" height="52" alt="image" src="https://github.com/user-attachments/assets/be7561c8-13e7-48a9-9598-f3edbdbb3520" />

12. 'show tables;' 명령어로 테이블 생성 확인

<img width="373" height="122" alt="image" src="https://github.com/user-attachments/assets/28614beb-1ccf-4deb-b695-c397491f52a7" />

13. 'INSERT INTO collect_data VALUES(‘dht11’,’2020-10-09 14:15:14’,27.4,77,50);' 입력하여 데이터 삽입

<img width="734" height="45" alt="image" src="https://github.com/user-attachments/assets/f8119fe2-3866-4633-bab8-dc04a2eb7fdb" />

14. 'SELECT * FROM collect_data;' 입력하여 잘 들어간 건지 확인 가능

<img width="504" height="127" alt="image" src="https://github.com/user-attachments/assets/bc0bf27b-e6c0-4ced-8228-f3bcbd586e08" />

15. 명령어 두 가지를 실행해서 'collect_time' 칼럼명을 'time'으로 수정하고, 'sensor' 칼럼명을 'sensor_id'로 수정.
* `ALTER TABLE collect_data CHANGE COLUMN collect_time time DATETIME;`
* `ALTER TABLE collect_data CHANGE COLUMN sensor sensor_id varchar(30);`

<img width="712" height="125" alt="image" src="https://github.com/user-attachments/assets/e63e6042-96f1-406d-afa2-12fe89f69479" />

16. 'ALTER TABLE collect_data MODIFY COLUMN time datetime AFTER humidity;' 입력하여 time 컬럼을 맨 뒤로 이동 가능.

<img width="706" height="61" alt="image" src="https://github.com/user-attachments/assets/57f53e24-a7a9-44dd-b4e0-d4c9dc6c4a39" />

17. 'describe collect_data'를 입력하여 테이블의 속성 확인 가능

<img width="658" height="183" alt="image" src="https://github.com/user-attachments/assets/3f32cd56-efa5-4551-ba4b-316bcf33c40a" />

18. 실습 하기 앞서 'truncate [테이블명];'을 입력하여 테이블을 비워주기
    * 'truncate collect_data;'

<img width="653" height="37" alt="image" src="https://github.com/user-attachments/assets/7f8807e7-aca3-4b55-a676-66bd37f014b4" />

19. 'exit'로 빠져나오기

<img width="230" height="56" alt="image" src="https://github.com/user-attachments/assets/cc5b7140-a4e3-4134-bef5-c1ac901fb5c3" />



## (2) Node-Red DHT11 데이터를 MariaDB에 연동
### Node-Red에 mysql 설치
* Node-Red에서 '설정 - 팔렛트 관리 - 설치가능한 노드'에서 'node-red-node-mysql' 검색해 설치

<img width="286" height="598" alt="image" src="https://github.com/user-attachments/assets/de08e864-11b9-4d7d-9d3f-4d3d2c32a0b2" />

<img width="637" height="130" alt="image" src="https://github.com/user-attachments/assets/a3e3f7c6-5561-41db-9f13-eddf9e6f7fbf" />

* 설치된 모습

<img width="182" height="47" alt="image" src="https://github.com/user-attachments/assets/065ef228-b9dc-428b-8e51-f14b32299dbe" />


### Node-Red에 DHT11 센서 설치
* 방금과 같은 방식으로 'node-red-contrib-dht-sensor'을 다운 받아 DHT11 센서 설치

<img width="638" height="181" alt="image" src="https://github.com/user-attachments/assets/44ab37c4-efc9-4b5a-8b28-95f2ff57d32a" />

* 설치된 모습

<img width="158" height="49" alt="image" src="https://github.com/user-attachments/assets/e46b0e35-b62d-42e8-81d1-23b1d7bf7a24" />


### 연동하기

1. 아래와 같이 노드를 연결하여 플로우 구성

<img width="982" height="337" alt="image" src="https://github.com/user-attachments/assets/fb3042d1-f1d9-4a8f-960c-c34abdcfc60a" />

2. rpi-dht22 노드 설정

<img width="553" height="579" alt="image" src="https://github.com/user-attachments/assets/0098b5de-04b1-4519-ae34-279292551b80" />

3. function 노드 설정

<img width="694" height="683" alt="image" src="https://github.com/user-attachments/assets/6e91dd0b-7c9c-438e-b91b-e9e096a93fac" />

> 입력한 코드
```
var sensor = "'" + msg.topic + "'";
var timezoneOffset = new Date().getTimezoneOffset() * 60000;
var timezoneDate = new Date(Date.now() - timezoneOffset);
var time = timezoneDate.toISOString().slice(0, 19).replace('T', ' ');
var temp_c = msg.payload;
var temp_f = temp_c * (9 / 5) + 32;
var humid = msg.humidity;

msg.topic = "INSERT INTO collect_data (`sensor`, `collect_time`, `temp_c`, `temp_f`, `humidity`) " +
    "VALUES (" + sensor + ", '" + time + "', '" + temp_c + "', '" + temp_f + "', '" + humid + "')";

return msg;
```

4. raspi_dht11 노드 설정

<img width="544" height="426" alt="image" src="https://github.com/user-attachments/assets/d2174332-2ee0-4dc6-9e35-34231161e59e" />

<img width="551" height="659" alt="image" src="https://github.com/user-attachments/assets/4c714aad-a550-4e2c-b60f-fe95304afc01" />

* MySQLdatabase에 들어가 설정


* dht11과 관련한 문제가 있어 우선 dht11 실습은 건너뜀.










# 2. USB 카메라 설치 및 연동

## (1) USB 카메라 설치

1. 'npm install node-red-contrib-usbcamera' 입력하여 설치

<img width="607" height="151" alt="image" src="https://github.com/user-attachments/assets/eb809281-3ed4-406f-99d0-71d1df3c7ff8" />

2. 'sudo apt-get install fswebcam' 입력하여 소프트웨어 설치

<img width="607" height="348" alt="image" src="https://github.com/user-attachments/assets/bbbde3e2-5132-4596-8b72-692f22df202f" />

3. 'v4l2-ctl --list-devices' 입력하여 카메라 연결 확인

<img width="578" height="489" alt="image" src="https://github.com/user-attachments/assets/914a4246-9521-404c-be29-11792f47cbe4" />

4. Node-RED 팔렛트 관리에서 다음과 같이 노드 설치
    * 'node-red-contrib-usbcamera' 설치

    <img width="636" height="294" alt="image" src="https://github.com/user-attachments/assets/ac0c27fa-1789-4a21-97de-a24e87c6466f" />

    * 'node-red-node-base64' 설치

    <img width="637" height="157" alt="image" src="https://github.com/user-attachments/assets/9a68a5eb-ab03-4ae0-8504-299cbc98d48a" />

    * 'node-red-contrib-image-output' 설치

    <img width="639" height="194" alt="image" src="https://github.com/user-attachments/assets/c189faa8-84dc-434f-8713-0787e2b8920f" />

## (2) USB 카메라 연동

1. 다음과 같이 플로우 구성
    * 사용한 노드: inject 노드, usbcamera 노드, base64 노드, template 노드, ui_template 노드, image 노드

<img width="1071" height="288" alt="image" src="https://github.com/user-attachments/assets/ce4cd165-64a4-41fa-9f92-ff17e7a3d023" />


2. inject 노드 설정
    * 기본 설정 수정 불필요

<img width="641" height="824" alt="image" src="https://github.com/user-attachments/assets/6fca5835-a8c0-41a8-885a-00c28a3c0c2d" />

3. usbcamera 노드 설정
    * 파일 모드 : Buffer

<img width="558" height="548" alt="image" src="https://github.com/user-attachments/assets/1bd1e470-53d7-4c30-a611-248952be94d5" />

4. base64 노드 설정
    * 기본 설정 수정 불필요

<img width="547" height="313" alt="image" src="https://github.com/user-attachments/assets/2c38c980-7442-430a-897a-bad2262b37c6" />

5. template 노드(주황색 노드) 설정 
    * `<img width="320px" height="240px" src="data:image/jpeg;base64,{{payload}}">` 입력

<img width="861" height="829" alt="image" src="https://github.com/user-attachments/assets/c34f2e35-a7b6-4ccd-a63d-44e4dee2add4" />

6. ui_template 노드(청록색 노드) 설정
    * `<div ng-bind-html="msg.payload"></div>`는 기본적으로 입력되어 있음.
    * 노드에 그룹과 탭을 지정
    * 그룹 이름: [USB Camera] 이미지 촬영
    * 탭 이름: USB Camera

<img width="561" height="831" alt="image" src="https://github.com/user-attachments/assets/996e0413-b240-4464-ba31-1f33c2515dbb" />

<img width="561" height="805" alt="image" src="https://github.com/user-attachments/assets/0f8788e6-1458-4af0-a738-2d9e3699512c" />

<img width="560" height="805" alt="image" src="https://github.com/user-attachments/assets/1363ae45-3fac-4103-8dfe-00778c4baaab" />

7. image preview노드(image 노드) 설정
    * 기본 설정 수정 불필요

<img width="559" height="808" alt="image" src="https://github.com/user-attachments/assets/0934d2e4-b05f-41f1-8daf-539c28b73f6e" />


8. 플로우 배포 후 inject 노드 버튼 눌러 이미지 촬영

### 실습 결과

* 우선 플로우에서 inject 노드의 버튼을 누르면 USB 카메라가 이미지를 촬영하여 플로우에서 출력해준다. 

<img width="1082" height="673" alt="image" src="https://github.com/user-attachments/assets/a79e176a-e565-4ad4-9b36-2b4dbe2c46b2" />

* 주소를 입력하여 대시보드에 접속하여 배포가 잘 되었는지 확인한다.
    * 대시보드 주소: `http://[라즈베리파이의_IP_주소]:1880/ui`
    * 대시보드에도 이미지가 업로드 되어 있다. 

<img width="1279" height="773" alt="image" src="https://github.com/user-attachments/assets/d9fe835a-91f4-4493-bdf6-ba4acd25f503" />

<img width="1275" height="592" alt="image" src="https://github.com/user-attachments/assets/8b55d9d9-a273-4f83-8e52-66e23a886153" />

























