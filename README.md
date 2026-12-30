# TIL

개발 과정에서 배운 내용을 제 언어로 다시 설명하고, 나중에 빠르게 복습할 수 있도록 기록하는 학습 저장소입니다.

단순한 개념 요약보다 **왜 필요한지, 어떻게 동작하는지, 실제 코드에서 무엇을 주의해야 하는지**를 함께 남기는 것을 목표로 합니다.

> 2026-12-30 기준 · 19개 학습 분야 · 학습 노트 254개
>
> 개발 경험과 프로젝트 소개는 [GitHub 프로필](https://github.com/j-moo)에서 확인할 수 있습니다.

## Start Here

- **최신 강의노트**: [센서 측정 누락과 제한된 이력 복구](./IoT/04_12_30_Sensor_Gaps_and_Bounded_History_Recovery/12_30_Sensor_Gaps_and_Bounded_History_Recovery.md) — 최신 온도를 읽어도 그래프가 비는 이유를 살펴보고, 센서에 남은 기록으로 빈칸을 채웁니다.
- **분야별로 이어 읽기**: [IoT 로드맵](./IoT/README.md)은 센서 측정값 수신부터, [Spring Boot 로드맵](./SpringBoot/README.md)은 서버와 데이터 접근의 기초부터 시작합니다.
- **기초부터 복습**: [Java](./Java/README.md) · [TypeScript](./TypeScript/README.md) · [React](./React/README.md) — 각 로드맵의 핵심 질문을 기준으로 필요한 노트를 찾습니다.

## Recently Updated

| 주제 | 핵심 내용 | 노트 |
| --- | --- | --- |
| 센서 이력 복구 | 빈 순번 계산, 보관 한도와 스냅샷, 중복·충돌 검사, 부분 복구와 그래프 표시 | [바로가기](./IoT/04_12_30_Sensor_Gaps_and_Bounded_History_Recovery/12_30_Sensor_Gaps_and_Bounded_History_Recovery.md) |
| 센서 측정 순번 | 부팅 세대, 16비트 순환, 중복·충돌 판정, 새 기준값을 읽는 조건 | [바로가기](./IoT/03_12_02_Sensor_Sequence_Numbers_and_Boot_Boundaries/12_02_Sensor_Sequence_Numbers_and_Boot_Boundaries.md) |
| BLE 재연결 | 구독 복구, 연결 세대로 이전 콜백 구분, 초기 Read와 알림의 화면 갱신 순서 | [바로가기](./IoT/02_11_21_BLE_Reconnection_and_State_Recovery/11_21_BLE_Reconnection_and_State_Recovery.md) |
| BLE 센서 데이터 | GATT 서비스·특성 발견, 읽기와 알림의 차이, 바이트 순서와 단위 해석 | [바로가기](./IoT/01_11_19_BLE_GATT_and_Sensor_Data/11_19_BLE_GATT_and_Sensor_Data.md) |
| SSE·폴링 전환 | 관찰 세대·revision·권한 오류·복귀 마감과 상태/이력 구분 | [바로가기](./SpringBoot/57_11_18_SSE_Polling_Failover_and_State_Recovery/11_18_SSE_Polling_Failover_and_State_Recovery.md) |
| SSE 용량 계획 | 평균 활성 구독·재배치 여유·DB 재생 비용·부하 시험 합격 기준 | [바로가기](./SpringBoot/56_11_17_SSE_Capacity_Planning_and_Load_Testing/11_17_SSE_Capacity_Planning_and_Load_Testing.md) |
| SSE 재연결과 점진적 종료 | 백오프·지터·재시도 예산, 연결 슬롯·재생 한도와 커서 보존 | [바로가기](./SpringBoot/55_11_13_SSE_Reconnect_Storms_and_Graceful_Drain/11_13_SSE_Reconnect_Storms_and_Graceful_Drain.md) |
| SSE 운영 관측성 | Micrometer·PromQL, 활성 연결·종료 이유·첫 전송과 화면 반영 진단 | [바로가기](./SpringBoot/54_11_12_SSE_Observability_and_Troubleshooting/11_12_SSE_Observability_and_Troubleshooting.md) |
| SSE 통합 테스트 | 실제 HTTP 재연결, 불완전 프레임·권한 철회·구독 정리와 프록시 버퍼링 | [바로가기](./SpringBoot/53_11_10_SSE_Integration_Testing_and_Proxy_Verification/11_10_SSE_Integration_Testing_and_Proxy_Verification.md) |
| SSE 연결 다중화 | 고정 관찰 범위·벡터 커서·슬롯별 재생과 reset·자원별 권한 | [바로가기](./SpringBoot/52_11_09_SSE_Multiplexing_and_Scoped_Cursors/11_09_SSE_Multiplexing_and_Scoped_Cursors.md) |
| SSE 이벤트 이력·재생 | Last-Event-ID, 상태와 이력의 동시 저장, 보존 경계·reset·누락 복구 | [바로가기](./SpringBoot/51_11_08_SSE_Event_Replay_and_Resynchronization/11_08_SSE_Event_Replay_and_Resynchronization.md) |
| 비동기 상태 조회·폴링과 SSE | 상태 스냅샷·revision·순차 요청·재연결, SseEmitter·권한·느린 소비자와 구독 정리 | [바로가기](./SpringBoot/50_11_03_Async_Status_Polling_and_SSE/11_03_Async_Status_Polling_and_SSE.md) |
| 업로드 통합 테스트·정합성 | 효과 전·후 실패, 응답 유실·latch·조건부 SQL·rollback, 대역·DB·S3·브라우저의 검증 범위 | [바로가기](./SpringBoot/49_11_02_Upload_Integration_Testing_and_Consistency/11_02_Upload_Integration_Testing_and_Consistency.md) |
| S3 Multipart Upload·중단과 재개 | part 계획·ETag·복합 체크섬·완료 목록, 응답 유실·고정 버전 검증·Abort와 미완료 정리 | [바로가기](./SpringBoot/48_11_01_S3_Multipart_Upload_and_Resume/11_01_S3_Multipart_Upload_and_Resume.md) |
| 사전 서명 URL·직접 업로드 | 서명 요청·조건부 PUT·CORS, TypeScript 전송·실제 바이트와 버전 검증·완료 재시도 | [바로가기](./SpringBoot/47_10_31_Presigned_Direct_Upload_and_Completion_Verification/10_31_Presigned_Direct_Upload_and_Completion_Verification.md) |
| 업로드 상태 관리·격리 검사 | 상태 머신·고정 버전·lease와 시도 token, 조건부 승인·만료 차단·정리와 실패 복구 | [바로가기](./SpringBoot/46_10_28_Upload_Lifecycle_Quarantine_and_Cleanup/10_28_Upload_Lifecycle_Quarantine_and_Cleanup.md) |
| 파일 업로드 API | multipart·RequestPart·DTO와 파일 검증, 제한 읽기·비공개 저장·CSRF와 실제 서버 검증 범위 | [바로가기](./SpringBoot/45_10_26_File_Upload_Multipart_and_Validation/10_26_File_Upload_Multipart_and_Validation.md) |
| 코딩 테스트 풀이 복습 | 반복형 DFS·연결 요소·정사각형 판정, 시간 구간·대기·heapq 다익스트라와 요청 1회 사용 검증 | [풀이 목록](./problem_review/README.md) |
| HTTP Range·조건부 다운로드 | 바이트 구간·ETag·If-Range·206/304/416, 고정 버전 부분 전송과 이어받기 | [바로가기](./SpringBoot/44_10_24_HTTP_Range_and_Conditional_Downloads/10_24_HTTP_Range_and_Conditional_Downloads.md) |
| Spring Boot 입문 시리즈 | IoC·DI, MVC·REST, JDBC·JPA, 트랜잭션·테스트·보안·운영, 외부 HTTP 연동·조회 최적화·마이그레이션·동시성 제어 | [로드맵](./SpringBoot/README.md) |
| React 입문 시리즈 | TypeScript 기반 컴포넌트·라우팅·상태 관리·CRUD·Firebase 인증 경로·테스트·오류 복구 | [로드맵](./React/README.md) |
| Firebase 웹 시리즈 | SDK 설정, 데이터·파일 저장소, Authentication, 계정 수명주기, App Check, Security Rules, Emulator 테스트와 커서 페이지네이션 | [로드맵](./Firebase/README.md) |
| TypeScript 핵심 핸드북 시리즈 | 기초 타입부터 함수·객체·제네릭·고급 타입·모듈·선언 파일·타입 오류 읽기까지 | [로드맵](./TypeScript/README.md) |
| API와 JSON 데이터 분석 | HTTP 요청, API Key, 중첩 JSON 탐색, 필터링·집계·정렬, I/O와 변환 로직 분리 | [바로가기](./Python/01_23_API_JSON_Data_Analysis/01_23_API_JSON_Data_Analysis.md) |
| NumPy·Pandas·Matplotlib | 배열 연산, DataFrame 전처리, 결측치 처리, 그룹 집계, 시계열 분석과 시각화 | [바로가기](./Python/01_30_NumPy_Pandas_Matplotlib/01_30_NumPy_Pandas_Matplotlib.md) |
| Vue JWT 인증 | Vue와 DRF 환경에서 JWT 인증 흐름과 사용자 상태 관리 | [바로가기](./Vue/06_12_JWT/06_12_JWT_lecture_note.md) |
| FastAPI | API 기초, 모델 서빙, API Gateway와 멀티모달 연동 | [바로가기](./FastAPI/05_22_FastAPI/05_22_FastAPI.md) |
| GitHub Actions CI | TypeScript·React 품질 검사와 Firebase Security Rules 테스트 자동화 | [로드맵](./Git/README.md) |
| Java 입문 시리즈 | 실행 환경·기본 문법·객체지향·컬렉션·예외·제네릭을 처음부터 연결해 학습 | [로드맵](./Java/README.md) |
| 웹 접근성 기초 | 시맨틱 HTML, 키보드·focus, 폼, ARIA와 React 동적 상태 접근성 | [로드맵](./Web/README.md) |
| 브라우저 웹 보안 기초 | SOP·CORS·cookie·XSS·CSRF·CSP와 React·Firebase의 신뢰 경계 | [로드맵](./Web/README.md) |
| Windows·Python 개발환경 | PowerShell 실행 정책, Conda 가상환경, 환경 정의 파일과 PEP 8 | [바로가기](./Python/08_17_Python_Development_Environment/08_17_Python_Development_Environment.md) |
| SQL 쿼리 해석 | GROUP BY의 결과 행, 스칼라 서브쿼리, EXISTS·NOT EXISTS, LIKE ESCAPE | [바로가기](./DB/08_17_SQL_Query_Reading/08_17_SQL_Query_Reading.md) |
| Hadoop·MapReduce | HDFS 블록·복제·장애 허용성과 Map·Shuffle·Combine·Reduce 흐름 | [로드맵](./DataEngineering/README.md) |
| UX/UI 설계 | 사용자 흐름, 라우팅, 화면 상태, 컨셉보드와 디자인 시스템 | [로드맵](./Web/README.md) |
| AI 코딩 도구 협업 | 범위·맥락·권한·인증 경로와 검증 가능한 완료 조건 | [바로가기](./ai/08_17_AI_Coding_Assistant_Workflow/08_17_AI_Coding_Assistant_Workflow.md) |
| JavaScript 배열 리팩터링 | map 반환값, 빈 배열 조건, splice·reduce와 읽기 좋은 개선 기준 | [바로가기](./Javascript/08_18_JavaScript_Array_Refactoring/08_18_JavaScript_Array_Refactoring.md) |
| JavaScript 문자열·2차원 배열 | 숫자 문자 판별, filter·map 구분, 열 추출과 행렬 계산 | [바로가기](./Javascript/08_19_JavaScript_String_and_2D_Array/08_19_JavaScript_String_and_2D_Array.md) |
| Oracle 계층형 쿼리 | START WITH·CONNECT BY·PRIOR와 LEVEL·순환·형제 정렬 | [바로가기](./DB/08_20_Oracle_Hierarchical_Query/08_20_Oracle_Hierarchical_Query.md) |
| JavaScript 참조·복사·불변성 | 객체 참조, 얕은·깊은 복사, 중첩 갱신과 structuredClone | [바로가기](./Javascript/08_22_JavaScript_Reference_Copy_and_Immutability/08_22_JavaScript_Reference_Copy_and_Immutability.md) |
| JavaScript 객체·다차원 배열 문제 해결 | 동적 키, 속성 검사, spread, map 인덱스, 행렬 대각선과 차원 순회 | [바로가기](./Javascript/08_23_JavaScript_Object_and_Multidimensional_Array_Problem_Solving/08_23_JavaScript_Object_and_Multidimensional_Array_Problem_Solving.md) |
| JavaScript 비동기 요청 제어 | Promise 동시성, 요청 취소, 경쟁 상태와 debounce | [바로가기](./Javascript/08_24_JavaScript_Async_Concurrency_and_Request_Control/08_24_JavaScript_Async_Concurrency_and_Request_Control.md) |

## Learning Timeline

2026년 7월 3일을 기준점으로, 12월 30일까지 **142개의 노트**를 추가했습니다. 아래는 이 기간의 학습 흐름이며 프로필 갱신 날짜와는 별도로 관리합니다.

| 기간 | 학습 축 | 주요 내용 |
| --- | --- | --- |
| 2026.07.04–07.07 | Python·Django·DB | 데이터 크롤링, 고급 Model/Form, 데이터베이스 모델링과 정규화 |
| 2026.07.08–07.23 | Java | 문법, 배열, I/O, 클래스·객체, 상속·인터페이스, 예외 처리, 컬렉션, 함수형 프로그래밍 |
| 2026.07.24–07.26 | TypeScript | 타입 기초, 함수·객체, 제네릭, 고급 타입, 클래스, 모듈과 학습 순서 정리 |
| 2026.07.26–08.11 | React·Firebase | 라우팅·상태 관리·CRUD, Firebase 인증·계정 수명주기·App Check·Rules·Emulator 테스트·커서 페이지네이션·오류 복구 |
| 2026.08.09 | TypeScript | 선언 파일, 외부 라이브러리 타입, 전역·모듈 보강, 선언 생성과 배포 |
| 2026.08.12 | GitHub Actions | TypeScript·React 자동 검사와 Firebase Emulator 기반 Security Rules 테스트 CI |
| 2026.08.13 | React·TypeScript | Hook·폼·상태 공유·Context·스타일 개념 보강과 타입 시스템 사고방식·오류 읽기 |
| 2026.08.14 | Java | 처음 학습자를 위한 전체 안내서와 제네릭·와일드카드·타입 안전성 심화 정리 |
| 2026.08.15 | Web·React | WCAG 원칙, 시맨틱 HTML, 키보드·focus, 폼과 동적 UI 접근성 |
| 2026.08.16 | Web·React·Firebase | 브라우저 origin 보안, CORS·cookie·XSS·CSRF·CSP와 서버 신뢰 경계 |
| 2026.08.17 | Python·DB·Data Engineering·Web·AI | 개발환경, SQL 쿼리 해석, Hadoop·MapReduce, UX/UI 설계, AI 코딩 도구 협업 |
| 2026.08.18 | JavaScript·DB | 배열 리팩터링과 스칼라 서브쿼리 보강 |
| 2026.08.19–08.20 | JavaScript·DB | 문자열·2차원 배열 처리와 Oracle 계층형 쿼리 |
| 2026.08.21 | Spring Boot | Java·Maven/Gradle·HTTP·DB·IoC/DI·Bean과 첫 프로젝트 실행 구조 사전 학습 |
| 2026.08.22 | JavaScript·React | 객체 참조, 얕은·깊은 복사와 불변 상태 갱신 |
| 2026.08.23 | JavaScript | 객체의 동적 키·속성 검사와 2·3차원 배열 문제 해결 패턴 |
| 2026.08.24 | JavaScript·Web API | Promise 동시성, 요청 취소, 경쟁 상태와 debounce |
| 2026.08.25 | Spring Boot | Initializr 생성 옵션, 프로젝트 구조, Wrapper와 첫 애플리케이션 실행 |
| 2026.08.26 | Spring Boot | IoC 컨테이너, Bean 등록, 생성자 주입, 다중 후보와 순환 의존성 진단 |
| 2026.08.28 | Spring Boot | 내장 서버, DispatcherServlet, Controller 매핑, HTTP 메시지 변환과 요청·응답 흐름 |
| 2026.08.29 | Spring Boot | 자원 중심 URI, HTTP 메서드·상태 코드, 요청·응답 DTO와 JSON API 계약 설계 |
| 2026.09.01 | Spring Boot | Bean Validation, 검증 계층, 사용자 정의 예외, ProblemDetail과 일관된 오류 응답 |
| 2026.09.02 | Spring Boot | 외부 설정 우선순위, ConfigurationProperties, Profile, 환경 변수와 비밀값 관리 |
| 2026.09.03 | Spring Boot | JDBC·DataSource·연결 풀부터 JPA·Hibernate·Spring Data Repository까지 데이터 접근 계층 |
| 2026.09.05 | Spring Boot | Entity 생명주기, 변경 감지·flush, 연관관계 주인, 지연 로딩·N+1과 DB 재조회 테스트 |
| 2026.09.06 | Spring Boot | Service 트랜잭션 경계, 예외별 rollback, 프록시·전파, 격리 수준과 실패 경로 통합 테스트 |
| 2026.09.06 | Spring Boot | 단위·MVC·JPA·전체 구성 테스트, MockitoBean, HTTP 계약과 테스트 격리 |
| 2026.09.07 | Spring Boot | Security 필터, 인증·인가, 비밀번호 해시, HTTP Basic, CSRF와 허용·거부 테스트 |
| 2026.09.08 | Spring Boot | 로그 레벨·민감 정보, Actuator 접근·노출·권한, liveness·readiness, 메트릭과 안전한 종료 |
| 2026.09.09 | Spring Boot | RestClient·전송 팩터리, timeout, HTTP·전송·응답 오류 분류, 클라이언트 테스트와 재시도 판단 |
| 2026.09.10 | Spring Boot | HTTP Interface 선언·프록시·RestClient 연결, 요청 매핑·오류 정책 이전과 클라이언트 계약 테스트 |
| 2026.09.11 | Spring Boot | 페이지·크기 입력 제한, 정렬 허용 목록·동점 기준, Page/Slice·응답 DTO와 MVC·JPA 조회 테스트 |
| 2026.09.12 | Spring Boot | 커서 기반 조회·복합 정렬 키, size + 1·다음 커서, 입력 검증과 삽입·삭제 시 탐색 경계 |
| 2026.09.13 | Spring Boot | Entity·DTO 조회 차이, 인터페이스·record Projection, SQL 관찰과 커서 계약 유지 |
| 2026.09.14 | Spring Boot | N+1 재현, 일반 join·fetch join·EntityGraph, 컬렉션 페이징과 부모 ID 기반 2단계 조회 |
| 2026.09.16 | Spring Boot | Batch Fetching 설정·Entity와 컬렉션의 묶음 단위, 후보·캐시·접근 순서와 조회 전략 비교 |
| 2026.09.17 | Spring Boot | PostgreSQL 실행 계획·복합 인덱스·탐색과 정렬 비용, 커서 경계와 결과 유지 검증 |
| 2026.09.19 | Spring Boot | Flyway 버전·체크섬·적용 이력, 기존 데이터 보충, 검증·복구와 배포 호환성 |
| 2026.09.20 | Spring Boot | JPA `@Version`, lost update 감지, 트랜잭션 rollback과 409·412 충돌 응답 |
| 2026.09.21 | Spring Boot | 비관적 행 잠금·조건부 UPDATE, 재고 차감, 잠금 대기·교착과 제한된 재시도 |
| 2026.09.22 | Spring Boot | 멱등성 키·요청 fingerprint·DB 유일 제약, 같은 payload의 응답 재생과 동시 요청 테스트 |
| 2026.09.23 | Spring Boot | Transactional Outbox, lease 기반 polling relay, 재시도·중복 전달·consumer inbox와 순서 정책 |
| 2026.09.26 | Spring Boot | Saga choreography·orchestration, forward retry·보상, 멱등 participant와 수동 복구 상태 |
| 2026.09.28 | Spring Boot | connect·read timeout과 업무 deadline, 멱등성 기반 재시도·backoff·jitter, circuit breaker·Bulkhead 경계 |
| 2026.09.29 | Spring Boot | Bulkhead·Rate Limiter, 동시성·호출량·유한 queue, decorator 순서·허가 반환·다중 서버 집계 |
| 2026.09.30 | Spring Boot | Spring Cache·Caffeine, hit/miss·키·쓰기 후 만료·무효화, 프록시·commit·다중 서버와 Ticker 테스트 |
| 2026.10.01 | Spring Boot | Redis 공유 캐시·키 prefix·직렬화·TTL, commit 후 삭제·동시 miss·장애 정책과 공유 테스트 |
| 2026.10.02 | Spring Boot | `@Async` 프록시·전용 실행기·대기열·제출 거절·Future 실패, 트랜잭션·종료 경계와 포화 테스트 |
| 2026.10.03 | Spring Boot | `@Scheduled` 주기·cron·시간대, 스케줄러 선택·중복 결과 보호와 실패·누락 복구 |
| 2026.10.04 | Spring Boot | Spring Batch 업무 식별·chunk 트랜잭션·체크포인트, CSV 적재와 실패 후 재시작·결과 검증 |
| 2026.10.05 | Spring Boot | Spring Batch retry·skip·filter 구분, 트랜잭션 경계·허용 누락·종료 상태와 결과 검증 |
| 2026.10.06 | Spring Boot | Batch DB Reader·고유 정렬 키·안정적인 페이징, 값 스냅샷 발행·재개 테스트와 입력·결과 대조 |
| 2026.10.07 | Spring Boot | Batch Partitioning·입력 범위·실행별 Reader와 상태, 자원 한도·부분 실패·재시작과 경계 테스트 |
| 2026.10.08 | Spring Boot | Batch JDBC 통합 테스트·SQL 뒤 실패·rollback, 같은 Instance 재시작·입력 보존·최종 값 대조와 병렬·프로세스 시험 구분 |
| 2026.10.09 | Spring Boot | Batch 실행 조회·최신 시도 확인, stop·restart·recover·abandon, 실행 주체 격리·관찰·복구 시험과 이력 보존 |
| 2026.10.11 | Spring Boot | Batch 다단계 Job·Tasklet 결과 대조, ExitStatus별 분기·종료 정책, 완료 Step의 재수행·재개 위치와 흐름 테스트 |
| 2026.10.12 | Spring Boot | Batch ExecutionContext 범위·저장 경계, 요약 승격·strict·소비자 계약 검사, 변경 감지·직렬화·재시작과 새 프로세스 검증 |
| 2026.10.15 | Spring Boot | Batch 비공개 CSV·파일 Writer 재시작, 바이트·건수·체크섬 검증, 원자적 이동과 공개 이력의 실패 경계·복구 |
| 2026.10.20 | Spring Boot | Batch 객체 스토리지·조건부 PUT·SHA-256·버전 대조, 응답 유실·DB 공개 확정 실패와 멱등 복구 |
| 2026.10.23 | Spring Boot | 파일 다운로드·소유자와 READY·고정 버전, HTTP 헤더·스트리밍 close/abort·전송 실패와 사전 서명 URL |
| 2026.10.24 | Spring Boot | HTTP Range·206/416·ETag·조건부 요청, 고정 버전 부분 전송·HEAD와 클라이언트 이어받기 검증 |
| 2026.10.25 풀이·10.26 정리 | Algorithm | 8방향 연결 묶음·정사각형 판정, 시간 제한 참가권 교환·가장 이른 도달 시각과 다익스트라·독립 구현 비교 |
| 2026.10.26 | Spring Boot | 파일 업로드·multipart와 JSON part, 크기·이름·UTF-8 검증·비공개 저장 경계·CSRF와 MockMvc/실제 서버 검증 구분 |
| 2026.10.28 | Spring Boot | 업로드 상태·격리 검사·고정 버전, lease·token·조건부 승인, 만료와 실제 삭제·미완료 객체 복구 |
| 2026.10.31 | Spring Boot·TypeScript | 사전 서명 직접 PUT·CORS·체크섬·조건부 쓰기, 고정 버전 대조·중복 완료·응답 유실과 만료 복구 |
| 2026.11.01 | Spring Boot·TypeScript | S3 Multipart Upload·part 계획·서명·manifest 대조, 복합 체크섬·고정 버전 검증·재개·Abort와 미완료 정리 |
| 2026.11.02 | Spring Boot·TypeScript | 업로드 실패 주입·응답 유실·재전송 회귀 검사, JDBC 동시 완료·취소·rollback 실험과 S3·브라우저 검증 경계 |
| 2026.11.03 | Spring Boot·TypeScript | 비동기 상태 스냅샷·revision, 순차 폴링·SSE·재연결·조회 권한·구독 정리와 클라이언트 회귀 검사 |
| 2026.11.08 | Spring Boot·PostgreSQL | SSE 이벤트 재생, 자원별 커서·보존 경계·reset과 화면 상태 회귀 검사 |
| 2026.11.09 | Spring Boot·JavaScript | SSE 연결 다중화, 고정 구독 범위·벡터 커서·자원별 재생과 권한 철회 |
| 2026.11.10 | Spring Boot·JavaScript | SSE 통합 테스트, 실제 로컬 HTTP 재연결·권한 철회·연결 정리와 프록시 버퍼링 비교 |
| 2026.11.12 | Spring Boot·Prometheus | SSE 운영 지표, 연결 수명·종료 사유·첫 전송과 화면 반영 진단 |
| 2026.11.13 | Spring Boot·JavaScript | SSE 재시도 정책·지터·시간 예산, 연결 슬롯과 배포 중 점진적 종료 |
| 2026.11.17 | Spring Boot·JavaScript | SSE 평균 활성 연결·배포 여유·재생 조회량과 부하 시험 합격 기준 |
| 2026.11.18 | Spring Boot·JavaScript | SSE에서 폴링으로 전환, 관찰 세대와 revision 비교, 상태 확인 후 스트림 복귀 |
| 2026.11.19 | IoT | BLE에서 센서 특성 찾기, 한 번 읽기와 알림 구독, 바이트열을 측정값으로 해석하는 방법 |
| 2026.11.21 | IoT | BLE 재연결과 구독 복구, 이전 콜백 차단, Read와 Notify로 현재 연결의 값 확인 |
| 2026.12.02 | IoT | 센서 측정 순번, 순환과 재부팅 구분, 비교 불가 시 기준값 확인 |
| 2026.12.30 | IoT | 센서 측정 누락과 제한된 이력 복구, 현재 온도와 과거 그래프의 갱신 기준 |

## Learning Areas

| 분야 | 내용 | 노트 |
| --- | --- | ---: |
| [Python](./Python) | 문법, 함수, 자료구조, 객체지향, API·JSON, 데이터 분석, Windows·Conda 개발환경 | 12 |
| [Algorithm](./Algorithm) | 배열, 문자열, 스택, 큐, 트리와 문제 해결 전략 | 16 |
| [Problem Review](./problem_review) | 알고리즘 문제 풀이·접근 과정 복기, 격자 연결 요소와 시간 제한 교환·실행 검증 | 25 |
| [Web](./Web) | HTML, CSS, 레이아웃, Bootstrap, 반응형 웹, 접근성, 브라우저 보안, UX/UI 설계 | 7 |
| [JavaScript](./Javascript) | 문법, DOM, 이벤트, 객체·다차원 배열, 불변성과 비동기 요청 제어 | 11 |
| [TypeScript](./TypeScript) | 정적 타입 검사, 함수·객체, 제네릭, 고급 타입, 클래스, 모듈, 선언 파일, 오류 읽기 | 8 |
| [React](./React) | 컴포넌트, Hook, 라우팅, 상태 관리, CRUD, Firebase 연동·보호 경로·테스트·오류 복구 | 29 |
| [Firebase](./Firebase) | SDK 설정, Firestore, Realtime Database, Storage, Authentication, 계정 수명주기, App Check, Rules, Emulator, 고급 query | 10 |
| [Vue](./Vue) | Vue 3, Composition API, Router, Pinia, JWT | 11 |
| [DB](./DB) | 관계형 데이터베이스, SQL, 모델 관계, 쿼리 해석과 Oracle 계층형 조회 | 9 |
| [Django](./Django) | Django, ORM, 인증, DRF 기반 API 개발 | 13 |
| [FastAPI](./FastAPI) | API 기초, 모델 서빙, API Gateway, 멀티모달 연동 | 1 |
| [AI](./ai) | 머신러닝, LLM, RAG, Fine-tuning, 모델 활용과 AI 코딩 도구 협업 | 17 |
| [Data Engineering](./DataEngineering) | HDFS 분산 저장, 장애 허용성과 MapReduce 배치 처리 | 1 |
| [IoT](./IoT) | 저전력 블루투스(BLE), GATT 서비스·특성, 센서 데이터 해석·재연결·측정 순번·이력 복구 | 4 |
| [Java](./Java) | Java 문법, 객체지향, 컬렉션, 제네릭, 예외 처리와 함수형 프로그래밍 | 17 |
| [Spring Boot](./SpringBoot) | IoC·DI, MVC·REST, JDBC·JPA·트랜잭션·테스트·보안·운영, 외부 HTTP·조회·마이그레이션·동시성·메시지·resilience·캐시·비동기·스케줄링·Batch·업로드·다운로드·실패 검증·SSE 재생·관측성·용량 계획·폴링 전환 | 58 |
| [Git](./Git) | 버전 관리, 원격 저장소와 GitHub Actions CI | 3 |
| [Markdown](./markdown) | Markdown 문법과 문서 작성 연습 | 2 |

현재 총 **254개의 학습 노트**를 관리하고 있습니다. README·작성 프롬프트·점검 보고서는 학습 노트 수에서 제외합니다.

## Current Focus

프로젝트에서 접하는 기술을 공부할 때는 **다른 예제에도 적용할 수 있는 원리와 검증 방법**을 TIL에 남깁니다. 프로젝트별 작업 이력은 별도로 관리합니다.

1. **IoT·센서 통신**: BLE로 받은 측정의 순서를 비교하고, 센서에 남은 기록으로 그래프의 빈 구간을 복구합니다. 다음 후보는 센서 측정 시각과 수신 시각 구분입니다.
2. **Spring Boot·외부 연동·운영**: 이 분야의 다음 후보는 상태 폴링의 조건부 GET·ETag와 304입니다. 표현이 바뀌지 않았을 때 본문 전송을 줄이고 마지막 확인값을 관리하는 방법을 다룹니다.
3. **Java 기반 강화**: 객체지향·컬렉션·제네릭을 복습하고 Entity의 동일성·동등성 문제로 연결합니다.
4. **React·TypeScript·Firebase 복습**: 타입 계약, 비동기 상태, 인증·인가, 접근성·오류 복구를 실제 사용자 흐름으로 설명합니다.
5. **학습 기록의 재현성**: 설명용 코드와 실행 가능한 코드를 구분하고, 문서 링크·집계·유지보수 도구를 검사합니다.

기존 데이터 분석·AI·알고리즘 학습 기록은 위의 분야별 목록과 학습 이력에서 이어서 확인할 수 있습니다.

## How I Write

각 노트는 가능한 한 다음 흐름으로 정리합니다.

1. 학습 주제가 해결하려는 문제와 전체 흐름을 먼저 파악합니다.
2. 핵심 개념을 처음 배우는 사람도 이해할 수 있도록 풀어 설명합니다.
3. 예제와 코드를 관련 개념 바로 옆에 배치하고 실행 흐름을 해설합니다.
4. 자주 발생하는 실수와 디버깅 기준을 함께 기록합니다.
5. 마지막에는 핵심 요약과 질문을 남겨 스스로 이해도를 확인합니다.

## Repository Structure

```text
TIL/
├── Python/          # Python, API·JSON, 데이터 분석
├── Algorithm/       # 자료구조와 알고리즘 강의
├── problem_review/  # 알고리즘 문제 풀이 기록
├── Web/             # HTML, CSS, 반응형 웹, 접근성과 브라우저 보안
├── Javascript/      # JavaScript와 DOM
├── TypeScript/      # 정적 타입 검사와 안전한 JavaScript 개발
├── React/           # 컴포넌트, state, JSX와 React 개발 환경
├── Firebase/        # Firestore, Realtime Database, Storage와 보안 규칙
├── Vue/             # Vue 생태계, JWT와 프론트엔드
├── DB/              # 데이터베이스와 SQL
├── Django/          # Django와 DRF
├── FastAPI/         # FastAPI와 모델 서빙
├── ai/              # 머신러닝과 생성형 AI
├── DataEngineering/ # HDFS와 MapReduce 기반 분산 데이터 처리
├── IoT/             # BLE 통신과 센서 데이터 해석
├── Java/            # Java 문법, 객체지향과 표준 라이브러리
├── SpringBoot/      # Spring Boot, Spring MVC와 데이터 접근
├── Git/             # Git과 버전 관리
└── markdown/        # 문서 작성 연습
```

## Note

라이브러리나 프레임워크의 API는 버전에 따라 달라질 수 있습니다. 각 문서의 환경과 공식 문서를 함께 확인하며 내용을 계속 보완합니다.

문서 유지보수에는 [읽기 전용 점검 도구](./scripts/check_notes.py)를 사용합니다. Python 3.10 이상에서 실행합니다.

```powershell
python scripts/check_notes.py
python -B -m unittest discover -s scripts -p 'test_*.py' -v
```

점검 범위와 수정·미검증 항목은 [2026-09-05 저장소 점검 기록](./docs/2026_09_05_Repository_Review.md)에 남겼습니다. 강의의 모든 코드 블록을 실행한 결과와 문서 정적 검사 결과는 구분합니다.
