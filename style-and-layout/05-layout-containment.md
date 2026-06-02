# 레이아웃 격리 — contain / content-visibility

---

## 🎯 핵심 질문

- `contain: layout`은 정확히 무엇을 격리하는가? `paint`/`size`/`style`은 또 무엇이 다른가?
- `contain`을 붙이면 왜 그 박스 안의 변경이 바깥에 영향을 주지 못하는가? 브라우저는 이를 어떻게 보장하는가?
- `content-visibility: auto`는 어떻게 화면 밖 요소의 렌더링 비용을 0으로 만드는가?
- `contain-intrinsic-size`는 왜 필요한가? 안 쓰면 스크롤이 어떻게 망가지는가?
- `contain: strict` vs `contain: content`의 차이는?

---

## 🔍 왜 이게 존재하는가

지금까지 본 모든 비용 — Recalc Style의 무효화 범위, Layout의 부모/형제 전파 — 의 본질은 **"브라우저는 안전을 위해 영향 범위를 보수적으로 잡는다"** 는 것이다. 자식 변경이 부모에 영향을 줄 수도 있으니 부모도 본다. 형제에 영향이 갈 수도 있으니 형제도 본다.

`contain`은 개발자가 브라우저에게 **약속**을 주는 메커니즘이다. "이 박스의 내부 변경은 절대 바깥으로 안 새어 나갑니다. 그러니 안심하고 이 박스만 보세요."

이 약속이 있으면 브라우저는:
- 무효화 범위를 박스 안으로 제한
- 부분 레이아웃 가능
- 페인트 영역을 박스 경계로 클리핑
- (`content-visibility: auto`의 경우) 화면 밖이면 렌더링 자체를 스킵

대규모 페이지(긴 리스트, 대시보드, 문서 뷰어)에서 한 줄 추가로 수십 배 성능 개선이 가능한, **현대 CSS의 가장 강력한 성능 도구**다.

---

## 😱 흔한 오해 또는 잘못된 사용

**오해 1: "`contain`은 마법의 속도 부스터"**

```css
/* ❌ 무지성 적용 */
* { contain: layout style paint; }
```

`contain`은 약속이고, 약속에는 제약이 따른다.

- `contain: size`를 붙이면 자식 크기로 부모가 자라지 않는다. **콘텐츠가 잘릴 수 있다.**
- `contain: layout`은 새 stacking context와 BFC를 만든다. **margin collapsing이나 absolute 위치가 달라질 수 있다.**
- 모든 곳에 적용하면 격리 비용(formatting context 생성)이 오히려 추가됨.

**오해 2: "`content-visibility: auto`만 붙이면 다 해결"**

```css
/* ❌ intrinsic size 없이 */
.article {
  content-visibility: auto;
}
```

화면 밖 article은 렌더링되지 않으므로 **높이가 0**이 된다. 스크롤바가 미친 듯이 튀고, 사용자가 스크롤할 때마다 article이 표시 영역에 들어오며 늘어났다 줄었다 한다.

```css
/* ✅ intrinsic size로 placeholder 크기 약속 */
.article {
  content-visibility: auto;
  contain-intrinsic-size: 0 500px;  /* 안 보일 때 500px로 가정 */
}
```

**오해 3: "`contain: paint`는 영역만 클리핑하는 거니까 안전"**

```css
.card {
  contain: paint;
  position: relative;
}
.card .dropdown {
  position: absolute;
  top: 100%;       /* 카드 밖에 표시하려는데... */
}
```

`contain: paint`는 페인트를 박스 경계로 클리핑한다. 카드 밖으로 나가야 할 드롭다운이 잘려 버린다. `overflow: hidden`과 비슷한 효과.

---

## ✨ 올바른 이해와 패턴

`contain`의 4가지 종류:

```
contain: layout
  자식의 레이아웃이 박스 밖에 영향 X
  반대로 박스 밖 변경이 자식에 미치는 영향도 제한
  → 부분 레이아웃 가능, Layout Boundary 형성

contain: paint  
  자식이 박스 경계 밖으로 그려지지 않음
  → 페인트 영역 축소, off-screen일 때 페인트 스킵 가능
  → 새 stacking context 생성

contain: size
  자기 크기가 자식과 무관하게 결정
  → width/height가 명시적이거나 contain-intrinsic-size 필요
  → 자식 변경이 자기 크기에 영향 못 줌

contain: style
  counter-increment, counter-reset 같은 스타일 효과가
  박스를 벗어나지 못함
  → 사용 빈도 낮음
```

**조합 단축:**

```css
contain: content;  /* = layout paint style (size 제외) */
contain: strict;   /* = layout paint style size (모두) */
```

