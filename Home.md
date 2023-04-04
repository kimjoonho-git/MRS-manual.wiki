# MRS
## Motion Recording System
- 키네틱 오브제의 움직임의 표현에 적합한 모션 제어 시스템
- 키네틱 오브제(움직임이 있는 오브제)

## 문서 내역
- MRS maunal
 
| 날짜 | Ver | 작성자 | 비고 |
|:-----:|:---:|:---:|:---:|
| 2022.03.01 | V1.0 | 노종성 | 기존 문서 작성 초안 |
| 2023.03.29 | V2.0 | 김준호 | 변경사항 추가, 내용 정리 |
|  |  |  |  |
|  |  |  |  |

## 목차  

* * * 
* * * 
# Introduciton
## 시스템 설명
- 오브제 모션을 녹화하여 플레이 하는 시스템 
- 오브제 구동을 위한 기능요소 들을 모듈화 하여 각 기능 요구에 따라 필요한 모듈을 조립하여 쓰는 형태   
- 오브제 모션 구동을 위한 액추에이터 및 드라이버는 상용 제품 사용  

![시스템 구성](https://user-images.githubusercontent.com/77485097/228151357-623b717c-1f16-4db0-acad-37daf87f231c.png)

## 시스템 영상

## 시스템 설정
### ID
- ID 는 main ID 와 sub ID 로 나뉨
### motion
- motion : 모터의 감속기 후단 위치제어값
- motion 의 제어값 범위 : 0 ~ 4095 (12bit)

--- 예시 --- 

* * *
## 시스템 분류 
### 모션 생성
- 모션 생성 및 편집을 수행

| 명칭 | 내용 | 제조사 |
|:-----:|:---:|:---:|
| MIDI | 실시간 모션 생성 | LAB |
| GUI | 모션 편집 및 설정 | LAB |
| ATC | 실시간 모션 생성 | LAB |
| USB2CAN| 모션제어창지와 모션구동장치 통신연결 보조 장치 | LAB |
### 모션 제어
- 모션 전체를 제어하며, 모션 녹화(생성), 재생, 시스템 제어 등의 역할

| 명칭 | 내용 | 제조사 |
|:-----:|:---:|:---:|
| REC(녹화기)| 실시간 모션 생성 및 제어장치, 메인컨트롤러 | LAB |
| PLAY | 모션 재생장치, 메인컨트롤러 | LAB |

### 모션 구동
- 모션은 각 축으로 구분되며, 그 각 축의 모션을 구동하는 역할  
- 모션 구동 장치는 Controller , Driver, Motor 로 구분(모션 한 축당 각 장치가 별도로 필요)  
#### Controller board
| 분류| 명칭 | 내용 | 제조사 |
|:-----:|:---:|:---:|:---:|
| Controller| BASE| Controller board 통신 및 전원 분배 | LAB |
| AC | MAI | AC motor 제어  | LAB |
| BLDC | MBI| BLDC motor 제어 | LAB |
| Dynamixel | DXL| Dynamixel motor 제어  | LAB |
| RC | MRI| RC motor 제어  | LAB |
#### Driver
| 분류| 명칭 | 내용 | 제조사 |
|:-----:|:---:|:---:|:---:|
| AC | AC servo Driver(MINAS A6) | AC motor 구동  | Panasonic |
| BLDC | BLDC Drvier(EPOS4) | BLDC motor 구동  | maxon |

#### Motor
| 분류| 명칭 | 내용 | 제조사 |
|:-----:|:---:|:---:|:---:|
| AC |  AC Motor(MSMF) | AC motor | Panasonic |
| BLDC | BLDC motor | BLDC motor | maxon |
| Dynamixel |  Dynamixel motor | Dynamixel motor | 로보티즈 |
| RC |  RC servo motor | RC motor | 하이텍 |

### 제어박스 부속품
- 제어기함 또는 제어박스 등으로 불리우며, 모션 제어장치들로 구성됨
- 오브제 시스템에 공통으로 들어가는 부속품

| 명칭 | 내용 | 제조사 |
|:-----:|:---:|:---:|
| 차단기 | 시스템 전원 관리| LS산전 |
| 노이즈 필터| 시스템 전원 관리|  |
| SMPS | 시스템 전원 공급 | MINWELL |
| 단자대 | 시스템 전원 분배| 오토닉스 |

### 기타 장치
- 기타 부속품

| 명칭 | 내용 | 제조사 |
|:-----:|:---:|:---:|
| SDcard| 모션 데이터 저장 메모리 |  |
| Photo Sensor| 모션 원점, 리미트 설정 | 오토닉스 |

### 케이블
- 장치간 전력 공급 및 통신 연결

* * * 
* * *
# System Configuration
## 모션 생성 장치
### MIDI
![MIDI](https://user-images.githubusercontent.com/77485097/229072030-2a1f6ba9-d413-4ddb-89b9-4d8b5ed7d25b.png)
- 실시간 오브제 모션 생성
### GUI
### ATC
### USB2CAN
- 데이터 변환 : USB <-> CAN
* * *
## 모션 제어 장치
### REC

- 모션 생성(녹화) 및 제어 장치

### PLAY
![PLAY](https://user-images.githubusercontent.com/77485097/229042767-8ed58c1a-1394-420e-b5c6-75d94fb7f54d.png)
- 모션 실행 및 제어 장치
* * *
## 모션 구동 장치
### Controller
#### BASE
![base10](https://user-images.githubusercontent.com/77485097/229042787-cac734b6-a356-45c5-a2d7-14d3905f3ec5.png)
- MRS board(모션 구동 장치)를 연결 하고 통신 및 전원을 분배 
- 핀멥
#### MAI
![MAI](https://user-images.githubusercontent.com/77485097/229042821-e9436520-af83-42bc-a5ab-89d606f708d5.png)
- AC servo motor 제어
#### MBI
![MBI](https://user-images.githubusercontent.com/77485097/229044046-dd5b19dc-f137-4f30-8a32-eb292daab54d.png)
- BLDC motor 제어
#### DXL

- Dynamixel motor 제어
#### MRI
![MRI](https://user-images.githubusercontent.com/77485097/229042848-02551458-b3d9-44b7-8a26-8c840154907a.png)
- RC servo motor 제어

### Driver
#### AC(panasonic) 
![ACservo driver](https://user-images.githubusercontent.com/77485097/229055360-f8db0ea8-0e46-4e60-bf0a-6cd4850fcbf1.png)
- AC servo motor 구동
- 종류 : MINAS A6 series
- 전압 : AC220V 단상 or AC110V 단상 
- 용량 : 50W, 100W, 200W, 400W, 750W, 1000W, 1500W, 2000W 사용 
---카탈로그 링크--- 
#### BLDC(maxon)
![MBDC driver_maxon](https://user-images.githubusercontent.com/77485097/229057135-b276d380-6f28-485c-8a47-6b63bbc5b7bc.PNG)
- BLDC motor 구동
- EPOS4 Micro : 24V 120W 
---카탈로그 링크--- 
#### Dynamixel
- 별도의 Driver 없음
#### RC
- 별도의 Driver 없음

### Motor
#### AC servo(panasonic)
![AC motor](https://user-images.githubusercontent.com/77485097/229062243-95816f5b-9256-44a6-b86b-975d357511b1.png)
- 종류 : panasonic 저관성모터 (MSMF series)
- 전압 : AC220V 단상 or AC110V 단상 
- 용량 : 50W, 100W, 200W, 400W, 750W, 1000W, 1500W, 2000W 사용 
---카탈로그--- 
#### BLDC(maxon)
![bldc motor_maxon ](https://user-images.githubusercontent.com/77485097/229062648-6bdd2719-190a-42ae-b030-c95f22f75adf.png)
---카탈로그 링크--- 
#### Dynamixel

#### RC servo(HiTec)
![RC motor_hitec)](https://user-images.githubusercontent.com/77485097/229063091-af36d3a1-da3b-4833-a201-318abfdfed85.png)
---카탈로그 링크--- 

## 제어기함

### 차단기
![차단기](https://user-images.githubusercontent.com/77485097/229069349-d81e244c-5e9e-49b5-b3fb-ca20638ab039.png)
- 전원 입력부, 전기 회로 보호 및 전력 차단
- 전압 : 단상 AC220V , 단상 AC110V
- 용량 : 16A, 20A, 25A, 30A 등


### 노이즈필터
![라인필터](https://user-images.githubusercontent.com/77485097/229069309-a2d5e9b7-3c24-4628-a453-13177fafaa1d.png)
- 전원 노이즈 저감
- 단일 모델 사용
- 모델명 : WYFS30T1BD

### SMPS 
![SMPS](https://user-images.githubusercontent.com/77485097/229070397-5e0a948e-15a3-4aac-a21a-0b96f0a9f8e3.png)
- MRS의 전원 공급
- 입력 전압 : AC220 or AC110
- 출력 전압 : DC24V
- 용량 : 100W, 200W, 400W 등

### 단자내(Autonics)
![단자대](https://user-images.githubusercontent.com/77485097/229067293-e3c24a12-d904-4b50-99a3-df24f4bd0607.png)
- 전원 분배
- Autonics 포토 마이크로센서 BS3,4,5 series 사용

* * *
## 기타 장치
### SD card
![sd card](https://user-images.githubusercontent.com/77485097/229067166-56e0939c-c353-4484-b1fd-4051b5f7f52e.png)
- 모션 데이터 저장
- 8g 이상 사용
### Photo Sensor
- 모션 범위 및 제한 설정

* * *
* * *
# Connection & Wiring
## 제어기함 구성
-계통도 넣기---
## 전원 구성
-계통도 넣기---
## 통신 구성
-계통도 넣기---
## 모션 축 구성(모터 및 센서)
-계통도 넣기---

## 구성 예시
[계통도_giant_face.pdf](https://github.com/kimjoonho-git/MRS-manual/files/11086967/_giant_face.pdf)
* * *
* * *
# Motion Setting
## SDcard(Motion Data)
 -Protocol 1.6 기준 
![image](https://user-images.githubusercontent.com/77485097/228452430-6af37b93-f94f-47cd-9651-6a1754b0fb94.png)

| 폴더 | 내용 | 비고 |
|:-----:|:---:|:---:|
| Log | 모션 중 이벤트 기록 |  |
| Media | 모션 움직임 데이터 |  |
| Setting | 모션 설정 데이터 |  |
| Midi | 미디 설정 데이터 |  |

### Log

### Media
| 파일 | 내용 | 비고 |
|:-----:|:---:|:---:|
| MT_ALL.cvs | 모션제어용 파일 | hex file |
| MTC_ALL.cvs | 모션편집용 파일 | ID,Motion data |
- Motion data 는 서로 변환이 가능 (전용 툴 사용하여 변환) 
- Motion Data 변환 
- Motion data : 0 ~ 4095

| 파일 | Motion ID | 비고 |
|:-----:|:---:|:---:|
| MotionData변환기 | 1~255 | 오리지날 |
| MotionData변환기_p2 | 1-1 ~ 1-255 ~255-255 | SUB ID 포함 |

- 모션 편집 툴
### Setting
![image](https://user-images.githubusercontent.com/77485097/228452310-f458fc27-27d7-47df-8902-44c2d612e69b.png)

| 파일 | 내용 | 예시 | 비고 |
|:-----:|:---:|:---:|:---:|
| MT_AT.txt | 축ID, 카운트  | 1.2,8314668 | AC,BLDC motor의 기준점 Absolute 위치값 저장 |
| MT_ATT.txt | 축ID | 1.2 | MT_AT 백업용, 축만 표시 |
| MT_CT.txt | 모션반복 | 100 | 모션을 반복 횟수 만큼 움직임후 멈춤 |
| MT_LI.txt | 축ID,Min값, Max값 | 2.4,300,3800 | 축의 모션 값의 제한 설정 |
| MT_LK.txt | 축ID1,offest1, 축ID2, offset2 | 2.4,290,2.5,-290 | ID1과 ID2를 링크로 연결, 모션 오프셋 설정 |
| MT_MS.txt | Data | MASTER | 제어보드의 MASTER/SLAVE 설정  |
| MT_RP.txt | Data | 1 | 모션 반복재생 설정, 0:사용안함, 1:반복재생 |
| MT_SQ.txt | |  |  |
| MT_ST.txt | AC,축ID,센서방향,모션각도,초기위치값,감속비, 초기화 순서 | AC,1.2,CCW,13000,0000,20,1 | ACmotor 설정값 |
| MT_ST.txt | BLDC,축ID,센서방향,모션각도,초기위치값,감속비, 한바퀴카운트, 초기화 순서 | BLDC,3.1,CW,2500,1000,50,4000,1 | BLDCmotor 설정값, C, Dynamixel morot는 설정값 없음 |
| MT_UN.txt |  |  |  |

- MT_ST 설정값 내용
![MT_ST 설정값](https://user-images.githubusercontent.com/77485097/228452030-a25bdf4f-14f5-4063-8f0a-6c7db159ca9f.png)

### Midi
![image](https://user-images.githubusercontent.com/77485097/228452664-0d8da735-374e-4208-a95c-2ab99586d599.png)

#### motor
![image](https://user-images.githubusercontent.com/77485097/228452710-4cec1d3b-8b95-48be-bbeb-9f18386042b5.png)

#### page
![image](https://user-images.githubusercontent.com/77485097/228452760-4b2c19df-507e-4a3e-bddb-dccc4df9c01f.png)

## MIDI

## GUI

* * *
* * *
# Driver Setting
## AC servo Motor Driver
## BLDC Motor Driver 
## Dynamixel Motor
## RC servo Motor
* * *
* * *
# CAN 통신 프로토콜 
- MRS 는 [CAN2.0] 기반으로 기기 간 통신함
| 규격 | 속도 | 비고 |
|:-----:|:---:|:---:|
| CAN2.0B | 1Mbps |  |

- CAN 통신은 2종류로 나뉜다. 
- CAN1 : 모션 제어 
- CAN2 : 모션 생성
- 유의사항 : 통신 선 양단에 종단 저항(120 Ohm) 설치 필수

## P1.0
- 초기 프로토콜
## P1.5
- 기본 프로토콜 
## P1.6
- ID : [ID] -> [main ID] , [SUB ID]  로 변경
## P2.0
- GUI 개발과 함께 프로토콜 변경
* * *
* * *
# Error


