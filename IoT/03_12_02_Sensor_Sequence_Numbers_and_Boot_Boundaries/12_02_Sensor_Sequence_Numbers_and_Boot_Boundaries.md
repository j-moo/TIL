# 센서 측정 순번과 재부팅 경계: 65535 다음에 온 0은 새 값일까?

- 🎯 글의 목표: Read 응답과 Notify 알림이 엇갈려도 같은 기기의 측정 순서대로 값을 비교하고, 순번의 순환과 센서 재부팅을 구별한다.
- 🧩 핵심 키워드: 측정 순번, 부팅 세대, 16비트 순환, 절반 범위, 기준값 재설정
- ⭐ 중요도: 높음. 앱에 늦게 도착한 값이 센서에서 더 늦게 만들어졌다는 보장은 없다.
- 📝 한눈에 보는 내용: 연결과 측정의 번호 구분 → 특성 값에 부팅 세대와 순번 추가 → 순환 비교 → 중복·충돌·비교 불가 처리
- 🔗 관련 주제: [BLE 재연결과 최신값 확인](../02_11_21_BLE_Reconnection_and_State_Recovery/11_21_BLE_Reconnection_and_State_Recovery.md) · [IoT 학습 로드맵](../README.md)
- 🧱 선수 지식: [BLE GATT로 센서 값 읽기](../01_11_19_BLE_GATT_and_Sensor_Data/11_19_BLE_GATT_and_Sensor_Data.md)의 Read·Notify, 숫자의 바이트 순서, Python의 나머지 연산

> 기준일 2026-12-02 · Bluetooth Core 5.4와 RFC 1982를 참고한다. 형식과 저장 정책은 가상의 온도계에만 적용하는 예시다. Python 3.12에서 특성 값의 바이트 해석과 비교를 검증했다. 실제 BLE 전송과 펌웨어의 부팅 번호 저장은 검증 범위가 아니다.

## 1. 들어가며

실내 온도계에서 `23.0 °C`가 알림으로 왔다. 그 직후 `24.0 °C`가 읽기 응답으로 도착했다. 어느 쪽이 최신 측정일까? 숫자의 크기나 도착 순서만으로는 알 수 없다. 온도계가 두 값을 만든 순서를 알아야 한다.

[앞 노트](../02_11_21_BLE_Reconnection_and_State_Recovery/11_21_BLE_Reconnection_and_State_Recovery.md)는 순번이 없는 v1에서 첫 유효 알림이 오면 초기 Read를 화면에 쓰지 않았다. 이번에는 센서가 측정마다 순번을 붙이는 v2를 연습한다. 이제 알림이 먼저 와도 뒤따른 Read가 **실제로 더 나중에 만든 값**이라면 반영할 수 있다.

## 2. 핵심 개념 정리

| 확인할 것 | 필요한 이유 |
| --- | --- |
| 현재 앱 연결에서 온 값인가? | 이전 연결의 늦은 콜백을 제외한다. |
| 같은 기기에서 어느 부팅 때 만든 값인가? | 재부팅 이후 순번이 다시 `0`부터 시작하는 것을 구별한다. |
| 같은 부팅이라면 어느 측정이 앞서는가? | 순번이 끝에서 `0`으로 넘어가도 비교한다. |
| 비교할 근거가 충분한가? | 순서를 확정할 수 없으면 화면 값을 추측해서 바꾸지 않는다. |

위에서부터 확인한다. 예를 들어 이전 연결에서 온 콜백은 순번이 커도 첫 단계에서 제외한다.

## 3. 본문 정리

### 3.1 연결 세대와 센서 측정 순번은 다르다

**연결 세대**는 앱이 연결마다 붙이는 번호다. 앱이 연결을 끊었다 다시 열면 바뀌지만, 그동안 센서가 재부팅했는지는 알려 주지 않는다. **부팅 세대**는 센서가 부팅할 때마다 올리는 번호다. 이 예제에서는 같은 기기의 부팅 세대가 `7`에서 `8`이 됐다면, `8`에서 만든 값이 `7`에서 만든 어떤 값보다 뒤에 생겼다는 계약을 둔다.

