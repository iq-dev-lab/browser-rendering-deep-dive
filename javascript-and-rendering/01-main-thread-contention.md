# 메인 스레드 경쟁 — JS가 모든 것을 멈추는 이유

---

## 🎯 핵심 질문

- 왜 JavaScript는 단일 스레드일까? 멀티 스레드로 만들면 안 되는 이유는?
- `for` 루프 한 줄이 어떻게 클릭 이벤트를 1초씩 지연시키는가?
- Long Task의 정의가 왜 하필 50ms인가? 60fps의 16.67ms가 아니라?
- INP(Interaction to Next Paint)는 정확히 무엇을 측정하는가?
- 메인 스레드가 막히면 정확히 어떤 일들이 동시에 멈추는가?

---

## 🔍 왜 이게 존재하는가

브라우저의 메인 스레드는 한 명의 바리스타가 모든 주문을 혼자 처리하는 카페와 같다. JavaScript 실행, 스타일 계산, 레이아웃, 페인트, 이벤트 처리, `requestAnimationFrame` 콜백 — 이 모든 일이 **단 하나의 스레드**에서 순차적으로 일어난다.

이게 처음부터 의도된 설계는 아니었다. 1995년 Brendan Eich가 10일 만에 JavaScript를 만들 때, 멀티스레드 동기화의 복잡성(deadlock, race condition, lock)을 피하기 위해 단일 스레드 + 이벤트 루프 모델을 선택했다. 결과적으로 JS 개발자는 mutex나 semaphore를 신경 쓸 필요가 없다.

하지만 그 대가는 크다. **DOM은 본질적으로 공유 상태**이고, 멀티 스레드에서 DOM을 동시에 수정한다면 일관성 보장이 거의 불가능하다. 그래서 브라우저는 다음 규칙을 강제한다.

> "메인 스레드에서 JS가 실행 중인 동안, 그 어떤 렌더링도, 그 어떤 이벤트 처리도 일어나지 않는다."

이게 바로 메인 스레드 경쟁(Main Thread Contention)의 본질이다. JS가 50ms 동안 실행되면, 그동안 사용자가 버튼을 클릭해도 브라우저는 그 클릭을 처리할 수 없다. 50ms 동안 화면이 얼어붙고, 50ms 동안 새 프레임이 그려지지 않는다.

Chapter 5에서 60fps의 예산이 16.67ms임을 봤다. JS가 그 예산의 가장 큰 도둑이라는 사실을, 이 챕터에서 본격적으로 파헤친다.

---

## 😱 흔한 오해 또는 잘못된 사용

**오해 1: "비동기로 만들면 메인 스레드를 안 막는다"**

```js
// ❌ async를 붙였으니 메인 스레드를 안 막을 거라 착각
async function processItems(items) {
  for (const item of items) {
    // 동기 작업 — async와 무관하게 메인 스레드 점유
    heavyCalculation(item);
  }
}

// 호출자
processItems(tenThousandItems); // 1500ms 동안 화면 멈춤
```

`async` 키워드는 함수가 Promise를 반환하게 만들 뿐, 내부의 동기 코드를 마법처럼 비동기로 만들지 않는다. `await`가 없으면 끝까지 동기 실행된다.

**오해 2: "Promise는 백그라운드 스레드에서 실행된다"**

```js
// ❌ Promise.then이 별도 스레드에서 돌 거라 착각
new Promise((resolve) => {
  for (let i = 0; i < 1_000_000_000; i++) {
    // 메인 스레드를 1초 점유
  }
  resolve();
}).then(() => console.log('done'));
```

Promise의 executor는 **동기적으로 즉시 실행된다**. `.then` 콜백만 microtask 큐로 들어갈 뿐, 실행되는 곳은 여전히 메인 스레드다.

**오해 3: "이벤트 핸들러 안의 코드는 별개로 처리된다"**

