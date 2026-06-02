# 레이아웃(Reflow) — 박스의 위치와 크기는 어떻게 결정되는가

---

## 🎯 핵심 질문

- `width: 100px`을 바꾸면 왜 형제와 부모, 심지어 다른 페이지 영역까지 영향을 받는가?
- 레이아웃은 트리의 어느 노드부터 어디까지 다시 계산하는가? 부분 레이아웃은 언제 가능한가?
- Reflow와 Repaint, Recalc Style의 차이는?
- "dirty" 플래그는 어떻게 전파되는가? 왜 형제 노드가 안 dirty해도 다시 계산될 수 있는가?
- 위치 속성 중 `position: absolute`와 `static`은 레이아웃 비용 면에서 어떻게 다른가?

---

## 🔍 왜 이게 존재하는가

스타일 계산이 끝나면 각 노드는 `font-size: 16px`, `width: 50%` 같은 **속성 값**을 갖는다. 그러나 화면에 그리려면 **픽셀 단위의 박스**가 필요하다. `width: 50%`는 부모의 50%인데, 부모의 너비는 또 그 위의 너비에 의존한다. `flex: 1`은 형제와 공간을 나눠 가져야 한다. `inline-block`은 줄바꿈을 결정해야 한다.

이 모든 것을 풀어 각 박스의 **(x, y, width, height)** 를 결정하는 단계가 **레이아웃(Layout, 또는 Reflow)** 이다.

레이아웃이 비싼 이유는 본질적으로 **상호 의존적**이기 때문이다.

- 부모 → 자식: 부모 너비가 바뀌면 % 자식 다시 계산
- 자식 → 부모: 자식 높이가 바뀌면 (height:auto인) 부모 높이 다시 계산
- 형제 → 형제: 한 박스 크기가 바뀌면 flex/inline 형제 재배치
- 콘텐츠 → 박스: 텍스트 wrap이 바뀌면 줄 수, 높이가 바뀜

따라서 한 노드의 변경이 **트리 전체로 번질 수 있다**. 이 챕터는 그 전파의 규칙을 설명한다.

---

## 😱 흔한 오해 또는 잘못된 사용

**오해 1: "내가 바꾼 노드만 다시 계산된다"**

```js
const item = document.querySelector('.item-42');
item.style.width = '200px';  // 이 노드만 영향?
```

천만에. 만약 `.item-42`가
- `display: flex` 컨테이너의 자식이면 → **형제 전체 재배치**
- `position: static`이면 → **이후 형제 모두 y 좌표 재계산**
- 부모가 `height: auto`면 → **부모 높이 재계산** → **그 형제까지 영향**

결국 **상위 컨테이너 전체 서브트리 레이아웃**이 트리거된다.

**오해 2: "transform도 레이아웃이다"**

```js
element.style.left = '100px';       // ❌ Layout 트리거
element.style.transform = 'translateX(100px)';  // ✅ Composite만
```

`top/left/right/bottom/width/height/margin/padding/border` 등 **기하학적 속성**은 레이아웃을 트리거한다. `transform`과 `opacity`는 (조건만 맞으면) Composite 단계에서 GPU가 처리한다.

**오해 3: "한 번에 여러 스타일을 바꿔도 레이아웃은 한 번"**

```js
// 이건 맞다 — 브라우저가 배칭함
element.style.width = '200px';
element.style.height = '100px';
element.style.padding = '10px';
// 다음 프레임에 1회 레이아웃
```

```js
// 이건 틀리다 — 읽기가 끼면 즉시 강제됨
element.style.width = '200px';
console.log(element.offsetHeight);  // ⚠️ 강제 동기 레이아웃
element.style.height = '100px';
console.log(element.offsetHeight);  // ⚠️ 또
```

`offsetHeight` 한 줄이 모든 펜딩 변경을 즉시 계산시킨다. 이게 Layout Thrashing의 원인 (다음 챕터).

---

## ✨ 올바른 이해와 패턴

레이아웃이 트리에 어떻게 번지는지 한눈에:

