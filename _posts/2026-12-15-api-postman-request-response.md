---
layout: post
title: "API 명세는 누가 먼저 만드나 — REST 설계, 상태 코드, Postman과 Swagger"
date: 2026-12-15 13:00:00 +0900
categories: [웹개발]
tags: [api, rest, postman, swagger, springdoc, openapi, dto, responseentity]
---

오늘은 프런트와 백엔드가 주고받는 API를 REST 규칙으로 설계하고, Postman으로 요청과 응답을 확인하고, Swagger(springdoc)로 명세서를 자동으로 만드는 흐름을 한 번에 배웠다. 핵심은 "백엔드가 아직 완성되지 않아도 프런트와 백엔드가 서로의 API를 확인할 수 있게 하는 것"이었다.

<!--more-->

## 상황 (Situation)

로코리에서 화면은 `/api/**`를 호출했고, 응답 모양은 저장소의 계약 문서(`CONTRACTS_API.md`)가 기준이었다. 그런데 그 문서는 사람이 손으로 쓰는 것이라, 코드와 어긋날 수 있다는 걱정이 있었다. 오늘 수업은 그 문제를 도구로 푸는 방법이었다.

## 배운 내용 (Task)

- REST 설계 규칙: URI는 자원(명사), HTTP 메서드는 행위(동사)
- `ResponseEntity`로 상태 코드 · 헤더 · 바디를 직접 정하기
- Postman에서 요청 영역과 응답 영역 구분하기
- Swagger(springdoc)로 API 명세서를 코드에서 만들기
- 명세서를 중심으로 프런트와 백엔드가 일하는 순서

## 정리한 내용 (Action)

### REST 설계: URI에는 동사를 넣지 않는다

`/getReservation`, `/doReserve`, `/cancelReservation`처럼 동사를 URI에 넣지 않는다. 자원은 URI로, 행위는 메서드로 나타낸다. 수업 예제는 예매(reservation) API였다.

| 하고 싶은 일 | 메서드 | URI | 성공 | 실패 |
| --- | --- | --- | --- | --- |
| 예매 목록 | GET | `/entity/reservations` | 200 OK | |
| 예매 상세 | GET | `/entity/reservations/{no}` | 200 OK | 404 Not Found |
| 예매하기 | POST | `/entity/reservations` | 201 Created + `Location` | 409 Conflict (이미 팔린 좌석) |
| 좌석 변경 | PUT | `/entity/reservations/{no}` | 200 OK | 404, 409 |
| 예매 취소 | DELETE | `/entity/reservations/{no}` | 204 No Content | 404 |

### 같은 실패도 이유마다 상태 코드가 달라야 한다

수업에서 가장 인상 깊었던 부분이다. 20시 정각에 좌석 하나를 수만 명이 동시에 누르면 성공하는 사람은 한 명이다. 나머지에게 무엇을 돌려줄까.

| 응답 | 프런트가 띄울 말 | 맞는가 |
| --- | --- | --- |
| 500 Internal Server Error | "서버 점검 중입니다" | 서버는 멀쩡하다. 거짓말이다 |
| 404 Not Found | "없는 좌석입니다" | 좌석은 분명히 있다 |
| **409 Conflict** | "이미 선택된 좌석입니다" + 배치도 새로고침 | 요청은 올바르지만 지금 상태와 충돌한다 |

없는 예매 번호로 조회했는데 500이 오던 버그 사례도 나왔다. `.get(0)`으로 꺼내면 `IndexOutOfBoundsException`이 터지고 Spring은 500을 보낸다. 하지만 진짜 상황은 "그런 예매는 없다"이므로 404여야 한다. **상태 코드는 프런트가 어떤 화면을 보여줄지 정하는 신호다.**

```java
Optional<ReservationDTO> found = findReservation(reservationNo);
if (found.isEmpty()) {
    return ResponseEntity
            .status(HttpStatus.NOT_FOUND)
            .body(new ResponseMessage(404, reservationNo + "번 예매 내역은 존재하지 않습니다.", null));
}
```

실패도 성공과 같은 응답 모양(`ResponseMessage`)으로 보내서, 프런트가 한 가지 형태만 처리하게 한다. 이 공통 응답 템플릿은 "여러 개발자가 API를 만들 때 표준 응답 클래스 하나로 응답하게" 하려는 것이다. 로코리의 에러 응답 `{ "error": { "code", "message" } }`와 같은 생각이다.

생성은 `201 Created`와 `Location` 헤더로 새 자원의 주소를 알려주고, 수정은 `200`(바디가 없다면 `204`), 삭제는 `204 No Content`를 쓴다. 수정에 `201`은 쓰지 않는다. 새 자원이 생긴 게 아니기 때문이다. 수정은 PUT이 자원 전체를 바꾸고, 일부만 바꿀 때는 PATCH를 쓴다.

