# 스크롤 성능 — Compositor Scroll vs Main Thread Scroll

---

## 🎯 핵심 질문

- 왜 어떤 페이지는 스크롤이 버터처럼 부드럽고, 어떤 페이지는 끊겨 보이는가?
- "Compositor scrolling"과 "Main thread scrolling"의 결정적 차이는?
- `passive: true` 리스너가 왜 그렇게 중요한가? 안 붙이면 정확히 무슨 일이 일어나는가?
- `scroll` 이벤트 핸들러에서 절대 하지 말아야 할 일은?
- IntersectionObserver는 scroll 핸들러의 완벽한 대체재인가?

---

## 🔍 왜 이게 존재하는가

스크롤은 사용자가 가장 자주 하는 인터랙션이고, 60fps가 가장 중요한 영역이다. 한 번이라도 끊기면 즉시 인지된다. 그래서 모든 모던 브라우저는 **스크롤을 메인 스레드 바깥에서 처리하려고 한다** — 정확히는 합성기(Compositor) 스레드에서.

브라우저에는 두 가지 핵심 스레드가 있다:

- **Main Thread**: JS 실행, Style/Layout/Paint
- **Compositor Thread**: 이미 만든 레이어를 합쳐서 화면에 출력

Compositor가 스크롤을 직접 처리하면 메인 스레드가 무거운 JS를 돌리고 있어도 스크롤은 부드럽게 흘러간다. 반대로 메인 스레드가 스크롤을 처리해야 하면, 메인이 막힐 때마다 스크롤도 멈춘다.

문제는 **스크롤 이벤트 리스너가 메인 스레드를 강제로 끌어들인다**는 점이다. 리스너에서 `e.preventDefault()`로 스크롤을 막을 수도 있으니, 브라우저는 리스너가 실행되어 그 결정을 내릴 때까지 스크롤을 시작할 수 없다. 이게 `passive`가 등장한 이유다.

---

## 😱 흔한 오해 또는 잘못된 사용

### 잘못된 예 1: 무거운 scroll 핸들러

```js
// ❌ 매 스크롤마다 Layout 강제 + 메인 스레드 점유
window.addEventListener('scroll', () => {
  document.querySelectorAll('.card').forEach(card => {
    const rect = card.getBoundingClientRect(); // 강제 Layout!
    if (rect.top < window.innerHeight) {
      card.classList.add('visible');
    }
  });
});
```

`getBoundingClientRect()`는 강제 Layout flush를 일으킨다. 100개 카드를 매 스크롤에 검사하면 한 프레임에 10ms+ 추가.

### 잘못된 예 2: passive 안 붙임

```js
// ❌ 브라우저: "이 리스너가 preventDefault 할 수도 있으니까 기다려야 함"
container.addEventListener('touchstart', onTouchStart);
container.addEventListener('wheel', onWheel);
```

기본값으로 `passive: false`. 브라우저는 리스너가 끝날 때까지 스크롤 시작을 200ms+ 미룰 수 있다.

### 잘못된 예 3: scroll 안에서 DOM 쓰기

```js
// ❌ Layout thrashing 폭발
window.addEventListener('scroll', () => {
  const y = window.scrollY;
  document.querySelector('.parallax').style.top = y * 0.5 + 'px';
  document.querySelector('.header').style.opacity = 1 - y / 500;
}, { passive: true }); // passive여도 너무 무거우면 jank
```

passive로 스크롤 자체는 부드러워도, 핸들러가 매 vsync에 5ms 잡아먹으면 다른 작업과 충돌.

### 잘못된 예 4: throttle도 안 거는 scroll

```js
// ❌ 스크롤 한 번에 50~100번 호출됨
window.addEventListener('scroll', expensiveHandler);
```

scroll 이벤트는 vsync보다 자주 발생할 수 있다(특히 트랙패드, 매끄러운 스크롤).

---

## ✨ 올바른 이해와 패턴

### Compositor Scroll의 조건

스크롤이 Compositor 스레드에서 처리되려면:

1. ✅ 이 스크롤 영역에 **non-passive 리스너가 없어야** (`touchstart`, `touchmove`, `wheel`)
2. ✅ `overflow: hidden`이 갑자기 바뀌지 않아야
3. ✅ root scroller 또는 별도 합성 레이어여야

