# requestAnimationFrame vs setTimeout — vsync에 정렬하라

---

## 🎯 핵심 질문

- `setTimeout(fn, 16)`은 60fps에 맞춰주지 않는다. 정확히 무엇이 어긋나는가?
- `requestAnimationFrame`은 정확히 언제, 어떤 보장으로 호출되는가?
- 백그라운드 탭에서 rAF와 setTimeout은 각각 어떻게 동작하는가?
- 한 프레임 안에서 여러 rAF 콜백의 실행 순서는?
- 새로 등장한 `scheduler.postTask`, `scheduler.yield`와 어떻게 다른가?

---

## 🔍 왜 이게 존재하는가

브라우저는 vsync 신호에 맞춰 화면을 새로 그린다. JS가 "다음 프레임에 이걸 반영해줘"라고 말하려면, **그 시각 변경 코드가 Style/Layout/Paint 직전, vsync에 맞춰 실행돼야** 한다.

`setTimeout`은 그런 보장이 없다. 단순히 "최소 N ms 후에 매크로태스크 큐에 넣어줘"다. 큐에 들어간 뒤 언제 실행되느냐는 다른 task의 상황에 따라 다르다. 또한 setTimeout은 최소 4ms로 클램프되고, 백그라운드 탭에서는 1000ms 이상으로 throttle된다.

`requestAnimationFrame`은 이런 문제를 해결하려고 도입됐다 (2010년 Mozilla, 표준화는 2013년 W3C). "다음 repaint 직전에 정확히 한 번 실행해줘" 라는 명시적 약속.

핵심 효과 세 가지:
1. **vsync 정렬**: 항상 프레임 페이스에 맞춰 실행
2. **자동 throttle**: 60Hz면 60회, 120Hz면 120회, 백그라운드면 0회
3. **배칭**: 같은 프레임에 등록된 모든 rAF가 한 번에 실행

---

## 😱 흔한 오해 또는 잘못된 사용

### 잘못된 예 1: setTimeout 16으로 애니메이션

```js
// ❌ 60fps에 맞춰주지 않음
function animate() {
  ball.style.transform = `translateX(${x}px)`;
  x += 2;
  setTimeout(animate, 16);
}
animate();
```

- setTimeout이 정확히 16ms 후에 실행된다는 보장 없음 (실제론 17~30ms 변동)
- vsync와 무관 → 한 vsync 안에 0번 또는 2번 실행 가능
- 백그라운드 탭에서도 계속 실행 → 배터리 낭비

### 잘못된 예 2: rAF 안에서 setTimeout으로 chain

```js
// ❌ rAF의 vsync 정렬을 깨버림
requestAnimationFrame(() => {
  setTimeout(() => updateStuff(), 0); // 다음 프레임으로 밀려남
});
```

이러면 rAF의 보장을 잃는다.

### 잘못된 예 3: 연속 rAF로 무한 루프 만들지 않음

```js
// ❌ 한 번만 실행되고 끝남
function tick() {
  update();
  render();
}
requestAnimationFrame(tick);
// 다음 프레임에 다시 등록해야 함
```

rAF는 **일회성**이다. setInterval처럼 자동 반복 아님.

### 잘못된 예 4: 같은 작업을 여러 번 rAF 등록

```js
// ❌ 같은 프레임에 100번 같은 일 함
items.forEach(item => {
  requestAnimationFrame(() => updateAll());
});
```

100개 아이템이 있으면 같은 함수가 100번 실행됨. 대신 한 번만 등록하고 그 안에서 처리.

---

## ✨ 올바른 이해와 패턴

### 표준 rAF 루프

```js
let running = true;

function tick(timestamp) {
  // timestamp = performance.now() 기준의 콜백 호출 시각
  update(timestamp);
  render();
  if (running) requestAnimationFrame(tick);
}

requestAnimationFrame(tick);

// 정지
function stop() { running = false; }
```

### Delta time 기반 (프레임율 독립)

```js
let lastTime = 0;

function tick(now) {
  const dt = (now - lastTime) / 1000; // 초
  lastTime = now;
  
  ball.x += ball.vx * dt; // 시간 기반 → 60/120/144Hz 동일하게 움직임
  
  ball.style.transform = `translate3d(${ball.x}px, 0, 0)`;
  requestAnimationFrame(tick);
}
requestAnimationFrame(now => { lastTime = now; tick(now); });
```

