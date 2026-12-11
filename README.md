# Park-On FastAPI 중계 서버

## 1. 소개

### 1.1 이 서버의 역할
Park-On에서 주차장 카메라(Python 객체인식 모듈)와 입구 차단기 장비가 보낸 이벤트를 받아 Spring Boot 백엔드로 전달하는 중계 서버입니다.

이 서버는 DB를 직접 수정하지 않습니다. 저장과 최종 판단(등록 차량 여부, 차단기 개방 정책, 주차 상태 변경)은 모두 Spring Boot가 하고, 이 서버는 그 앞에서 다음 세 가지를 맡습니다.

- 이벤트 종류(입차 · 출차 · 번호판 갱신)에 맞는 Spring Boot API로 나눠 보냄
- OCR이 잘못 읽은 번호판을 등록 차량 목록과 비교해 보정
- 번호를 못 읽은 주차 기록(UNKNOWN)에 입구 차단기에서 인식한 번호판을 찾아 연결 (역추적)

### 1.2 전체 구조에서의 위치

```
주차장 카메라 (객체인식)          입구 카메라 / 차단기 장비
        |                                  |
        | POST /api/event                  | POST /api/check-plate
        |                                  | GET  /api/gate/status
        v                                  v
              FastAPI 중계 서버 (이 저장소)
              - 번호판 보정 (Levenshtein)
              - 역추적 (백그라운드 작업)
                        |
                        | REST API (httpx 비동기)
                        v
                Spring Boot Backend
                        |
                        v
                  MySQL Database
```

## 2. 기술 스택
- Python
- FastAPI
- Uvicorn
- httpx (Spring Boot 비동기 호출)
- Pydantic (요청 모델)
- python-Levenshtein (번호판 유사도 비교)
- asyncio (백그라운드 작업, Lock)

## 3. 폴더 구조

```
server/
├── main.py            # FastAPI 앱 생성, CORS, 라우터 등록 (/api 접두사)
├── config.py          # Spring Boot 주소, API 목록, 보정 · 대기 기준값
├── requirements.txt
└── routers/
    ├── parking.py     # 주차장 이벤트: 입차 · 출차 · 번호판 갱신, 번호판 보정
    └── gate.py        # 입구 차단기: 등록 차량 확인, 통과 로그, 역추적
```

## 4. API 목록

| 메서드 | 경로 | 호출하는 쪽 | 하는 일 | 전달하는 Spring Boot API |
|---|---|---|---|---|
| POST | /api/event | 주차장 카메라 | event 값에 따라 입차 · 출차 · 번호판 갱신 처리 | /api/parking/entry, /exit, /update-plate |
| POST | /api/check-plate | 입구 카메라 | 등록 차량 확인 + 차단기 개방 여부 반환 | /api/gate/check |
| POST | /api/entry-log | 입구 장비 | 입구 통과 기록 저장 | /api/gate/log |
| GET | /api/gate/control | 입구 장비 | 관리자 상시 개방 설정 조회 | /api/gate/control |
| GET | /api/gate/status | 아두이노 차단기 | 번호판 기준 차단기 개방 여부 조회 | /api/gate/check |
| GET | / | - | 서버 동작 확인 | - |

/api/event의 event 값은 네 가지입니다.

| event | 의미 |
|---|---|
| entry_quick | 차가 칸에 들어온 순간, 번호 인식 전에 먼저 "주차 중"으로 표시 |
| entry | OCR로 읽은 번호판과 함께 입차 저장 |
| exit | 출차 |
| update | 이미 주차된 칸의 번호판만 갱신 |

## 5. 주요 흐름

### 5.1 입차
```
차량이 칸에 들어옴
-> entry_quick: 번호 없이 먼저 PARKED로 저장 (화면에 바로 반영)
   - 이미 주차 중이면(409) 무시
   - 두 칸에 걸쳐 주차했으면(linked_zone) 옆 칸도 같이 입차 처리하고, 두 칸을 짝으로 기억
   - 번호판 역추적 시작
-> entry: OCR 번호판 도착
   -> 번호판 보정 (5.2)
   -> 칸이 이미 주차 중이면 번호판만 갱신, 비어 있으면 입차 저장
   -> OCR이 실패했다고 표시된 경우 관리자 알림 전송
   -> 보정 결과가 없으면 역추적 시작, 있으면 입구 대기 목록에서 해당 번호 제거
   -> 짝 칸이 있으면 같은 번호판으로 갱신
```

### 5.2 번호판 보정
OCR은 한두 글자를 잘못 읽는 경우가 많아서, 저장하기 전에 등록 차량 목록과 비교합니다.

