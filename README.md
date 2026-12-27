# table-order

매장 테이블의 태블릿에서 메뉴를 보고 주문하거나 직원을 부르는 **테이블 오더 시스템의 백엔드 API**입니다.

주문을 받는 API 서버와 주문을 처리하는 서버를 나누고, 그 사이를 Kafka로 이었습니다. 메뉴처럼 자주 읽는 데이터는 Redis에 캐싱합니다.

> F-Lab에서 진행한 백엔드 개인 프로젝트입니다. 개발은 2025년 6월에 멈췄고, 아직 끝나지 않은 부분은 [현재 상태](#현재-상태)에 적었습니다.

## 기술 스택

| 구분 | 사용 기술 |
|---|---|
| 언어·프레임워크 | Java 17, Spring Boot 3.4.4 |
| 저장소 | MongoDB(메뉴·주문·통계), Redis(캐시·일 매출) |
| 메시지 | Apache Kafka |
| 빌드 | Gradle 멀티 모듈, `buildSrc` 컨벤션 플러그인 |
| 그 밖에 | MapStruct, Lombok, JUnit 5 |

## 구조

```text
[태블릿] ──▶ module-api ──▶ Redis(캐시) / MongoDB
                 │
                 └─ order-topic ──▶ module-kafka
                                       ├─ 메뉴·옵션·가격 확인
                                       ├─ order-status-topic ─▶ 주문 상태 저장(MongoDB)
                                       └─ order-cache-topic ──▶ 주문 내역 저장(MongoDB, Redis)
                                              ├─ order-stat-topic ──▶ 판매 수량 집계(MongoDB)
                                              └─ order-price-topic ─▶ 일 매출 집계(Redis)
```

주문 API는 주문을 Kafka에 넣고 바로 응답합니다. 가격 확인과 저장은 `module-kafka`가 이어서 하고, 태블릿은 주문 상태 API로 결과를 확인합니다.

| 모듈 | 하는 일 |
|---|---|
| `module-api` | HTTP API, API 키 인증, 메뉴 조회와 캐싱, Kafka로 주문 보내기 |
| `module-kafka` | Kafka 메시지를 받아 주문 확인, 저장, 집계 |
| `module-common` | 두 모듈이 함께 쓰는 문서(Document), DTO, Repository, Redis 설정 |

### 설계에서 신경 쓴 점

- **API 키로 매장 구분**: 요청에 매장 번호를 받지 않고, 인증 헤더의 API 키로 매장을 찾습니다. 찾은 결과는 하루 동안 캐싱합니다.
- **메뉴 캐싱**: 매장별 전체 메뉴를 Redis에 1시간 동안 둡니다. 목록 타입을 역직렬화하지 못하던 문제는 직접 만든 `ListRedisSerializer`로 해결했습니다.
- **가격 확인**: 주문에 담긴 메뉴와 옵션의 가격을 DB와 비교해, 다르면 주문을 받지 않습니다.

고민한 과정은 [개발 이슈 기록](docs/notes/development-issues.md)에 있습니다.

## API

모든 요청에 `Authorization: Bearer {apiKey}` 헤더가 필요합니다.

| 메서드 | 경로 | 설명 |
|---|---|---|
| GET | `/menu` | 카테고리별 전체 메뉴 |
| GET | `/menu/{menuId}` | 메뉴 상세와 옵션 |
| GET | `/menu/call` | 직원 호출 항목(물, 젓가락 등) |
| POST | `/order/table/{tableNum}` | 주문 |
| GET | `/order/table/{tableNum}` | 테이블의 주문 내역 |
| GET | `/order/table/{tableNum}/status` | 주문 상태 |
| DELETE | `/order/table/{tableNum}` | 테이블의 주문 내역 비우기 |
| POST | `/order/table/{tableNum}/call` | 직원 호출 |

요청과 응답의 예시는 [API 문서](API.md)에 있습니다. 설계할 때 쓴 문서라 실제 코드와 다른 곳이 있습니다. 예를 들어 직원 호출의 본문은 `{"call": [...]}`이 아니라 `["callId", ...]` 배열입니다.

## 시작하기

**필요한 것:** JDK 17, MongoDB, Redis, Kafka

기본 설정은 로컬 개발용이며 [db.yml](module-common/src/main/resources/db.yml)과 [kafka.yml](module-common/src/main/resources/kafka.yml)에 있습니다.

| 서비스 | 주소 | 계정 |
|---|---|---|
| MongoDB | `localhost:27017` | `root` / `root` |
| Redis | `127.0.0.1:6379` | `default` / `1234` |
| Kafka | `localhost:9092` | 없음 |

세 서비스를 켠 뒤, 터미널 두 개에서 각각 실행합니다. API 서버의 포트는 4300입니다.

```bash
./gradlew :module-api:bootRun
```

```bash
./gradlew :module-kafka:bootRun
```

매장을 등록하는 API가 없어 `store`, `category`, `menu`, `option`, `call` 컬렉션에 데이터를 직접 넣어야 합니다. 예시 데이터는 [module-api/src/test/resources](module-api/src/test/resources)에 있습니다. 예시의 `storeId`, `menuId` 같은 식별자는 MongoDB에서 `_id`로 저장됩니다.

```bash
curl -H "Authorization: Bearer testapikey1" http://localhost:4300/menu
```

### 빌드

```bash
./gradlew assemble
```

## 현재 상태

| 항목 | 상태 |
|---|---|
| 주문 저장과 집계 | `OrderConsumer`의 상태 비교가 잘못되어, 가격 확인을 통과한 주문도 저장 단계로 넘어가지 않습니다 |
| 주문 내역 조회 | 내역을 조회하지만 응답에 담지 않습니다 |
| 테스트 | 주문 처리를 `module-kafka`로 옮긴 뒤 `OrderServiceTest`를 고치지 않아 `./gradlew test`가 컴파일되지 않습니다 |
| 매장 등록, 메뉴 언어 변경 | API 문서에만 있고 만들지 않았습니다 |
