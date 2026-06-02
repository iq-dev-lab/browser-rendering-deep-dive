# Render Tree (LayoutTree) — DOM + CSSOM의 합체

---

## 🎯 핵심 질문

- DOM과 CSSOM이 결합되어 만들어지는 **렌더 트리(과거 RenderTree, 현재 LayoutTree)**는 정확히 무엇인가?
- DOM 노드와 LayoutObject는 왜 **1:1이 아닌가**? (의사 엘리먼트, 익명 박스, `<head>` 등)
- `display: none`은 트리에서 **제외**, `visibility: hidden`은 트리에 **포함** — 이 차이가 성능과 동작에 미치는 영향은?
- Blink가 RenderTree에서 LayoutTree로 이름을 바꾼 배경은? (LayoutNG, paint와의 분리)
- 스타일 재계산(Style Recalc) → 레이아웃 트리 재구성 → 레이아웃 → 페인트의 단계 구분은 왜 필요한가?

---

## 🔍 왜 이게 존재하는가

DOM은 **문서 구조**를 표현하고, CSSOM은 **스타일 규칙**을 표현한다. 그러나 실제로 화면에 무엇이 어디에 그려질지 결정하려면:

1. **각 DOM 노드에 어떤 스타일이 적용되는가?** (Style Resolution)
2. **그 스타일에 따라 박스가 어떤 모양으로 만들어지는가?** (Layout Object 생성)
3. **박스들이 어떻게 배치되는가?** (Layout)
4. **각 박스가 어떻게 픽셀로 그려지는가?** (Paint)

이 중 1번이 끝나고 2번을 시작할 때 만들어지는 게 **레이아웃 트리**다. DOM + 계산된 스타일 = 레이아웃 트리. 이걸 별도 트리로 만드는 이유:

- **DOM에 없는 박스가 필요할 때가 있다** — `::before`, `::after`, 익명 박스(anonymous block)
- **DOM에 있어도 박스가 없을 때가 있다** — `display: none`, `<head>` 안의 노드, `<script>`
- **레이아웃 알고리즘은 트리 순회 + 박스 크기 계산**에 특화된 구조가 필요. DOM 노드는 너무 많은 부가 기능을 들고 있어 무겁다.

옛 이름은 **RenderTree**였지만, Blink가 LayoutNG라는 새 레이아웃 엔진을 도입(2019)하면서 **레이아웃과 페인트를 명확히 분리**하기 위해 **LayoutTree**로 개명했다. 페인트는 별도의 PaintPropertyTree와 cc::Layer 트리에서 처리된다 (Chapter 4~5).

---

## 😱 흔한 오해 또는 잘못된 사용

### 오해 1 — DOM 트리와 렌더 트리는 같다

```html
<head>
  <title>제목</title>
  <style>...</style>
</head>
<body>
  <h1>안녕</h1>
  <p style="display:none">숨김</p>
</body>
```

DOM에는 6개 노드가 있지만 LayoutTree에는 body, h1, h1의 텍스트만 들어간다. `<head>`, `<title>`, `<style>`, `display:none`인 `<p>`는 모두 제외.

### 오해 2 — display:none과 visibility:hidden은 비슷하다

```css
.hide1 { display: none; }       /* 박스 없음. 공간도 안 차지. */
.hide2 { visibility: hidden; }  /* 박스는 있음. 공간 차지. 그냥 안 그림. */
```

이 둘은 성능에서도 완전히 다르다:
- `display:none` → LayoutObject 자체가 없음. 자식 노드의 스타일도 계산 안 함(보통)
- `visibility:hidden` → 모든 자식이 LayoutObject 생성, 레이아웃 참여, 페인트만 스킵

수만 개의 노드를 토글하는 가상 스크롤 컴포넌트에서 `visibility:hidden`을 쓰면 **모두 레이아웃**되어 끔찍하게 느려진다.

### 오해 3 — display:none은 "공짜"

