---
layout: post
title: "API가 뭔지 Postman으로 눈에 보이게 — 요청 영역과 응답 영역, 그리고 Body의 key"
date: 2026-12-15 13:00:00 +0900
categories: [웹개발]
tags: [api, postman, rest, json, dto, request, response]
---

오늘은 API를 Postman으로 직접 호출해 보며 요청(request)과 응답(response)을 구분했다. 로코리에서 화면이 서버와 주고받던 일이 도구 안에서 어떻게 보이는지 대응해서 정리했다.

<!--more-->

## 상황 (Situation)

한 달 동안 프런트에서 `/api/**`를 호출하는 화면을 만들었지만, 요청이 어떤 칸에 담겨 가는지는 화면 코드 안에서만 봤다. Postman은 같은 요청을 칸으로 나눠서 보여준다.

## 배운 내용 (Task)

- Postman 화면에서 **요청 영역**과 **응답 영역**을 구분하기
- GET의 Query Params와 POST의 Body가 담기는 곳
- Body의 key와 백엔드 이름이 일치해야 하는 이유

## 정리한 내용 (Action)

### 화면은 위가 요청, 아래가 응답

수업에서는 `GET localhost:8080/entity/reservations`(예매 목록 조회)로 시작했다.

| 영역 | 칸 | 의미 |
| --- | --- | --- |
| 요청(request) | 메서드 · 주소, Docs, Params, Authorization, Headers, Body, Scripts, Settings | 프런트가 API를 요청할 때 설정하는 공간 |
| 응답(response) | Body, Cookies, Headers, Test Results | 백엔드가 응답한 결과가 보이는 영역 |

응답 Body는 JSON으로 보고, Preview나 Visualize로도 볼 수 있다.

### GET은 Params, POST는 Body

- **Params(Query Params)**: 주소 뒤에 `?key=value`로 붙는 값을 Key/Value 칸에 넣는다.
- **Body**: 요청에 같이 담아 보낼 값이다. `raw`에서 JSON 형태로 쓴다.

```json
POST localhost:8080/entity/reservations

{
  "seat": "B-7",
  "name": "홍길동",
  "pwd": "1234"
}
```

### key는 백엔드 이름과 맞아야 한다

이 날 가장 중요하게 적은 문장이다. Body JSON의 **key는 백엔드의 DTO 필드명, 또는 매개변수 이름과 반드시 일치**해야 한다. `seat`을 `seatNo`로 보내면 서버는 그 값을 못 받고, 그 자리는 `null`이 된다.

```java
public record ReservationRequest(String seat, String name, String pwd) {}
```

로코리에서 API 계약 문서(`CONTRACTS_API.md`)가 기준이 되는 이유가 이것이다. 필드 이름 하나가 다르면 프런트와 백엔드가 서로 다른 말을 하게 된다.

## 결과 (Result)

화면 코드에서 `fetch`로 부르던 일을 Postman의 칸과 대응해서 이해했다. 응답이 이상할 때는 요청 영역을 보고, 서버가 안 받는다면 key 이름부터 확인하면 된다.

## 더 학습하면 좋은 개념

- 상태 코드(200 · 201 · 400 · 401 · 404)로 응답 읽기
- Authorization 칸과 세션 쿠키 · CSRF 토큰
- Collection으로 요청을 모아 두고 반복 테스트하기

같은 날 회원 관리 예제도 다뤘는데, 그 부분은 다음 글에서 따로 정리할 예정이다.
