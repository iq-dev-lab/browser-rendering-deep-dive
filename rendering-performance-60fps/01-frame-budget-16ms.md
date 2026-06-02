# 프레임 예산 — 16.6ms 안에서 모든 것이 일어난다

---

## 🎯 핵심 질문

- 60fps를 유지하려면 한 프레임에 정확히 몇 ms를 써야 하는가?
- 16.6ms 안에서 JS, Style, Layout, Paint, Composite는 어떻게 시간을 나눠 쓰는가?
- 왜 "50ms 이상의 Long Task"가 단지 1프레임이 아니라 여러 프레임을 잡아먹는가?
- 브라우저가 vsync에 맞춰 프레임을 그리지 못하면 화면에서 어떤 일이 벌어지는가?
- 프레임 예산을 초과하는 작업을 어떻게 분할(yield)해야 하는가?

---

## 🔍 왜 이게 존재하는가

대부분의 디스플레이는 60Hz로 동작한다. 1초에 60번 화면을 다시 그리고, 한 번 그리는 데 주어진 시간은 `1000ms ÷ 60 = 16.6666...ms`다. 브라우저는 이 vsync(수직 동기화) 신호에 맞춰 새 프레임을 합성해 디스플레이에 넘긴다. 만약 vsync 전까지 새 프레임이 준비되지 않으면, 디스플레이는 이전 프레임을 한 번 더 보여준다. 사용자 입장에서는 이게 바로 **jank(스터터)**다.

문제는 이 16.6ms가 "JS만의 예산"이 아니라는 점이다. 브라우저 자체도 일을 해야 한다 — 스타일 재계산, 레이아웃, 페인트, 합성, 그리고 다음 프레임 준비. 실제로 우리 JS 코드가 쓸 수 있는 시간은 보통 **10ms 정도**로 본다(120Hz라면 약 4ms). 이 빡빡한 예산을 어떻게 분배하느냐가 60fps의 전부다.

> 💡 120Hz 디스플레이가 늘면서 예산은 더 빡빡해진다. 120Hz는 한 프레임이 8.3ms. iPad Pro, 최신 안드로이드, Pro Display XDR 등이 여기에 해당한다.

---

## 😱 흔한 오해 또는 잘못된 사용

### 오해 1: "16ms 안에 끝내면 된다"

```js
// ❌ 16ms 꽉 채우면 안전하다고 착각
function updateList(items) {
  const start = performance.now();
  items.forEach(item => {
    renderItem(item); // 각 5ms씩 4개 = 20ms
  });
  console.log(performance.now() - start); // 20ms — 1프레임 드롭
}
```

JS가 16ms를 다 쓰면 브라우저가 Style/Layout/Paint/Composite를 할 시간이 0이 된다. 결과적으로 거의 항상 프레임을 놓친다.

### 오해 2: `setTimeout(fn, 0)`으로 분할하면 끝

```js
// ❌ 매크로태스크는 vsync와 무관하게 실행
items.forEach(item => {
  setTimeout(() => renderItem(item), 0);
});
```

매크로태스크는 큐에 쌓이지만, 브라우저가 렌더링 단계로 넘어가는 시점과 어긋난다. 결국 한 프레임에 여러 setTimeout 콜백이 몰려 실행될 수도 있다.

### 오해 3: Long Task 한 번은 한 프레임만 잡아먹는다

```js
// ❌ 80ms 블록 = 80ms 동안 입력, 애니메이션 전부 멈춤
function blockingWork() {
  const end = performance.now() + 80;
  while (performance.now() < end) {} // CPU bound
}
```

80ms 블록이면 60Hz 기준 약 **5프레임 연속 드롭**. 그 사이의 클릭, 스크롤, 호버 효과까지 전부 멈춘다.

---

## ✨ 올바른 이해와 패턴

브라우저의 한 프레임은 대략 이렇게 흘러간다:

```
vsync                                                              vsync
  │                          16.6ms                                  │
  ├──────────────────────────────────────────────────────────────────┤
  │ Input │  rAF  │   JS    │ Style │ Layout │ Paint │ Composite │ ▒ │
  │ ~1ms  │ ~1ms  │  ~6ms   │ ~1ms  │  ~2ms  │ ~2ms  │   ~2ms    │   │
  └──────────────────────────────────────────────────────────────────┘
                                                              여유분(~1ms)
```

- **Input**: 큐에 쌓인 입력 이벤트 처리 (pointer, scroll 등)
- **rAF**: `requestAnimationFrame` 콜백 실행
- **JS**: timer, microtask, promise 콜백 실행
- **Style**: 변경된 노드의 computed style 재계산
- **Layout**: geometry 재계산 (위치/크기)
- **Paint**: 레이어별 픽셀 채우기 (CPU)
- **Composite**: GPU에 레이어 합성 명령 전송