```javascript
// 데이터 1만 개 미리 렌더링하고 hide?
for (let i = 0; i < 10000; i++) {
  const div = document.createElement('div');
  div.className = 'hidden-item';  // display:none
  div.innerHTML = bigTemplate(data[i]);
  container.appendChild(div);
}
// "어차피 안 보이니까 빠르겠지" ← 부분적으로만 맞음
```

DOM 노드는 모두 메모리에 존재한다. 일부는 자식 스타일이 lazy하게 계산되지만, `display`를 푸는 순간 전부 재계산된다. 진짜 공짜는 **DOM에 없는 것**이다 (가상 스크롤).

---

## ✨ 올바른 이해와 패턴

### DOM, CSSOM, LayoutTree의 관계

```
       DOM Tree                    CSSOM
       ────────                    ─────
       html                        h1 { font-size:48px }
       ├─ head                     p { margin:16px 0 }
       │  ├─ title                 .x { display:none }
       │  └─ style                 ::before{content:"!"}
       └─ body
          ├─ h1 "안녕"                       │
          ├─ p.x "숨김"                      │
          └─ p::before (가상)                ▼
                                  Style Recalc
                                  (각 노드에 ComputedStyle 부여)
                                       │
                                       ▼
                                  LayoutTree 구성
                                       │
                                       ▼
       LayoutTree
       ──────────
       LayoutView (root)
       └─ LayoutBlockFlow <body>
          ├─ LayoutBlockFlow <h1>
          │  └─ LayoutText "안녕"
          └─ LayoutBlockFlow <p>
             └─ LayoutInline ::before
                └─ LayoutText "!"
       // p.x (display:none) 제외
       // head, title, style 제외
```

### display vs visibility 비교

```
DOM:                              DOM:
<div>                             <div>
  <span class="hide-none">A</span>  <span class="hide-visi">A</span>
  <span>B</span>                    <span>B</span>
</div>                            </div>

CSS: .hide-none{display:none}     CSS: .hide-visi{visibility:hidden}

LayoutTree:                       LayoutTree:
LayoutBlockFlow <div>             LayoutBlockFlow <div>
└─ LayoutInline <span>"B"         ├─ LayoutInline <span>"A" (invisible)
                                  └─ LayoutInline <span>"B"

화면 출력:    "B"                  화면 출력:    "    B" (A 공간 비어있음)
```

### 패턴: 진짜 숨기기

```css
/* 화면에는 안 보이지만 스크린리더는 읽음 (a11y) */
.sr-only {
  position: absolute;
  width: 1px; height: 1px;
  padding: 0; margin: -1px;
  overflow: hidden;
  clip: rect(0,0,0,0);
  white-space: nowrap;
  border: 0;
}

/* 완전히 제거 (성능 최우선) */
.gone { display: none; }

/* 보이지만 입력 비활성 + 레이아웃 유지 */
.fade { visibility: hidden; pointer-events: none; }

/* 모던 대안: 박스도 비주얼도 빠지지만 자식은 살아 있음 */
.contents-only { display: contents; }  /* 자기 박스만 사라짐 */
```

---

## 🔬 내부 동작 원리

### Blink의 LayoutObject 계층

```cpp
// third_party/blink/renderer/core/layout/layout_object.h
class LayoutObject {
  Node* node_;                    // 대응되는 DOM 노드 (있을 수도)
  LayoutObject* parent_;
  LayoutObject* previous_;
  LayoutObject* next_;
  scoped_refptr<ComputedStyle> style_;
  PhysicalRect frame_rect_;       // 위치 + 크기
  // ...
};

class LayoutBox : public LayoutObject {
  LayoutUnit margin_top_, margin_right_, ...;
  // box model 데이터
};

class LayoutBlockFlow : public LayoutBox {
  // block + inline children 흐름 (가장 흔한 타입)
};

class LayoutText : public LayoutObject {
  String text_;
  HeapVector<NGInlineItem> inline_items_;  // 라인 박스 후보들
};

class LayoutImage : public LayoutReplaced {
  ImageResourceContent* image_resource_;
};
```

### 스타일 → 트리 구성 흐름