```js
button.addEventListener('click', () => {
  // 사용자가 클릭하면 이 함수가 task로 큐에 들어감
  // 하지만 실행은 다른 task가 끝난 뒤에야 시작됨
  const result = sortHugeArray(items); // 200ms
  render(result);                       // 100ms
  // 이 300ms 동안 다음 클릭, 스크롤, 애니메이션 모두 정지
});
```

이벤트 핸들러도 결국 task로 큐잉되고, **다른 task와 줄을 서서** 순차 실행된다.

---

## ✨ 올바른 이해와 패턴

메인 스레드는 **시간을 잘게 나눠 양보**해야 한다. 16ms 안에 끝나지 않는 작업은 쪼개야 한다.

```js
// ✅ 시간 슬라이싱: 5ms마다 메인 스레드에 양보
async function processItemsYielding(items) {
  const CHUNK_DEADLINE = 5;
  let start = performance.now();

  for (let i = 0; i < items.length; i++) {
    heavyCalculation(items[i]);

    if (performance.now() - start > CHUNK_DEADLINE) {
      await yieldToMain();      // 메인 스레드에 양보
      start = performance.now();
    }
  }
}

function yieldToMain() {
  return new Promise(resolve => setTimeout(resolve, 0));
}
```

이렇게 하면 사용자 입력과 렌더링이 작업 사이사이에 끼어들 수 있다.

```
┌────────────────────────────────────────────────────────────┐
│ Bad: 한 번에 모든 작업                                     │
├────────────────────────────────────────────────────────────┤
│ [████████████████ JS 1500ms ████████████████]              │
│  ↑ 사용자 클릭 — 1500ms 뒤에야 처리됨                      │
└────────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────┐
│ Good: 5ms마다 양보                                         │
├────────────────────────────────────────────────────────────┤
│ [JS5][R][JS5][R][JS5][C][JS5][R][JS5][R][JS5][R]...        │
│       ↑       ↑  ↑    ↑                                    │
│      paint   paint click paint                             │
│       사용자 클릭이 즉시 다음 슬롯에 처리됨                │
└────────────────────────────────────────────────────────────┘
```

핵심 원칙은 단순하다.

1. **모든 작업은 50ms 이하로**: Long Task의 경계
2. **인터랙션 콜백은 16ms 이하로**: 다음 프레임을 막지 않게
3. **데이터 변환은 Worker로**: 메인 스레드에서 빼낸다 (04 문서)

---

## 🔬 내부 동작 원리

브라우저(Chromium 기준) 메인 스레드의 핵심은 `TaskQueue`와 이벤트 루프다.

```
┌─ Renderer Process (Main Thread) ──────────────────────────┐
│                                                            │
│  ┌─ Event Loop ─────────────────────────────────────────┐  │
│  │                                                      │  │
│  │   while (true) {                                     │  │
│  │     task = oldestTaskInQueue();    // FIFO          │  │
│  │     run(task);            // ← 여기서 막히면 끝     │  │
│  │     while (microtasks.length) {                      │  │
│  │       run(microtasks.shift());                       │  │
│  │     }                                                │  │
│  │     if (shouldRender()) {                            │  │
│  │       runAnimationFrames();                          │  │
│  │       updateStyle();                                 │  │
│  │       updateLayout();                                │  │
│  │       paint();                                       │  │
│  │     }                                                │  │
│  │   }                                                  │  │
│  └──────────────────────────────────────────────────────┘  │
│                                                            │
└────────────────────────────────────────────────────────────┘
```

`run(task)`가 50ms를 넘어가면 그동안:

- ❌ 큐에 쌓인 클릭/터치 이벤트 처리 불가
- ❌ `requestAnimationFrame` 콜백 실행 불가
- ❌ Style/Layout/Paint 단계 도달 불가
- ❌ 컴포지터 스레드에서 새 프레임 합성도 결국 막힘 (메인 의존 시)

