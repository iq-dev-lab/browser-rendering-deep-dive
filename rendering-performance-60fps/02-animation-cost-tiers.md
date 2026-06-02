# 애니메이션 비용 등급 — Composite vs Paint vs Layout

---

## 🎯 핵심 질문

- 왜 `transform`은 60fps인데 `top`/`left`는 30fps도 안 나오는가?
- 어떤 CSS 속성이 Layout을 유발하고, 어떤 게 Paint만, 어떤 게 Composite만 트리거하는가?
- "GPU 가속"은 정확히 무엇이 GPU로 가는가?
- `will-change`는 만능 부적인가, 아니면 잘못 쓰면 더 느려지는가?
- 어떤 속성을 골라야 할지 판단하는 결정 트리는?

---

## 🔍 왜 이게 존재하는가

브라우저 렌더링 파이프라인은 **Style → Layout → Paint → Composite** 순서다. 각 단계는 비싸기로 정렬되어 있다:

```
[비쌈] Layout    : 위치/크기 재계산 — 자식들도 줄줄이 영향
       Paint     : 픽셀 채우기 — CPU 작업
[쌈]   Composite : 이미 만든 레이어를 GPU가 합치기
```

CSS 속성을 바꾸면 그 속성이 어느 단계에 영향을 주는지에 따라 그 이후 단계가 전부 다시 실행된다. `width`를 바꾸면 Layout → Paint → Composite 다 다시. `background-color`를 바꾸면 Paint → Composite. `transform`을 바꾸면 Composite만.

이게 왜 그렇게 큰 차이를 만드냐면 — Composite는 **이미 비트맵으로 만들어진 레이어**를 GPU가 좌표만 바꿔서 다시 합성하는 작업이라 거의 공짜다. 반면 Layout은 DOM 트리를 거슬러 올라가며 다시 계산해야 하고, 큰 트리에서는 10ms+를 우습게 잡아먹는다.

> 💡 "60fps 애니메이션을 원한다면 Composite-only 속성만 건드려라"가 모든 모션 코드의 첫 번째 규칙이다.

---

## 😱 흔한 오해 또는 잘못된 사용

### 잘못된 예 1: `top`/`left`로 움직이기

```css
/* ❌ 매 프레임 Layout → Paint → Composite */
.box {
  position: absolute;
  top: 0;
  transition: top 300ms;
}
.box.move { top: 200px; }
```

이게 왜 나쁘냐면, `top`을 바꿀 때마다 **이 요소의 위치만 바뀌는 게 아니라** absolute가 아닌 형제/부모의 흐름도 다시 검증해야 하기 때문이다. 큰 페이지에서는 Layout이 5~20ms 걸린다.

### 잘못된 예 2: `width`로 진행 바 만들기

```css
/* ❌ 매 프레임 Layout */
.progress {
  width: 0%;
  transition: width 1s linear;
}
.progress.full { width: 100%; }
```

전부 Layout. `transform: scaleX()`로 바꿔야 한다.

### 잘못된 예 3: `box-shadow` 키프레임

```css
/* ❌ 매 프레임 Paint (대형 영역) */
@keyframes pulse {
  0%   { box-shadow: 0 0 0 0 rgba(0,0,0,.5); }
  100% { box-shadow: 0 0 0 30px rgba(0,0,0,0); }
}
```

`box-shadow`는 Paint를 매 프레임 트리거하고, 그것도 **그림자 영역 전체**를 다시 칠한다. opacity 변화로 바꿔야 한다.

### 잘못된 예 4: `will-change` 남용

```css
/* ❌ 모든 요소에 will-change → 메모리 폭발 */
* { will-change: transform, opacity; }
```

`will-change`는 브라우저에게 "이 요소 곧 바뀔 거니까 미리 별도 레이어로 만들어 둬"라고 말하는 것. 모든 요소에 걸면 GPU 메모리가 폭발하고, 오히려 합성이 느려진다.

---

