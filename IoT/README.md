# IoT 학습 로드맵

사물 인터넷(IoT) 장치가 보낸 데이터는 어떤 과정을 거쳐 앱의 측정값이 될까? 첫 주제는 저전력 블루투스(BLE)다. 장치에 연결하는 일, 필요한 값을 찾는 일, 받은 바이트에 의미를 부여하는 일을 나누어 살펴본다.

## 학습 순서

| 순서 | 주제 | 핵심 질문 | 노트 |
| ---: | --- | --- | --- |
| 01 | BLE GATT로 센서 값 읽기 | 어떤 특성에서 값을 받아야 하며, 알림으로 받은 바이트가 어떤 측정값인지 어떻게 알 수 있을까? | [특성 발견부터 알림 바이트 해석까지](./01_11_19_BLE_GATT_and_Sensor_Data/11_19_BLE_GATT_and_Sensor_Data.md) |
| 02 | BLE 재연결과 최신값 확인 | 다시 연결된 뒤 확인한 값과 이전 값은 어떻게 구분할까? | [재구독·초기 읽기·늦은 응답 처리](./02_11_21_BLE_Reconnection_and_State_Recovery/11_21_BLE_Reconnection_and_State_Recovery.md) |
| 03 | 센서 측정 순번과 재부팅 경계 | 센서가 만든 순서를 어떻게 비교하고, 순번이 0이 된 이유를 어떻게 구분할까? | [부팅 세대와 16비트 순환 비교](./03_12_02_Sensor_Sequence_Numbers_and_Boot_Boundaries/12_02_Sensor_Sequence_Numbers_and_Boot_Boundaries.md) |
| 04 | 센서 측정 누락과 제한된 이력 복구 | 최신 온도를 읽어도 그래프가 비어 있다면 센서에 남은 기록으로 어디까지 채울 수 있을까? | [빈 순번 계산과 보관 범위별 복구](./04_12_30_Sensor_Gaps_and_Bounded_History_Recovery/12_30_Sensor_Gaps_and_Bounded_History_Recovery.md) |

바이트와 바이트 순서가 낯설다면 [문자열·인코딩의 바이트 표현](../Algorithm/02_06_String/02_06_String.md)에서 먼저 복습할 수 있다. 센서 값은 문자열이 아닐 수도 있으므로, 01에서는 같은 바이트를 어떤 규칙으로 숫자로 읽는지에 집중한다.

## 다음 학습 후보

**센서 측정 시각과 수신 시각 구분**: 연결이 끊긴 동안 측정한 값들이 한꺼번에 도착하면 그래프의 시간축에서 어디에 놓아야 할까?