**Long Task의 정의(50ms)는 어디서 왔나?**

W3C Long Tasks API 스펙은 50ms를 "사용자가 지연을 인지하기 시작하는 경계"로 정의한다. RAIL 모델에서 입력 응답은 100ms 이내가 목표인데, 이미 큐에 다른 작업이 있을 수 있으니 단일 task는 그 절반인 50ms로 제한한 것이다.

**INP(Interaction to Next Paint)란?**

INP는 페이지 수명 동안 발생한 모든 인터랙션 중 **최악(또는 98 백분위)의 지연**을 측정한다. 측정 구간은:

```
[user input] ──── input delay ──── [event handler] ──── processing ──── [next paint]
       └────────────────────── INP (ms) ─────────────────────────────────────┘
```

- **Input delay**: 다른 task가 끝나기를 기다린 시간 (큐잉 지연)
- **Processing**: 이벤트 핸들러 + microtask 실행 시간
- **Presentation delay**: 핸들러 종료 후 다음 paint까지

Good < 200ms, Needs improvement 200~500ms, Poor > 500ms. **메인 스레드가 막히면 세 구간이 모두 늘어난다.**

---

## 💻 실험으로 확인하기

Chrome DevTools → Performance 탭에서 다음 코드를 녹화하자.

```html
<button id="btn">클릭</button>
<script>
  function blockMainThread(ms) {
    const start = performance.now();
    while (performance.now() - start < ms) { /* spin */ }
  }
  document.getElementById('btn').onclick = () => blockMainThread(800);
</script>
```

Performance 패널에서 관찰할 것:

1. **빨간 삼각형(Long Task 마커)**: Main 트랙 상단에 50ms 이상 task에 빨간 빗금이 표시된다.
2. **Interactions 트랙**: 클릭이 발생한 시점과 다음 paint 시점 사이 거리(INP)를 표시한다.
3. **Frames 트랙**: 800ms 동안 새 프레임이 그려지지 않는 빈 공간이 보인다.

DevTools 콘솔에서 Long Task를 직접 관측할 수도 있다.

```js
new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    console.log(`Long task: ${entry.duration.toFixed(1)}ms`);
  }
}).observe({ type: 'longtask', buffered: true });
```

추가로 `web-vitals` 라이브러리로 실서비스 INP를 수집하는 게 표준이다.

```js
import { onINP } from 'web-vitals';
onINP(({ value, id }) => sendToAnalytics({ name: 'INP', value, id }));
```

---

## ⚡ 성능 임팩트

| 시나리오 | Long Task 수 | TBT | INP | UX |
|---------|--------------|-----|-----|-----|
| 동기 1500ms 작업 | 1 | 1450ms | 1500ms+ | 동결 |
| 100ms × 15회 | 15 | 750ms | 100~150ms | 끊김 |
| 5ms 슬라이스 × 300회 | 0 | 0ms | <50ms | 부드러움 |
| Worker로 오프로딩 | 0 | 0ms | <50ms | 매끄러움 |

- **TBT(Total Blocking Time)**: 모든 Long Task의 (duration - 50ms) 합. Lighthouse 핵심 지표.
- **INP**: 인터랙션 응답성. Core Web Vitals 정식 지표(FID 대체, 2024년 3월).
- **FID(First Input Delay)**: 첫 인터랙션의 입력 지연. 이제 INP로 대체됨.

실측: React 앱에서 무거운 정렬 함수를 5ms 슬라이스로 쪼개니 INP가 920ms → 130ms로 떨어진 사례가 흔하다.

---

## 🤔 트레이드오프

**단일 스레드 + 이벤트 루프 모델**

- ✅ 동기화 코드 불필요 (lock, mutex 없음)
- ✅ DOM 일관성 자동 보장
- ✅ 멘탈 모델이 단순
- ❌ CPU 코어를 다 못 씀 (기본적으로)
- ❌ 한 작업이 모든 것을 막을 수 있음
- ❌ 비동기 코드의 복잡성을 개발자에게 떠넘김