## ✨ 올바른 이해와 패턴

### 비용 등급 표

| 등급 | 단계 | 대표 속성 | 비용 (1080p 기준) |
|------|------|----------|------------------|
| 🟢 **Composite-only** | Composite | `transform`, `opacity`, `filter`* | ~0.5ms |
| 🟡 **Paint** | Paint + Composite | `color`, `background-color`, `box-shadow`, `border-radius`, `visibility` | ~2~5ms |
| 🔴 **Layout** | Layout + Paint + Composite | `width`, `height`, `top`, `left`, `margin`, `padding`, `font-size`, `display` | ~5~20ms |

\* `filter`는 합성기에서 처리되지만 일부 필터(blur 등)는 비싸다.

### Bad → Good 변환 패턴

```css
/* ❌ Layout */
.tooltip { top: 100px; left: 50px; }
.tooltip.show { top: 80px; left: 50px; }

/* ✅ Composite-only */
.tooltip { transform: translate3d(50px, 100px, 0); }
.tooltip.show { transform: translate3d(50px, 80px, 0); }
```

```css
/* ❌ Layout */
.menu { height: 0; transition: height .3s; }
.menu.open { height: 240px; }

/* ✅ Composite-only (단, scale은 내부 컨텐츠 왜곡 주의) */
.menu { transform: scaleY(0); transform-origin: top; transition: transform .3s; }
.menu.open { transform: scaleY(1); }
```

```css
/* ❌ Paint */
.btn:hover { background-color: red; } /* 큰 버튼이면 비쌈 */

/* ✅ 작은 영역이라면 그대로 둬도 됨 — 무조건 안 좋은 게 아님 */
```

### 결정 트리

```
이 속성을 매 프레임 바꾸려는가?
  │
  ├─ Yes → 어떤 단계를 트리거?
  │         │
  │         ├─ Layout 트리거 → 다른 속성으로 바꿀 수 있나?
  │         │   │
  │         │   ├─ Yes → transform/opacity로 변환
  │         │   └─ No  → debounce / requestIdleCallback
  │         │
  │         ├─ Paint 트리거 → 영역이 큰가?
  │         │   │
  │         │   ├─ Yes → 별도 레이어로 격리 or opacity 트릭
  │         │   └─ No  → 그대로 OK
  │         │
  │         └─ Composite-only → 그대로 OK (60fps)
  │
  └─ No (한 번만) → 비용 무관, 가독성 위주
```

---

## 🔬 내부 동작 원리

### 합성 레이어(Compositor Layer)

브라우저는 페이지를 **여러 비트맵 레이어**로 나눠서 GPU에 올린다. 각 레이어는 GPU 텍스처. Composite 단계는 이 텍스처들을 정해진 변환(translate, rotate, scale, opacity)을 적용해 화면에 합치는 일이다.

```
┌──────────────────────────────────┐
│ Display (최종 합성된 화면)        │
└──────────────────────────────────┘
        ▲
        │ GPU compositor 합침
        │
   ┌────┴────┬─────────┬──────────┐
   │ Layer 0 │ Layer 1 │ Layer 2  │  ← 각각 GPU 텍스처
   │ (BG)    │ (모달)   │ (커서)   │
   └─────────┴─────────┴──────────┘
```

`transform`이나 `opacity`만 바꾸면 **레이어 비트맵은 그대로 두고** GPU에게 "이 텍스처를 (x, y, scale) 변환해서 합쳐달라"고만 다시 요청하면 끝. 매우 저렴.

반면 `width`를 바꾸면 비트맵 자체를 다시 그려야 하고(Paint), 위치 계산도 다시 해야 한다(Layout).

### 레이어 승격 조건 (블링크/크로미움 기준)

- 3D transform (`translate3d`, `translateZ(0)`) 사용
- `<video>`, `<canvas>` (WebGL/WebGPU)
- `position: fixed` 또는 `position: sticky`
- 애니메이션 중인 `transform`/`opacity`
- `will-change: transform | opacity`
- `filter`, `backdrop-filter`
- `isolation: isolate`

