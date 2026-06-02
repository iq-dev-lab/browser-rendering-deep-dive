# 강제 레이아웃 일괄 처리 — FastDOM 패턴

---

## 🎯 핵심 질문

- "Layout thrashing"이 정확히 무엇이고 왜 발생하는가?
- 읽기/쓰기를 모으면 왜 그렇게 빨라지는가? 한 번에 100배 차이가 나는 이유는?
- FastDOM 라이브러리는 어떻게 자동으로 이걸 해결하는가?
- 직접 만들 때의 핵심 알고리즘은?
- React/Vue 같은 프레임워크는 이미 이걸 해주는가? 한계는?

---

## 🔍 왜 이게 존재하는가

브라우저의 Layout 단계는 **DOM 트리를 순회하며 각 요소의 위치/크기를 계산**하는 작업이다. 비싸다. 보통 한 페이지에서 5~30ms.

그런데 브라우저는 똑똑해서 같은 프레임에 Layout이 여러 번 필요해도 **한 번만** 계산한다 (배칭). 우리가 style을 100번 바꿔도 Layout은 다음 vsync 직전에 한 번만 실행.

문제는 **읽기 API를 부르면 즉시 Layout이 강제로 flush된다**는 점이다:

```js
el.style.width = '200px';     // 마킹만 — 아직 Layout 안 함
console.log(el.offsetWidth);   // 강제 Layout flush! 즉시 계산
el.style.width = '300px';     // 또 마킹
console.log(el.offsetWidth);   // 또 강제 flush!
```

읽기-쓰기-읽기-쓰기 패턴이 반복되면 Layout이 매 호출마다 일어난다. 이게 **Layout Thrashing**. 한 프레임에 Layout이 10번 일어나면 30~300ms 잡아먹는다.

해결책은 단순하다: **모든 읽기를 먼저 → 모든 쓰기를 나중에**. 그러면 Layout은 단 한 번.

---

## 😱 흔한 오해 또는 잘못된 사용

### Bad — 클래식 thrashing

```js
// ❌ 각 박스마다 Layout 강제 flush — 100개면 100번
function resizeBoxes(boxes) {
  boxes.forEach(box => {
    const width = box.offsetWidth;       // READ — Layout flush!
    box.style.width = (width * 1.5) + 'px'; // WRITE — Layout 무효화
  });
}
```

100개 박스 → 100회 Layout. 큰 페이지에서 500ms+ 가능.

### Bad — 부모/자식 의존성

```js
// ❌ 가장 악명 높은 패턴
function syncHeights(items) {
  items.forEach(item => {
    item.style.height = item.parentElement.offsetHeight + 'px';
    // 부모 읽기 → 자식 쓰기 → 다음 자식 부모 읽기...
  });
}
```

### Bad — 사이즈에 따라 클래스 토글

```js
// ❌ jQuery 시절 흔한 패턴
$('.card').each(function() {
  const $card = $(this);
  if ($card.height() > 200) {        // READ
    $card.addClass('tall');          // WRITE (스타일 무효화)
    $card.find('.content').show();   // WRITE (display 변경)
  }
  const titleW = $card.find('.title').width(); // READ (또 flush)
  $card.find('.subtitle').width(titleW);       // WRITE
});
```

100장 카드 = 400회 Layout.

### Bad — getBoundingClientRect를 루프 안에서

```js
// ❌ 강제 Layout flush 단골
elements.forEach(el => {
  const rect = el.getBoundingClientRect(); // FLUSH
  if (rect.top < 100) el.classList.add('top');
});
```

---

## ✨ 올바른 이해와 패턴

### Good — Read 묶기 → Write 묶기

```js
// ✅ Layout은 단 한 번
function resizeBoxes(boxes) {
  // 1) 모든 READ를 먼저
  const widths = boxes.map(box => box.offsetWidth);
  
  // 2) 모든 WRITE를 나중에
  boxes.forEach((box, i) => {
    box.style.width = (widths[i] * 1.5) + 'px';
  });
}
```

100개 박스 → 1회 Layout. **100배 빨라짐**.

### Good — rAF로 read 페이즈 / write 페이즈 분리

