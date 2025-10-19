# 1. DB 설치 및 연동
* 라즈베리파이에 mariaDB를 설치한다.
* mariaDB: mysql 기반 관계형 데이터베이스 

## (1) 설치 진행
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

14.

15.


















# 2. USB 카메라 설치 및 연동
























# 3. 개별 프로젝트 관련