**언제 무엇을 쓰나:**

```
┌────────────────────────────────────────────────────────┐
│ 자주 갱신되는 위젯 (차트, 라이브 데이터)              │
│ → contain: layout style paint                          │
│ → 가능하면 width/height 고정                            │
├────────────────────────────────────────────────────────┤
│ 긴 리스트의 각 아이템                                  │
│ → contain: content                                     │
│ → 또는 content-visibility: auto + intrinsic-size      │
├────────────────────────────────────────────────────────┤
│ 화면 밖 가능성이 큰 거대 섹션 (article, 챕터)         │
│ → content-visibility: auto                             │
│ → contain-intrinsic-size 필수                          │
├────────────────────────────────────────────────────────┤
│ 클리핑이 필요한 카드 (자식이 안 튀어나오게)            │
│ → contain: paint (또는 overflow: hidden)              │
└────────────────────────────────────────────────────────┘
```

**다이어그램: 무효화 범위 비교**

```
contain 없음 — 변경이 트리 전체로 번질 수 있음

      <body>
        ├── 헤더
        ├── <div class="panel">  ← 여기 자식 변경
        │     ├── A
        │     └── B  (변경)
        └── 푸터
                      ↑
            B 변경이 A, panel, body, 헤더, 푸터까지
            잠재적으로 영향 (높이 변경 등)


contain: layout — 변경이 .panel 안에 갇힘

      <body>
        ├── 헤더
        ├── <div class="panel" style="contain:layout">
        │     ├── A
        │     └── B  (변경)  ┐
        └── 푸터              │
                              │
            변경 영향이 panel 경계 안으로 제한됨
            panel 자체 크기는 변할 수 있음
            → 더 강하게 가두려면 contain: size 추가
```

---

## 🔬 내부 동작 원리

**1. `contain: layout` — Layout Boundary**

이전 챕터(03)에서 본 `IsLayoutBoundary()` 조건에 직접적으로 영향:

```cpp
// Blink 의사 코드
bool LayoutObject::IsLayoutBoundary() const {
  return StyleRef().ContainsLayout()
      || StyleRef().ContainsStrict()
      || /* ... 다른 조건들 */;
}

void LayoutObject::MarkContainerChainForLayout() {
  LayoutObject* object = this;
  while (object) {
    if (object->IsLayoutBoundary()) {
      // 여기서 멈춤! 부모 체인 전파 종료
      object->SetChildNeedsLayout();
      break;
    }
    object->SetChildNeedsLayout();
    object = object->Container();
  }
}
```

→ dirty 플래그가 contain 박스에서 멈춰서 부모로 안 올라간다. 다음 `UpdateLayout()`에서 이 박스만 재레이아웃.

**2. `contain: paint` — Paint 클리핑 + Stacking Context**

```cpp
// 페인트 시점
if (style.ContainsPaint()) {
  // 박스 경계로 clipping
  context.Clip(border_box_rect);
  // 새 stacking context
  // z-index 자식들이 박스 밖으로 못 나감
}
```

또한 박스가 viewport 밖이면 **페인트 자체를 스킵**할 수 있다. (clipping이 보장되므로 안전)

**3. `contain: size` — Intrinsic Size 격리**

```cpp
// 자식 크기 계산 시 normally
LayoutUnit computed_height = ComputeFromChildren();

// contain: size일 때
LayoutUnit computed_height = StyleRef().IntrinsicHeight();
// 또는 명시된 height
// 자식과 무관하게 결정 → 자식 레이아웃이 부모에 영향 못 줌
```

**4. `content-visibility: auto` — 렌더링 자체를 건너뛰기**

이게 가장 강력하다. 메커니즘:

```
1. 박스가 viewport에 가깝지 않으면 (browser-managed proximity)
   → 박스를 "skipped" 상태로 표시
   → 자식의 Style, Layout, Paint 모두 스킵
   → 단, contain-intrinsic-size로 약속한 크기는 차지

2. 박스가 viewport에 가까워지면
   → "rendered" 상태로 전환
   → 자식의 정상 렌더링 파이프라인 시작
   → 'contentvisibilityautostatechange' 이벤트 발생

3. 다시 멀어지면 → 스킵 복귀
```

내부적으로 Blink는 `DisplayLockContext`를 사용해 서브트리의 렌더링을 일시 중지/재개한다. IntersectionObserver와 유사한 메커니즘으로 viewport 근접성을 추적한다.

**5. `contain-intrinsic-size`의 역할**

```css
.article {
  content-visibility: auto;
  contain-intrinsic-size: 0 500px;
  /* width 0 (auto), height 500px로 placeholder */
}
```

