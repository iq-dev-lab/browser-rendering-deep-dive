# 레이아웃 트리거 속성 — 어떤 한 줄이 즉시 Layout을 강제하는가

---

## 🎯 핵심 질문

- 정확히 어떤 DOM 속성/메서드 호출이 강제 동기 레이아웃을 일으키는가? 외워야 할 리스트는?
- CSS 속성마다 Layout/Paint/Composite 중 어디까지 트리거하는지 어떻게 빨리 판단하는가?
- `offsetTop`과 `getBoundingClientRect()`는 비용이 같은가 다른가?
- `transform`이 Layout을 안 일으키는데도 어떤 경우엔 일으키는 함정은?
- 새로 추가된 `ResizeObserver`, `IntersectionObserver`는 비용 면에서 어떻게 다른가?

---

## 🔍 왜 이게 존재하는가

지금까지 챕터 3은 "Layout은 비싸다, 피해라"를 반복해왔다. 그런데 실무에서 가장 중요한 건 **"내가 작성한 이 한 줄이 Layout을 트리거하는가?"** 를 즉각 판단하는 능력이다.

이건 두 측면이 있다.

1. **JS 측**: 어떤 DOM API 호출이 펜딩 변경을 동기로 강제 계산시키는가?
2. **CSS 측**: 어떤 속성을 바꾸면 Layout이 필요한가? (vs Paint만, vs Composite만)

이 챕터는 이 두 리스트를 정리하고, 그 뒤에 있는 메커니즘을 설명한다. 이걸 알면 코드 리뷰에서 한눈에 위험 지점을 찾고, 애니메이션을 Composite-only로 최적화할 수 있다.

---

## 😱 흔한 오해 또는 잘못된 사용

**오해 1: "읽기는 다 비슷한 비용"**

```js
el.tagName          // 비용 거의 0
el.className        // 비용 거의 0
el.children.length  // 비용 거의 0
el.offsetWidth      // ⚠️ 강제 레이아웃
el.scrollTop        // ⚠️ 강제 레이아웃
```

같은 게터처럼 보여도 기하학적 정보를 묻는 순간 비용이 폭증.

**오해 2: "CSS 변경은 다 Recalc Style만 일으킨다"**

```css
.box.active {
  background: red;     /* Paint만 */
  color: white;        /* Paint만 */
  border: 2px solid;   /* ⚠️ Layout (테두리 두께 변경 = 박스 크기 변경) */
  font-size: 18px;     /* ⚠️ Layout (텍스트 measure 다시) */
  transform: scale(1.1); /* Composite만 */
  opacity: 0.5;        /* Composite만 (조건 만족 시) */
}
```

같은 클래스 변경이라도 어떤 속성을 건드리는가에 따라 비용이 1000배 차이.

**오해 3: "`will-change`를 다 붙이면 빠르다"**

```css
* { will-change: transform; }  /* ❌ */
```

`will-change`는 브라우저에게 "이거 곧 바뀔 거니까 미리 별도 레이어로 띄워둬"라는 hint. 모든 곳에 붙이면:
- 레이어 폭증 → GPU 메모리 부족
- 합성 비용 증가
- 텍스트 안티앨리어싱 깨짐 가능

꼭 필요한 곳에만, 변경 직전에 붙이고 변경 후 떼는 게 정석.

---

## ✨ 올바른 이해와 패턴

### JS 측: 강제 동기 레이아웃을 일으키는 호출

**Element 박스 정보**
```
offsetTop / offsetLeft / offsetWidth / offsetHeight / offsetParent
clientTop / clientLeft / clientWidth / clientHeight
scrollTop / scrollLeft / scrollWidth / scrollHeight
getBoundingClientRect()
getClientRects()
```

**텍스트 measure**
```
innerText (textContent는 안전)
```

**스타일 계산**
```
getComputedStyle(el).<property>
```