```js
// ✅ passive 명시 → Compositor가 즉시 스크롤 시작
window.addEventListener('scroll', onScroll, { passive: true });
window.addEventListener('touchstart', onTouch, { passive: true });
window.addEventListener('wheel', onWheel, { passive: true });
```

### scroll 핸들러 안에서 안전한 패턴

```js
// ✅ rAF로 묶어서 한 프레임에 한 번만 처리, 읽기/쓰기 분리
let ticking = false;
let lastY = 0;

window.addEventListener('scroll', () => {
  lastY = window.scrollY; // 읽기만 (성능 영향 없음)
  if (!ticking) {
    requestAnimationFrame(() => {
      updateParallax(lastY); // 쓰기만
      ticking = false;
    });
    ticking = true;
  }
}, { passive: true });

function updateParallax(y) {
  // transform만 — Composite-only
  parallax.style.transform = `translate3d(0, ${y * 0.5}px, 0)`;
}
```

### IntersectionObserver로 대체

```js
// ✅ scroll 이벤트 0번, 메인 스레드 영향 없음
const io = new IntersectionObserver(entries => {
  entries.forEach(e => {
    e.target.classList.toggle('visible', e.isIntersecting);
  });
}, { rootMargin: '0px 0px -100px 0px' });

document.querySelectorAll('.card').forEach(c => io.observe(c));
```

### 다이어그램 — 두 가지 스크롤 경로

```
[Main Thread Scroll]                  [Compositor Scroll]
                                      
사용자 휠 입력                          사용자 휠 입력
     │                                      │
     ▼                                      ▼
┌──────────┐                          ┌────────────┐
│   Main   │ ← passive: false          │ Compositor │ ← passive: true
│  Thread  │   리스너 결과 기다림      │  Thread    │   즉시 스크롤
└──────────┘                          └────────────┘
     │                                      │
     │ JS 실행, getBoundingClientRect       │ GPU에 transform 명령
     │ (10ms+ 가능)                         │ (~0.5ms)
     ▼                                      ▼
   Layout                                  화면
     ▼
   Paint
     ▼
   Composite
     ▼
   화면

평균 5~30ms 지연                        ~1ms, 항상 60fps
```

---

## 🔬 내부 동작 원리

### Compositor가 스크롤을 처리하는 메커니즘

Chrome의 합성기는 페이지를 여러 레이어로 나눠 GPU 텍스처로 들고 있다. 사용자가 휠을 굴리면:

1. 입력 이벤트가 **GPU 프로세스 → Browser 프로세스 → Compositor 스레드**로 도착
2. Compositor가 "이 스크롤 영역에 메인 스레드 리스너가 있나?" 확인
3. 없으면 (또는 모두 passive면) → Compositor가 즉시 레이어를 위로 translate
4. 새 픽셀이 필요한 영역만 메인 스레드에 Paint 요청 (raster work)

Paint가 따라오지 못해도 일단 **화면은 움직인다**. 안 그려진 부분은 checkerboard(체커보드 패턴)로 임시 표시되기도 한다. 이게 모바일 Safari에서 가끔 보이는 "회색 영역" 현상.

### passive가 등장한 역사

원래 `addEventListener`의 세 번째 인자는 boolean(useCapture)이었다. 2016년 W3C는 옵션 객체를 받도록 확장하면서 `passive`를 추가했다. 배경:

- 모바일에서 `touchmove` 리스너가 있으면 스크롤이 항상 메인 의존
- 측정 결과: 대다수 리스너는 사실 `preventDefault()`를 부르지 않음
- 그런데도 브라우저는 만약을 대비해 기다림 → 평균 100~300ms 지연

`passive: true`는 "절대 preventDefault 안 부를게"라는 약속. Compositor가 안심하고 스크롤 시작. Chrome 56부터 `document`-level touchstart/touchmove는 명시 안 해도 passive로 간주(이것 때문에 "Ignored attempt to cancel..." 경고가 떴던 것).

### scroll 이벤트의 정체

```
사용자 휠
   ↓
Compositor가 스크롤 처리 (메인 스레드 무관)
   ↓
다음 vsync 직전, 메인 스레드에 "scroll 이벤트 발생"이라고 알림
   ↓
JS scroll 핸들러 실행
```

즉, **scroll 이벤트는 스크롤 자체를 막을 수 없다** — 이미 일어난 일을 통지받는 것뿐이다. 그래서 `e.preventDefault()`도 무의미. (이것 때문에 scroll은 항상 passive 취급. 명시 안 해도 됨.)