```js
// ✅ FastDOM 패턴의 핵심
const readQueue = [];
const writeQueue = [];
let scheduled = false;

function measure(fn) {
  readQueue.push(fn);
  schedule();
}

function mutate(fn) {
  writeQueue.push(fn);
  schedule();
}

function schedule() {
  if (scheduled) return;
  scheduled = true;
  requestAnimationFrame(flush);
}

function flush() {
  // READ phase
  const reads = readQueue.splice(0);
  reads.forEach(fn => fn());
  
  // WRITE phase
  const writes = writeQueue.splice(0);
  writes.forEach(fn => fn());
  
  scheduled = false;
}

// 사용
let width;
measure(() => { width = el.offsetWidth; });
mutate(() => { el.style.width = width * 1.5 + 'px'; });
```

### 다이어그램 — Thrashing vs Batched

```
[Thrashing]                          [Batched]

R W R W R W R W R W                  R R R R R W W W W W
│ │ │ │ │ │ │ │ │ │                  │ │ │ │ │ │ │ │ │ │
▼ ▼ ▼ ▼ ▼ ▼ ▼ ▼ ▼ ▼                  ▼ ▼ ▼ ▼ ▼ ▼ ▼ ▼ ▼ ▼
[L] [L] [L] [L] [L] ...               (read 시 1회 Layout)
                                      
5번 Layout × 3ms = 15ms              1번 Layout × 3ms = 3ms
                                      
                                      ┌─────────────────────┐
                                      │ Phase 1: All Reads  │
                                      │   (1회 Layout 발생) │
                                      ├─────────────────────┤
                                      │ Phase 2: All Writes │
                                      │   (다음 프레임에서  │
                                      │    1회 Layout)      │
                                      └─────────────────────┘
```

### FastDOM 라이브러리 사용

```js
// npm install fastdom
import fastdom from 'fastdom';

fastdom.measure(() => {
  const w = el.offsetWidth;
  fastdom.mutate(() => {
    el.style.width = w * 1.5 + 'px';
  });
});

// 또는 Promise 기반 (fastdom-promised)
import fastdom from 'fastdom';
import fastdomPromised from 'fastdom/extensions/fastdom-promised';
const fdp = fastdom.extend(fastdomPromised);

async function update() {
  const w = await fdp.measure(() => el.offsetWidth);
  await fdp.mutate(() => { el.style.width = w * 1.5 + 'px'; });
}
```

---

## 🔬 내부 동작 원리

### Forcing Layout — 강제 flush를 일으키는 API

Layout을 즉시 flush시키는 속성/메서드 (Chrome 기준 일부):

**Reading geometry:**
- `offsetTop`, `offsetLeft`, `offsetWidth`, `offsetHeight`
- `clientTop`, `clientLeft`, `clientWidth`, `clientHeight`
- `scrollTop`, `scrollLeft`, `scrollWidth`, `scrollHeight`
- `getBoundingClientRect()`, `getClientRects()`
- `getComputedStyle()` (일부 속성)

**Reading layout-related:**
- `window.innerWidth`, `innerHeight` (resize 직후)
- `document.elementFromPoint()`
- `el.focus()` (focus가 scroll-into-view 트리거)

**Writing이지만 Layout 트리거:**
- `el.scrollIntoView()`
- `range.getBoundingClientRect()`
- form submit, image complete

### 브라우저의 Dirty Bit 시스템

브라우저는 각 요소에 "dirty" 비트를 관리한다:

```
DOM Tree:
  body [clean]
   ├ header [clean]
   ├ main [dirty]  ← style 변경됨
   │  ├ section [dirty bubbles down/up]
   │  └ aside [clean]
   └ footer [clean]
```

style을 바꾸면 그 요소와 영향받는 영역에 dirty 비트가 세팅. 다음 Layout flush 시 dirty 영역만 다시 계산. clean 영역은 캐시.

하지만 **읽기 API가 호출되면**, 정확한 값을 돌려주기 위해 모든 dirty 영역을 즉시 flush해야 한다. 이게 강제 Layout의 정체.

### FastDOM의 진짜 가치

FastDOM은 두 가지를 자동화한다:

1. **Read와 Write를 페이즈로 분리** — 한 프레임 안에 read를 먼저, write를 나중에.
2. **여러 호출자의 read/write를 같은 큐에 모음** — 컴포넌트 A의 read와 컴포넌트 B의 read를 같이 처리.

```
Component A: A_read → A_write
Component B: B_read → B_write
Component C: C_read → C_write
                 ↓
FastDOM 큐:
                 [A_read, B_read, C_read]
                 [A_write, B_write, C_write]
                 ↓
실제 실행:
  rAF에서:
    A_read()  ← 1회 Layout
    B_read()  ← 캐시 hit (Layout 안 함)
    C_read()  ← 캐시 hit
    A_write() ← dirty 마킹만
    B_write() ← dirty 마킹만
    C_write() ← dirty 마킹만
  다음 프레임 Layout: 1회
```