**전역/뷰포트**
```
window.innerWidth / innerHeight
window.scrollX / scrollY
window.scrollTo, scrollBy
document.scrollingElement
document.elementFromPoint(x, y)
document.elementsFromPoint(x, y)
document.caretPositionFromPoint()
```

**기타**
```
HTMLImageElement.width / height (자연 크기 아님)
HTMLInputElement.focus() (포커스 가능성 계산)
range.getBoundingClientRect(), getClientRects()
SVGSVGElement.computeCTM(), getBBox()
SVGTextContentElement.getNumberOfChars(), getComputedTextLength()
mouseEvent.layerX / layerY / offsetX / offsetY
```

**관측자 콜백**
```
ResizeObserver callback — 콜백 안에서 자동 동기화됨
IntersectionObserver callback — 일반적으로 안전 (비동기 측정)
```

### CSS 측: 속성별 트리거 단계

CSS Triggers (https://csstriggers.com/) 표를 단순화하면:

```
Layout 트리거 (가장 비쌈)
├── 박스 크기: width, height, min-*, max-*, padding, margin, border
├── 위치: top, right, bottom, left
├── display, position, float, clear
├── 폰트: font-family, font-size, font-weight, line-height
├── 텍스트: white-space, word-break, letter-spacing
├── 레이아웃 컨테이너: flex-*, grid-*, justify-*, align-*
├── overflow, vertical-align
└── columns, column-*

Paint 트리거 (Layout 없이)
├── 색: color, background-color, background-image
├── 테두리 시각: border-style, border-radius, border-color
├── 그림자: box-shadow, text-shadow
├── 시각 효과: outline, visibility
└── (대부분의 비기하학적 시각 속성)

Composite만 (가장 쌈, GPU)
├── transform
├── opacity
└── filter (조건부)
```

**규칙 외우는 법:**

```
1. "박스의 크기나 위치를 바꾸나?" → Layout
2. "픽셀 색만 바뀌나?" → Paint
3. "GPU가 합성하면 끝인가?" (transform, opacity) → Composite
```

**다이어그램: 변경 → 영향 단계**

```
스타일 속성 변경
       │
       ▼
┌─────────────────┐
│ Recalc Style    │ ← 모든 스타일 변경
└────────┬────────┘
         │
         ├── 박스 크기/위치 변경? ──Yes──▶ ┌─────────┐
         │                                  │ Layout  │
         │                                  └────┬────┘
         │                                       │
         ▼ No                                    ▼
   ┌──────────────────────────────────────────────┐
   │ Paint                                        │
   └──────────────┬───────────────────────────────┘
                  │
                  ├── transform/opacity만? ──Yes──┐
                  │                                │
                  ▼ No                            ▼
            ┌──────────────────────────────────────┐
            │ Composite (GPU)                      │
            └──────────────────────────────────────┘
```

**올바른 패턴: 애니메이션은 transform/opacity로**

```css
/* ❌ Bad — 매 프레임 Layout */
@keyframes slide {
  from { left: 0; }
  to   { left: 300px; }
}

/* ✅ Good — Composite만 */
@keyframes slide {
  from { transform: translateX(0); }
  to   { transform: translateX(300px); }
}
```

---

## 🔬 내부 동작 원리

**1. 동기 강제의 메커니즘**

이전 챕터에서 본 `offsetHeight`처럼, 기하학적 게터는 내부에서 `Document::UpdateStyleAndLayoutForNode()`를 호출한다. 이는 펜딩된 모든 변경에 대해 풀 파이프라인을 동기로 실행.

```cpp
// 의사 코드 패턴
class Element {
  int offsetWidth() {
    GetDocument().UpdateStyleAndLayoutForNode(this);
    return /* 계산된 값 */;
  }
  
  DOMRect getBoundingClientRect() {
    GetDocument().UpdateStyleAndLayoutForNode(this);
    return /* 합성된 사각형 */;
  }
};
```

`getBoundingClientRect()`는 추가로 transform까지 적용된 최종 위치를 반환하므로 약간 더 비싸다.

**2. 어떤 속성이 Layout을 일으키는가 — Blink 분류**

CSS 속성마다 변경 시 어떤 무효화가 필요한지 Blink는 메타데이터로 갖고 있다.

```cpp
// CSSPropertyInvalidations.cpp 같은 파일에서
struct CSSPropertyMetadata {
  AffectsLayout affects_layout;
  AffectsPaint affects_paint;
  AffectsComposite affects_composite;
};
```

스타일 비교 후 어떤 속성이 바뀌었는지 보고 적절한 `SetNeedsLayout()` / `SetNeedsPaint()` 등을 호출.

**3. transform / opacity가 특별한 이유**

이 두 속성은 **합성 단계의 변환 행렬**로 표현 가능하다. 즉 픽셀을 다시 그리지 않고 GPU의 셰이더가 이미 그려진 텍스처를 변환해서 출력. 단, 조건이 있다.

```
transform이 Composite-only로 처리되는 조건:
1. 해당 요소가 별도 compositor layer
   (will-change: transform, transform 자체 적용, position: fixed 등)
2. transform 값이 단순 행렬 변환
3. 자식의 페인트가 부모 변환에 의존하지 않음

조건을 못 만족하면 transform도 Paint 트리거 가능
```

`opacity` 비슷. `opacity: 0.5`로 떨어지는 순간 별도 레이어로 분리되어야 GPU 합성 가능.

**4. 관측자(Observer)들의 차이**

```cpp
// ResizeObserver
// 매 프레임 전, 관측 중인 요소들의 크기를 동기 측정 후 콜백
// 콜백 안에서 또 크기를 바꾸면 다음 프레임으로 미루는 loop detection

// IntersectionObserver  
// 비동기, idle 시간에 측정
// 일반적으로 메인 스레드 영향 적음
```

→ scroll 이벤트로 위치 추적하는 것보다 IntersectionObserver를 쓰면 훨씬 가볍다.

---

## 💻 실험으로 확인하기

**실험 1: 속성별 비용 분류**

```js
const el = document.querySelector('.target');

// 1. 비용 거의 없는 게터 (참고용)
performance.mark('cheap-s');
for (let i = 0; i < 10000; i++) el.tagName;
performance.mark('cheap-e');
console.log('tagName x10000:', performance.measure('a', 'cheap-s', 'cheap-e').duration);

// 2. 레이아웃 강제 게터
performance.mark('exp-s');
for (let i = 0; i < 10000; i++) {
  el.style.width = (100 + i % 2) + 'px';
  el.offsetWidth;  // 매번 강제
}
performance.mark('exp-e');
console.log('offsetWidth x10000:', performance.measure('b', 'exp-s', 'exp-e').duration);
```

비교하면 수 천 배 차이.

**실험 2: transform vs left 애니메이션**

```html
<div class="a" style="position:absolute; left:0;">A</div>
<div class="b" style="position:absolute; transform:translateX(0);">B</div>

<script>
let start;
function step(t) {
  if (!start) start = t;
  const dx = ((t - start) / 10) % 300;
  document.querySelector('.a').style.left = dx + 'px';
  document.querySelector('.b').style.transform = `translateX(${dx}px)`;
  requestAnimationFrame(step);
}
requestAnimationFrame(step);
</script>
```

Performance 녹화: A는 매 프레임 보라색 Layout 막대, B는 보라색이 없음.

**실험 3: Paint Flashing**

```
DevTools → More tools → Rendering → "Paint flashing" 체크
```

색이 바뀌는 영역이 초록색으로 깜빡인다. transform 애니메이션은 깜빡임 거의 없음, left 애니메이션은 페인트 다시 함.

**실험 4: 레이어 확인**

```
DevTools → More tools → Layers
→ transform 적용된 요소가 별도 레이어로 분리됐는지 확인
→ will-change: transform 추가 시 강제로 레이어 생성
```

---

## ⚡ 성능 임팩트

**테스트: 1000번 반복 호출 시간 (Apple M1, Chrome 120)**

| 작업 | 시간 |
|------|------|
| `el.tagName` 읽기 | ~0.1 ms |
| `el.className` 읽기 | ~0.1 ms |
| `el.getAttribute()` 읽기 | ~0.2 ms |
| `el.style.color = 'red'` 쓰기 (dirty만) | ~0.5 ms |
| `el.offsetWidth` 첫 읽기 (강제) | ~1-50 ms (페이지 크기 의존) |
| `el.getBoundingClientRect()` 첫 읽기 | ~1-50 ms |
| `getComputedStyle(el).width` 첫 읽기 | ~1-50 ms |

**테스트: 100개 요소 애니메이션, 60fps 유지**

| 속성 | 평균 프레임 시간 |
|------|-----------------|
| `left` (Layout) | ~22 ms (드롭 발생) |
| `margin-left` (Layout) | ~24 ms |
| `transform: translateX` | ~3 ms (60fps 안정) |
| `opacity` | ~2 ms |

**핵심 메시지**: 애니메이션에선 무조건 `transform`/`opacity`. 그 외 속성은 60fps 보장 어려움.

---

## 🤔 트레이드오프

**✅ transform/opacity 사용의 장점**
- Composite-only → GPU가 거의 공짜로 처리
- 60fps 보장 쉬움
- Layout/Paint 부담이 다른 작업으로 갈 수 있음

**❌ 단점**
- 별도 레이어 생성 → GPU 메모리 사용
- 텍스트가 transform 안에서 안티앨리어싱이 다르게 보일 수 있음
- 레이어가 너무 많으면 합성 자체가 부담

**✅ 기하학적 게터 사용의 장점**
- 정확한 픽셀 값 즉시 획득
- 측정 후 동적 결정 가능 (반응형 동작)

**❌ 단점**
- 펜딩 변경을 모두 동기 처리시킴
- 루프 안에서 쓰면 Thrashing
- 측정값 자체는 다음 프레임에 또 바뀔 수 있음 (race)

**✅ Observer API들의 장점**
- IntersectionObserver: 비동기, scroll 이벤트 대체
- ResizeObserver: window resize 이벤트보다 정밀(요소 단위)
- 일반적으로 강제 동기 없이 동작

**❌ 단점**
- 콜백 안에서 또 DOM을 만지면 loop 가능
- 약간의 학습 곡선

**⚖️ 균형점**
- 게터: 한 번에 모아서, 변경 전에
- 애니메이션: transform/opacity 우선
- 스크롤/가시성 추적: IntersectionObserver
- 크기 변화 감지: ResizeObserver
- `will-change`: 진짜 자주 변하는 것에만, 일시적으로

---

## 📌 핵심 정리

```
[ Layout Trigger Properties 핵심 정리 ]

1. 강제 동기 레이아웃 게터 (외워야 함)
   offsetXxx / clientXxx / scrollXxx
   getBoundingClientRect / getClientRects
   getComputedStyle().*
   innerText
   window.innerWidth/Height, scrollX/Y
   document.elementFromPoint

2. CSS 속성의 비용 단계
   width/height/padding/margin/border 등 박스   → Layout
   top/left/right/bottom (position 변경)         → Layout
   font-size/line-height/font-family             → Layout
   background/color/border-color/box-shadow      → Paint
   transform / opacity (조건 만족 시)            → Composite

3. 빠른 판단 규칙
   "박스 크기/위치가 바뀌나?" → Layout
   "픽셀 색만?" → Paint
   "transform/opacity?" → Composite

4. 애니메이션 황금 규칙
   left/top → transform: translate
   width/height → transform: scale
   display 토글 → opacity + visibility

5. Observer 우선
   scroll 이벤트 → IntersectionObserver
   window resize → ResizeObserver

6. will-change
   자주 변하는 것에만, 변경 전후로 토글
   * 에 적용 금지

7. 면접 한 줄
   "기하학적 게터(offset/scroll/client/getBoundingClientRect)는
    모두 펜딩된 스타일/레이아웃을 동기로 강제하는 동기 호출이다.
    CSS 속성 중 박스 크기·위치·폰트 관련은 Layout을 트리거하고,
    transform/opacity는 Composite-only로 60fps 애니메이션의 정답이다."
```

---

## 🤔 생각해볼 문제

**Q1.** 다음 중 강제 동기 레이아웃을 일으키지 **않는** 것은?

```
A. element.offsetTop
B. window.scrollY
C. element.dataset.foo
D. getComputedStyle(element).color
E. document.elementFromPoint(0, 0)
```

> 💡 **해설**
> C. `dataset`은 단순히 `data-*` 속성 값을 읽는 게터로, 레이아웃과 무관. 나머지는 모두 기하학적/계산된 정보를 요구하므로 펜딩 변경을 동기 처리. 특히 D `getComputedStyle`은 색이라도 펜딩된 다른 스타일 변경을 같이 계산해야 하므로 트리거.

**Q2.** 다음 애니메이션을 60fps로 만들어라. 현재는 25fps에서 드롭.

```css
.card:hover {
  transition: all 0.3s;
  width: 320px;       /* 현재 280px */
  height: 200px;      /* 현재 180px */
  margin-top: -10px;
  box-shadow: 0 10px 30px rgba(0,0,0,0.3);
}
```

> 💡 **해설**
> `width`, `height`, `margin-top` 모두 Layout 트리거. 카드가 100개면 매 프레임 100개 레이아웃. 해결:
> ```css
> .card {
>   transition: transform 0.3s, box-shadow 0.3s;
>   /* 원래 크기는 그대로 */
> }
> .card:hover {
>   transform: scale(1.143) translateY(-10px);  /* 320/280 ≈ 1.143 */
>   box-shadow: 0 10px 30px rgba(0,0,0,0.3);
> }
> ```
> transform은 Composite-only. box-shadow는 Paint지만 한 카드에 국한. 추가로 `will-change: transform`을 hover 직전에 JS로 붙이거나 hover에서 정의하면 레이어 분리. (box-shadow는 사실 페인트 비용이 있으니 매우 큰 카드에선 별도 ::after로 분리하는 트릭도)

**Q3.** scroll 이벤트로 100개 요소의 가시성을 추적하고 있다. CPU 사용량이 높다. 어떻게 개선하나?

> 💡 **해설**
> 현재 코드는 아마도:
> ```js
> window.addEventListener('scroll', () => {
>   elements.forEach(el => {
>     const rect = el.getBoundingClientRect();  // 강제 동기 100회
>     if (rect.top < window.innerHeight) { /* visible */ }
>   });
> });
> ```
> scroll 이벤트는 초당 수십 번 발생 → 매번 100번 forced reflow. 해결:
> ```js
> const observer = new IntersectionObserver(entries => {
>   entries.forEach(e => {
>     if (e.isIntersecting) { /* visible */ }
>   });
> }, { rootMargin: '0px' });
> elements.forEach(el => observer.observe(el));
> ```
> IntersectionObserver는 비동기 측정, 메인 스레드 부담 거의 없음. scroll 이벤트 자체를 제거하고 가시성 변화만 받음. 또는 부득이 scroll 이벤트가 필요하면 `requestAnimationFrame` 안에서 처리하고, 측정은 한 번만.

---

<div align="center">

**[⬅️ 이전: 레이아웃 격리](./05-layout-containment.md)** | **[홈으로 🏠](../README.md)**

</div>