```
              ┌────────┐
              │ <html> │
              └───┬────┘
                  │
              ┌───▼────┐
              │ <body> │  ← height:auto면 영향 받음
              └───┬────┘
                  │
            ┌─────▼──────┐
            │  .container │  ← flex/grid면 형제 재배치
            └─────┬──────┘
              ┌───┴───┬───────┐
              ▼       ▼       ▼
          .item-1  .item-2  .item-3
                     ▲
                     │
              여기 width 변경

영향 범위:
  - .item-2 자신 (당연)
  - .item-1, .item-3 (flex면 재배치)
  - .container (height:auto면 높이 변경)
  - body (위와 같이)
  - html, scrollbar 위치까지

→ 결국 거의 트리 전체
```

**부분 레이아웃(Subtree Layout)이 가능한 조건:**

```
┌───────────────────────────────────────────────┐
│ 다음 모두 만족하면 서브트리만 레이아웃         │
│                                               │
│ 1. 변경된 노드가 sizing context의 root        │
│    (position: absolute/fixed,                 │
│     overflow: hidden + 고정 크기,             │
│     contain: layout/strict)                   │
│                                               │
│ 2. 변경이 외부 크기에 영향 없음               │
│    (내부 콘텐츠 변경, 명시적 width/height)    │
│                                               │
│ 3. 자손의 변화가 형제/부모에 안 전파됨        │
└───────────────────────────────────────────────┘
```

**올바른 패턴**

```css
/* 자주 바뀌는 패널은 격리 */
.panel {
  contain: layout style;
  width: 320px;       /* 고정 크기로 외부와 분리 */
  height: 480px;
}
```

```js
// position: absolute 박스는 정상 흐름에서 빠짐
.tooltip { position: absolute; }
// → tooltip 위치 변경이 형제에 영향 없음
```

---

## 🔬 내부 동작 원리

Blink의 레이아웃 시스템 핵심 구조:

```
DOM Tree           Style Tree           Layout Tree
┌──────┐          ┌──────┐             ┌────────────┐
│ Node │ ───────▶ │ Style│ ──────────▶ │LayoutObject│
└──────┘          └──────┘             └────────────┘

LayoutObject는 박스/인라인/플렉스/그리드 등
구체 타입(LayoutBlockFlow, LayoutFlexibleBox 등)으로 분화.
display: none 노드는 LayoutObject가 없음.
```

**1. NeedsLayout 플래그**

```cpp
class LayoutObject {
  bool self_needs_layout_;            // 본인이 dirty
  bool children_need_layout_;         // 자손에 dirty 있음
  bool needs_positioned_movement_layout_; // 위치만 재계산
  
  void SetNeedsLayout(...) {
    self_needs_layout_ = true;
    // 부모 체인을 따라 올라가며 children_need_layout_ 표시
    LayoutObject* o = Parent();
    while (o && !o->children_need_layout_) {
      o->children_need_layout_ = true;
      o = o->Parent();
    }
  }
};
```

핵심: **dirty 플래그가 부모 방향으로 전파된다.** 다음 프레임의 `Document::UpdateLayout()`은 root부터 트리를 내려가며 `children_need_layout_`이 true인 가지만 진입한다.

**2. 레이아웃 알고리즘 (예: LayoutBlockFlow)**

```
1. 부모로부터 available width를 받음
2. 자식들을 순회하며 Layout 호출
   - Block 자식은 한 줄씩 쌓기
   - Inline 자식은 줄(Line)을 구성
3. 자식들의 결과로 자기 height 결정 (height:auto일 때)
4. 부모에게 자기 크기 반환
```

**3. Layout Boundary (부분 레이아웃의 경계)**

Blink는 "이 박스에서 일어난 변경은 밖으로 안 새어 나간다"고 판단할 수 있을 때 해당 박스를 **Layout Boundary**로 표시한다. 조건은 대략:

```cpp
// 의사 코드
bool IsLayoutBoundary(LayoutObject* o) {
  if (o->StyleRef().Contain() & kContainLayout) return true;
  if (o->IsLayoutView()) return true;
  if (o->StyleRef().HasFixedWidth() && o->StyleRef().HasFixedHeight() &&
      o->StyleRef().OverflowX() != EOverflow::kVisible &&
      o->IsAtomicInlineLevel() == false) {
    return true;
  }
  return false;
}
```

