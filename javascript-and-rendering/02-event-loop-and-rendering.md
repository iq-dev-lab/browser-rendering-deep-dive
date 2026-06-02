# 이벤트 루프와 렌더링 — Task, Microtask, 그리고 프레임의 순서

---

## 🎯 핵심 질문

- Task와 Microtask는 정확히 어떻게 다른가? 누가 누구보다 먼저 실행되는가?
- `Promise.then`은 왜 `setTimeout(fn, 0)`보다 먼저 실행되는가?
- `requestAnimationFrame` 콜백은 task인가 microtask인가, 아니면 둘 다 아닌가?
- microtask 무한 루프가 왜 페이지를 영원히 멈출 수 있는가?
- HTML 스펙이 정의한 "Update the rendering" 단계의 정확한 순서는?

---

## 🔍 왜 이게 존재하는가

이벤트 루프는 브라우저의 심장박동이다. 매 프레임마다 일정한 순서로 작업을 처리하지 않으면, 화면 깜빡임, 입력 누락, 애니메이션 끊김이 발생한다. HTML Living Standard의 "Event loops" 섹션은 이 순서를 매우 엄격하게 정의한다.

문제는 이 순서가 직관적이지 않다는 것이다. "비동기"라는 단어 하나로 묶이는 동작들이 실제로는 전혀 다른 큐와 우선순위로 흐른다.

- `setTimeout` / `setInterval` / `MessageChannel` / `fetch` 응답 / DOM 이벤트 → **Task 큐**
- `Promise.then` / `queueMicrotask` / `MutationObserver` → **Microtask 큐**
- `requestAnimationFrame` → **Animation frame 콜백 리스트** (별도)
- `requestIdleCallback` → **Idle 큐** (별도)

각 큐의 처리 시점이 다르고, 그 사이에 Style/Layout/Paint가 끼어든다. 이 순서를 모르면 "왜 내 코드는 즉시 반영되지 않지?", "왜 애니메이션이 한 프레임 늦지?" 같은 문제를 영원히 디버깅하게 된다.

---

## 😱 흔한 오해 또는 잘못된 사용

**오해 1: "Promise는 비동기니까 다음 프레임에 실행된다"**

```js
// ❌ then이 다음 프레임 paint 이후 실행될 거라 기대
console.log('1');
Promise.resolve().then(() => console.log('2'));
console.log('3');
// 출력: 1, 3, 2  (모두 같은 task 내부에서 처리됨)
```

`.then` 콜백은 현재 task가 끝나자마자, **렌더링이 일어나기 전에** 실행된다. "다음 프레임"은 절대 아니다.

**오해 2: "rAF는 task의 한 종류다"**

```js
// ❌ setTimeout과 rAF가 같은 우선순위라고 생각
setTimeout(() => console.log('timeout'), 0);
requestAnimationFrame(() => console.log('raf'));
// 어느 게 먼저인지 확신 못함 → 실제로는 case-by-case
```

`rAF` 콜백은 task 큐가 아니라 "현재 프레임의 Update the rendering 단계"에서 실행된다. setTimeout 0은 즉시 다음 task로 큐잉되지만, rAF는 다음 paint 직전에 모여서 실행된다.

**오해 3: "microtask를 재귀적으로 큐잉해도 괜찮다"**

```js
// ❌ 메인 스레드를 영구적으로 점유, 페이지 동결
function spawn() {
  Promise.resolve().then(spawn);
}
spawn();
// 브라우저: paint 못함, 클릭 못 받음, 결국 "페이지 응답 없음"
```

microtask 큐는 **비워질 때까지 절대 멈추지 않는다**. 안에서 새 microtask를 큐잉하면 그것도 즉시 처리된다. 무한 루프가 되면 렌더링과 입력이 영원히 차단된다.

**오해 4: "queueMicrotask로 양보가 된다"**

```js
// ❌ 양보될 거라 착각
function process(items, i = 0) {
  if (i >= items.length) return;
  heavy(items[i]);
  queueMicrotask(() => process(items, i + 1));
}
```

이건 양보가 아니다. 같은 task 내부에서 계속 돈다. 양보하려면 `setTimeout` 같은 task 큐잉이 필요하다.

---

## ✨ 올바른 이해와 패턴