```cpp
// 매우 단순화된 흐름
void Document::UpdateStyleAndLayoutTree() {
  // 1) 스타일 재계산
  StyleResolver& resolver = GetStyleResolver();
  for (Element& el : DepthFirst(*this)) {
    ComputedStyle* style = resolver.ResolveStyle(el);
    el.SetComputedStyle(style);
  }

  // 2) LayoutTree 동기화
  for (Element& el : DepthFirst(*this)) {
    AttachLayoutTree(el);
  }
}

void Element::AttachLayoutTree() {
  ComputedStyle* style = GetComputedStyle();

  if (!style || style->Display() == EDisplay::kNone) {
    DetachLayoutTree();  // 트리에서 제거
    return;
  }

  if (!layout_object_) {
    layout_object_ = CreateLayoutObject(*style);
    parent_->layout_object_->AddChild(layout_object_);
  } else {
    layout_object_->SetStyle(style);  // 스타일 갱신
  }

  for (Node& child : Children())
    child.AttachLayoutTree();
}
```

`display: none`은 트리에서 **물리적으로 빠진다**. 따라서 자식 LayoutObject도 만들어지지 않는다. 단, 자식의 ComputedStyle은 부모가 none이면 일반적으로 lazy 계산이지만, `getComputedStyle`로 강제 접근하면 계산된다.

### 의사 엘리먼트와 익명 박스

```cpp
// ::before / ::after
class LayoutBlockFlow : public LayoutBox {
  void GeneratePseudoElement(PseudoId pseudo_id) {
    if (ComputedStyle* style = StyleForPseudoElement(pseudo_id)) {
      LayoutObject* pseudo_layout = LayoutObject::CreateObject(pseudo_id, style);
      AddChild(pseudo_layout);
    }
  }
};

// 익명 박스 (anonymous block)
// 예: <div>text<p>block</p>text</div>
//     - inline 'text'와 block <p>가 섞이면
//     - Blink가 익명 블록으로 inline을 감쌈
LayoutBlockFlow <div>
├─ LayoutBlockFlow [anonymous]  ← DOM에 없음!
│  └─ LayoutText "text"
├─ LayoutBlockFlow <p>
│  └─ LayoutText "block"
└─ LayoutBlockFlow [anonymous]
   └─ LayoutText "text"
```

### LayoutNG와 이름 변경

```
구 RenderTree 시대 (~2018)             현 LayoutTree + LayoutNG (2019~)
─────────────────────                  ─────────────────────────────
RenderObject (레이아웃+페인트 한몸)    LayoutObject (레이아웃)
   ├─ 직접 paint 메서드                   ├─ 레이아웃만 담당
   └─ 두 책임이 얽혀 디버깅 난해          └─ PaintPropertyTree로 페인트 분리

                                       LayoutNG (Next Generation)
                                       - 라인 박스 모델 재작성
                                       - 불변(immutable) fragment
                                       - 멀티스레드 친화
                                       - 캐시 효율 ↑
```

### 메모리 비교

```
DOM Node (Element)        ~250 bytes
LayoutObject (BlockFlow)  ~300~500 bytes (style ref + box model)
ComputedStyle             ~700~1500 bytes (~400개 속성)
```

5000개 가시 요소면 LayoutTree만 1.5~2.5MB. 그래서 가상 스크롤이 필수.

---

## 💻 실험으로 확인하기

### 실험 1 — display:none vs visibility:hidden

```html
<style>
  .item { width:100px; height:30px; }
  .none { display:none; }
  .hidden { visibility:hidden; }
</style>
<div id="c"></div>
<script>
  const c = document.getElementById('c');
  const N = 5000;
  for (let i=0;i<N;i++) {
    const d = document.createElement('div');
    d.className = 'item hidden';   // 또는 'item none'
    d.textContent = 'x';
    c.appendChild(d);
  }
  performance.mark('start');
  for (const d of c.children) d.classList.toggle('hidden');  // 또는 'none'
  // 강제 레이아웃
  c.offsetHeight;
  performance.mark('end');
  performance.measure('toggle', 'start', 'end');
  console.log(performance.getEntriesByName('toggle')[0].duration);
</script>
```