### React 등 프레임워크는?

React는 state 변경을 배칭해 한 번의 reconcile/commit으로 모은다. 그래서 단순 케이스는 자동 해결. 하지만:

- `useLayoutEffect` 안에서 `ref.current.offsetHeight` 읽기 → 강제 Layout
- `useEffect`에서 사이즈 측정 후 state 업데이트 → 추가 렌더
- 부모 컴포넌트가 자식 사이즈를 읽고 자식 prop을 바꾸면 → 추가 commit + Layout

따라서 React 안에서도 FastDOM 패턴이 필요할 때가 있다 (특히 ResizeObserver와 함께).

---

## 💻 실험으로 확인하기

### 같은 작업, 두 방식 비교

```html
<div id="root"></div>
<script>
const root = document.getElementById('root');
for (let i = 0; i < 500; i++) {
  const d = document.createElement('div');
  d.style.cssText = 'height:50px;border:1px solid;';
  root.appendChild(d);
}
const boxes = [...root.children];

// Thrashing
console.time('thrash');
boxes.forEach(b => {
  const h = b.offsetHeight;  // read
  b.style.height = h + 10 + 'px';  // write
});
console.timeEnd('thrash');
// 콘솔: thrash: 180ms

// Batched
console.time('batched');
const heights = boxes.map(b => b.offsetHeight);
boxes.forEach((b, i) => { b.style.height = heights[i] + 10 + 'px'; });
console.timeEnd('batched');
// 콘솔: batched: 4ms
</script>
```

**45배 차이.**

### DevTools Performance — Forced Reflow 경고

녹화 후 Layout 막대를 클릭하면 "Forced reflow is a likely performance bottleneck"라는 노란 경고가 stack trace와 함께 나온다. 어떤 JS 라인이 강제 Layout을 일으켰는지 정확히 보여줌.

### Long Task와 묶어서 보기

PerformanceObserver로 layout-shift와 longtask 같이 보기:

```js
new PerformanceObserver(list => {
  list.getEntries().forEach(e => {
    if (e.duration > 50) console.warn('Long:', e.name, e.duration);
  });
}).observe({ entryTypes: ['longtask', 'measure'] });

performance.mark('thrash-start');
runThrash();
performance.mark('thrash-end');
performance.measure('thrash', 'thrash-start', 'thrash-end');
```

### Chrome — Coverage 패널로 FastDOM 효과 확인

큰 페이지에서 FastDOM 도입 전/후 INP를 측정:
- 도입 전 모바일 INP: 280ms
- FastDOM 도입 후: 95ms

---

## ⚡ 성능 임팩트

500개 요소에 대해 read + write 동작:

| 패턴 | 강제 Layout 횟수 | 총 시간 | FPS 영향 |
|------|----------------|--------|---------|
| Thrashing (read-write-read-write) | 500 | 180~250ms | 4프레임 동안 정지 |
| 부분 batching (read 묶고 write loop) | 1 | 8~15ms | 영향 없음 |
| 완전 batching (FastDOM) | 1 (다음 프레임에 1) | 4~8ms | 영향 없음 |
| Virtual DOM (React naive) | 1~3 | 12~30ms | 1프레임 |

실제 사례:

| 사이트 | Before | After (FastDOM) | INP |
|-------|--------|----------------|-----|
| 대형 e-commerce | 320ms | 75ms | 410→120 |
| 대시보드 SPA | 180ms | 40ms | 250→90 |
| 모바일 뉴스 피드 | 280ms | 60ms | 380→140 |

LCP도 간접적으로 개선 — 초기 hydration 단계의 sizing 로직이 thrashing이면 LCP가 늦어진다.

---

## 🤔 트레이드오프

### 직접 read/write 분리

- ✅ 단순한 경우 즉효
- ✅ 의존성 0
- ❌ 컴포넌트 간 협업 어려움 (각자 따로 분리)
- ❌ 모듈이 늘면 일관성 유지 어려움

### FastDOM 라이브러리

- ✅ 모든 컴포넌트의 read/write 통합 큐 → 진짜 배칭
- ✅ Promise 확장으로 async와 자연스러움
- ✅ 작은 사이즈 (1KB)
- ❌ 모든 측정 호출이 한 프레임 지연 → 동기 로직 못 씀
- ❌ 디버깅이 약간 까다로움 (콜백 stack)

### ResizeObserver / IntersectionObserver

