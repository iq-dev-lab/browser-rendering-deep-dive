# Core Web Vitals 연결 — LCP / CLS / INP를 렌더링 파이프라인에 매핑하기

---

## 🎯 핵심 질문

- **LCP(Largest Contentful Paint)** 는 렌더링 파이프라인의 어느 단계에서 측정되는가?
- **CLS(Cumulative Layout Shift)** 의 "Layout"은 Blink의 Layout 단계와 정확히 같은가?
- **INP(Interaction to Next Paint)** 가 메인 스레드 응답성과 직결되는 이유는?
- 왜 Google은 FID 대신 INP를 채택했고, 무엇이 더 정확해졌나?
- Core Web Vitals 점수를 올리려면 렌더링 파이프라인의 어느 부분을 손봐야 하나?

---

## 🔍 왜 이게 존재하는가

웹 성능은 오랫동안 **"로드 시간"** 한 가지로 측정됐다. 하지만 1초에 모든 게 로드돼도 LCP가 3초면 사용자는 답답하다고 느낀다. 1초에 콘텐츠가 보여도 그 후 광고가 끼어들어 레이아웃이 튀면 사용자는 짜증난다. 1초 만에 보였어도 클릭이 200ms 후에 반응하면 끊긴다고 느낀다.

Google이 만든 **Core Web Vitals**는 사용자 체감의 세 측면을 분리해 측정한다:

- **LCP**: "콘텐츠가 언제 다 보이는가" (로딩 속도)
- **CLS**: "보이는 것이 흔들리지 않는가" (시각적 안정성)
- **INP**: "내 입력에 빨리 반응하는가" (응답성)

중요한 점: 이 세 지표는 **각각 렌더링 파이프라인의 다른 단계와 직결**된다. 즉, "LCP를 어떻게 개선하지?"라는 질문은 "Paint 단계의 어디를 손봐야 하지?" 라는 질문으로 번역된다. CWV를 파이프라인 관점으로 보면, 최적화 전략이 즉시 구체화된다.

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: CWV 점수만 보고 임의로 손대기

```js
// Lighthouse: LCP 4.2초 → "이미지 lazy loading 켜야지"
<img src="hero.jpg" loading="lazy" alt="hero" />

// CLS 0.25 → "transition 줄여야지"
.banner { transition: none; }

// INP 350ms → "debounce 걸자"
input.addEventListener('input', debounce(handler, 300));
```

**무엇이 잘못됐나?**

1. **LCP 이미지에 `loading="lazy"`** — Hero 이미지는 viewport 안에 있으므로 lazy 처리하면 오히려 LCP가 늦어진다. lazy는 viewport 밖 이미지용.
2. **CLS 원인은 transition이 아님** — CLS는 *예기치 못한 layout shift* (광고/이미지 로드/폰트 swap)에서 발생. CSS transition은 의도된 변화로 무관.
3. **INP에 debounce 300ms** — 사용자 입력 후 300ms 동안 핸들러 자체가 실행 안 되므로 INP는 더 나빠진다. 정작 문제는 핸들러 내부의 long task.

CWV 점수와 *원인 파이프라인 단계*를 매핑하지 않으면 손대는 곳이 다 헛다리.

---

## ✨ 올바른 이해와 패턴

### After: 지표 → 파이프라인 단계 매핑

```
┌─────────────────────────────────────────────────────────────┐
│   Browser Rendering Pipeline                                │
│                                                             │
│   Parse → Style → Layout → Paint → Composite → Display      │
│                     │        │         │                    │
│                     │        │         └─→ Frame 출력        │
│                     │        │                              │
│                     │        └────────────────┐             │
│                     │                         │             │
│                     ▼                         ▼             │
│                  ┌──────┐                  ┌──────┐         │
│                  │ CLS  │                  │ LCP  │         │
│                  └──────┘                  └──────┘         │
│                                                             │
│   Main Thread (JS execution + handler)                      │
│       │                                                     │
│       └─→ input → handler → next paint                      │
│                              │                              │
│                              ▼                              │
│                           ┌──────┐                          │
│                           │ INP  │                          │
│                           └──────┘                          │
└─────────────────────────────────────────────────────────────┘
```

### 지표별 핵심 매핑