- `visibility` 토글: 페인트 무효화만. 빠름 (~몇 ms).
- `display` 토글: LayoutTree 재구성 + Layout + Paint. 느림 (수십~수백 ms).

단, **초기 렌더링**에서는 `display:none`이 훨씬 가볍다 (LayoutObject 자체 안 만들어짐). 이 비대칭을 이해해야 한다.

### 실험 2 — LayoutTree 시각화

DevTools **Performance** 탭 기록:
- "Recalculate Style" — 스타일 재계산
- "Layout" / "Layout Tree" — 트리 구성 + 레이아웃
- "Pre-paint" / "Paint" — 페인트 단계

`chrome://flags/#enable-experimental-web-platform-features`에서 추가 메트릭을 켤 수 있다.

### 실험 3 — 익명 블록 확인

```html
<div id="x">
  text1
  <p>block</p>
  text2
</div>
<script>
  // DevTools의 Elements > Computed에서 보면
  // text1, text2가 익명 블록에 감싸진 걸 직접 볼 수는 없지만
  // Layout 디버깅을 켜면 확인 가능
</script>
```

`chrome://flags`에서 "Show layout shift regions"나 "Paint flashing" 등을 켜서 시각화.

### 실험 4 — `display: contents`

```html
<style>
  .grid { display: grid; grid: auto / repeat(3, 1fr); gap:8px }
  .wrapper { display: contents; }   /* 자기 박스만 사라짐 */
  .cell { padding:8px; background:#eee }
</style>
<div class="grid">
  <div class="wrapper">
    <div class="cell">A</div>
    <div class="cell">B</div>
  </div>
  <div class="cell">C</div>
</div>
```

`.wrapper`는 LayoutObject가 생성되지 않지만, 자식들은 부모 `.grid`의 직계 자식처럼 배치된다.

---

## ⚡ 성능 임팩트

| 작업 | 시간 (5000 노드 기준) |
|---|---|
| 스타일 재계산 (전체) | ~30~80 ms |
| LayoutTree 구성 | ~10~30 ms |
| 레이아웃 (Layout) | ~20~60 ms |
| 페인트 (Paint) | ~5~20 ms |
| `display:none` → 표시 토글 | 전체 파이프라인 다시 |
| `visibility` 토글 | 페인트만 (~5~10 ms) |
| `opacity` / `transform` 변경 | 합성만 (~1~3 ms, GPU) |

| 메모리 | 1만 가시 노드 |
|---|---|
| DOM | ~2~4 MB |
| LayoutTree | ~3~5 MB |
| ComputedStyle | ~7~15 MB (공유로 줄어듦) |
| 총 | ~15~25 MB |

**Lighthouse 경고선** — DOM Size 1500+, Layout Tree 깊이 32+ 시 경고.

---

## 🤔 트레이드오프

### LayoutTree를 DOM과 별도로 두는 점
- ✅ 레이아웃 알고리즘에 최적화된 자료구조
- ✅ 의사 엘리먼트, 익명 박스 자연스럽게 표현
- ✅ `display:none` 같은 케이스에서 메모리/계산 절약
- ❌ DOM 변경 → LayoutTree 동기화 비용
- ❌ DOM 노드와 LayoutObject 매핑 추적 필요

### `display:none` 사용
- ✅ 메모리 절약, 자식 LayoutObject 생성 안 함
- ✅ 레이아웃 참여 안 함 → 초기 렌더링 빠름
- ❌ 다시 보이려면 LayoutTree 재구성 (느림)
- ❌ 트랜지션 못 걸음 (박스가 없으니까)

### `visibility:hidden` 사용
- ✅ 토글 빠름 (페인트만 영향)
- ✅ 공간 유지 → 레이아웃 깜빡임 없음
- ✅ 트랜지션 가능
- ❌ 자식 모두 LayoutObject 생성 → 초기 비용
- ❌ 메모리 절약 효과 없음

### `display:contents`
- ✅ 래퍼 박스 제거로 그리드/플렉스에 자연스럽게 참여
- ✅ 시맨틱 마크업 유지하면서 시각적 박스 제거
- ❌ 일부 a11y 이슈 (구형 브라우저 스크린리더)
- ❌ border/background는 사라짐