HTML 스펙의 "processing model" 한 사이클은 다음과 같다.

```
┌──────────────────────────────────────────────────────────────┐
│  ONE EVENT LOOP TICK                                          │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  1. Task 큐에서 가장 오래된 task 하나를 꺼내 실행            │
│     (click 핸들러, setTimeout 콜백, fetch resolve, ...)      │
│                                                              │
│  2. Microtask 체크포인트                                     │
│     while (microtask_queue.length) {                         │
│       run(microtask_queue.shift());                          │
│     }                                                        │
│     ← Promise.then, queueMicrotask, MutationObserver         │
│                                                              │
│  3. 렌더링 기회 (paint해야 하는가?)                          │
│     if (!shouldRender()) goto 1;                             │
│                                                              │
│  4. Update the rendering (per 렌더 가능한 Document):         │
│     a. resize 이벤트 발행                                    │
│     b. scroll 이벤트 발행                                    │
│     c. MediaQueryList 콜백                                   │
│     d. CSS 애니메이션 이벤트 큐                              │
│     e. document.fullscreenElement 업데이트                   │
│     f. context lost 이벤트                                   │
│     g. ── requestAnimationFrame 콜백 실행 ──                 │
│     h. IntersectionObserver 콜백                             │
│     i. ResizeObserver 콜백                                   │
│     j. ── Style 재계산 ──                                    │
│     k. ── Layout (Reflow) ──                                 │
│     l. ── Paint ──                                           │
│                                                              │
│  5. Idle period가 있으면 requestIdleCallback 실행            │
│                                                              │
│  6. goto 1                                                   │
└──────────────────────────────────────────────────────────────┘
```

이 그림으로 모든 오해가 풀린다.

```js
// ✅ 출력 순서를 정확히 예측
console.log('A: sync');
setTimeout(() => console.log('E: macrotask'), 0);
requestAnimationFrame(() => console.log('F: raf'));
Promise.resolve().then(() => console.log('C: microtask 1'));
queueMicrotask(() => console.log('D: microtask 2'));
console.log('B: sync');

// 출력: A, B, C, D, F, E
//      (sync) → (microtasks) → (rAF, paint) → (next task)
```

**옳은 양보 패턴**

```js
// ✅ task 단위 양보 — 입력과 paint가 끼어들 수 있음
async function processWithYield(items) {
  for (const item of items) {
    work(item);
    if (shouldYield()) await new Promise(r => setTimeout(r, 0));
  }
}
```

---

## 🔬 내부 동작 원리

Chromium(Blink + V8)에서 이벤트 루프는 `MessageLoop` + `TaskScheduler`로 구현된다. 핵심 클래스는 `scheduler::MainThreadSchedulerImpl`이다.

```
┌─ Blink Main Thread Scheduler ────────────────────────────────┐
│                                                               │
│  Task Queues (우선순위별로 분리):                            │
│    ┌────────────────────────────────────────────────────┐    │
│    │ kInputEventQueue       (priority: HIGHEST)         │    │
│    │ kCompositorQueue       (priority: HIGH)            │    │
│    │ kDefaultQueue          (priority: NORMAL)          │    │
│    │ kIdleQueue             (priority: LOW)             │    │
│    │ kThrottleableQueue     (백그라운드 탭에서 throttle)│    │
│    └────────────────────────────────────────────────────┘    │
│                                                               │
│  V8 Microtask Queue (Isolate별):                             │
│    - Promise.then, queueMicrotask, async/await 재개          │
│    - 매 task 종료 시 v8::Isolate::PerformMicrotaskCheckpoint │
│                                                               │
│  Frame Scheduler:                                            │
│    - VSync 신호(60Hz면 16.67ms마다) 도착하면                │
│    - BeginMainFrame → rAF → Style → Layout → Paint commit   │
│                                                               │
└───────────────────────────────────────────────────────────────┘
```

**V8의 Microtask Checkpoint**

V8은 모든 JS 진입(call from C++)이 끝날 때 자동으로 microtask 체크포인트를 수행한다(`kAutoMicrotask` 정책). Blink는 한 task 실행 후:

```cpp
// 의사코드
void MainThread::RunTask(Task task) {
  isolate->Enter();
  task.Run();
  isolate->PerformMicrotaskCheckpoint();  // ← microtask 다 비움
  isolate->Exit();
  // 이제 paint scheduler가 다음 단계 결정
}
```

**왜 microtask는 한 번에 다 비우는가?**

Promise 체이닝의 의미론적 일관성 때문이다. `a.then(b).then(c)`에서 `b`가 끝나면 `c`가 즉시 실행되어야 사용자가 기대한 "체인"이 끊기지 않는다. 만약 사이에 paint를 끼우면 중간 상태가 화면에 노출될 수 있다.

대신 그 대가가 무한 루프 위험이다. 그래서 무거운 작업은 microtask가 아니라 task로 넘겨야 한다.

**rAF가 paint 직전에 실행되는 이유**

애니메이션은 "다음 프레임을 그리기 직전에 상태를 결정"해야 가장 매끄럽다. 만약 rAF가 paint 이후에 실행되면, 그 결과는 한 프레임 뒤에야 화면에 반영된다.

```
   rAF (state 결정) ─→ Style ─→ Layout ─→ Paint (그 state 반영)
                ←─── 같은 프레임 안 ───→
```

---

## 💻 실험으로 확인하기

다음 코드를 콘솔에서 실행해 순서를 확인해보자.

```js
console.log('start');

setTimeout(() => console.log('timeout 1'), 0);

Promise.resolve()
  .then(() => {
    console.log('promise 1');
    return Promise.resolve();
  })
  .then(() => console.log('promise 2 (chained)'));

queueMicrotask(() => {
  console.log('queueMicrotask 1');
  queueMicrotask(() => console.log('queueMicrotask 2 (nested)'));
});

requestAnimationFrame(() => console.log('raf'));

console.log('end');

// 출력:
// start
// end
// promise 1
// queueMicrotask 1
// promise 2 (chained)
// queueMicrotask 2 (nested)
// raf            (← paint 직전)
// timeout 1      (← 다음 task)
```

**DevTools Performance로 시각화**

녹화를 켜고 위 코드를 실행하면 Main 트랙에서 다음을 본다.

- 한 노란색 task 블록 안에 `console.log` 직접 호출과 microtask 콜백이 같은 막대로 묶임
- 그 직후 보라색 "Animation frame fired" 막대 (rAF)
- 보라색 "Recalculate Style", 보라색 "Layout", 초록색 "Paint"
- 다시 노란색 task 블록 안에 `setTimeout` 콜백

**Microtask 무한 루프 실험 (브라우저 멈춤 주의)**

```js
// 30초 후 자동 종료
const start = performance.now();
function spam() {
  if (performance.now() - start > 30_000) return;
  Promise.resolve().then(spam);
}
spam();
// 이 동안 페이지: 클릭 불가, 스크롤 불가, 새 paint 없음
```

DevTools 성능 녹화에서 단일 거대한 task 블록이 30초간 이어지는 걸 볼 수 있다.

---

## ⚡ 성능 임팩트

| 패턴 | 다음 paint 지연 | 사용자 체감 |
|------|----------------|------------|
| 동기 100ms | 100ms | 끊김 |
| microtask 재귀 100ms | 100ms (동일) | 동결 |
| rAF 안에 100ms 작업 | 100ms (이번 프레임 누락) | 한 프레임 늦음 |
| setTimeout으로 분할 (5ms × 20) | ~16ms (다음 프레임 정상) | 매끄러움 |

**핵심 인사이트**

- microtask와 동기 코드의 비용은 동일하다 — 둘 다 현재 task 안에서 실행
- task로 분할해야만 다음 프레임 paint 기회가 생긴다
- rAF 콜백 자체가 길면 그 프레임을 무조건 놓친다 (Ch5 참조)

---

## 🤔 트레이드오프

**Microtask 우선 처리**

- ✅ Promise 체인의 의미론적 일관성 보장
- ✅ DOM 변경을 일괄적으로 감지(MutationObserver)
- ❌ 무한 루프 위험 (paint와 입력 영구 차단)
- ❌ 무거운 작업을 microtask에 넣으면 양보 안 됨

**rAF의 특수 위치**