반대로 `wheel`, `touchstart`, `touchmove`는 스크롤이 시작되기 **전에** 발생하므로 preventDefault가 의미 있고, 따라서 기본값 `passive: false`.

### Layout Thrashing이 스크롤에서 특히 치명적인 이유

`getBoundingClientRect()` → 메인 스레드가 Layout flush → Compositor에 새 레이어 트리 전달 → 그동안 스크롤은 합성기에서 진행 → 다음 프레임에서 메인이 "어, 내가 그린 위치랑 합성기가 그린 위치가 다르네" → 다시 동기화 → jank.

---

## 💻 실험으로 확인하기

### Performance 패널 — Scrolling Performance Issues

DevTools → Rendering → **Scrolling performance issues** 체크. 메인 스레드에 묶인 스크롤 영역이 빨간 박스로 표시된다 — "Touch event listener", "Wheel event listener" 등 이유까지.

### 콘솔 경고

```
[Violation] Added non-passive event listener to a scroll-blocking 'touchstart' event.
Consider marking event handler as 'passive' to make the page more responsive.
```

이 경고가 보이면 즉시 passive 추가.

### Lighthouse "Does not use passive listeners"

PWA 감사에서 자주 등장. 점수 영향은 작지만 UX 영향은 큼.

### 직접 측정

```js
// 스크롤 핸들러 비용 측정
let scrollCount = 0;
let totalTime = 0;

window.addEventListener('scroll', () => {
  const t0 = performance.now();
  // ... 핸들러 본체
  totalTime += performance.now() - t0;
  scrollCount++;
}, { passive: true });

// 5초 후
setTimeout(() => {
  console.log(`평균: ${(totalTime / scrollCount).toFixed(2)}ms / ${scrollCount}회`);
}, 5000);
```

### IntersectionObserver vs scroll 비교

```html
<!-- scroll 방식 -->
<script>
let calls = 0;
window.addEventListener('scroll', () => {
  document.querySelectorAll('.card').forEach(c => {
    const r = c.getBoundingClientRect();
    c.dataset.visible = r.top < innerHeight;
  });
  calls++;
}, { passive: true });
</script>
```

vs

```html
<!-- IO 방식 -->
<script>
let calls = 0;
new IntersectionObserver(entries => {
  entries.forEach(e => e.target.dataset.visible = e.isIntersecting);
  calls++;
}).observe(...);
</script>
```

스크롤 1초 후: scroll 방식 60회+ × 8ms = 480ms 누적 / IO 방식 3~5회 × 0.5ms.

---

## ⚡ 성능 임팩트

| 시나리오 | 스레드 | 평균 프레임 | INP |
|---------|-------|------------|-----|
| 핸들러 없음 | Compositor | 60fps | <50ms |
| passive: true + 가벼운 rAF | Compositor | 60fps | <100ms |
| passive: true + 무거운 (getBoundingClientRect) | Compositor (시각) + Main 점유 | 30~50fps | 150ms+ |
| passive: false | Main blocked | 20~40fps | 300ms+ |
| passive: false + 무거운 핸들러 | 최악 | 10~20fps | 500ms+ |

실제 사례: 한 e-commerce 사이트에서 헤더의 scroll 이벤트에 `passive: false`로 박혀 있던 코드를 `passive: true`로 바꾸기만 했더니 모바일 INP가 312ms → 89ms로 개선됐다.

---

## 🤔 트레이드오프

### passive: true

- ✅ Compositor 스크롤 보장 → 부드러움
- ✅ INP 개선
- ❌ preventDefault 사용 불가 → 스크롤 잠그기/사용자 정의 스크롤 불가능
- ❌ 가로 스와이프로 페이지 이전 등 일부 제스처 컨트롤 불가

### IntersectionObserver로 scroll 대체

- ✅ scroll 이벤트 0회, 메인 스레드 영향 없음
- ✅ rootMargin으로 미리/나중 트리거 조절
- ❌ 정확한 스크롤 위치는 못 받음 (parallax엔 불충분)
- ❌ 옵저버 등록 자체에 약간의 오버헤드

### parallax/sticky 효과 직접 구현

- ✅ 정밀 제어
- ❌ 거의 항상 scroll 핸들러 필요
- 💡 대신 CSS `position: sticky`, `scroll-timeline`, View Transitions로 가능한 한 CSS에 위임