---

## 📌 핵심 정리

```
┌─ LayoutTree (구 RenderTree)
│   = DOM + ComputedStyle 결합 결과
│   = 화면에 박스가 생기는 노드만 포함
│   = 의사 엘리먼트(::before/::after), 익명 블록 포함
│
├─ DOM 노드 ≠ LayoutObject
│   • <head>, <title>, <style>: LayoutObject 없음
│   • display:none: LayoutObject 없음
│   • ::before, ::after: DOM에 없는데 LayoutObject 있음
│   • 익명 블록: 자동 생성
│
├─ display:none vs visibility:hidden
│   display:none      → 트리에서 제외, 공간 없음, 토글 비용 큼
│   visibility:hidden → 트리에 포함, 공간 차지, 토글 페인트만
│   display:contents  → 자기 박스만 제거, 자식은 부모로 승격
│
├─ 파이프라인
│   DOM + CSSOM → Style Recalc → LayoutTree → Layout → Paint
│
├─ 이름 변경 (2019~)
│   RenderTree → LayoutTree (LayoutNG 도입)
│   페인트는 PaintPropertyTree로 분리
│
└─ 메모리
    Element ~250B, LayoutObject ~400B, ComputedStyle ~1KB
    1만 노드 ≈ 15~25MB
```

---

## 🤔 생각해볼 문제

**Q1.** `<details>` 요소가 닫혀 있을 때, 내부 자식 노드들은 LayoutTree에 포함될까?

> 💡 **해설**
> 닫힌 `<details>`의 내용은 사용자 에이전트 스타일시트에서 `display:none`과 유사한 처리를 받아 **LayoutTree에서 제외**된다. 그래서 닫힌 details 안에 무거운 컨텐츠를 두어도 초기 렌더링이 가볍다. 사용자가 열면 그제서야 LayoutTree에 추가되고 레이아웃이 일어난다. 이런 점에서 `<details>`는 "lazy 콘텐츠" 패턴을 시맨틱하게 구현하는 좋은 방법이다. 단, 검색 엔진은 닫혀 있어도 내용을 본다.

**Q2.** React에서 `{condition && <Component />}`로 조건부 렌더링을 하는 것과, `<div style={{display: condition ? 'block' : 'none'}}><Component /></div>`로 처리하는 것은 LayoutTree 관점에서 어떻게 다른가?

> 💡 **해설**
> 전자는 condition이 false면 **DOM 자체가 없으므로** LayoutObject는 물론 DOM 노드도 만들어지지 않는다. 메모리/초기 비용 최소. 후자는 DOM 노드는 항상 존재하고 ComputedStyle도 계산되며, display 토글만 일어난다. 자주 토글되는 패널이면 후자가 **재마운트 비용**(이벤트 리스너, 상태 초기화)을 피해 유리할 수 있다. 하지만 거의 안 보이는 컴포넌트라면 전자가 압도적으로 가볍다. 트레이드오프를 의식적으로 선택해야 한다.

**Q3.** 어떤 페이지에서 LayoutTree 깊이가 50을 넘어가면 어떤 문제가 생길까?

> 💡 **해설**
> 깊이가 깊을수록 **스타일 재계산과 레이아웃이 재귀적으로 더 많이 호출**되어 시간이 증가한다. 또한 스택 사용량 증가로 메인 스레드 캐시 효율이 떨어진다. 무엇보다 셀렉터 매칭 시 부모 체인을 거슬러 올라가는 비용(`.parent .child`)이 누적된다. Lighthouse는 깊이 32 이상에서 경고를 띄운다. 보통 과도한 div 중첩(div soup), HOC를 무차별 적용한 React 트리에서 발생하며, 컴포넌트 합성 패턴이나 `display:contents`로 완화할 수 있다.

---

<div align="center">

**[⬅️ 이전: script와 파싱 — async/defer/module](./04-script-parsing-blocking.md)** | **[홈으로 🏠](../README.md)**

</div>