- 스킵 상태일 때 박스의 크기로 사용됨
- → 스크롤바 길이가 안정적
- 새로 표시되면 실제 콘텐츠로 갱신

자동 추정도 가능:

```css
contain-intrinsic-size: auto 500px;
/* 한 번 렌더된 후엔 그때 측정한 크기를 기억해서 재사용 */
```

---

## 💻 실험으로 확인하기

**실험 1: contain의 효과 측정**

```html
<style>
  .panel { width: 300px; padding: 10px; border: 1px solid; }
  .contained { contain: layout; }
  .item { padding: 4px; }
</style>

<div id="root"></div>
<script>
const root = document.getElementById('root');
// 두 가지 패널 100개씩
for (let i = 0; i < 100; i++) {
  root.insertAdjacentHTML('beforeend',
    `<div class="panel ${i % 2 ? 'contained' : ''}">
       <div class="item">A</div>
       <div class="item">B</div>
     </div>`);
}

function bench(selector, label) {
  const els = document.querySelectorAll(selector + ' .item');
  performance.mark('s');
  els.forEach(el => { el.style.padding = (4 + Math.random()) + 'px'; });
  document.body.offsetHeight;  // 강제 동기 레이아웃
  performance.mark('e');
  console.log(label, performance.measure('m', 's', 'e').duration);
}

bench('.panel:not(.contained)', 'no contain');
bench('.panel.contained',       'contain: layout');
</script>
```

`contain: layout`이 더 빠르다. 페이지가 클수록 격차 커짐.

**실험 2: content-visibility: auto 효과**

```html
<style>
  section {
    contain-intrinsic-size: 0 800px;
    /* content-visibility: auto;  ← 토글 */
  }
</style>

<!-- 매우 무거운 섹션 200개 -->
```

Performance 녹화: `content-visibility: auto` 적용 전후로 **초기 페이지 로드 시 Layout/Paint 시간**이 극적으로 줄어든다. 예: 1200ms → 80ms 같은 차이.

**실험 3: DevTools Layers 패널**

```
DevTools → More tools → Layers
→ contain: paint 적용한 박스가 별도 compositor layer로 분리됐는지 확인
```

**실험 4: Rendering 패널의 "FPS meter"**

긴 페이지에서 스크롤 시 FPS를 측정. `content-visibility: auto` 적용 전후로 평균 FPS 변화 확인.

---

## ⚡ 성능 임팩트

**테스트 1: 1000개 카드, 각 카드 안에서 작은 변경 반복**

| 설정 | 초당 변경 처리량 |
|------|----------------|
| `contain` 없음 | ~120 ops/sec |
| `contain: layout` | ~1,800 ops/sec |
| `contain: layout paint size` | ~2,400 ops/sec |

**테스트 2: 200개 article의 긴 페이지 초기 렌더링**

| 설정 | 초기 Layout 시간 | 초기 Paint 시간 |
|------|-----------------|----------------|
| 일반 | ~850 ms | ~600 ms |
| `content-visibility: auto + intrinsic-size` | ~95 ms | ~70 ms |

**약 10배 차이**. 페이지가 길고 깊을수록 효과가 커진다.

**테스트 3: 무한 스크롤 리스트 메모리**

`content-visibility: auto`는 DOM 노드를 제거하진 않지만 LayoutObject/PaintLayer 생성을 지연시킨다. 메모리 절약은 30-40% 수준 (페이지에 따라).

---

## 🤔 트레이드오프

**✅ `contain`의 장점**
- 무효화 범위 격리 → 부분 레이아웃
- 자주 갱신되는 위젯에 즉효
- CSS만으로 적용 가능 (JS 변경 필요 없음)
- 비교적 안전 (잘못 써도 시각적 깨짐 정도)

**❌ 단점**
- `size`는 콘텐츠 잘림 위험
- `paint`는 자식이 박스 밖으로 못 나감 (드롭다운, 툴팁)
- `layout`은 stacking context/BFC 형성 → 미세한 레이아웃 차이
- 너무 많이 쓰면 격리 자체의 비용

**✅ `content-visibility: auto`의 장점**
- 비가시 영역의 렌더링 비용을 사실상 0으로
- 초기 렌더링과 스크롤 성능 동시 개선
- 가장 큰 한 줄 윈

**❌ 단점**
- `contain-intrinsic-size` 안 쓰면 스크롤바가 망가짐
- 페이지 내 검색(Ctrl+F)이 스킵된 콘텐츠 못 찾는 경우 있음 (브라우저 개선 중)
- 접근성: 스킵된 콘텐츠가 스크린 리더에서 어떻게 보이는지 주의
- 애니메이션 진입/이탈 시 미세한 깜빡임 가능
- 브라우저 지원: Chromium 계열은 OK, Safari는 16.4+ 부터

