# 페인트 — Draw Call 목록 생성

---

## 🎯 핵심 질문

- Layout Tree는 어떻게 "그리기 명령(Draw Call)"으로 바뀌는가?
- Paint 단계의 출력물인 Display List(Paint Artifact)는 정확히 무엇인가?
- 페인트 순서는 어떻게 결정되는가 — DOM 순서? CSS `z-index`? 그 둘 다 틀린 경우는?
- Stacking Context(쌓임 맥락)는 왜 존재하며, 어떤 속성이 새 Stacking Context를 만드는가?
- "페인트한다"와 "픽셀이 화면에 찍힌다"가 왜 같은 말이 아닌가?

---

## 🔍 왜 이게 존재하는가

Layout이 끝나면 우리는 "어떤 박스가 어디에 얼마만큼 크게 있는지"를 안다. 하지만 그 박스를 화면에 그리려면 더 많은 정보가 필요하다. 배경색은? 보더는? 박스 안의 텍스트는 어떤 글리프(glyph)로? 그림자는? 그라데이션은? 그리고 결정적으로 **누가 누구 위에 그려져야 하는가?**

브라우저가 GPU에게 한 번에 "이 페이지 그려"라고 말할 수는 없다. GPU는 더 원시적인 명령("이 사각형을 빨간색으로 채워", "이 비트맵을 이 위치에 그려")만 이해한다. 그래서 브라우저는 Layout Tree를 **순서대로 실행 가능한 그리기 명령의 리스트**로 변환한다. 이 리스트가 바로 **Display List**(Blink 내부에선 `PaintArtifact`)다.

왜 리스트 형태인가? 두 가지 이유다.