### CSS scroll-driven animations

- ✅ Composite 스레드에서 실행 → 메인과 완전 독립
- ❌ 브라우저 지원 (Chrome 115+, Safari/Firefox 진행 중)

---

## 📌 핵심 정리

```
┌─ 스크롤 60fps 체크리스트 ────────────────────────────┐
│                                                      │
│  [반드시] passive 명시:                              │
│    window.addEventListener('scroll', fn,             │
│      { passive: true });                             │
│    container.addEventListener('touchstart', fn,      │
│      { passive: true });                             │
│    container.addEventListener('wheel', fn,           │
│      { passive: true });                             │
│                                                      │
│  [반드시] scroll 핸들러는 rAF로 묶기:                │
│    let pending = false;                              │
│    onScroll = () => {                                │
│      if (pending) return;                            │
│      pending = true;                                 │
│      requestAnimationFrame(() => {                   │
│        doWork();                                     │
│        pending = false;                              │
│      });                                             │
│    };                                                │
│                                                      │
│  [금지] scroll 안에서:                               │
│    × getBoundingClientRect (강제 Layout)             │
│    × offsetTop, clientHeight 등 (강제 Layout)        │
│    × 다른 요소의 style 읽고 쓰기 (thrashing)         │
│                                                      │
│  [대체] 가능하면 scroll 안 쓰기:                     │
│    - 등장 효과 → IntersectionObserver                │
│    - 고정 헤더 → position: sticky                    │
│    - 진행률 → CSS scroll-driven animation            │
│                                                      │
│  [측정] DevTools Rendering "Scrolling perf issues"   │
│                                                      │
└──────────────────────────────────────────────────────┘
```

---

## 🤔 생각해볼 문제

**Q1.** `addEventListener('scroll', fn)`은 명시 안 해도 자동으로 passive다. 그런데 `wheel`은 왜 자동 passive가 아닌가?

> 💡 **해설**
> scroll 이벤트는 스크롤이 **이미 일어난 후** 발화되므로 preventDefault가 어차피 무의미하다. 따라서 브라우저가 안전하게 passive 취급 가능. 반면 wheel은 스크롤 **이전**에 발화돼 preventDefault로 스크롤을 막을 수 있는 의미 있는 동작. 자동으로 passive 처리하면 기존 wheel 기반 zoom, 가로 스크롤 캐치 등이 깨지기 때문에 호환성을 위해 기본 `passive: false`를 유지.

**Q2.** scroll 핸들러에서 `requestAnimationFrame`을 쓰면 한 프레임에 한 번만 실행되니까 항상 부드러워야 한다. 그런데 여전히 jank가 보인다. 가능한 원인은?

> 💡 **해설**
> rAF 자체는 한 번이지만 그 안의 코드가 (1) 강제 Layout 유발, (2) 너무 많은 DOM 변경, (3) 다른 곳의 expensive style/composite 변경을 트리거할 수 있다. 또 (4) 그 시점에 메인 스레드가 다른 Long Task 중이면 rAF 자체가 늦게 실행. (5) scroll이 Compositor에서 처리되는데 rAF는 메인이라, 둘이 다른 프레임을 보고 있으면 미세하게 튀어 보일 수도. 해결: rAF 안에서 transform만 쓰고, Layout 읽기는 scroll 발화 시점에 캐시.

**Q3.** Parallax 효과를 IntersectionObserver로 만들 수 없는 이유와, 모던 대안은?

> 💡 **해설**
> IO는 "교차했다/안 했다"의 이진 상태(또는 threshold 단계)만 알려주지, **현재 스크롤 위치에 비례한 연속값**은 안 준다. Parallax는 스크롤 진행률(0~1)을 알아야 transform 비율을 정한다. 모던 대안: **CSS scroll-driven animations** (`animation-timeline: scroll()` / `view()`)을 쓰면 컴포지터 스레드에서 스크롤 진행률 기반 애니메이션을 실행한다. Chrome 115+ 지원, 안 되는 브라우저는 scroll + rAF fallback.

---

<div align="center">

**[⬅️ 이전: 애니메이션 비용 등급](./02-animation-cost-tiers.md)** | **[다음: requestAnimationFrame vs setTimeout ➡️](./04-raf-vs-settimeout.md)**

</div>
