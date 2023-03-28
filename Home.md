# MRS
> Motion Recording System(이하 MRS)
- 키네틱 오브제의 움직임의 표현에 적합한 모션 제어시스템
- 키네틱 오브제(움직임이 있는 오브제)

- 목차

# Introduciton
## 시스템 설명
-오브제 모션을 녹화하여 플레이 하는 시스템 
-오브제 구동을 위한 기능요소들을 모듈화 하여 각 기능 요구에 따라 필요한 모듈을 조립하여 쓰는 형태 
-오브제 모션 구동을 위한 액추에이터 및 드라이버는 상용제품 사용

![시스템 구성](https://user-images.githubusercontent.com/77485097/228151357-623b717c-1f16-4db0-acad-37daf87f231c.png)

## 시스템 영상

## 시스템 분류 
### 모션 생성
- 모션 생성 및 편집을 수행

| 명칭 | 내용 | 제조사 |
|:-----:|:---:|:---:|
| MIDI | 실시간 모션 생성 | LAB |
| GUI | 모션 편집 및 설정 | LAB |
| ATC |                  | LAB |
| USB2CAN|               | LAB |
### 모션 제어
- 모션 전체를 제어하며, 모션 녹화(생성), 재생, 시스템 제어등의 역할
| 명칭 | 내용 | 제조사 |
|:-----:|:---:|:---:|
| REC(녹화기)| 실시간 모션 생성 및 제어장치, 메인컨트롤러 | LAB |
| PLAY | 모션 재생장치, 메인컨트롤러 | LAB |

### 모션 구동
-모션은 각 축으로 구분되며, 그 각축의 모션을 구동하는 역할
-모션 구동 장치는 Controller , Driver, Motor 로 구분(모션 한 축당 각 장치가 별도로 필요)

| 분류| 명칭 | 내용 | 제조사 |
|:-----:|:---:|:---:|:---:|
| AC Controller | MAI | AC motor 제어  | LAB |
| AC Drvier | AC servo Driver(MINAS A6) | AC motor 구동  | Panasonic |
| AC Motor |  AC Motor(MSMF) | AC motor | Panasonic |
| BLDC Controller | MBI| BLDC motor 제어  | LAB |
| BLDC Drvier | BLDC Drvier(EPOS4) | BLDC motor 구동  | maxon |
| BLDC Motor | BLDC motor | BLDC motor | - |
| Dynamixel Controller | DXL| Dynamixel motor 제어  | LAB |
| Dynamixel Motor |  Dynamixel motor | Dynamixel motor | - |
| RC Controller | MRI| RC motor 제어  | LAB |
| RC Motor |  RC servo motor | RC motor | - |

* * *