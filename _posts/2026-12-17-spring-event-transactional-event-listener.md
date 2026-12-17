---
layout: post
title: "결제가 알림 때문에 롤백된다고? — 스프링 이벤트와 @TransactionalEventListener"
date: 2026-12-17 10:30:00 +0900
categories: [Spring-Core]
tags: [spring, event, eventlistener, transactionaleventlistener, transaction, requires-new, 결합도]
---

수강 결제 예제로 도메인 사이의 결합을 이벤트로 끊어 보고, 그 이벤트가 트랜잭션과 어떻게 엮이는지를 세 단계(섹션)로 확인했다. 알림 시스템이 고장 났을 때 결제까지 롤백되던 문제가 마지막 섹션에서 풀린다.

<!--more-->

## 상황 (Situation)

수강 결제가 완료되면 해야 할 일이 둘 있다. 수강을 승인하고, 수강생에게 알림을 보낸다. 결제, 수강, 알림은 서로 다른 바운디드 컨텍스트라서, 결제 코드가 나머지를 직접 아는 구조가 맞는지를 따져 보는 수업이었다.

## 배운 내용 (Task)

- 직접 호출 구조의 문제 두 가지(결합, 트랜잭션 묶임)
- `ApplicationEventPublisher`와 `@EventListener`
- `@TransactionalEventListener`와 커밋 뒤 실행
- AFTER_COMMIT 리스너에서 DB를 바꿀 때의 함정

## 정리한 내용 (Action)

### section01. 이벤트 없이 직접 호출하기

일부러 이벤트 없이 결제 서비스가 수강과 알림을 직접 호출하게 만들었다.

```java
@Transactional
public Payment pay(Long enrollmentId, int amount) {
    Payment payment = paymentRepository.save(new Payment(enrollmentId, amount));
    enrollmentService.approve(enrollmentId);                         // 수강 컨텍스트 직접 호출
    notificationSender.send(amount + "원 결제가 완료되었습니다.");      // 알림 컨텍스트 직접 호출
    return payment;
}
```

문제가 두 가지 있었다.

1. **결합**: 결제가 수강과 알림을 모두 안다. 결제 뒤에 할 일(포인트 적립, 강사 알림 등)이 늘 때마다 결제 코드를 고쳐야 한다.
2. **한 트랜잭션**: 알림 시스템이 실패하면 결제와 수강 승인까지 모두 롤백된다.

알림 장애는 `PUT /notification/fail-mode?enabled=true`로 흉내 냈다. 장애 모드에서 결제를 요청하면 500이 오고, 결제 목록에도 2번 결제가 없고, 2번 수강도 `APPLIED` 그대로였다. 알림은 부가 기능인데 결제를 막아 버린 것이다.

### section02. 스프링 이벤트로 의존 끊기

결제는 자기 일(결제 저장)만 하고 "결제가 완료됐다"는 사실을 이벤트로 발행한다. 누가 받는지는 모른다.

```java
private final ApplicationEventPublisher eventPublisher;

@Transactional
public Payment pay(Long enrollmentId, int amount) {
    Payment payment = paymentRepository.save(new Payment(enrollmentId, amount));
    eventPublisher.publishEvent(
            new PaymentCompletedEvent(payment.getPaymentId(), enrollmentId, amount));
    return payment;
}
```

이벤트는 레코드 하나다.

```java
public record PaymentCompletedEvent(Long paymentId, Long enrollmentId, int amount) {}
```

받는 쪽에 필요한 값만 담는다. 엔티티를 통째로 넘기면 다른 컨텍스트가 결제의 내부 구조에 묶이기 때문이다. 수강과 알림은 각자 리스너를 만들어 구독한다.

```java
@EventListener
@Order(1)
public void approve(PaymentCompletedEvent event) { ... }          // 수강 승인

@EventListener
@Order(2)
public void notifyStudent(PaymentCompletedEvent event) { ... }    // 수강생 알림

@EventListener(condition = "#event.amount >= 150000")
@Order(3)
public void notifyAdmin(PaymentCompletedEvent event) { ... }      // 고액만 관리자 알림
```

- 파라미터 타입으로 받을 이벤트가 정해진다.
- `@Order`는 리스너가 여러 개일 때 순서다(숫자가 작을수록 먼저).
- `condition`에 SpEL을 쓰면 조건이 참일 때만 실행된다. 15만원 이상 결제일 때만 관리자에게 알리는 식이다.
- 하나의 이벤트를 여러 컨텍스트가 받을 수 있고, 새 구독자를 추가해도 결제 코드는 바뀌지 않는다. 결합 문제가 풀렸다.

