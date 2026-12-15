---
layout: post
title: "Vite 리액트와 뭐가 다를까 — Next.js 첫 실행과 App Router 폴더 규칙"
date: 2026-12-01 20:00:00 +0900
categories: [React]
tags: [react, nextjs, app-router, vite, controlled-component]
---

리액트에 이어 Next.js를 처음 다뤘다. 프로젝트를 만들어 실행해 보고, 폴더 구조가 곧 라우팅이 되는 App Router의 규칙을 정리했다. 같은 날 `value`와 `defaultValue` 차이도 다뤘다.

<!--more-->

## 상황 (Situation)

지난 시간까지는 Vite로 만든 리액트 앱에서 `react-router-dom`으로 라우팅을 직접 구성했다. Next.js는 그걸 폴더 구조로 대신해 준다고 해서, 같은 걸 다르게 푸는 방식이 궁금했다.

## 배운 내용 (Task)

- Vite 기반 리액트 앱과 Next 앱을 실행했을 때의 차이
- `app` 폴더 안의 라우팅 규칙, 그리고 라우팅에서 빠지는 폴더
- 입력 요소의 `value` 와 `defaultValue`

## 정리한 내용 (Action)

### 실행해 보니 포트부터 다르다

| | 개발 서버 주소 |
| --- | --- |
| Vite 기반 react-app | `localhost:5173` |
| Next 앱 (`next dev`) | `localhost:3000` |

수업에서 띄운 Next는 16.4.6이었고, 개발 서버가 Turbopack으로 떴다. Vite에서는 `npm run dev`가 Vite를 실행하고, Next에서는 같은 `npm run dev`가 `next dev`를 실행한다. 명령은 같아도 뒤에서 도는 도구와 포트가 다르다는 걸 터미널 출력에서 바로 확인했다.

### `app` 폴더 규칙: `_` 로 시작하는 폴더는 라우팅에서 빠진다

App Router에서는 `app` 아래의 폴더 구조가 곧 주소가 된다. 그런데 `_components` 처럼 밑줄로 시작하는 폴더는 **페이지 라우터에서 제외**된다. 그래서 화면에 쓰는 컴포넌트를 `app` 안에 같이 두어도, `/_components` 같은 주소가 만들어지지 않는다.

```text
app/
├─ page.js              → /
├─ about/
│  └─ page.js           → /about
└─ _components/         → 주소가 생기지 않음 (공용 컴포넌트 보관용)
```

React Router에서는 어떤 컴포넌트가 페이지인지를 `routes` 설정 코드로 지정했는데, Next는 폴더와 파일 이름이 그 역할을 한다. 대신 "이 폴더는 페이지가 아니다"를 알려주는 규칙이 따로 필요하고, 그게 밑줄 접두어였다.

### `value` 와 `defaultValue`

입력창에 `value`를 주면 값을 리액트 state가 쥐는 **제어 컴포넌트**가 되어, `onChange`로 state를 바꿔야 글자가 바뀐다. `defaultValue`는 처음 값만 정해 주고 그 뒤는 브라우저가 관리하는 **비제어 컴포넌트**다.

```jsx
<input value={name} onChange={(e) => setName(e.target.value)} />   // 제어
<input defaultValue="홍길동" />                                     // 비제어
```

`value`만 주고 `onChange`를 빼먹으면 입력해도 글자가 안 바뀌는 증상이 나온다.

## 결과 (Result)

Vite 리액트와 Next가 "같은 리액트인데 서버와 라우팅을 다루는 방식이 다르다"는 걸 직접 실행해서 확인했다.

## 더 학습하면 좋은 개념

- `page.js`, `layout.js` 같은 App Router의 예약 파일 이름
- 서버 컴포넌트와 클라이언트 컴포넌트(`"use client"`)
- 지난 글의 SSR/CSR 차이를 Next 안에서 다시 보기