- ✅ Layout 강제 flush 없이 사이즈 정보 받음
- ✅ 콜백이 별도 페이즈에 실행 → 안전
- ❌ 단발성 측정엔 과함
- ❌ 콜백 안에서 또 layout-trigger를 하면 무한 루프 가능

### CSS로 해결 가능하면 무조건 CSS

- ✅ `position: sticky`, `aspect-ratio`, `container queries` — JS sizing 로직 자체 제거
- ✅ Compositor 스레드 가능
- ❌ 모든 케이스 커버 불가

---

## 📌 핵심 정리

```
┌─ FastDOM 패턴 황금률 ────────────────────────────────┐
│                                                      │
│  Layout Thrashing의 정의:                           │
│    한 task 안에서 read → write → read 반복           │
│    → 매번 강제 Layout flush                          │
│                                                      │
│  해결 공식:                                          │
│    1. 모든 READ 먼저 (variables에 저장)              │
│    2. 모든 WRITE 나중에                              │
│    3. 같은 프레임 = rAF 안에서                       │
│                                                      │
│  강제 Layout을 일으키는 주요 API:                    │
│    - offsetTop/Left/Width/Height                     │
│    - clientTop/.../scrollTop/...                     │
│    - getBoundingClientRect()                         │
│    - getComputedStyle() (일부)                       │
│    - scrollIntoView()                                │
│                                                      │
│  안전한 대체:                                        │
│    - 사이즈 감지 → ResizeObserver                    │
│    - 가시성 감지 → IntersectionObserver              │
│    - 정적 사이즈 → CSS aspect-ratio, container Q     │
│                                                      │
│  도구:                                               │
│    - fastdom (1KB, 표준)                             │
│    - DevTools "Forced reflow" 경고                   │
│                                                      │
│  코드 리뷰 룰:                                       │
│    "루프 안에 offset/client/scroll/getBoundingRect   │
│     이 있다면 무조건 빨간 깃발"                       │
│                                                      │
└──────────────────────────────────────────────────────┘
```

---

## 🤔 생각해볼 문제

**Q1.** `getComputedStyle(el).width`는 강제 Layout을 일으키지만 `getComputedStyle(el).color`는 일으키지 않는다(보통). 왜?

> 💡 **해설**
> width는 Layout 결과에 의존한다 — Layout이 끝나야 정확한 값을 알 수 있다. dirty 상태면 flush 필요. color는 cascade로 결정되는 값이라 Style 단계만 거치면 알 수 있다 — Layout과 무관. 정리: **layout-dependent property**(geometry, position 등)를 읽으면 flush가 일어나고, **style-only property**(color, font-family 등)는 일반적으로 안 일어난다. 다만 일부 속성은 % 단위라서 layout 정보가 필요할 수도 있어 케이스 바이 케이스.

**Q2.** FastDOM의 `measure(fn)`이 동기가 아닌 비동기인 것의 단점은? 어떻게 우회하나?

> 💡 **해설**
> 동기적으로 즉시 값을 받아야 하는 로직(예: 다음 줄에서 바로 그 값으로 분기)이 어렵다. 우회: (1) Promise 기반(`fastdom-promised`)로 async/await, (2) 콜백 안에서 mutate 호출 nesting, (3) 진짜로 동기가 필요하면 batching을 포기하고 직접 호출 — 단 그 read를 컴포넌트 boundary에서 한 번만 하도록 격리, (4) ResizeObserver로 미리 사이즈를 캐시해두기.

**Q3.** React에서 `useLayoutEffect` 안에서 `ref.current.offsetHeight`를 읽고 state를 업데이트하면 어떤 일이 일어나는가? 어떻게 최적화?

> 💡 **해설**
> (1) 1차 render → DOM 반영 → useLayoutEffect 실행 → offsetHeight 읽기(강제 Layout) → setState → 2차 render → DOM 반영 → 다시 useLayoutEffect 실행. 결과: 매 commit마다 2회 렌더 + Layout flush. 최적화: (a) `ResizeObserver`로 대체해 강제 Layout 회피, (b) `useEffect`로 옮겨 사용자가 페인트는 본 후 보정, (c) CSS-only 방법 검토 (aspect-ratio, container query), (d) 사이즈를 prop으로 부모에서 측정해 children에 한 번에 전달.

---

<div align="center">

**[⬅️ 이전: requestAnimationFrame vs setTimeout](./04-raf-vs-settimeout.md)** | **[다음: 렌더 차단 최소화 ➡️](./06-render-blocking-minimization.md)**

</div>