1. **순서가 곧 Z축이다.** 캔버스 위에 페인트칠하듯, 나중에 그린 것이 위에 보인다. Display List는 본질적으로 페인터 알고리즘(Painter's Algorithm)을 따른다.
2. **나중에 재실행하기 위해서다.** Display List는 "기록된 명령"일 뿐 실제 픽셀이 아니다. 화면 크기가 바뀌거나 DPR(device pixel ratio)이 달라져도 같은 명령을 다른 해상도로 다시 실행하면 된다. Rasterization과 Paint를 분리한 핵심 설계 이유.

Paint는 **CPU에서 메인 스레드(또는 컴포지터 워커)가 실행하는 "기록" 단계**이지, 픽셀이 만들어지는 단계가 아니다. 픽셀은 다음 단계인 Rasterization에서 만들어진다.

---

## 😱 흔한 오해 또는 잘못된 사용

**오해 1: "z-index만 높이면 항상 위에 온다"**

```html
<!-- ❌ z-index가 작동하지 않는 케이스 -->
<div class="parent">
  <div class="behind" style="z-index: 9999;">나 위에 있을 거야!</div>
</div>
<div class="front">난 z-index도 없는데 왜 위?</div>

<style>
  .parent { /* position: static (기본값) */ }
  .behind { position: static; z-index: 9999; } /* z-index 무시됨 */
  .front  { position: relative; }
</style>
```

`z-index`는 **positioned element(`position: relative/absolute/fixed/sticky`)에서만 작동**한다. `position: static`인 요소에 z-index를 9999를 줘봐야 무시된다. 더 나아가, **새 Stacking Context를 만든 부모 안에 갇히면** 그 안의 z-index 9999도 부모의 z-index 1 옆에 있으면 한참 아래에 있을 수 있다.

**오해 2: "DOM 순서대로 그려진다"**

```html
<!-- ❌ 페인트 순서를 DOM으로 추론하면 틀림 -->
<div style="position: absolute; top: 0;">A (먼저 선언)</div>
<div style="float: left;">B</div>
<div style="position: relative; z-index: 1;">C (나중 선언)</div>
```

DOM 순서, float 여부, positioning, z-index, opacity, transform이 전부 페인트 순서에 개입한다. "위에서 아래로 페인트한다"는 직관은 절반만 맞다.

**오해 3: "Paint가 곧 화면에 그리는 일이다"**

DevTools Performance 탭에서 Paint 이벤트가 5ms 나오면 "5ms 동안 화면이 그려졌다"고 생각하기 쉽다. 아니다. Paint 5ms는 **Display List를 만드는 데** 걸린 시간이고, 실제 픽셀이 만들어지는 Rasterize와 Composite는 별도다.

---

## ✨ 올바른 이해와 패턴

페인트 순서는 CSS 2.1 부록 E의 **stacking order**에 따라 결정된다. 한 Stacking Context 안에서는 다음 순서로 그려진다(아래로 갈수록 위에 그려짐):

```
┌─────────────────────────────────────────────────┐
│ 7. positioned 요소 중 z-index > 0인 것          │ ← 가장 위
│ 6. positioned 요소 중 z-index: auto / 0         │
│ 5. 인라인 박스들                                │
│ 4. float 박스들                                 │
│ 3. 블록 박스들 (in-flow, non-inline)            │
│ 2. positioned 요소 중 z-index < 0인 것          │
│ 1. 현재 Stacking Context의 background/border    │ ← 가장 아래
└─────────────────────────────────────────────────┘
```

**Stacking Context를 만드는 주요 속성**:

```css
/* 새 Stacking Context를 생성하는 속성들 */
.context-creators {
  /* 클래식 */
  position: relative; z-index: 1;     /* z-index가 auto가 아닌 positioned */
  position: fixed;                     /* z-index 없어도 생성 */
  position: sticky;                    /* z-index 없어도 생성 */

  /* 모던 */
  opacity: 0.99;                       /* 1 미만이면 생성 */
  transform: translateZ(0);            /* none이 아니면 생성 */
  filter: blur(0);                     /* none이 아니면 생성 */
  will-change: transform;              /* 컴포지터 힌트 */
  isolation: isolate;                  /* 명시적으로 격리 */
  mix-blend-mode: multiply;            /* normal이 아니면 생성 */
  contain: layout;                     /* 또는 paint, strict */
}
```

Stacking Context는 **z-index의 격리 단위**다. 부모가 새 컨텍스트를 만들면, 자식들의 z-index 9999는 그 컨텍스트 안에서만 의미가 있다. 부모 자체의 z-index가 1이라면, 옆 컨텍스트의 z-index 2짜리 요소가 자식들을 모두 덮는다.

```
[부모 SC (z:1)]      [옆 요소 (z:2)]
  └ 자식 (z:9999)        ↑
        ↑                 │
        └─ 이게 아래 ←────┘
```

---

## 🔬 내부 동작 원리

Blink의 페인트 파이프라인은 대략 다음과 같다:

```
LayoutObject Tree
       │
       ▼ (PrePaint 단계)
PaintPropertyTree 구성
  ├─ TransformPaintPropertyNode
  ├─ ClipPaintPropertyNode
  ├─ EffectPaintPropertyNode (opacity, filter)
  └─ ScrollPaintPropertyNode
       │
       ▼ (Paint 단계 — 메인 스레드)
PaintArtifact 생성
  ├─ DisplayItemList (그리기 명령 시퀀스)
  │   ├─ DrawingDisplayItem (실제 SkPicture 조각)
  │   ├─ ForeignLayerDisplayItem (iframe, canvas, video)
  │   └─ ScrollHitTestDisplayItem
  └─ PaintChunk (속성 트리 인덱스 + display item 범위)
       │
       ▼ (Commit — 메인 → Compositor)
cc::LayerTreeHost에 전달
```

핵심 자료구조 두 개를 짚자.

**DisplayItem**: 하나의 그리기 명령. Skia의 `SkPicture`(녹화된 그리기 명령) 또는 `SkRecord`로 백킹된다. 예: "(10, 20)에 100×50 크기 빨간 사각형 그리기", "(50, 100)에 'Hello' 글리프 그리기".

**PaintChunk**: DisplayItem들의 묶음 + 어떤 paint property(transform/clip/effect)가 적용되는지의 인덱스. 청크 단위로 합성 레이어로 분리될 수 있다.

**Paint Property Tree**는 SPv2(Slimming Paint v2) 이후의 핵심 개념이다. 예전엔 GraphicsLayer마다 트랜스폼/클립/이펙트를 들고 있었지만, 이제는 **노드의 트리**로 분리되어 있다. 이 분리 덕에 컴포지터가 "트랜스폼만 바뀌었네? Display List 재생성 없이 합성만 다시 하자"는 판단을 할 수 있다.

Stacking Context를 처리할 땐 재귀적으로 **PaintLayer**(레이아웃 레이어, 합성 레이어와 다름)를 순회한다. `PaintLayerPainter::Paint()`가 위에서 설명한 7단계 순서를 그대로 코드로 구현하고 있다.

```
PaintLayerPainter::PaintLayerContents()
  ├─ PaintBackgroundForFragments()       // 단계 1
  ├─ PaintChildren(kNegativeZOrderChildren) // 단계 2
  ├─ PaintForegroundForFragments()       // 단계 3-5
  ├─ PaintChildren(kNormalFlowChildren)  // 같은 z 평면
  ├─ PaintChildren(kPositiveZOrderChildren) // 단계 6-7
  └─ PaintOverlayScrollbars()
```

---

## 💻 실험으로 확인하기

**1) Paint Flashing으로 페인트 영역 시각화**