| 지표 | 측정 시점 | 파이프라인 단계 | 주된 원인 |
|------|----------|----------------|----------|
| **LCP** | 최대 콘텐츠가 처음 페인트된 순간 | **Paint** | 큰 이미지 로드 지연, 서버 응답 지연, render-blocking CSS/JS |
| **CLS** | 페이지 라이프타임 동안의 예기치 못한 layout shift 누적 | **Layout** | 폰트 swap, 이미지 size 미지정, dynamic injection, ad |
| **INP** | 사용자 입력 → 다음 paint까지 latency 중 최악값(p98) | **Main thread + Paint** | Long task, 큰 핸들러, 합성 차단 |

### 올바른 진단 → 처방

```
LCP 느림
  → Performance 패널 Timing 트랙에서 LCP 마커 위치 확인
  → 그 이전의 큰 노랑(JS) 또는 파랑(Network) 막대 식별
  → 처방: preload, priority hints, server push, code split

CLS 큼
  → Layout shift 이벤트의 source 확인 (DevTools Experience 섹션)
  → 처방: img/iframe에 width/height 지정, font-display, 
          광고 슬롯 크기 예약, transform으로 변환 (layout 안 일으킴)

INP 큼
  → Performance에서 input event 이후 main thread 추적
  → 처방: long task 쪼개기 (yield to scheduler), 
          핸들러 안의 동기 layout 제거, debounce가 아닌 throttle 검토
```

---

## 🔬 내부 동작 원리

### LCP 측정 메커니즘

Blink는 페이지가 로드되는 동안 **LCP candidate** 를 계속 추적한다:

```
┌──────────────────────────────────────────────┐
│  Each Paint event:                           │
│    for element in newly-painted elements:    │
│      if element.size > current_largest:      │
│        candidate = element                   │
│        emit largest-contentful-paint entry   │
│                                              │
│  Stop on first user input (scroll/click/tap) │
└──────────────────────────────────────────────┘
```

- 크기 = 화면에 보이는 영역(viewport-clipped)
- 후보 타입: `<img>`, `<image>` in SVG, `<video>` poster, background-image, block-level text
- 측정 종료 트리거: 첫 user input (Google이 정한 휴리스틱 — 사용자가 인터랙트한 시점부터는 "로딩"이 아니라 "사용"으로 간주)

```js
// 직접 관찰
new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    console.log('LCP candidate:', entry.element, entry.startTime, 'size:', entry.size);
  }
}).observe({ type: 'largest-contentful-paint', buffered: true });
```

### CLS 측정 메커니즘

```
┌──────────────────────────────────────────────┐
│  Each Layout completion:                     │
│    if any element moved without user input:  │
│      impact_fraction = (affected area) /     │
│                        viewport_area         │
│      distance_fraction = (max move dist) /   │
│                          viewport_dim        │
│      shift_value = impact * distance         │
│      add to current session window           │
│                                              │
│  Session window: 1s gap, max 5s              │
│  CLS = max session window sum                │
└──────────────────────────────────────────────┘
```

- "사용자 입력 후 500ms 내의 layout shift"는 무시됨 (의도된 변화로 간주)
- `transform: translate` 로 옮긴 건 layout이 아니므로 CLS에 안 잡힘 — composite-only

### INP 측정 메커니즘

```
┌────────────────────────────────────────────────┐
│  Each interaction (click/tap/key):             │
│                                                │
│    t1 = input event timestamp                  │
│                                                │
│    [handlers run on main thread]               │
│    [style / layout / paint / composite]        │
│                                                │
│    t2 = next frame presented to screen         │
│                                                │
│    interaction_latency = t2 - t1               │
│                                                │
│  INP = p98 (or worst) across page lifetime     │
└────────────────────────────────────────────────┘
```

핵심: INP는 **handler 시간만이 아니라 그 후의 paint까지** 포함한다. 즉 "JS는 빠른데 페인트가 느리면 INP는 여전히 나쁘다."

#### 왜 FID에서 INP로 바뀌었나

- **FID** (First Input Delay): 첫 입력의 *처리 시작 지연*만 측정 → 첫 클릭 후 1초간 멈춰도 FID는 좋게 나옴
- **INP**: 페이지 전체 라이프타임의 *모든 인터랙션 종합 응답성* → 실제 사용 경험에 훨씬 가까움

---