**⚖️ 균형점**
- 페이지 골격은 일반 흐름
- **자주 갱신되는 격리된 위젯**: `contain: content` 또는 `contain: strict`
- **긴 정적 콘텐츠 (블로그, 문서, 댓글)**: `content-visibility: auto` + `contain-intrinsic-size`
- 드롭다운/팝오버를 가진 박스는 `contain: paint` 피하기 (또는 portal로 분리)

---

## 📌 핵심 정리

```
[ contain / content-visibility 핵심 정리 ]

1. contain의 4가지
   layout — 무효화/레이아웃 영향이 박스 안으로 갇힘
   paint  — 페인트가 박스 경계로 클리핑
   size   — 자식과 무관하게 박스 크기 결정
   style  — counter 등 스타일 효과 격리

2. 단축
   contain: content  = layout + paint + style
   contain: strict   = layout + paint + style + size

3. content-visibility: auto
   viewport 근처가 아니면 자식 Style/Layout/Paint 스킵
   contain-intrinsic-size 필수 (placeholder 크기)

4. 적용 가이드
   자주 변경되는 위젯       → contain: content
   긴 정적 섹션             → content-visibility: auto
   클리핑 필요한 카드       → contain: paint
   고정 크기 패널           → contain: strict

5. 함정
   - contain: size는 콘텐츠 잘림
   - contain: paint는 자식이 박스 밖으로 못 감
   - content-visibility는 intrinsic-size 없으면 스크롤 깨짐
   - body 같은 루트엔 contain 적용 X

6. 면접 한 줄
   "contain은 브라우저에게 '이 안의 변경이 밖으로 안 새어
    나간다'고 약속하는 hint. 그 약속으로 부분 레이아웃과
    페인트 스킵이 가능해진다."
```

---

## 🤔 생각해볼 문제

**Q1.** 다음 컴포넌트에 어떤 `contain` 값이 적절한가?

```html
<!-- 차트 컴포넌트. 1초마다 데이터 갱신 -->
<div class="chart" style="width: 600px; height: 400px;">
  <svg>...수많은 path...</svg>
</div>
```

> 💡 **해설**
> `contain: strict` (또는 `layout paint size`)가 적합. 이유: (1) 크기가 명시적으로 고정 → `size` 안전. (2) SVG가 박스 안에 그려져야 함 → `paint`로 클리핑. (3) 1초마다 갱신되는 자식 변경이 페이지 전체로 번지면 안 됨 → `layout`. 단, 차트 안에서 툴팁이 박스 밖으로 튀어나와야 한다면 `paint`는 빼야 한다.

**Q2.** 댓글 1000개가 있는 페이지에서 초기 렌더링이 너무 느리다. `content-visibility: auto`를 어떻게 적용하나?

> 💡 **해설**
> ```css
> .comment {
>   content-visibility: auto;
>   contain-intrinsic-size: auto 120px;  /* 평균 댓글 높이 추정 */
> }
> ```
> `auto` 키워드는 한 번 렌더된 댓글의 실제 크기를 기억해 다음 스킵 시 사용한다. 추가 고려사항: (1) 페이지 내 검색이 깨지면 안 되는 환경이라면 주의. (2) 댓글 안에 lazy load 이미지가 있다면 그건 그대로 두면 됨 (content-visibility가 자동 처리). (3) 첫 화면에 보이는 N개에는 `content-visibility: visible`로 명시해 초기 LCP에 포함되게.

**Q3.** `contain: layout`을 붙였더니 갑자기 absolute 자식의 위치가 달라졌다. 왜?

> 💡 **해설**
> `contain: layout`은 자기 박스를 **containing block**으로 만든다(transform이나 will-change처럼). 그래서 안의 `position: absolute` 자식이 (이전에는 더 위의 ancestor를 기준으로 위치 잡았다면) 이제는 이 박스를 기준으로 잡는다. `top: 0; left: 0`이 다른 좌표를 의미하게 됨. 해결: (1) absolute 자식의 위치 계산을 이 박스 기준으로 다시 정의. (2) 자식을 portal로 박스 밖에 두기. (3) `contain`을 layout 없이 다른 값들만 사용.

---

<div align="center">

**[⬅️ 이전: Layout Thrashing](./04-layout-thrashing.md)** | **[다음: 레이아웃 트리거 속성 ➡️](./06-layout-trigger-properties.md)**

</div>