```
Spring Boot에서 등록 차량 번호 목록 조회 (/api/parking/cars)
-> 목록에 똑같은 번호가 있으면 그대로 사용
-> 없으면 Levenshtein 거리(몇 글자가 다른지)가 가장 가까운 번호를 찾음
   - 가장 가까운 후보가 2대 이상이면 판단하지 않고 비워 둠 -> 역추적으로 넘김
   - 거리 2 이하면 그 등록 번호로 교체 (예: 12가1284 -> 12가1234)
   - 거리 3 이상이면 OCR 원본 그대로 사용
-> 목록 조회에 실패하면 OCR 원본 사용
```

### 5.3 입구 차단기
```
입구 카메라가 번호판 인식
-> POST /api/check-plate
-> Spring Boot /api/gate/check 호출 (등록 차량 여부 + 차단기 정책 판단)
-> 개방되는 등록 차량이면 입구 대기 목록에 (번호판, 통과 시각) 추가
-> gate_open true/false 반환 -> 차단기가 개방 여부 결정
```
Spring Boot가 오류를 내거나 연결이 안 되면 gate_open을 false로 돌려 차단기를 닫힌 상태로 둡니다.

### 5.4 번호판 역추적
주차장 카메라가 번호를 못 읽어도, 그 차는 몇 분 전에 입구 차단기를 지나며 번호가 찍혔을 가능성이 큽니다. 이 점을 이용해 입구 대기 목록과 번호 없는(UNKNOWN) 주차 기록을 짝지어 줍니다.

```
백그라운드 작업 시작 (동시에 하나만 실행)
-> 5초마다, 최대 20회 반복
   -> 입구 통과 후 10분이 지난 번호는 대기 목록에서 제거
   -> Spring Boot에서 번호 없는 주차 기록 조회 (/api/gate/unmatched)
   -> 아래 규칙으로 매칭
   -> 연결되면 /api/gate/assign-plate로 저장하고 대기 목록에서 제거, 짝 칸도 같은 번호로 갱신
```

| 입구 대기 번호 | 번호 없는 주차 기록 | 처리 |
|---|---|---|
| 1개 | 1개 | 바로 연결 |
| 1개 | 여러 개 | 가장 최근에 입차한 기록에 연결 |
| 여러 개 | 1개 | 누구인지 특정할 수 없어 다음 회차까지 대기 |
| 여러 개 | 여러 개 | 관리자에게 후보 번호 목록과 함께 알림 후 종료 |

### 5.5 출차
```
출차 이벤트
-> Spring Boot /api/parking/exit 저장
-> 백그라운드 확인: 30초마다 최대 10회 칸 상태 조회
   - 비어 있으면 확인 종료
   - 아직 주차 중으로 남아 있으면 출차 요청 다시 전송
-> 입구 대기 목록에서 해당 번호 제거, 짝 칸 정보 제거
```
출차 요청이 한 번 실패해도 칸이 계속 "주차 중"으로 남지 않게 하기 위한 재확인입니다.

## 6. 설정 (config.py)

| 값 | 기본값 | 설명 |
|---|---|---|
| SPRING_BOOT_URL | 시연 서버 주소 | 요청을 전달할 Spring Boot 주소. 실행 환경에 맞게 변경 |
| APARTMENT_NO | 1 | 이 장비가 설치된 아파트 번호. 요청에 apartment_no / apartmentNo / a_no가 없으면 이 값 사용 |
| PLATE_MATCH_THRESHOLD | 2 | 번호판 보정 시 허용하는 최대 글자 차이 |
| GATE_CHECK_MINUTES | 10 | 입구 통과 후 역추적 대기 목록에 남겨 두는 시간(분) |

## 7. 실행 방법
필요한 것: Python 3, 실행 중인 Park-On Spring Boot 서버

```
pip install -r requirements.txt
uvicorn main:app --host 0.0.0.0 --port 8000
```

- 동작 확인: http://localhost:8000/
- API 문서(FastAPI 기본 제공): http://localhost:8000/docs

## 8. 알아둘 점
- 입구 대기 목록과 두 칸 주차 짝 정보는 서버 메모리에만 있어서, 서버를 재시작하면 초기화됩니다.
- Spring Boot 주소는 config.py에 직접 적혀 있으므로 환경이 바뀌면 수정해야 합니다.

## 9. 참고 링크
- 백엔드: [lth0330/graduation](https://github.com/lth0330/graduation)
- 관리자 웹: [lth0330/graduation_front](https://github.com/lth0330/graduation_front)
- FastAPI 중계 서버: [hanwooya361/server](https://github.com/hanwooya361/server) (이 저장소)