그런데 로그를 보면 리스너가 **발행한 쪽과 같은 스레드, 같은 트랜잭션**에서 동기로 실행된다. 그래서 알림 장애 모드에서 결제를 요청하면 section01과 똑같이 500이 오고 결제까지 롤백된다. 의존은 끊었지만 트랜잭션은 아직 묶여 있다.

### section03. `@TransactionalEventListener`로 트랜잭션 결과에 맞추기

바뀐 것은 리스너뿐이고 결제 서비스 코드는 section02와 같다.

```java
@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
@Transactional(propagation = Propagation.REQUIRES_NEW)
public void approve(PaymentCompletedEvent event) {
    enrollmentService.approve(event.enrollmentId());
}
```

`phase`로 실행 시점을 고른다.

| phase | 실행 시점 |
| --- | --- |
| `AFTER_COMMIT` (기본값) | 커밋에 성공한 뒤 |
| `AFTER_ROLLBACK` | 롤백된 뒤 |
| `AFTER_COMPLETION` | 커밋이든 롤백이든 끝난 뒤 |
| `BEFORE_COMMIT` | 커밋 직전, 같은 트랜잭션 안 |

콘솔에서 "결제하기 메서드 끝" 로그 다음에 리스너가 실행되는 걸 확인했다. 알림이 실패해도(콘솔에 예외 로그만 남는다) 결제는 이미 커밋돼서 `200`이 오고, 결제도 저장되어 있고 수강도 `APPROVED`다. AFTER_COMMIT 리스너의 예외는 호출한 쪽으로 전달되지 않고 로그로만 남는다.

### 함정: AFTER_COMMIT에서 DB를 바꾸면 조용히 사라진다

커밋은 끝났어도 원래 트랜잭션의 자원(커넥션, 영속성 컨텍스트)은 아직 정리되지 않고 묶여 있다. 이때 `@Transactional`(REQUIRED) 메서드를 호출하면 그 자원을 이어서 쓰게 되어 **변경이 DB에 반영되지 않는다. 예외도 나지 않는다.** 그래서 수강 승인 리스너에는 `REQUIRES_NEW`를 붙여 새 트랜잭션에서 실행한다. 스프링 6.1부터는 `@TransactionalEventListener`에 `@Transactional`을 붙일 때 `REQUIRES_NEW`나 `NOT_SUPPORTED`만 허용하고, `REQUIRED`는 실행 시 오류다.

실습으로 `REQUIRES_NEW`를 주석 처리하고 DB를 초기화한 뒤 다시 결제해 봤다. "수강 승인됨" 로그는 찍히는데 수강 목록에서는 1번 수강이 `APPLIED` 그대로였다. 로그만 보고 성공이라고 믿으면 안 된다는 걸 확인했다.

## 결과 (Result)

| | 결합 | 알림 장애 시 결제 |
| --- | --- | --- |
| section01 직접 호출 | 결제가 수강 · 알림을 안다 | 롤백된다 |
| section02 `@EventListener` | 끊김 | 롤백된다 (같은 트랜잭션) |
| section03 `@TransactionalEventListener` | 끊김 | 유지된다 (커밋 뒤 실행) |

이벤트로 **누가 아느냐**(결합)를 풀고, 트랜잭션 리스너로 **어디서 실행되느냐**(트랜잭션 경계)를 풀었다. 둘은 다른 문제여서 section02에서 하나만 풀렸던 것이다.

## 로코리와 연결해 보기

로코리의 규칙 중 "알림(SSE 등)은 트랜잭션 커밋 뒤에 보낸다"가 바로 이 내용이다. 커밋 전에 알림을 보냈는데 트랜잭션이 롤백되면, 손님에게 없는 예약의 알림이 가기 때문이다. 예약 · 쿠폰 · 잔액은 한 트랜잭션이어야 하고 알림은 그 뒤에 따로 가야 한다.

## 더 학습하면 좋은 개념

- 폴더 이름에 `Async`가 있는데, 오늘 코드에는 `@Async`가 아직 없었다. 이어서 비동기 리스너를 배울 것 같다.
- 알림이 실패했을 때 재시도 · 보상 처리(아웃박스 패턴)
- `fallbackExecution`: 트랜잭션 밖에서 발행된 이벤트 처리