**시간 슬라이싱**

- ✅ 메인 스레드 양보로 응답성 회복
- ✅ Long Task 분해로 INP 개선
- ❌ 전체 작업 완료 시간은 약간 늘어남 (스케줄링 오버헤드)
- ❌ 상태 일관성을 개발자가 관리해야 함

---

## 📌 핵심 정리

```
┌─ Chapter 6-1 정리 ────────────────────────────────────────┐
│                                                            │
│ 1. JS는 단일 스레드 — 실행 중 모든 렌더링/이벤트 정지     │
│                                                            │
│ 2. Long Task = 50ms+ 단일 task                            │
│    - W3C Long Tasks API 기준                              │
│    - TBT, INP의 주요 원인                                 │
│                                                            │
│ 3. INP = input delay + processing + presentation         │
│    - Good < 200ms, Poor > 500ms                          │
│                                                            │
│ 4. async/Promise는 마법이 아니다                          │
│    - 동기 코드는 여전히 메인 스레드 점유                  │
│                                                            │
│ 5. 해결책 3가지:                                          │
│    a) 시간 슬라이싱 (yield to main)                       │
│    b) Web Worker로 오프로딩                               │
│    c) 작업 자체를 줄이기 (메모이제이션 등)                │
│                                                            │
└────────────────────────────────────────────────────────────┘
```

---

## 🤔 생각해볼 문제

**Q1.** `setTimeout(fn, 0)`은 정말 0ms 뒤에 실행되는가? 만약 메인 스레드가 1000ms 동안 점유 중이라면 언제 실행될까?

> 💡 **해설**
> `setTimeout(fn, 0)`은 "최소 0ms 이후의 task 큐에 fn을 추가"라는 뜻이다. 현재 실행 중인 task가 끝나고, 그 사이의 모든 microtask가 비워진 뒤에야 실행 기회가 온다. 1000ms 점유 중이라면 fn은 최소 1000ms 뒤에 실행된다. 또한 HTML5 스펙상 중첩된 setTimeout은 5회를 넘으면 최소 지연이 4ms로 강제된다.

**Q2.** Long Task의 임계값이 60fps 기준 16.67ms가 아니라 50ms인 이유는 무엇인가? 16.67ms로 정의하면 어떤 문제가 생길까?

> 💡 **해설**
> Long Task의 목적은 "사용자가 인지하는 지연"을 식별하는 것이지 프레임 누락을 잡는 것이 아니다. 모든 16ms 초과 task를 보고하면 노이즈가 너무 많고(정상적 layout/paint도 자주 16ms 초과), 의미 있는 지연 신호가 묻힌다. 프레임 드롭은 별도로 `requestAnimationFrame` 시간 측정으로 추적한다. 50ms는 RAIL 모델의 입력 응답 목표(100ms)의 절반으로, 큐잉 여유를 둔 값이다.

**Q3.** 코드가 `for (let i = 0; i < 1e9; i++) {}` 한 줄뿐이라면, 이 함수를 `async`로 만들고 `await Promise.resolve()`를 루프 안에 넣으면 메인 스레드 양보가 될까?

> 💡 **해설**
> 안 된다. `await Promise.resolve()`는 microtask로 재개를 예약할 뿐, 메인 스레드를 task 단위로 양보하지 않는다. 현재 task가 끝나기 전까지 microtask만 계속 실행되며, 사용자 입력(task)은 처리되지 않는다. 진짜 양보하려면 `await new Promise(r => setTimeout(r, 0))` 또는 `await scheduler.yield()`처럼 새 task를 만들어야 한다. 이 차이는 02번 문서의 이벤트 루프 순서로 명확히 설명된다.

---

<div align="center">

**[다음: 이벤트 루프와 렌더링 ➡️](./02-event-loop-and-rendering.md)**

</div>