### 한 프레임에 한 번만 보장하는 패턴 (rAF 배칭)

```js
let scheduled = false;

function requestUpdate() {
  if (scheduled) return;
  scheduled = true;
  requestAnimationFrame(() => {
    scheduled = false;
    doUpdate();
  });
}

// 호출이 100번 들어와도 doUpdate는 다음 프레임에 한 번만 실행
input.addEventListener('input', requestUpdate);
window.addEventListener('resize', requestUpdate);
```

### rAF vs setTimeout 결정 트리

```
이 작업이 시각 변경을 일으키나?
  │
  ├─ Yes → 다음 프레임에 반영되어야 하나?
  │         │
  │         ├─ Yes → requestAnimationFrame ✅
  │         └─ No  → setTimeout 또는 idle callback
  │
  └─ No  → 단순 지연인가, 휴식 시간 활용인가?
            │
            ├─ 정확한 ms 지연 → setTimeout
            ├─ 가능할 때 → scheduler.postTask
            ├─ 한가할 때 → requestIdleCallback
            └─ 메인 양보  → scheduler.yield / await 0
```

---

## 🔬 내부 동작 원리

### 한 프레임의 라이프사이클 — rAF가 끼는 자리

```
vsync 신호
   │
   ▼
┌──────────────────────────────────────────────┐
│ 1. 입력 이벤트 처리 (pointerdown, scroll...) │
│ 2. setTimeout/microtask 등 task 실행          │
│ 3. rAF 콜백들 일괄 실행 ← HERE                │
│ 4. ResizeObserver / IntersectionObserver     │
│ 5. Style 재계산                              │
│ 6. Layout                                    │
│ 7. Paint (raster)                            │
│ 8. Composite → GPU                           │
└──────────────────────────────────────────────┘
   │
   ▼
다음 vsync
```

rAF 콜백은 Style 직전에 실행되므로:
- 여기서 `style.transform` 같은 변경을 하면 같은 프레임에 반영됨
- 여기서 `getBoundingClientRect()`를 부르면 이전 Layout 결과 사용 (강제 flush 없음 — 그 직전 task에서 무언가 변경했다면 다시 발생할 수 있음)

### setTimeout의 클램프와 throttle

W3C HTML spec:
- 중첩 5회 이상이면 최소 4ms 클램프
- 백그라운드 탭에서는 최소 1000ms 클램프 (Chrome, 일부 조건)
- 일부 브라우저는 배터리 절약 모드에서 더 강하게 throttle

```js
console.time('setTimeout 0');
let count = 0;
function loop() {
  if (++count < 100) setTimeout(loop, 0);
  else console.timeEnd('setTimeout 0'); // 보통 400~500ms (4ms × 100)
}
loop();
```

### rAF의 백그라운드 동작

```js
// 백그라운드 탭에서:
requestAnimationFrame(fn); // 호출되지 않음 (탭이 다시 활성화될 때까지)
setTimeout(fn, 100);       // 최소 1초 후로 throttle
setInterval(fn, 50);       // 최소 1초 간격

// Active 탭이지만 OS-level 절전:
requestAnimationFrame(fn); // 30Hz로 낮춰질 수 있음
```

따라서 **게임/시각 애니메이션은 무조건 rAF**, 데이터 폴링/타이머는 setTimeout이 적합.

### 같은 프레임의 rAF 콜백 순서

```js
requestAnimationFrame(() => console.log(1));
requestAnimationFrame(() => {
  console.log(2);
  requestAnimationFrame(() => console.log('next frame')); // 다음 프레임으로
});
requestAnimationFrame(() => console.log(3));

// 출력: 1, 2, 3 → (다음 프레임) → 'next frame'
```

같은 프레임 안에서는 등록 순서대로. 콜백 안에서 새로 등록한 rAF는 **다음 프레임**에 실행.

### scheduler API와의 관계

```js
// Chrome 94+
scheduler.postTask(fn, { priority: 'user-blocking' }); // 즉시
scheduler.postTask(fn, { priority: 'user-visible' });  // setTimeout(0) 수준
scheduler.postTask(fn, { priority: 'background' });    // idle callback 수준

// Chrome 115+
await scheduler.yield(); // 메인 스레드 양보 후 재개
```