### will-change의 진짜 동작

```css
.modal {
  will-change: transform;
}
```

브라우저가 이 요소를 미리 별도 레이어로 승격시키고 GPU 텍스처를 준비한다. 첫 애니메이션 프레임에서 "레이어 만드는 비용"이 사라진다. 하지만 GPU 메모리를 계속 점유하므로:

- ✅ 곧 애니메이션할 요소에만
- ✅ 애니메이션 직전 JS로 동적으로 추가/제거
- ❌ 모든 요소에 박지 말 것

```js
// ✅ 호버 직전에만 추가
btn.addEventListener('mouseenter', () => {
  btn.style.willChange = 'transform';
});
btn.addEventListener('mouseleave', () => {
  btn.style.willChange = 'auto';
});
```

---

## 💻 실험으로 확인하기

### Chrome DevTools — Layers 패널

`Cmd+Shift+P` → "Show Layers"

각 합성 레이어를 3D로 시각화. 클릭하면 "Compositing Reasons"가 보인다:
- "Has 3D transform"
- "Has will-change: transform"
- "Has animation of opacity"

### Rendering 패널 — Paint flashing

녹색 깜빡임이 다시 칠해진 영역. `transform`을 쓰면 깜빡이지 않고, `top`을 쓰면 매 프레임 깜빡인다.

### Performance 패널 비교

```js
// 실험: 100개 요소를 1초간 이동

// A안: top
boxes.forEach(b => b.style.transition = 'top 1s');
boxes.forEach(b => b.style.top = '300px');

// B안: transform
boxes.forEach(b => b.style.transition = 'transform 1s');
boxes.forEach(b => b.style.transform = 'translateY(300px)');
```

Performance recording:
- A: Layout 막대가 매 프레임 5~10ms — 평균 35fps
- B: Composite만 1ms 미만 — 안정적 60fps

### CSS Triggers