→ `contain: layout` 또는 `overflow: hidden + 고정 크기`가 경계를 만든다.

**4. Positioned Movement Layout**

`position: absolute` 박스의 `top/left`만 바뀌면 — 크기가 안 바뀌고 부모/형제에 영향 없으면 — **단지 위치 이동만** 수행하는 경량 경로가 있다 (`needs_positioned_movement_layout_`). 정상 흐름 박스보다 훨씬 싸다.

**5. Recalc Style → Layout → Paint → Composite**

각 단계는 Performance 탭에 다른 색으로 표시된다.

```
보라(연):   Recalculate Style
보라(진):   Layout
초록:       Paint
하늘색:     Composite Layers
```

Layout은 거의 항상 Recalc Style 직후에 따라온다. Recalc Style이 박스 크기/표시 속성을 바꿨다면 자동으로 Layout이 필요해진다.

---

## 💻 실험으로 확인하기

**실험 1: 부분 레이아웃 vs 전체 레이아웃**

```html
<style>
  .normal { width: 200px; padding: 10px; border: 1px solid; }
  .contained {
    width: 200px; padding: 10px; border: 1px solid;
    contain: layout;
  }
</style>

<div id="a" class="normal">A</div>
<div id="b" class="contained">B</div>

<script>
function bench(el) {
  performance.mark('s');
  for (let i = 0; i < 100; i++) {
    el.style.padding = (10 + i % 2) + 'px';
    el.offsetHeight;  // 강제 동기 레이아웃
  }
  performance.mark('e');
  console.log(el.id, performance.measure('m', 's', 'e').duration);
}

bench(a);  // contain 없음
bench(b);  // contain: layout
</script>
```

contain이 있는 쪽이 일관되게 빠르고, 페이지에 다른 콘텐츠가 많을수록 차이가 커진다.

**실험 2: 레이아웃 영역 시각화**

```
DevTools → More tools → Rendering
→ "Layout Shift Regions" 체크 (이건 CLS용)
→ Performance 녹화 후 보라색 Layout 막대 확인
```

각 Layout 막대를 클릭하면 "Nodes that need layout"이 보인다. 이게 트리에서 얼마나 번졌는지 직접 보여준다.

**실험 3: position 차이**

```js
// static (정상 흐름)
target.style.position = 'static';
target.style.height = '200px';   // 형제 y좌표 모두 영향

// absolute (흐름에서 빠짐)
target.style.position = 'absolute';
target.style.height = '200px';   // 형제 영향 없음
```

Performance 녹화하면 static 케이스가 더 많은 노드를 레이아웃한다.

---

## ⚡ 성능 임팩트

| 변경 종류 | 영향 범위 | 5000 노드 페이지 비용 |
|----------|---------|---------------------|
| `transform`만 변경 | 본인 (Composite) | < 1 ms |
| `position: absolute` 박스의 `top` | 본인 + 경량 path | ~2 ms |
| `position: absolute` 박스의 `width` | 본인 서브트리 | ~5 ms |
| `position: static` 박스의 `height` | 본인 + 이후 형제 | ~15 ms |
| 루트 가까운 박스의 `width` | 트리 거의 전체 | ~50 ms |
| `body` 폰트 사이즈 | 모든 텍스트 노드 | ~80 ms (텍스트 measure 포함) |
| 텍스트 콘텐츠 변경 (긴 단락) | 본인 + 부모 (height:auto) | ~3 ms |

**핵심**: 레이아웃 비용은 "내가 만진 노드" 수가 아니라 "**다시 계산되는 박스**" 수에 비례한다. 박스가 정상 흐름에 깊이 박혀 있을수록 비싸다.

---

## 🤔 트레이드오프

**✅ 정상 흐름(flow layout)의 장점**
- 콘텐츠 길이에 자연스럽게 적응 (텍스트, 이미지)
- 반응형 디자인이 쉬움
- 시맨틱 HTML과 잘 맞음

**❌ 단점**
- 부모-자식-형제가 강하게 결합
- 한 노드 변경이 트리 전체로 번질 수 있음