`postTask`는 setTimeout의 후속이며, rAF의 vsync 정렬과는 별개 메커니즘. 시각 변경엔 여전히 rAF.

---

## 💻 실험으로 확인하기

### vsync 정렬 확인

```js
// 두 방식의 실제 호출 간격 측정
let lastRaf = 0, lastTimeout = 0;
const rafGaps = [], toGaps = [];

function rafTick(now) {
  if (lastRaf) rafGaps.push(now - lastRaf);
  lastRaf = now;
  if (rafGaps.length < 60) requestAnimationFrame(rafTick);
}

function toTick() {
  const now = performance.now();
  if (lastTimeout) toGaps.push(now - lastTimeout);
  lastTimeout = now;
  if (toGaps.length < 60) setTimeout(toTick, 16);
}

requestAnimationFrame(rafTick);
setTimeout(toTick, 16);

setTimeout(() => {
  console.log('rAF avg:', avg(rafGaps).toFixed(2), 'std:', std(rafGaps).toFixed(2));
  console.log('setTimeout avg:', avg(toGaps).toFixed(2), 'std:', std(toGaps).toFixed(2));
}, 2000);

// 예상 결과:
// rAF avg: 16.67ms, std: 0.5ms
// setTimeout avg: 17.2ms, std: 3.5ms ← 변동 큼
```

### DevTools Performance — Frames 트랙

녹화하면 각 프레임이 막대로 보이고, rAF 콜백이 그 프레임의 "Animation Frame Fired" 마커로 표시된다. setTimeout 콜백은 "Timer Fired"로 별도 표시 — 마커 위치를 보면 vsync와 어긋나는 게 보임.

### 백그라운드 탭 실험

콘솔에 입력 후 다른 탭으로:

```js
let n = 0;
const id = setInterval(() => console.log('interval', ++n), 100);
// 다른 탭으로 → 1초마다만 찍힘
// 돌아오면 다시 100ms 간격
```

```js
let m = 0;
function raf() {
  console.log('raf', ++m);
  requestAnimationFrame(raf);
}
requestAnimationFrame(raf);
// 다른 탭으로 → 완전 정지
```

---

## ⚡ 성능 임팩트

300px 이동 (1초) 애니메이션을 100번 반복 측정:

| 방식 | 평균 FPS | 프레임 시간 표준편차 | 백그라운드 |
|-----|---------|---------------------|----------|
| `setTimeout(fn, 16)` | 52 | 4.2ms | 1Hz로 throttle |
| `setInterval(fn, 16)` | 53 | 4.0ms | 1Hz로 throttle |
| `requestAnimationFrame` | **60** | 0.5ms | 0Hz (정지) |
| CSS `transition` | **60** | 0.2ms (Compositor) | 0Hz |

CPU 사용량 (1시간 idle 페이지):
- 빈 페이지: 0.3%
- setInterval(fn, 16) 돌리는 페이지(백그라운드): 1.2% (throttle 됐는데도)
- rAF 루프(백그라운드): 0.4% (정지하므로)

INP/LCP 영향:
- 페이지 진입 시 setTimeout 기반 로딩 애니메이션 → LCP 측정 윈도우에 영향
- rAF 기반 → 브라우저가 더 잘 스케줄링

---

## 🤔 트레이드오프

### rAF

- ✅ vsync 정렬 → 60/120Hz 자동 대응
- ✅ 백그라운드 탭에서 자동 정지 → 배터리 절약
- ✅ 같은 프레임 변경 배칭 가능
- ❌ 백그라운드에서 정지 → 시간 측정 부정확
- ❌ "특정 ms 후 실행"은 못 함 (목적이 다름)

### setTimeout

- ✅ 명시적 지연
- ✅ 백그라운드에서도 (느려지지만) 실행
- ✅ 단순한 API
- ❌ vsync 정렬 안 됨
- ❌ 최소 4ms 클램프, throttle
- ❌ 시각 작업엔 부적합

### CSS transition/animation

- ✅ 보통 Compositor 스레드에서 실행 (메인 영향 없음)
- ✅ JS 없음 → 가장 가벼움
- ❌ 동적 값 계산 어려움 (CSS 변수로 우회)
- ❌ 정밀 제어 한계