[csstriggers.com](https://csstriggers.com)에서 속성별 단계를 확인할 수 있다 (Blink/WebKit/Gecko 모두).

---

## ⚡ 성능 임팩트

100개 박스를 1초간 이동(60fps = 60프레임)했을 때:

| 방식 | 단계 | 프레임당 시간 | 실제 FPS | GPU 메모리 |
|-----|------|--------------|---------|-----------|
| `top` | Layout | 8~15ms | 35~45 | 낮음 |
| `margin-top` | Layout | 8~15ms | 35~45 | 낮음 |
| `transform: translateY()` | Composite | 0.3~0.8ms | **60** | +20MB |
| `transform` + `will-change` | Composite | 0.2~0.5ms | **60** | +30MB |
| `transform` (2D, 레이어 미승격) | Paint | 3~6ms | 50~58 | 낮음 |

opacity 페이드(1s):

| 방식 | 단계 | FPS |
|-----|------|-----|
| `display: none` ↔ `block` | Layout 발생 | 페이드 자체 안 됨 |
| `visibility` | Paint | 60 (그러나 hit-test 다름) |
| `opacity` | Composite | **60** |

LCP 영향: 첫 로딩 직후 무거운 hero 애니메이션을 `width`로 하면 LCP가 200~400ms 늦어진다. `transform`으로 바꾸면 같은 효과로 LCP 영향 거의 0.

---

## 🤔 트레이드오프

### Composite-only 속성만 쓰기

- ✅ 60fps 거의 보장
- ✅ 메인 스레드 부담 없음 → JS와 병행 가능
- ❌ 표현이 제한적 (height 변경, 텍스트 reflow 등 진짜 안 됨)
- ❌ Composite 레이어 = GPU 메모리 추가

### will-change 적극 사용

- ✅ 첫 프레임의 레이어 생성 비용 제거
- ✅ 매끄러운 transition 시작
- ❌ 메모리 사용량 증가
- ❌ 잘못 쓰면 오히려 합성 트리 복잡도 증가

### CSS 애니메이션 vs JS rAF

- ✅ CSS: Composite Thread에서 실행 가능 → 메인 스레드 블록돼도 부드러움
- ✅ JS: 정밀 제어, 동적 값 계산 가능
- ❌ CSS: 동적 값 계산 어려움 (CSS 변수로 우회 가능)
- ❌ JS: 메인 스레드에 묶임

---

## 📌 핵심 정리

```
┌─ CSS 애니메이션 황금률 ─────────────────────────────┐
│                                                     │
│  60fps 원하면 두 속성만 건드려라:                   │
│    1. transform                                     │
│    2. opacity                                       │
│                                                     │
│  비용 등급:                                         │
│    🟢 Composite: transform, opacity, filter         │
│    🟡 Paint:     color, background, box-shadow      │
│    🔴 Layout:    top/left, width/height, margin     │
│                                                     │
│  변환 패턴:                                         │
│    top/left   → translate                           │
│    width      → scaleX                              │
│    height     → scaleY                              │
│    margin     → translate                           │
│    display    → opacity + pointer-events            │
│                                                     │
│  will-change:                                       │
│    - 곧 애니메이션할 요소에만                       │
│    - JS로 진입 시 추가, 종료 시 제거                │
│    - 정적으로 모든 요소에 박지 말 것                │
│                                                     │
│  검증: DevTools Rendering "Paint flashing"          │
│         녹색이 안 보여야 진짜 Composite-only         │
│                                                     │
└─────────────────────────────────────────────────────┘
```

---

## 🤔 생각해볼 문제

**Q1.** `transform: scaleY(2)`로 메뉴를 펼치면 60fps인데, 메뉴 안의 텍스트가 흐릿하게 늘어나 보인다. 왜이고 어떻게 해결?

> 💡 **해설**
> `scale`은 비트맵 자체를 늘리기 때문에 텍스트 글리프도 같이 확대돼 흐릿해진다. 해결책: (1) 메뉴 컨테이너를 `scaleY`하고, 내부 텍스트는 반대로 `scaleY(1/scale)`를 적용해 보정, (2) 또는 max-height 트랜지션을 받아들이고 한 번만 발생하는 거니까 layout 비용을 감수, (3) clip-path로 마스킹. 실무에선 (1)이 일반적이며 framer-motion 등이 자동 처리해준다.

**Q2.** `position: fixed` 헤더가 스크롤 시 매 프레임 깜빡거리는 jank가 보인다. 합성 레이어인데 왜?

> 💡 **해설**
> fixed는 보통 별도 레이어지만, 그 위에 `backdrop-filter: blur()`가 있으면 매 프레임 백그라운드를 다시 샘플링해야 한다 — 매우 비싸다. 또는 헤더 안에 그림자/blur 효과가 있어 매 스크롤마다 Paint가 발생할 수 있다. 해결: backdrop-filter를 정적 알파블렌딩으로 대체, 또는 `transform: translateZ(0)`으로 강제 레이어 승격 + 내부 그림자를 SVG로.

**Q3.** `will-change: transform`을 박았는데 오히려 더 느려졌다. 가능한 원인 3가지는?

> 💡 **해설**
> (1) **너무 많은 요소에 박음** → GPU 메모리 한계 도달 → 텍스처가 메인 메모리로 스왑됨. (2) **너무 큰 요소에 박음** → 단일 텍스처가 GPU 텍스처 한계(보통 4096px)를 초과해 타일로 분할. (3) **합성 트리가 복잡해짐** → 부모/자식 레이어 관계가 꼬여 stacking context 재계산. 해결: 실제로 변할 요소에만, 그것도 transition 직전/직후로 동적으로 적용.

---

<div align="center">

**[⬅️ 이전: 프레임 예산 16.6ms](./01-frame-budget-16ms.md)** | **[다음: 스크롤 성능 ➡️](./03-scroll-performance.md)**

</div>