**✅ 격리 기법(contain, absolute, fixed size)의 장점**
- 변경의 폭발 반경 차단
- 부분 레이아웃 가능 → 큰 성능 이득
- 자주 갱신되는 패널/위젯에 최적

**❌ 단점**
- 디자인 유연성 일부 희생
- 잘못 쓰면 콘텐츠 잘림(overflow), 의도치 않은 크기

**⚖️ 균형점**
- 페이지의 **정적 골격**은 정상 흐름
- **동적 영역**(차트, 라이브 피드, 모달, 드래그 가능 패널)은 격리
- 애니메이션은 `transform`/`opacity`로 → Layout 회피

---

## 📌 핵심 정리

```
[ Layout/Reflow 핵심 정리 ]

1. Layout = 박스의 (x, y, w, h) 결정
   스타일 → 박스 트리(LayoutObject) → 픽셀 좌표

2. dirty 플래그는 부모로 전파
   SetNeedsLayout → 부모 체인에 children_need_layout_
   다음 프레임에 root부터 dirty 가지만 순회

3. 트리 전체로 번지는 조건
   - height:auto 부모
   - flex/grid 컨테이너 자식
   - position: static의 이후 형제
   - 루트 가까운 노드 변경

4. 격리 조건
   - position: absolute/fixed
   - contain: layout / strict
   - overflow:hidden + 고정 크기

5. Layout을 회피하는 속성
   transform, opacity → Composite만 (Ch4 참조)

6. 가장 비싼 한 줄
   "기하학적 속성을 바꾸고 즉시 읽기"
   → forced reflow (다음 챕터)
```

---

## 🤔 생각해볼 문제

**Q1.** 다음 중 가장 비싼 레이아웃을 트리거하는 것은?

```js
// A
document.body.style.fontSize = '18px';

// B
document.querySelector('.tooltip').style.left = '100px';
// .tooltip은 position:absolute

// C
document.querySelector('.card-42').style.transform = 'translateY(10px)';
```

> 💡 **해설**
> A가 압도적으로 비싸다. `font-size`는 상속 속성이라 모든 자손의 스타일이 재계산되고, 폰트 크기 변화는 거의 모든 텍스트의 measure를 다시 시켜야 한다. 결국 페이지 전체 재레이아웃. B는 absolute라 정상 흐름에서 빠져 있고, 크기 변경 없이 위치만 바뀌므로 positioned movement layout 경량 경로. C는 transform이라 레이아웃 자체가 일어나지 않고 Composite만.

**Q2.** `display: grid` 컨테이너 안에서 자식 하나의 `width`를 바꾸면 어떻게 되는가? `display: block`과 비교하면?

> 💡 **해설**
> grid의 경우, 그리드 트랙 크기 계산이 자식의 크기에 의존할 수 있으므로(특히 `auto`나 `min-content` 트랙) **컨테이너의 트랙 재계산 + 모든 자식 재배치**가 일어난다. block에서는 자식 width 변경이 그 자식 서브트리 + 이후 형제(있다면)에 영향. 일반적으로 grid/flex가 block보다 한 변경의 영향 범위가 넓다. 다만 grid는 트랙이 고정이면(`grid-template-columns: 200px 200px`) 영향 범위가 좁아진다.

**Q3.** 무한 스크롤 리스트에서 매 프레임 아이템 추가 시 레이아웃 비용을 줄이려면?

> 💡 **해설**
> (1) 리스트 컨테이너에 `contain: layout style` 적용. (2) 각 아이템에 고정 또는 명시적 height. (3) 가시 영역 밖 아이템은 `content-visibility: auto` (다음 챕터들). (4) 추가는 `DocumentFragment`로 묶어 한 번에 append → 레이아웃 1회로 끝. (5) 윈도잉(react-window 등)으로 DOM 노드 수 자체를 가시 영역만큼만 유지. (6) 절대 사이즈 읽기(`scrollHeight`)는 추가 후 한 번만, 다음 프레임에서.

---

<div align="center">

**[⬅️ 이전: 셀렉터 성능](./02-selector-performance.md)** | **[다음: Layout Thrashing ➡️](./04-layout-thrashing.md)**

</div>