**측정 순번**은 한 부팅 안에서 측정마다 붙이는 번호다. 센서는 새 측정이 확정됐을 때만 순번을 올리고, 부팅 세대·순번·온도를 하나의 측정값으로 함께 저장한다. Read와 Notify가 같은 측정을 전달하면 번호와 온도는 같아야 한다. Read 요청 횟수나 알림 재전송 횟수로 순번을 올리면, 같은 측정을 새 측정으로 잘못 분류하게 된다. [Bluetooth Core 5.4 GATT §4.8.1·§4.10](https://www.bluetooth.com/wp-content/uploads/Files/Specification/HTML/Core-54/out/en/host/generic-attribute-profile--gatt-.html)은 특성 값을 읽고 알리는 절차를 정의한다. 여기서 번호를 붙이는 규칙은 가상 온도계의 설계다.

⚠️ 주의: 부팅 세대의 숫자 크기로 앞뒤를 비교하려면 **센서가 전원을 꺼도 저장된 번호를 보존하고, 새 번호를 확정한 뒤 측정값을 내보내야 한다.** 이 예제는 부팅 세대가 같은 기기에서 재사용되거나 순환하지 않는다고 가정한다. 난수로 만든 부팅 ID는 두 부팅이 다르다는 표지는 될 수 있지만 숫자 크기로 앞뒤를 가릴 수 없다. 공장 초기화로 기존 번호를 잃었다면 기기 등록을 다시 확인하고 기준값을 새로 잡아야 한다.

### 3.2 가상 온도계의 v2 특성 값 읽기

v1은 버전과 온도만 보냈다. v2는 그 사이에 부팅 세대와 측정 순번을 넣는다. **같은 바이트 배열을 다르게 해석하지 않도록** 앱과 센서 양쪽에서 버전·길이·바이트 순서에 합의해야 한다. 다음은 `부팅 7 · 순번 65535 · -1.25 °C`를 담은 9바이트다.

| 위치(0부터) | 크기와 의미 | 예시 바이트 → 값 |
| --- | --- | --- |
| 0 | 부호 없는 1바이트, 형식 버전 | `02` → v2 |
| 1~4 | 부호 없는 4바이트, 부팅 세대(`1`부터 시작) | `07 00 00 00` → 7 |
| 5~6 | 부호 없는 2바이트, 측정 순번 | `ff ff` → 65535 |
| 7~8 | 부호 있는 2바이트, 0.01 °C 단위의 온도 | `83 ff` → -125 → -1.25 °C |

여러 바이트로 된 숫자는 작은 자리부터 놓는 **리틀 엔디언(little-endian)**을 쓴다. 아래 §3.2~3.4를 순서대로 실행하면 외부 패키지 없이 동작하는 **Python 대화형 예제**가 된다. 먼저 수신한 특성 값에서 필드를 꺼낸다. `@dataclass(frozen=True)`는 필드에 다시 대입하는 것을 막아, 순번을 비교하는 동안 원본 측정값을 바꾸지 않도록 돕는다. [Python 3.12 `struct`](https://docs.python.org/3.12/library/struct.html#format-strings) · [Python 3.12 `dataclasses`](https://docs.python.org/3.12/library/dataclasses.html#frozen-instances)

```pycon
>>> from dataclasses import dataclass
>>> from struct import Struct
>>> V2 = Struct("<BIHh")  # <: 리틀 엔디언, B: 버전, I: 부팅 세대, H: 순번, h: 음수가 가능한 온도.
>>> @dataclass(frozen=True)
... class Sample:
...     boot: int  # 어느 부팅에서 만들었는지 가리킨다.
...     seq: int  # 같은 부팅 안에서 만든 순서를 가리킨다.
...     centi_c: int  # 원본 정수를 보존해 중복·충돌 판정에 그대로 쓴다.

>>> def decode_v2(payload: bytes) -> Sample:
...     if len(payload) != V2.size or payload[0] != 2:  # 길이가 다르면 [0]을 읽지 않으므로 빈 값도 안전하게 거절한다.
...         raise ValueError("expected a 9-byte v2 sample")
...     _, boot, seq, centi_c = V2.unpack(payload)  # 검사한 버전은 버리고 비교에 필요한 필드를 얻는다.
...     if boot == 0:  # 이 형식에서 0은 아직 부팅 세대가 설정되지 않은 값이다.
...         raise ValueError("boot generation is not set")
...     return Sample(boot, seq, centi_c)  # 값 하나를 한 번에 반환한다.

>>> last = decode_v2(bytes.fromhex("02 07 00 00 00 ff ff 83 ff"))  # 문서의 16진수 표기를 바이트로 바꿔 검사한다.
>>> last
Sample(boot=7, seq=65535, centi_c=-125)
>>> last.centi_c / 100  # °C 변환은 화면에 표시할 때만 한다.
-1.25
>>> decode_v2(bytes.fromhex("01 83 ff"))  # v1을 v2로 해석하지 않는다.
Traceback (most recent call last):
    ...
ValueError: expected a 9-byte v2 sample
>>> decode_v2(bytes.fromhex("03 07 00 00 00 ff ff 83 ff"))  # 길이가 맞아도 지원하지 않는 버전이다.
Traceback (most recent call last):
    ...
ValueError: expected a 9-byte v2 sample
>>> decode_v2(b"")  # 길이 검사를 먼저 해서 빈 입력에서도 버전 위치에 접근하지 않는다.
Traceback (most recent call last):
    ...
ValueError: expected a 9-byte v2 sample
>>> decode_v2(bytes.fromhex("02 00 00 00 00 00 00 83 ff"))  # v2 길이라도 부팅 세대가 0이면 거절한다.
Traceback (most recent call last):
    ...
ValueError: boot generation is not set

```

### 3.3 같은 부팅의 16비트 순번 비교하기

2바이트 순번에는 `0`부터 `65535`까지만 넣을 수 있다. 그래서 `65535` 다음 번호는 `0`으로 돌아간다. 이 동작을 **순환(wraparound)**이라 한다. 숫자가 큰 쪽을 최신으로 고르면, 바로 이 순간에 늦게 만들어진 `0`을 놓친다.

순번을 원 위에 놓고 `(들어온 순번 - 마지막 순번) % 65536`으로 앞으로 몇 칸 떨어져 있는지 구한다. 예를 들어 `65535 → 0`의 차는 `1`, 반대 방향인 `0 → 65535`의 차는 `65535`다. 부팅 세대가 같고 두 측정 사이가 실제로 **32,768번 미만**이라는 전제에서 짧은 쪽이 앞서는 방향이다. 이 계산은 [RFC 1982 §3.2](https://www.rfc-editor.org/rfc/rfc1982.html#section-3.2)의 순환 번호 비교를 응용한 것으로 BLE의 공통 규칙은 아니다.

| 앞으로 잰 거리 | 이 예제에서의 뜻 |
| ---: | --- |
| 0 | 같은 순번이다. 온도도 같으면 중복, 다르면 충돌이다. |
| 1–32,767 | 들어온 값이 더 나중에 만들어졌다. |
| 32,768 | 양방향 거리가 같아서 순서를 정할 수 없다. 기준값을 다시 확인한다. |
| 32,769–65,535 | 반대로 돌아가는 거리가 더 짧으므로 들어온 값이 더 오래됐다. |

⚠️ 주의: 나머지 계산만으로는 비교 범위를 벗어났는지 항상 알아낼 수 없다. 실제로 `40,000`번 앞선 값도 위 표만 적용하면 오래된 값으로 보인다. 비교 범위는 **두 값이 얼마나 떨어질 수 있는지**를 제한하는 조건이다. 장기 단절이나 전송 대기로 그 조건을 확인할 수 없으면 기존 값과 비교하지 말고 기준값부터 다시 잡는다.

예를 들어 센서의 측정 간격이 최소 1초이고 **두 값의 측정 시점**이 10분 이내라는 근거가 있다면, 최대 600칸 차이이므로 비교할 수 있다. 앱에서 두 콜백을 10분 안에 받았다는 사실만으로는 부족하다. 하나가 오래 대기하던 값일 수 있기 때문이다.

### 3.4 부팅 경계를 먼저 비교하고 화면에서 사용할 결과 고르기

아래 함수는 이미 해석한 두 측정값을 받고 비교 결과만 반환한다. 들어온 값은 **같은 기기의 현재 연결**에서 유효한 Read·Notify로 받은 값이어야 한다. 부팅 세대가 다르면 순번을 비교하지 않는다. 같은 부팅에서 앞 절의 범위 조건을 확인하는 일과, 결과에 따라 기존 측정값을 바꾸는 일은 호출자가 맡는다.

```pycon
>>> def compare_sample(last: Sample, incoming: Sample) -> str:
...     if incoming.boot > last.boot:  # 새 부팅의 첫 순번이 0이어도 기존 부팅보다 나중이다.
...         return "new_boot"
...     if incoming.boot < last.boot:  # 지나간 부팅의 값으로 상태를 되돌리지 않는다.
...         return "old_boot"
...     delta = (incoming.seq - last.seq) % 65536  # 같은 부팅의 순번에서만 순환 거리를 계산한다.
...     if delta == 0:  # 같은 번호에 붙는 온도는 전달 경로와 무관해야 한다.
...         return "duplicate" if incoming.centi_c == last.centi_c else "conflict"
...     if delta == 32768:  # 정확히 반 바퀴면 비교 결과를 만들 수 없다.
...         return "ambiguous"
...     return "newer" if delta < 32768 else "older"  # 반 바퀴보다 짧은 쪽을 기준으로 방향을 정한다.

>>> wrapped = decode_v2(bytes.fromhex("02 07 00 00 00 00 00 f4 01"))  # 부팅 7, 순번 0, 5.00 °C.
>>> compare_sample(last, wrapped)  # 같은 부팅에서 65535 → 0은 한 칸 앞으로 간 것이다.
'newer'
>>> compare_sample(wrapped, last)  # 순환 직전 값이 늦게 왔다.
'older'
>>> compare_sample(wrapped, Sample(7, 2, 600))  # 늦게 도착한 초기 Read라도 더 나중에 측정한 값이면 반영할 수 있다.
'newer'
>>> compare_sample(wrapped, Sample(7, 0, 500))  # 동일 샘플을 Read와 Notify에서 모두 받았다.
'duplicate'
>>> compare_sample(wrapped, Sample(7, 0, 501))  # 같은 부팅·순번에 다른 온도가 들었다.
'conflict'
>>> compare_sample(wrapped, Sample(7, 32767, 520))  # 반 바퀴 미만의 마지막 경계다.
'newer'
>>> compare_sample(wrapped, Sample(7, 32768, 520))  # 정확히 절반은 어느 쪽도 앞서지 않는다.
'ambiguous'
>>> compare_sample(wrapped, Sample(7, 32769, 520))  # 비교 범위 안이라면 반대 방향으로 32767칸이다.
'older'
>>> compare_sample(Sample(7, 43, 500), Sample(8, 0, 510))  # 새 부팅에서는 센서가 다시 0부터 시작한다.
'new_boot'
>>> compare_sample(Sample(8, 0, 510), Sample(7, 44, 530))  # 예전 부팅의 순번이 더 커도 무시한다.
'old_boot'

```

`newer`·`new_boot`일 때 화면에 쓰고, `duplicate`·`older`·`old_boot`는 표시값을 바꾸지 않는다. `conflict`·`ambiguous`는 원인을 확인하고 기준값을 다시 잡을 신호다. 예를 들어 연결이 오래 끊겼다면, 앞 노트처럼 이전 연결의 콜백을 제외하고 현재 기기에서 **새 Read로 현재 특성 값**을 받아 기준으로 삼는다. 이 예제는 센서가 현재 측정값 하나를 제공하고 이력 알림을 재전송하지 않는다고 가정한다. 기준을 잡기 전에 도착한 알림과 기준을 새로 잡기 전에 쌓여 비교 범위를 확인할 수 없는 알림은 화면에 반영하지 않는다.

이 방식으로 화면을 복구해도 이전 측정 이력을 모두 얻는 것은 아니다. 같은 번호의 충돌이 반복되면 한 값을 임의로 고르지 말고 센서가 세 필드를 함께 저장하는지 확인한다.

저장소 루트에서 아래 명령을 실행한다. [Python `doctest`](https://docs.python.org/3.12/library/doctest.html#command-line-usage)는 문서 안 예제와 예상 출력을 직접 비교한다. Python 3.12.12에서 바이트 해석, 잘못된 형식 거절, 순환·재부팅·중복·충돌·절반 범위 판정을 확인했다. 연결 복구, 기준값을 다시 읽는 통신 절차, 실제 기기의 부팅 세대 저장은 이 함수 밖의 일이다.

```powershell
python -X utf8 -m doctest -v IoT/03_12_02_Sensor_Sequence_Numbers_and_Boot_Boundaries/12_02_Sensor_Sequence_Numbers_and_Boot_Boundaries.md
```

## 4. 적용 관점에서 다시 보기

| 증상 | 먼저 확인할 것 |
| --- | --- |
| 이전 연결의 응답이 새 화면을 바꾼다 | 서로 다른 연결의 값을 비교하기 전에 연결 세대로 콜백을 걸렀는가? |
| 센서가 재부팅한 뒤 더 작은 순번을 모두 거절한다 | 순번보다 부팅 세대를 먼저 비교하는가? |
| 오래 끊겼다가 돌아온 뒤 새 값이 오래된 값으로 판정된다 | 이전 기준값과 새 값의 거리가 절반 미만이라는 근거가 있는가? |
| 같은 순번인데 Read와 Notify의 온도가 다르다 | 같은 기기·부팅에서 온 값인가? 센서가 번호와 온도를 한 측정으로 함께 보존하는가? |

확인 순서는 **연결과 기기 → 부팅 → 측정 순번**이다. 이전 값과 비교할 근거가 없다면 화면에 남은 숫자를 마지막 확인값으로 보여 주고, 현재 특성의 새 읽기부터 시작한다.

## 5. 배운 점 / 확장 포인트

### 5.1 이번 노트의 핵심 이해

연결 번호는 앱의 수신 범위를, 부팅 세대는 순번을 비교할 범위를 정한다. 순번은 그 안에서 측정의 순서를 알려 주지만, 순환하는 숫자 두 개만으로 얼마나 많은 측정이 지나갔는지 항상 알 수는 없다.

### 5.2 이전·다음 학습과의 연결

[앞 노트](../02_11_21_BLE_Reconnection_and_State_Recovery/11_21_BLE_Reconnection_and_State_Recovery.md)의 연결 세대 검사에 측정 순서 비교를 더했다. 다음 노트인 [센서 측정 누락과 제한된 이력 복구](../04_12_30_Sensor_Gaps_and_Bounded_History_Recovery/12_30_Sensor_Gaps_and_Bounded_History_Recovery.md)에서는 화면의 최신값을 복구하는 일과 빠진 측정을 채우는 일이 어떻게 다른지 살펴본다.

### 5.3 더 파볼 만한 주제

부팅 세대를 저장하던 중 전원이 꺼져도 같은 번호가 다시 쓰이지 않게 하려면, 펌웨어는 언제 저장 성공을 확인하고 언제부터 측정값을 공개해야 할까?

### 5.4 참고 자료

- [Bluetooth SIG · Core 5.4 GATT](https://www.bluetooth.com/wp-content/uploads/Files/Specification/HTML/Core-54/out/en/host/generic-attribute-profile--gatt-.html) — §4.8.1·§4.10에서 특성 값의 읽기와 알림 절차를 구분한다.
- [RFC 1982 · Serial Number Arithmetic §3.2](https://www.rfc-editor.org/rfc/rfc1982.html#section-3.2) — 일정 비트 수의 번호를 비교할 때 정확히 절반만큼 벌어진 경우를 확인한다.
- [Python 3.12 · struct](https://docs.python.org/3.12/library/struct.html#format-strings) · [dataclasses](https://docs.python.org/3.12/library/dataclasses.html#frozen-instances) · [doctest](https://docs.python.org/3.12/library/doctest.html#command-line-usage) — 바이트의 크기·순서, 필드 재대입 방지, 대화형 예제 검사 방법을 확인한다.

## 6. 요약 정리

1. Read와 Notify로 같은 측정을 받으면 같은 순번이 와야 한다. 순번은 전송이 아니라 **측정**에 붙는다.
2. 앱의 연결 세대와 센서의 부팅 세대를 따로 본다. 부팅 순서가 확실할 때만 서로 다른 부팅을 비교한다.
3. 같은 부팅에서 `65535 → 0`은 순번이 한 칸 증가한 것이다.
4. 정확히 반 바퀴의 차는 판정할 수 없다. 비교 범위를 벗어났을 가능성이 있으면 새 기준값을 읽는다.
5. 같은 번호에 온도까지 같으면 중복이고, 온도가 다르면 충돌이다. 현재 화면을 추측으로 덮지 않는다.

🧠 기억할 것: 순번부터 비교하지 말고, 그 번호가 어느 연결과 어느 부팅에 속하는지부터 확인한다.

## 7. 미니 퀴즈 또는 체크리스트

1. 같은 기기에서 부팅 `7`, 순번 `65535` 뒤에 부팅 `7`, 순번 `0`이 왔다. 예제 조건에서 이것은 재부팅인가?
2. 마지막 값은 부팅 `8`, 순번 `1`이다. 같은 앱 연결에서 부팅 `7`, 순번 `500` 값이 늦게 왔다. 표시값을 바꿀까?
3. 같은 부팅에서 순번 `0`과 `32768`을 보았다. 나중에 받은 쪽을 최신이라고 할 수 있을까?
4. 순번 `1`은 순번 `0`보다 항상 정확히 한 번 뒤에 측정한 값인가?

<details>
<summary>정답과 해설</summary>

1. 아니다. 부팅 세대가 같고 앞으로 잰 거리가 1이다. 16비트 순번이 끝에서 0으로 돌아간 경우다.
2. 바꾸지 않는다. 순번을 비교하기 전에 부팅 세대 7이 8보다 앞선 부팅임을 확인할 수 있다.
3. 안 된다. 정확히 반 바퀴라 어느 방향도 더 짧지 않다. 현재 값을 다시 읽어 기준을 잡는다.
4. 아니다. 한 바퀴보다 더 지났을 수도 있다. 같은 부팅이고 비교 범위가 지켜질 때만 한 칸 증가로 해석한다.

</details>