- ✅ paint와 동기화된 부드러운 애니메이션
- ✅ 백그라운드 탭에서 자동 일시정지 (CPU 절약)
- ❌ 다른 콜백보다 실행 시점 예측이 까다로움
- ❌ rAF 안에서 무거운 작업하면 그 프레임 통째로 잃음

**Task 큐 (우선순위 분리)**

- ✅ 입력 이벤트가 일반 task보다 우선 처리됨
- ✅ 백그라운드 탭에서 throttling 가능
- ❌ 큐 간 우선순위는 브라우저 구현 의존적
- ❌ 같은 큐 안에서는 FIFO — 새치기 불가

---

## 📌 핵심 정리

```
┌─ Chapter 6-2 정리 ────────────────────────────────────────┐
│                                                            │
│ 1 tick = 1 task + 모든 microtasks + (선택적) 렌더링       │
│                                                            │
│ ┌─────────────────────────────────────────────┐           │
│ │ 실행 순서 (한 tick 내):                     │           │
│ │  1) Task 1개 (FIFO에서 꺼냄)               │           │
│ │  2) Microtask 큐 완전히 비우기              │           │
│ │  3) (선택) Update the rendering 단계        │           │
│ │     - resize/scroll 이벤트                  │           │
│ │     - rAF 콜백                              │           │
│ │     - IntersectionObserver, ResizeObserver │           │
│ │     - Style → Layout → Paint                │           │
│ │  4) (선택) requestIdleCallback              │           │
│ └─────────────────────────────────────────────┘           │
│                                                            │
│ 큐별 진입:                                                │
│   Task        ← setTimeout, MessageChannel, 이벤트, fetch │
│   Microtask   ← Promise.then, queueMicrotask, MO         │
│   rAF list    ← requestAnimationFrame                    │
│   Idle list   ← requestIdleCallback                      │
│                                                            │
│ 양보 = task 큐잉. microtask는 양보가 아니다.              │
│                                                            │
└────────────────────────────────────────────────────────────┘
```

---

## 🤔 생각해볼 문제

**Q1.** `await fetch('/api')` 다음 줄의 코드는 task인가 microtask인가? 그 사이에 rAF가 끼어들 수 있는가?

> 💡 **해설**
> `await` 다음 줄은 microtask로 재개된다. fetch 응답이 도착하면 → task로 promise resolve가 큐잉되고 → 그 task 안에서 await 재개 microtask가 실행된다. 같은 task 안에서 microtask가 끝나므로 rAF는 그 사이에 끼어들 수 없다. 다만 await 재개가 시작되기 전(다른 task가 큐에서 실행되는 사이)에는 rAF가 실행되는 다른 사이클이 있을 수 있다.

**Q2.** 다음 코드의 출력 순서는?
```js
requestAnimationFrame(() => {
  console.log('raf');
  Promise.resolve().then(() => console.log('promise in raf'));
  queueMicrotask(() => console.log('mt in raf'));
});
```

> 💡 **해설**
> 출력: `raf`, `promise in raf`, `mt in raf`. rAF 콜백도 결국 task 실행 컨텍스트(엄밀히는 rendering 단계의 일부) 안에서 돌고, 콜백이 끝나면 microtask 체크포인트가 동작한다. Promise.then과 queueMicrotask는 큐잉 순서대로 처리된다.

**Q3.** `MutationObserver` 콜백은 microtask로 분류된다. 만약 DOM을 100개 변경한 직후 콜백 안에서 또 DOM을 1개 더 변경하면 어떻게 될까? 무한 루프가 될 수 있는가?

> 💡 **해설**
> MutationObserver는 한 microtask 체크포인트당 한 번만 콜백을 발화한다. 콜백 안의 추가 변경은 다음 microtask 체크포인트에서 또 한 번 콜백을 발화시킨다. 만약 콜백이 매번 새 변경을 만든다면, microtask 체크포인트는 큐가 빌 때까지 계속 돌므로 이론상 무한 루프가 가능하다 — 그리고 그동안 paint와 입력은 모두 차단된다. 실제로 일부 라이브러리 버그로 페이지가 영구 멈추는 사례가 있었다.

---

<div align="center">

**[⬅️ 이전: 메인 스레드 경쟁](./01-main-thread-contention.md)** | **[다음: 작업 분할 — Long Task 쪼개기 ➡️](./03-long-task-splitting.md)**

</div>
