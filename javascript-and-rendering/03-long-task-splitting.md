# 작업 분할 — Long Task 쪼개기로 INP 살리기

---

## 🎯 핵심 질문

- `setTimeout(fn, 0)` / `MessageChannel` / `scheduler.yield()` / `requestIdleCallback` — 정확히 무엇이 다른가?
- 각 yield 방식의 실제 지연(ms)은 얼마이고 우선순위는 어떻게 다른가?
- "5ms마다 양보" 같은 시간 슬라이싱은 어떻게 구현해야 안정적인가?
- React 18의 Concurrent Mode는 어떤 yield 메커니즘을 쓰는가?
- 양보를 너무 자주 하면 전체 작업이 오히려 느려지는 이유는?

---

## 🔍 왜 이게 존재하는가

01번 문서에서 메인 스레드의 단일성과 Long Task(50ms+)의 위험을, 02번 문서에서 이벤트 루프의 정확한 순서를 봤다. 이제 실용적 질문이다.

> "어떻게 메인 스레드를 양보해서 사용자 입력을 끼워 넣을 것인가?"

전통적인 답은 `setTimeout(fn, 0)`이었다. 하지만 이건 여러 문제가 있다.

1. **최소 4ms 강제**: HTML5 스펙상 중첩된 setTimeout은 5번째부터 최소 4ms로 clamp된다 — 1000번 양보하면 4초가 오버헤드.
2. **우선순위 없음**: 입력 이벤트가 큐에 있어도 setTimeout이 새치기될 수 있다.
3. **취소 불가**: 한 번 큐잉되면 cancel하기 번거롭다.

이 문제를 해결하기 위해 점진적으로 새 도구들이 등장했다.

- **`MessageChannel`**: clamp 회피, 더 빠른 양보
- **`requestIdleCallback`**: 한가할 때만 실행 (저우선)
- **`scheduler.postTask()` / `scheduler.yield()`**: 표준화된 우선순위 기반 스케줄링 (Chrome 94+, 2023년 정착)

각 도구의 차이를 명확히 알아야 INP를 진짜로 개선할 수 있다.

---

## 😱 흔한 오해 또는 잘못된 사용

**오해 1: "setTimeout 0이면 즉시 양보 = 무조건 좋다"**

```js
// ❌ 매 아이템마다 양보 — 오버헤드가 본 작업보다 큼
async function processOverYielding(items) {
  for (const item of items) {
    work(item);  // 0.1ms
    await new Promise(r => setTimeout(r, 0));  // 4ms+ 오버헤드
  }
}
// items 1000개 → 본 작업 100ms, 양보 오버헤드 4000ms+
```

양보는 비용이 있다. 매번 양보하면 task 큐잉 오버헤드, 재진입 비용, GC 압박이 누적된다.

**오해 2: "Promise.resolve().then으로 양보된다"**

```js
// ❌ 이건 microtask — task 양보 아님 (02번 문서 참조)
async function fakeYield(items) {
  for (const item of items) {
    work(item);
    await Promise.resolve();  // 같은 task 안에서 계속 돔
  }
}
```

`await Promise.resolve()`는 microtask로 재개된다. 02번 문서에서 봤듯, microtask는 양보가 아니다.

**오해 3: "requestIdleCallback에 인터랙션 처리를 맡긴다"**

```js
// ❌ idle 시간에만 실행됨 — 사용자가 계속 활동 중이면 영원히 안 돌 수 있음
button.onclick = () => {
  requestIdleCallback(() => {
    updateUI();  // 언제 실행될지 모름
  });
};
```

`requestIdleCallback`은 "한가할 때 처리할 일"용이다. 인터랙션 응답에는 부적합 — Safari는 아직 미구현이기도 하다.

**오해 4: "한 번에 작은 청크로 나누면 끝"**

```js
// ❌ 청크 크기가 너무 작거나 큼 — 동적으로 조정해야 함
function processChunked(items, chunkSize = 10) {
  let i = 0;
  function tick() {
    for (let j = 0; j < chunkSize && i < items.length; j++, i++) {
      work(items[i]);
    }
    if (i < items.length) setTimeout(tick, 0);
  }
  tick();
}
// 만약 work()가 1ms면 10개 = 10ms, 100ms면 10개 = 1초 (Long Task!)
```

고정 청크 크기는 위험하다. 시간 기반(deadline)으로 동적 조정해야 한다.

---

## ✨ 올바른 이해와 패턴

**패턴 1: 시간 기반 슬라이싱 (deadline yield)**