DevTools → `Cmd+Shift+P` → "Show paint flashing rectangles" 활성화. 페인트가 다시 일어나는 영역이 초록색으로 깜빡인다. `body { color: red; }`를 토글해보면 페이지 전체가 깜빡인다.

**2) Stacking Context 트리 확인**

DevTools → `Cmd+Shift+P` → "Show stacking contexts overlay" (Chrome 최신). 또는 Elements 탭에서 요소 선택 → Computed → `position`, `z-index`, `will-change` 확인. 3rd-party 확장 [CSS Stacking Context Inspector](https://chrome.google.com/webstore/detail/css-stacking-context-insp)도 유용.

**3) Display List 덤프(고급)**

`chrome://flags`에서 "Enable web platform features" 활성화 후, 콘솔에서 `internals.elementLayerTreeAsText(document.body)`(테스트 빌드에서만) 또는 Performance 탭 → Paint 이벤트 클릭 → "Paint Profiler" 탭에서 SkPicture를 명령 단위로 재생할 수 있다.

```js
// 페인트 비용 측정
performance.mark('paintStart');
document.querySelector('.heavy').style.background = 'red';
requestAnimationFrame(() => {
  requestAnimationFrame(() => {
    performance.mark('paintEnd');
    performance.measure('paint', 'paintStart', 'paintEnd');
    console.log(performance.getEntriesByName('paint')[0].duration);
  });
});
```

---

## ⚡ 성능 임팩트

| 페인트 트리거 | 영향 영역 | 평균 페인트 시간(1080p) |
|---|---|---|
| `background-color` 변경 (작은 요소) | 해당 요소 박스 | 0.3~1 ms |
| `color` 변경 (긴 텍스트 영역) | 텍스트 박스 전체 | 2~5 ms |
| `box-shadow` 추가 | 박스 + 그림자 영역 | 5~15 ms |
| `border-radius` 큰 값 + `overflow:hidden` | 클립 마스킹 비용 추가 | +2~4 ms |
| `filter: blur(20px)` | 블러 영역 (셰이더) | 10~30 ms |
| 전체 페이지 리페인트 | 모든 레이어 | 20~80 ms |

Stacking Context가 많으면 페인트 순회 비용도 늘어난다. 1000개 요소 중 절반이 `transform: translateZ(0)`을 갖고 있으면, 페인트 트리 깊이가 깊어지면서 PrePaint(paint property tree 갱신) 시간만 5~10ms 늘어나는 사례가 있다.

---

## 🤔 트레이드오프

**Display List 방식 (vs 즉시 그리기)**
- ✅ 재실행 가능 — DPR 변경, 리사이즈 시 같은 명령 재사용
- ✅ Rasterization을 워커 스레드/GPU로 옮길 수 있음
- ✅ 부분 무효화(invalidation) 가능 — 바뀐 부분만 다시 기록
- ❌ 메모리 사용 — Display List 자체가 메모리를 먹음
- ❌ 한 단계 추상화 추가 — 디버깅 어려움