> 💡 "안전 마진"으로 JS는 10ms 이내, 전체는 12ms 이내로 끝내는 것을 목표로 잡는다. 나머지 4ms는 브라우저의 변동성을 흡수하는 버퍼다.

### 작업 분할 — Yield to Browser

```js
// ✅ 작업을 잘게 쪼개고 프레임마다 양보
async function renderItems(items) {
  for (const item of items) {
    renderItem(item);
    if (shouldYield()) {
      await yieldToMain();
    }
  }
}

function shouldYield() {
  // 5ms마다 양보
  return performance.now() - lastYield > 5;
}

function yieldToMain() {
  return new Promise(resolve => {
    // 새 API: scheduler.yield() (Chrome 115+)
    if ('scheduler' in window && 'yield' in scheduler) {
      scheduler.yield().then(resolve);
    } else {
      setTimeout(resolve, 0);
    }
  });
}
```

---

## 🔬 내부 동작 원리

크롬의 메인 스레드는 다음과 같은 루프를 돈다(단순화):

```
┌─────────────────────────────────────────────────────────┐
│  Event Loop (Main Thread)                               │
│                                                         │
│  ┌───────────┐                                          │
│  │ Task Queue│ ──► Task 실행 (script, timer, event)    │
│  └───────────┘         │                                │
│                        ▼                                │
│              Microtask Queue 비우기                     │
│                        │                                │
│                        ▼                                │
│   ┌──── vsync 도달했나? ────┐                           │
│   │           │              │                          │
│   No          Yes                                       │
│   │           │                                         │
│   │           ▼                                         │
│   │   ┌─────────────────────────────────┐               │
│   │   │ Update the Rendering            │               │
│   │   │  1. resize / scroll events      │               │
│   │   │  2. mediaquery / animation tick │               │
│   │   │  3. requestAnimationFrame cbs   │               │
│   │   │  4. IntersectionObserver        │               │
│   │   │  5. Style → Layout → Paint      │               │
│   │   │  6. Composite (Compositor에 전달)│               │
│   │   └─────────────────────────────────┘               │
│   │           │                                         │
│   ◄───────────┘                                         │
└─────────────────────────────────────────────────────────┘
```

### vsync와 BeginFrame

GPU 프로세스의 Compositor가 디스플레이의 vsync 신호를 받아 **BeginFrame** 메시지를 메인 스레드에 보낸다. 메인 스레드는 그 시점에 "rendering steps"를 실행한다. 만약 JS task가 너무 길어서 BeginFrame 신호를 못 잡으면, 그 프레임은 그냥 스킵된다(드롭).

### Long Task의 정의

W3C Long Tasks API는 **50ms를 초과하는 task**를 Long Task로 정의한다. 50ms = 약 3프레임. 즉, 한 번 Long Task가 발생하면 3프레임 연속 드롭이 거의 확정된다. 그래서 50ms가 임계점으로 잡힌 것이다.

```js
new PerformanceObserver(list => {
  for (const entry of list.getEntries()) {
    console.warn('Long Task:', entry.duration + 'ms', entry.name);
  }
}).observe({ type: 'longtask', buffered: true });
```

INP(Interaction to Next Paint)도 같은 맥락이다. 사용자 입력 후 다음 페인트까지가 200ms 이내여야 "Good"인데, 중간에 Long Task가 끼면 바로 깨진다.

---

## 💻 실험으로 확인하기

### Chrome DevTools — Performance 패널

1. DevTools → **Performance** 탭 열기
2. ⚙️ 기어 → **CPU: 4x slowdown** 설정 (모바일 시뮬레이션)
3. Record 시작 → 페이지 상호작용 → Stop
4. **Main** 트랙에서 노란색(Script)/보라색(Layout)/녹색(Paint) 블록 확인
5. **Frames** 트랙에서 빨간 삼각형 = 드롭된 프레임

### Long Task 빨간 모서리

50ms 넘는 task는 task 박스 우상단에 **빨간 삼각형**이 표시된다. 클릭하면 stack trace까지 보인다.

### Rendering 패널

`Cmd+Shift+P` → "Show Rendering"

- **Frame Rendering Stats**: 실시간 fps 카운터, GPU 메모리
- **Paint Flashing**: 다시 칠해지는 영역 녹색 깜빡임
- **Layer borders**: 합성 레이어 시각화

```js
// 간단한 Long Task 시뮬레이터
document.querySelector('#btn').addEventListener('click', () => {
  const end = performance.now() + 200; // 200ms 블록
  while (performance.now() < end) {}
});
// 클릭 시 INP 200ms, 약 12프레임 드롭
```

---

## ⚡ 성능 임팩트

| 시나리오 | 프레임 시간 | 실제 FPS | INP | UX |
|---------|------------|---------|-----|----|
| JS 5ms + 렌더 5ms | 10ms | 60 | <50ms | 매우 부드러움 |
| JS 12ms + 렌더 4ms | 16ms | 60 (턱걸이) | ~100ms | 부드러움 |
| JS 20ms + 렌더 5ms | 25ms | 40 | ~150ms | 약간 끊김 |
| JS 80ms 블록 1회 | 80ms (1회) | 평균 55 | 200ms+ | 명확한 hitch |
| 매 프레임 30ms | 30ms | 30 | 300ms+ | 끊김 명확 |