### scheduler.postTask

- ✅ 우선순위 명시
- ✅ Promise 기반 → async와 자연스러움
- ❌ Safari/Firefox 미지원 (폴리필 필요)
- ❌ vsync 정렬 아님 — 시각엔 여전히 rAF

---

## 📌 핵심 정리

```
┌─ 언제 무엇을 쓸 것인가 ─────────────────────────────┐
│                                                     │
│  시각 변경 (애니메이션, 진행률, 위치):              │
│    → requestAnimationFrame                          │
│    → 또는 CSS transition/animation (가능하면)       │
│                                                     │
│  특정 시간 후 실행 (debounce, 자동 닫힘):           │
│    → setTimeout                                     │
│                                                     │
│  반복 작업 (폴링):                                  │
│    → setInterval (또는 setTimeout 재귀)             │
│    → 백그라운드 동작 필요 시 Web Worker             │
│                                                     │
│  메인 스레드 양보 (긴 작업 분할):                   │
│    → scheduler.yield() (Chrome 115+)                │
│    → setTimeout(0) fallback                         │
│                                                     │
│  한가할 때 (analytics 전송, 캐시 정리):              │
│    → requestIdleCallback                            │
│    → scheduler.postTask({ priority: 'background' }) │
│                                                     │
│  rAF 규칙:                                          │
│    1. 시각 변경은 rAF 콜백 안에서                   │
│    2. 같은 프레임 작업은 배칭 패턴으로              │
│    3. delta time으로 프레임율 독립                  │
│    4. 콜백 안에서 다음 rAF를 등록해 루프            │
│                                                     │
└─────────────────────────────────────────────────────┘
```

---

## 🤔 생각해볼 문제

**Q1.** `requestAnimationFrame` 안에서 `getBoundingClientRect()`를 부르는 것이 일반 task 안에서 부르는 것보다 안전한 이유는?

> 💡 **해설**
> rAF 콜백은 브라우저가 곧 Style/Layout을 실행하기 직전에 호출된다. 이 시점에서 `getBoundingClientRect()`를 부르면, 보통 직전 프레임의 Layout 결과가 그대로 유효하기 때문에 **추가 강제 Layout이 일어나지 않을 가능성이 높다**. 반면 일반 task 안에서는 다른 코드가 style을 변경했다면 강제 Layout flush가 발생. 단, rAF 안에서도 같은 콜백에서 먼저 style을 변경한 뒤 읽으면 thrashing 발생.

**Q2.** 60Hz 모니터에서 `setTimeout(fn, 16)`을 1000번 호출하면 16초가 아니라 17~25초 걸린다. 왜?

> 💡 **해설**
> (1) 최소 4ms 클램프 — 중첩 깊이 5 이상이면 최소 4ms. (2) 매번 task 큐를 거치면서 스케줄링 지연. (3) 16ms는 "최소" 지연이고, 그 시점에 메인 스레드가 다른 일을 하고 있으면 더 늦게 실행. (4) 마지막 setTimeout이 실행되는 데까지 모든 누적 지연 합산. 정확한 페이스가 필요하면 rAF + delta time 또는 absolute target time 기반으로 재계산.

**Q3.** rAF로 만든 부드러운 애니메이션이 화면 녹화 도구에서는 가끔 끊겨 보인다. 왜?

> 💡 **해설**
> (1) 화면 녹화 도구가 별도 vsync에 캡처하므로 브라우저 vsync와 위상이 어긋나 aliasing이 발생할 수 있음. (2) 녹화 도구가 메인 시스템 부하를 증가시켜 GPU 합성이 가끔 늦어짐. (3) 녹화는 30fps인데 페이지는 60fps라 일부 프레임이 누락됨 — 이건 영상의 한계지 페이지 문제 아님. (4) DevTools 자체가 켜져 있으면 5~20% 성능 저하 가능. 실제 jank를 확인하려면 chrome://tracing이나 PerformanceObserver로 측정.

---

<div align="center">

**[⬅️ 이전: 스크롤 성능](./03-scroll-performance.md)** | **[다음: 강제 레이아웃 일괄 처리 FastDOM ➡️](./05-batch-read-write-fastdom.md)**

</div>