```js
// ✅ 5ms를 넘으면 양보, 다시 5ms 채울 때까지 계속
async function yieldyProcess(items) {
  let chunkStart = performance.now();
  for (const item of items) {
    work(item);
    if (performance.now() - chunkStart >= 5) {
      await yieldToMain();
      chunkStart = performance.now();
    }
  }
}
```

**패턴 2: `scheduler.yield()` (있을 때) → MessageChannel (fallback)**

```js
// ✅ 표준 우선순위 보존 양보
async function yieldToMain() {
  if ('scheduler' in window && 'yield' in scheduler) {
    return scheduler.yield();   // 모던 Chrome (115+)
  }
  return new Promise((resolve) => {
    const ch = new MessageChannel();
    ch.port1.onmessage = () => resolve();
    ch.port2.postMessage(null);  // setTimeout보다 빠름
  });
}
```

**패턴 3: 우선순위 기반 `scheduler.postTask`**

```js
// ✅ user-blocking / user-visible / background 세 우선순위
scheduler.postTask(renderCriticalUI, { priority: 'user-blocking' });
scheduler.postTask(prefetchNext,    { priority: 'background' });
```

**도구 비교 다이어그램**

```
                     실행 시점          우선순위        지연 (실측)
┌────────────────────────────────────────────────────────────────┐
│ Promise.resolve   │ 즉시 (microtask) │ 양보 아님   │  <0.01ms  │
│   .then           │                  │             │           │
├────────────────────────────────────────────────────────────────┤
│ queueMicrotask    │ 즉시 (microtask) │ 양보 아님   │  <0.01ms  │
├────────────────────────────────────────────────────────────────┤
│ scheduler.yield() │ 다음 task,       │ 호출 우선   │   ~0.1ms  │
│                   │ 입력보다 뒤      │ 순위 유지   │           │
├────────────────────────────────────────────────────────────────┤
│ MessageChannel    │ 다음 task        │ NORMAL      │   ~0.1ms  │
│                   │                  │             │           │
├────────────────────────────────────────────────────────────────┤
│ setTimeout(fn, 0) │ 다음 task        │ NORMAL      │ ~4ms      │
│                   │ (clamp 적용)     │ (clamp 시)  │ (5중첩+)  │
├────────────────────────────────────────────────────────────────┤
│ requestAnimation  │ 다음 paint 직전  │ rAF list    │ 0~16ms    │
│ Frame             │                  │             │           │
├────────────────────────────────────────────────────────────────┤
│ requestIdleCall   │ 한가할 때만      │ IDLE        │ 0~50ms+   │
│ back              │                  │             │ (보장X)   │
└────────────────────────────────────────────────────────────────┘
```

**선택 가이드**

- **인터랙션 직후 양보**: `scheduler.yield()` (입력 우선순위 유지)
- **백그라운드 작업 분할**: `scheduler.postTask({ priority: 'background' })`
- **호환성 필요**: `MessageChannel`
- **진짜 한가할 때**: `requestIdleCallback`
- **다음 paint 동기화**: `requestAnimationFrame`

---

## 🔬 내부 동작 원리

**setTimeout의 4ms clamp**

```cpp
// Blink: DOMTimer::install()
const int kMaxTimerNestingLevel = 5;
const double kMinimumInterval = 0.004;  // 4ms

if (nesting_level >= kMaxTimerNestingLevel)
  interval = max(interval, kMinimumInterval);
```

HTML5 스펙은 중첩 5단계 이상부터 최소 4ms를 강제한다 — 1990년대 CPU 보호를 위한 유산이지만, 모던 브라우저에도 남아있다.

**MessageChannel은 왜 빠른가?**

`MessageChannel`은 별도의 task source인 `postMessage queue`를 사용한다. 이 큐는 timer queue처럼 clamp가 없다. Blink 내부에서는 `kMessagingQueue`라는 별도 task queue로 라우팅된다.

```cpp
// 의사코드
void HandlePostMessage() {
  ScheduleTask(kMessagingQueue, PRIORITY_NORMAL, callback);
  // timer min-delay 검사 없음
}
```

**scheduler.yield()의 우선순위 보존**

`scheduler.yield()`의 가장 중요한 특성은 **호출자의 inherit priority**다.

```
[user-blocking task 실행 중]
  ↓ scheduler.yield()
[큐: user-blocking 작업이 yield된 continuation]
  ↑ 다른 user-blocking task가 끼어들 수 있지만,
    background task에 새치기당하지 않음
```

기존 `setTimeout` 방식은 양보 직후 task가 NORMAL 큐로 가버려 background 작업이 끼어들 수 있다. `scheduler.yield()`는 이를 막는다.