## 💻 실험으로 확인하기

### 실험 1: LCP candidate 추적

```html
<style>body { margin:0; }</style>
<h1>Welcome</h1>
<img id="hero" src="https://placekitten.com/1200/600" />
<script>
new PerformanceObserver((list) => {
  for (const e of list.getEntries()) {
    console.log('LCP:', Math.round(e.startTime), 'ms',
                e.element.tagName, 'size:', e.size);
  }
}).observe({ type: 'largest-contentful-paint', buffered: true });
</script>
```

콘솔에서 보는 흐름:

```
LCP: 120 ms H1     size: 8400      ← 처음엔 H1이 최대
LCP: 480 ms IMG    size: 720000    ← 이미지 로드 후 IMG로 갱신
(첫 클릭 후 더 이상 갱신 안 됨)
```

### 실험 2: CLS 시각화

DevTools → Rendering 패널 → **Layout Shift Regions** 체크

```
┌─────────────────────────────────────┐
│  Header                              │
│                                      │
│  Hero text                           │
│  ┌──────────────────┐                │
│  │ ░░░░░░░░░░░░░░░░ │ ← 파란 깜빡임 │
│  │ ░░ shift area ░░ │   layout shift│
│  └──────────────────┘   발생 영역   │
│                                      │
│  Content (광고 로드되며 아래로 밀림)  │
└─────────────────────────────────────┘
```

이미지에 `width`/`height` 추가 → 다시 측정 → 파란 깜빡임 사라짐.

### 실험 3: INP 측정 후 long task 발견

```js
// 의도적으로 무거운 핸들러
button.addEventListener('click', () => {
  const start = performance.now();
  while (performance.now() - start < 200) {} // 200ms 블록
  document.getElementById('result').textContent = 'done';
});

new PerformanceObserver((list) => {
  for (const e of list.getEntries()) {
    if (e.interactionId) {
      console.log('Interaction:', e.name, 'duration:', e.duration, 'ms');
    }
  }
}).observe({ type: 'event', buffered: true, durationThreshold: 16 });
```

콘솔:
```
Interaction: click  duration: 218 ms
```

DevTools Performance에서 그 클릭을 찾아 — Long Task(▲), main thread 블로킹 시각화.

---

## ⚡ 성능 임팩트

### CWV 점수 임계값 (Google 권장)

| 지표 | Good | Needs Improvement | Poor |
|------|------|-------------------|------|
| LCP | ≤ 2.5s | ≤ 4.0s | > 4.0s |
| CLS | ≤ 0.1 | ≤ 0.25 | > 0.25 |
| INP | ≤ 200ms | ≤ 500ms | > 500ms |

### 개선 사례 수치

```
Before (전형적 SPA 진입 페이지):
  LCP: 4.8 s  (lazy 잘못 적용된 hero image)
  CLS: 0.32   (광고 + font swap)
  INP: 480 ms (큰 hydration task)

After:
  - hero에 fetchpriority="high", lazy 제거
  - img width/height 명시, font-display: optional
  - hydration을 InteractionToNextPaint 후로 미룸 (scheduler.yield)
  
  LCP: 1.9 s
  CLS: 0.04
  INP: 150 ms
```

---

## 🤔 트레이드오프

✅ **장점**

- 사용자 체감을 세 측면으로 분리 — 진단/처방이 구체적
- 각 지표가 파이프라인 단계와 매핑돼 최적화 전략이 명확
- web-vitals.js 라이브러리로 실사용자 RUM 데이터 수집 가능
- SEO 랭킹 시그널이라 비즈니스 임팩트 직접적

❌ **단점**

- 실험실 측정(Lighthouse)과 실사용자 측정(CrUX) 결과가 자주 다름
- INP는 페이지 라이프타임 동안 누적되므로 SPA 라우팅 후 측정 까다로움
- 모바일 4G 시나리오에서 LCP < 2.5s 달성이 쉽지 않음
- CLS는 무한 스크롤/사용자 의도 변화와의 경계가 모호

❌ **함정**

- LCP를 줄이려고 hero image를 작게 → 다른 큰 텍스트가 LCP가 됨 (해결 안 됨)
- CLS만 보고 transform으로 다 바꿔도 사용자가 보는 흔들림은 그대로 (체감 != 점수)
- INP는 p98 가까운 worst-case라 1회 잘못된 인터랙션이 점수 전체를 망침