> 💡 평균 FPS는 의미가 적다. **p95 프레임 시간**과 **최악 Long Task**가 체감 성능을 결정한다.

---

## 🤔 트레이드오프

### 작업을 잘게 쪼개기

- ✅ 메인 스레드 양보 → 입력 응답성 향상
- ✅ Long Task 제거 → INP 점수 개선
- ❌ 전체 처리 시간은 미세하게 늘어남 (스케줄링 오버헤드)
- ❌ 코드가 비동기로 복잡해짐 (async/await 전염)

### Web Worker로 옮기기

- ✅ 메인 스레드 완전 해방
- ✅ CPU 멀티코어 활용
- ❌ DOM 접근 불가 → 결과 전송 후 메인이 다시 DOM 업데이트
- ❌ postMessage 직렬화 비용 (큰 객체일수록 비쌈)

### `scheduler.postTask` / `scheduler.yield`

- ✅ 우선순위(`user-blocking`, `user-visible`, `background`) 표현 가능
- ✅ setTimeout보다 정확한 양보
- ❌ Safari 등 일부 브라우저 미지원 (폴리필 필요)

---

## 📌 핵심 정리

```
┌─ 60fps의 진실 ──────────────────────────────────────┐
│                                                     │
│  한 프레임 = 16.6ms (120Hz면 8.3ms)                 │
│  JS 예산  ≈ 10ms                                    │
│  나머지   = Style + Layout + Paint + Composite      │
│                                                     │
│  Long Task = 50ms 초과 → 3프레임 이상 드롭          │
│  Long Task 1회 = INP 점수 망가짐                    │
│                                                     │
│  해결책:                                            │
│    1. 50ms 넘는 작업을 5~10ms 청크로 분할           │
│    2. scheduler.yield() / setTimeout(0)으로 양보    │
│    3. CPU bound 작업은 Web Worker로                 │
│    4. requestIdleCallback으로 비중요 작업 미루기     │
│                                                     │
│  측정:                                              │
│    - DevTools Performance "Frames" 트랙             │
│    - PerformanceObserver longtask                   │
│    - Web Vitals INP (목표 <200ms)                   │
│                                                     │
└─────────────────────────────────────────────────────┘
```

---

## 🤔 생각해볼 문제

**Q1.** 120Hz 디스플레이에서 같은 코드가 60Hz보다 더 끊겨 보일 수 있다. 왜인가?

> 💡 **해설**
> 120Hz는 프레임 예산이 8.3ms로 절반이다. 60Hz에서 12ms로 끝나던 작업이 120Hz에선 매번 1프레임씩 드롭된다. 그런데 60Hz에서는 한 번도 안 끊기던 게 120Hz에선 끊겨 보이니, 사용자는 "120Hz라더니 왜 더 끊겨?"라고 느낀다. 또한 120Hz는 인접 프레임 차이가 더 작아 jitter가 더 잘 보인다. 그래서 고주사율 환경은 더 엄격한 예산을 요구한다.

**Q2.** `setTimeout(fn, 0)`과 `requestAnimationFrame(fn)`은 둘 다 "비동기로 미루기"인데, 60fps 애니메이션에는 왜 rAF만 적합한가?

> 💡 **해설**
> setTimeout은 매크로태스크 큐에 들어가 가능한 빨리 실행된다 — vsync와 무관. 한 vsync 안에 여러 번 호출될 수도 있고, 다음 vsync 직전에 실행돼 그 프레임을 놓칠 수도 있다. rAF는 브라우저가 BeginFrame을 받은 직후, Style/Layout 직전에 정확히 한 번 호출한다. 즉 rAF는 vsync에 동기화돼 있어 "이번 프레임에 반영될" 시각 변경을 모으는 데 최적이다.

**Q3.** Long Task 50ms 임계점은 왜 하필 50ms인가? 100ms나 16ms로 잡지 않은 이유는?

> 💡 **해설**
> 16ms는 1프레임 — 너무 빡빡해서 거의 모든 task가 위반. 100ms는 RAIL 모델의 "사용자가 즉각 반응으로 느끼는" 한계 — task 단위로는 너무 관대. 50ms는 "사용자 입력에 100ms 안에 응답하려면, 입력이 들어왔을 때 진행 중인 task가 최대 50ms이어야 평균적으로 안전" 이라는 RAIL의 추론에서 나왔다. 즉 "입력 발생 시점이 task 중간이라고 가정하면 50ms 후엔 응답 가능"이라는 계산이다.

---

<div align="center">

**[다음: 애니메이션 비용 등급 ➡️](./02-animation-cost-tiers.md)**

</div>