**Stacking Context 분리**
- ✅ z-index 충돌을 모듈 단위로 격리
- ✅ 컴포지터가 합성 레이어 분리 후보로 사용
- ❌ 의도치 않게 만들어진 SC가 자식의 z-index를 가둠 (debug 지옥)
- ❌ `opacity: 0.99` 같은 트릭이 SC를 만들어 다른 SC의 z 위치를 깨뜨림

---

## 📌 핵심 정리

```
[Paint 단계의 본질]

  Paint = Display List(Paint Artifact) 만들기
        = 픽셀이 아니라 "그리기 명령의 시퀀스"

  순서 결정자 (강한 순서):
    1. Stacking Context 격리
    2. CSS 2.1 부록 E의 7단계 stacking order
    3. 같은 단계 안에서는 DOM 순서

  Stacking Context 생성 조건:
    • position + z-index(non-auto)
    • position: fixed / sticky
    • opacity < 1, transform != none, filter != none
    • will-change, isolation: isolate, contain: paint

  핵심:
    "Paint != 화면에 그리기"
    "z-index != 절대 Z축 위치"
    "DOM 순서 != 페인트 순서"
```

---

## 🤔 생각해볼 문제

**Q1.** `position: relative`인 부모 안에 `position: absolute; z-index: 99999;`인 자식을 두었는데도, 형제 요소(`position: relative; z-index: 1;`)에 가려진다. 부모 스타일은 그대로 두고 자식만 위로 올리려면 어떻게 해야 할까?

> 💡 **해설**
> 부모가 `position: relative`이지만 `z-index: auto`라 새 Stacking Context를 안 만들었을 가능성이 크다. 잠깐 — `position: relative + z-index: auto`도 SC를 만들지 않는다. 하지만 `position: relative; z-index: 0`(또는 다른 값)을 주면 SC가 생기고, 부모의 z-index가 형제(z:1)보다 낮으면 자식 z:99999도 그 컨텍스트 안에 갇혀 형제 아래로 간다. 해결책: 형제의 z-index를 낮추거나, 부모를 `position: relative; z-index: 2` 이상으로 올리거나, 자식을 부모 밖으로 portal 처리하거나, 자식에 `position: fixed`(다른 컨텍스트 기준)로 빼는 방법이 있다.

**Q2.** `opacity: 0.99`를 어떤 카드 컴포넌트에 추가했더니, 카드 안에 있던 드롭다운 메뉴가 갑자기 옆 모달의 z-index 100보다 아래에 숨어버렸다. 왜?

> 💡 **해설**
> `opacity < 1`은 새 Stacking Context를 만든다. 그 카드의 SC 안에선 드롭다운의 z-index가 최상위지만, **카드 자체의 z-index가 auto(=0과 비슷)**라 z-index 100짜리 모달의 SC 아래에 통째로 깔린다. 해법: 카드에 `z-index: 1000`을 명시하거나, opacity를 빼거나, 드롭다운을 `<body>` 직속으로 portal하거나, `isolation: isolate`를 다른 곳에 추가해 의도된 격리 구조를 만든다.

**Q3.** 같은 레이아웃인데 한 페이지는 Paint 12ms, 다른 페이지는 Paint 38ms가 나온다. 둘 다 같은 요소 개수, 같은 텍스트 양이다. 어디서 차이가 날 수 있을까?

> 💡 **해설**
> Paint 자체의 비용은 "기록할 명령의 수와 복잡도"에 비례한다. 같은 레이아웃이어도 (a) `box-shadow`, `filter`, `border-radius + overflow:hidden`, 그라데이션, 텍스트 그림자 같은 비용 큰 효과가 늘어났는지, (b) Stacking Context 수가 많아 paint tree walk가 깊은지, (c) 텍스트가 같은 양이지만 폰트 폴백이 많이 발생해 글리프 셰이핑이 늘어났는지, (d) 페인트 무효화 영역이 큰지(작은 글자 하나 바꿔도 부모 SC 전체가 무효화될 수 있음) 등을 의심해야 한다. 페인트 비용은 "DOM 개수"보다 "효과의 복잡도와 무효화 영역"에 더 강하게 의존한다.

---

<div align="center">

**[다음: 합성 레이어 — Compositing Layers ➡️](./02-compositing-layers.md)**

</div>