---

## 📌 핵심 정리

```
┌────────────────────────────────────────────────────┐
│  Core Web Vitals = 사용자 체감의 세 측면            │
│                                                    │
│  LCP (Largest Contentful Paint)                    │
│    측정 단계: Paint                                │
│    원인:      이미지 로드, render-blocking         │
│    처방:      preload, priority hints, optimize    │
│                                                    │
│  CLS (Cumulative Layout Shift)                     │
│    측정 단계: Layout (after first paint)           │
│    원인:      size 미지정, font swap, ad inject    │
│    처방:      width/height, font-display, reserve  │
│                                                    │
│  INP (Interaction to Next Paint)                   │
│    측정 단계: Main thread + Paint                  │
│    원인:      long task, 핸들러 안의 sync layout   │
│    처방:      yield, scheduler.postTask, throttle  │
│                                                    │
│  핵심 통찰                                          │
│   "지표 → 파이프라인 단계 → 처방" 의 매핑이         │
│   CWV 최적화의 본질                                │
└────────────────────────────────────────────────────┘
```

---

## 🤔 생각해볼 문제

**Q1.** LCP가 3.5초로 측정됐다. Performance 패널에서 LCP 마커 직전을 보니 메인 스레드는 비어 있고, 네트워크 트랙에 이미지 다운로드가 길게 그려져 있다. 무엇이 진짜 원인이며 어떻게 고치나?

> 💡 **해설**
> 원인은 **이미지 다운로드 자체의 지연**. 메인 스레드가 비었다는 건 JS · Layout · Paint가 빠르다는 뜻이고, 이미지 바이트가 도착해야 그릴 수 있는 상태. 처방: (1) `<link rel="preload" as="image" href="hero.jpg" fetchpriority="high">` 로 일찍 시작, (2) HTTP/2 push 또는 103 Early Hints, (3) 이미지 압축 (AVIF/WebP), (4) CDN 거리 단축, (5) `<img loading="eager" fetchpriority="high">` (lazy 제거). 코드 최적화로는 해결 안 됨 — 바이트가 빨리 도착하게 하는 것이 핵심.

**Q2.** CLS가 0.18로 측정됐다. 그런데 페이지에서 사용자가 "흔들림"을 느끼는 곳은 없어 보인다. 어떻게 원인을 찾을까?

> 💡 **해설**
> DevTools → Performance 녹화 → **Experience** 섹션에서 빨간 layout shift 막대 클릭 → Summary에 영향받은 요소(node) 목록과 shift 발생 시각이 나타난다. Rendering 패널에서 **Layout Shift Regions**도 켜서 페이지 스크롤하며 깜빡임 영역 관찰. 흔한 숨은 원인: (1) 폰트 swap(FOIT/FOUT)으로 텍스트 박스 크기 변동, (2) viewport 밖이지만 측정엔 잡히는 영역(아래쪽 광고), (3) 첫 1초 사이의 짧은 shift — 사람 눈은 못 보지만 점수엔 누적. 처방: font-display 조정, ad slot 크기 예약, transform 사용.

**Q3.** INP가 한 인터랙션에서 600ms로 측정됐다. 핸들러 자체는 50ms만 걸렸다고 한다. 나머지 550ms는 어디로 갔나?

> 💡 **해설**
> INP는 *input → next paint* 전체 latency를 잰다. 가능한 시나리오: (1) 핸들러 실행 *전* input delay — 다른 long task가 이미 메인 스레드를 점유 중. (2) 핸들러 후 layout/paint가 무거움 — 대량 DOM 변경, 큰 영역 페인트, 합성 레이어 재구성. (3) Compositor가 다음 vsync까지 대기. Performance 패널에서 input event 마커 → 다음 frame까지를 한눈에 보면 어느 단계가 큰지 식별 가능. 흔한 범인: 핸들러에서 `innerHTML = ...` 으로 큰 트리 교체 → 자동으로 큰 layout/paint 유발 → 핸들러는 끝나도 paint가 한참 걸림.

---

<div align="center">

**[⬅️ 이전: Rendering 패널](./02-rendering-panel.md)** | **[다음: about:tracing / Perfetto ➡️](./04-about-tracing-perfetto.md)**

</div>