```
┌─ Blink Scheduler Queues (우선순위 순) ───────────────┐
│  1. Input event queue          (HIGHEST)              │
│  2. Compositor queue           (HIGH)                 │
│  3. User-blocking task queue   (HIGH)                 │
│  4. User-visible task queue    (NORMAL)               │
│  5. Default queue              (NORMAL)               │
│  6. Background task queue      (LOW)                  │
│  7. Idle queue                 (LOWEST)               │
└────────────────────────────────────────────────────────┘
```

**React 18의 Scheduler**

React Concurrent Mode의 핵심은 `scheduler` 패키지다. 이건 내부적으로 `MessageChannel`(Chrome) 또는 `setImmediate`(Node)로 양보하며, 다섯 우선순위(Immediate, UserBlocking, Normal, Low, Idle)를 시뮬레이션한다. React 18부터는 5ms 슬라이스로 자동 양보하는 게 기본이다.

```js
// React 내부 의사코드
function workLoopConcurrent() {
  while (workInProgress !== null && !shouldYield()) {
    performUnitOfWork(workInProgress);
  }
}
function shouldYield() {
  return performance.now() >= deadline;  // 5ms 슬라이스
}
```

---

## 💻 실험으로 확인하기

다음 코드로 1만 개 아이템 처리 시 INP 차이를 측정해보자.

```html
<button id="btn">Heavy Process</button>
<button id="probe">Probe Click</button>
<script>
const items = Array.from({ length: 10000 }, (_, i) => i);

function work(item) {
  // 아이템당 약 0.05ms 가량의 작업
  let s = 0;
  for (let i = 0; i < 1000; i++) s += Math.sqrt(item + i);
  return s;
}

async function yieldToMain() {
  if ('scheduler' in window && 'yield' in scheduler) return scheduler.yield();
  return new Promise(r => {
    const ch = new MessageChannel();
    ch.port1.onmessage = () => r();
    ch.port2.postMessage(0);
  });
}

document.getElementById('btn').onclick = async () => {
  let start = performance.now();
  for (const item of items) {
    work(item);
    if (performance.now() - start > 5) {
      await yieldToMain();
      start = performance.now();
    }
  }
};

document.getElementById('probe').onclick = () => console.log('clicked!');

// INP 관측
new PerformanceObserver((list) => {
  for (const e of list.getEntries()) {
    if (e.interactionId) console.log('interaction:', e.duration.toFixed(1), 'ms');
  }
}).observe({ type: 'event', buffered: true, durationThreshold: 16 });
</script>
```

**관측 절차**

1. DevTools → Performance 녹화 시작
2. Heavy Process 클릭 → 즉시 Probe Click 여러 번 클릭
3. 녹화 중지, Main 트랙 확인

비교 결과(예상):

| 방식 | 청크당 시간 | Long Task | Probe Click INP |
|------|------------|-----------|-----------------|
| 동기 처리 | 600ms (1개) | 1개 | ~600ms |
| setTimeout 0 매번 | 0.05ms (1만개) | 0개 | ~4ms |
| 5ms deadline + setTimeout | ~5ms 청크 | 0개 | ~10ms |
| 5ms deadline + MessageChannel | ~5ms 청크 | 0개 | ~6ms |
| 5ms deadline + scheduler.yield | ~5ms 청크 | 0개 | ~5ms |

---

## ⚡ 성능 임팩트

**실서비스 사례**

- 대형 SPA의 검색 결과 렌더링: 1200ms 동기 → 5ms 슬라이스 적용 → INP 1100ms → 90ms
- 표 정렬(10만 행): 800ms → Worker로 정렬 후 결과만 메인에서 렌더 → INP <50ms
- 마크다운 파서: 동기 350ms → scheduler.postTask(background) 사용 → 초기 응답 0ms, 전체 완료 약간 늘어남(400ms)

**양보 빈도의 황금비**

너무 자주 양보 → 오버헤드 폭증. 너무 드물게 → INP 악화. 일반적 권장:

- 사용자 입력 핸들러: **5ms마다** 양보
- 백그라운드 작업: **50ms마다** 양보 (Long Task 임계 직전)
- 애니메이션 콜백: 양보 금지 (rAF 안에서 16ms 안에 끝낼 것)

---

## 🤔 트레이드오프

**시간 슬라이싱의 이점**

- ✅ INP/TBT 즉각 개선
- ✅ 사용자 입력 응답성 회복
- ✅ 점진적 결과 표시 가능 (스트리밍 UI)

**시간 슬라이싱의 비용**