### Postman: 위는 요청, 아래는 응답

수업에서는 `GET localhost:8080/entity/reservations`(예매 목록 조회)로 시작했다.

| 영역 | 칸 | 의미 |
| --- | --- | --- |
| 요청(request) | 메서드 · 주소, Docs, Params, Authorization, Headers, Body, Scripts, Settings | 프런트가 API를 요청할 때 설정하는 공간 |
| 응답(response) | Body, Cookies, Headers, Test Results | 백엔드가 응답한 결과가 보이는 영역 |

GET은 **Params**(주소 뒤 `?key=value`)로, POST는 **Body**의 `raw` JSON으로 값을 보낸다.

```json
POST localhost:8080/entity/reservations

{ "seat": "B-7", "name": "홍길동", "pwd": "1234" }
```

Body JSON의 **key는 백엔드 DTO 필드명 또는 매개변수 이름과 반드시 일치**해야 한다. `@RequestBody`는 Jackson이 key와 변수명으로 값을 채우는데, key가 다르면 에러 없이 `null`로 들어온다. 그래서 프런트와 "key 이름"을 약속해야 한다.

### Swagger: 명세서를 코드에서 뽑는다

`springdoc-openapi-starter-webmvc-ui` 의존성을 추가하고 `OpenAPI` 빈 하나를 등록하면 `localhost:8080/swagger-ui/index.html`에서 API 명세서와 테스트 화면이 열린다.

```java
@Bean
public OpenAPI openAPI() {
    return new OpenAPI()
            .components(new Components())
            .info(new Info()
                    .title("예매 API 명세서")
                    .description("기획자, QA, 프론트, 백엔드 개발자들이 확인하는 명세서")
                    .version("v.1.0.0"));
}
```

설명은 어노테이션으로 코드에 붙인다.

| 어노테이션 | 붙이는 곳 | 하는 일 |
| --- | --- | --- |
| `@Tag` | 컨트롤러 | API 묶음의 이름과 설명 |
| `@Operation` | 메서드 | 한 줄 요약(summary)과 설명 |
| `@ApiResponses` / `@ApiResponse` | 메서드 | 응답할 수 있는 케이스(200 · 404 · 409 · 500)와 설명 |
| `@Parameter` | 매개변수 | 경로 변수 · 쿼리 설명과 예시 |
| `@Schema` | DTO 클래스와 필드 | 필드 설명과 `example` 값 |

예를 들어 `ReservationDTO`의 `no`에는 "예매 시 서버가 새로 부여하므로 요청에 넣은 값은 무시된다"를 적어서, 프런트가 코드를 열어 보지 않아도 알 수 있게 했다.

### 명세서를 중심으로 일하는 순서

수업에서 정리한 원칙이다.

1. **Notion에 먼저 명세서를 작성**해 놓는다.
2. 백엔드가 그 명세대로 **API 명세서(Swagger)를 만들어 놓는다**. 예제 컨트롤러가 `List`를 DB 대신 쓴 것처럼, 아직 DB가 없어도 API는 먼저 만들 수 있다.
3. 프런트는 백엔드가 만들어 놓은 것을 **실시간으로 확인하면서 구현**한다.

Swagger에는 단점도 있다. 서버가 배포되기 전까지는 프런트가 명세서를 확인할 수 없다. 그래서 Swagger 설정을 해 두고, 프런트와 백엔드가 각각 개발이 끝나지 않았더라도 서로의 API를 확인할 수 있게 하는 것이 좋다.

## 결과 (Result)

API를 "주소와 메서드, 상태 코드, 응답 모양"으로 나눠서 볼 수 있게 됐다. 요청이 이상할 때는 Postman에서 요청 칸과 응답 칸을 나눠 보고, 서버가 값을 못 받으면 key 이름부터 확인하면 된다.

로코리의 `CONTRACTS_API.md`도 같은 역할이었다. 차이는 문서를 사람이 쓰느냐, 코드에서 뽑느냐인데, 코드에서 뽑으면 코드와 문서가 어긋나지 않는 장점이 있다.

## 더 학습하면 좋은 개념

- 상태 코드 읽기: 401 · 403의 차이
- Postman Collection으로 요청을 모아 두고 반복 테스트하기
- 동시 요청에서 좌석 하나만 성공시키는 방법(DB 잠금)
- 로그인 · 세션 쿠키 · CSRF를 Authorization 칸에 연결하기

같은 날 회원 관리 예제도 다뤘는데, 그 부분은 다음에 따로 정리할 예정이다.