- ❌ 전체 작업 완료 시간 증가 (5~20% 오버헤드)
- ❌ 상태 일관성 관리 필요 (중간에 다른 코드가 데이터 변경 가능)
- ❌ 디버깅 복잡도 상승 (콜 스택이 끊김)

**scheduler API 채택**

- ✅ 우선순위 기반 정확한 제어
- ✅ AbortController로 취소 가능
- ❌ Safari/Firefox 지원 부족 (2026년 기준 일부)
- ❌ Polyfill 필요한 경우 많음

**Web Worker로 빼는 게 더 낫지 않나?**

- DOM 접근 필요 작업 → 메인에 남겨야 함 → 슬라이싱
- 순수 계산 (정렬, 파싱, 압축) → Worker가 더 우수 (04번 문서)

---

## 📌 핵심 정리

```
┌─ Chapter 6-3 정리 ────────────────────────────────────────┐
│                                                            │
│ 1. 양보 도구 우선순위 (모던 → 호환성):                    │
│    scheduler.yield() > MessageChannel > setTimeout 0      │
│                                                            │
│ 2. setTimeout 0의 함정:                                   │
│    - 중첩 5단계 이상 4ms clamp                            │
│    - 1000회 양보 = 4초 오버헤드                           │
│                                                            │
│ 3. requestIdleCallback / rAF는 양보용이 아님              │
│    - rIC: 한가할 때만 실행 (보장 X)                       │
│    - rAF: paint 동기화용                                  │
│                                                            │
│ 4. 시간 기반 슬라이싱 패턴:                               │
│    ┌────────────────────────────────────┐                │
│    │ start = now()                      │                │
│    │ for item of items:                 │                │
│    │   work(item)                       │                │
│    │   if now() - start > 5:            │                │
│    │     await yieldToMain()            │                │
│    │     start = now()                  │                │
│    └────────────────────────────────────┘                │
│                                                            │
│ 5. 양보 빈도:                                             │
│    인터랙션 5ms / 백그라운드 50ms / 애니메이션 X         │
│                                                            │
│ 6. React 18 Concurrent = 자동 5ms 슬라이스               │
│                                                            │
└────────────────────────────────────────────────────────────┘
```

---

## 🤔 생각해볼 문제

**Q1.** `scheduler.yield()`와 `await new Promise(r => setTimeout(r, 0))`의 가장 큰 의미적 차이는 무엇인가?

> 💡 **해설**
> 우선순위 상속이다. `scheduler.yield()`는 호출자의 우선순위를 상속한 continuation을 큐잉한다. 예를 들어 user-blocking 작업이 yield하면 그 continuation은 user-blocking 큐로 돌아온다. setTimeout은 무조건 normal-priority task로 큐잉되므로, 양보 직후 background 작업에 새치기당할 수 있다. 입력 응답에 민감한 코드라면 scheduler.yield()가 결정적으로 유리하다.

**Q2.** 100개 아이템을 처리할 때 각 아이템이 100ms 걸린다. 5ms 슬라이싱을 적용하면 어떻게 동작하는가?

> 💡 **해설**
> 의미 없다. 한 아이템이 이미 100ms — 5ms를 넘으니 매 아이템마다 양보가 발생하지만, 양보 전에 이미 100ms Long Task가 만들어진다. 슬라이싱은 **하나의 작업 단위가 짧을 때**만 효과적이다. 이런 경우는 (a) 아이템 처리 자체를 더 작은 단위로 쪼개거나, (b) Web Worker로 빼야 한다 (04번 문서).

**Q3.** `requestIdleCallback`의 `deadline.timeRemaining()`은 무엇을 반환하는가? 이 값을 기준으로 슬라이싱하면 좋은 선택인가?

> 💡 **해설**
> 브라우저가 추정한 "다음 프레임까지 남은 idle 시간(ms)"을 반환한다. 최대 50ms로 clamp된다. 슬라이싱 기준으로는 매력적으로 보이지만 두 가지 한계가 있다. 첫째, Safari가 미구현이라 호환성이 떨어진다. 둘째, idle이 부족하면 콜백이 아예 호출되지 않거나 50ms 늦게 호출될 수 있다 — 인터랙션 응답이나 시간 제약 있는 작업엔 부적합하다. 진짜 한가할 때만 처리할 prefetch나 analytics 전송에 적합하다.

---

<div align="center">

**[⬅️ 이전: 이벤트 루프와 렌더링](./02-event-loop-and-rendering.md)** | **[다음: Web Worker로 오프로딩 ➡️](./04-web-worker-offloading.md)**

</div>
