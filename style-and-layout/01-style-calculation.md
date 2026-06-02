# 스타일 계산 — Recalc Style은 왜 보라색인가

---

## 🎯 핵심 질문

- 브라우저는 어떻게 `div.card > p.title` 같은 셀렉터를 수천 개의 노드에 매칭시키는가?
- Cascade(계단식)와 상속(Inheritance) 규칙은 정확히 어떤 순서로 적용되는가?
- "Computed Style"은 우리가 작성한 CSS와 무엇이 다른가? `em`, `%`, `inherit`은 언제 해소되는가?
- Performance 탭에 찍히는 보라색 막대 "Recalculate Style"은 정확히 무엇을 측정하는가?
- 1만 개 노드를 가진 페이지에서 `body { color: red }` 한 줄만 바꿔도 왜 5ms가 걸리는가?

---

## 🔍 왜 이게 존재하는가

브라우저는 HTML 파싱이 끝나면 DOM 트리를 만든다. 하지만 DOM 노드만으로는 화면에 그릴 수 없다. 각 노드가 **어떤 색, 어떤 크기, 어떤 폰트, 어떤 마진을 가지는가**를 결정해야 한다. 이 결정 과정이 바로 **스타일 계산(Style Calculation)** 이다.

문제는 CSS의 표현력이다. 우리는 다음과 같이 작성한다.

```css
.card { color: black; font-size: 16px; }
.card.highlighted > p { color: red; }
article p:first-child { font-weight: bold; }
@media (max-width: 768px) { .card { font-size: 14px; } }
```

여기서 `.card.highlighted > p`가 페이지의 어떤 `<p>`에 적용될지 미리 알 수 없다. 또한 `font-size: 1.2em`처럼 부모를 참조하는 단위, `inherit`처럼 명시적 상속, `var(--primary)` 같은 커스텀 속성까지 얽혀 있다. 브라우저는 이 모든 것을 풀어 각 노드마다 **단 하나의 확정된 스타일 값 집합(Computed Style)** 을 만들어야 한다.

스타일 계산이 별도 단계로 존재하는 이유는 명확하다. **레이아웃은 폰트 크기, 박스 사이즈, display 값이 확정돼야 시작할 수 있다.** 그 전에 모든 노드의 스타일이 "수치"로 환산돼야 한다.

---

## 😱 흔한 오해 또는 잘못된 사용

흔한 오해 1: "CSS는 선언적이니까 비용이 없다"

```html
<!-- 1만 개 div -->
<div class="item"></div>
<div class="item"></div>
...
```

```js
// 클래스 하나 토글했을 뿐인데...
document.body.classList.add('dark-mode');
```

```css
/* 이런 셀렉터가 수백 개 있다면 */
body.dark-mode .item:nth-child(odd) { background: #222; }
body.dark-mode .item:hover .icon { color: red; }
body.dark-mode .sidebar > ul li a span { color: white; }
```

`body`에 클래스를 붙이는 한 줄이지만, 브라우저는 **모든 `.item` 노드에 대해 매칭을 다시 시도**해야 한다. 1만 노드 × 셀렉터 N개 = 거대한 비용.

흔한 오해 2: "Computed Style은 그냥 `style` 속성"

```js
element.style.fontSize    // "" (인라인 스타일만)
getComputedStyle(element).fontSize  // "16px" (실제 적용된 값)
```

`getComputedStyle()`은 단순한 게터가 아니다. 호출 시점에 **펜딩된 스타일 변경을 강제로 계산**시키는 동기 작업이다. 루프 안에서 100번 호출하면 100번 재계산이 발생할 수 있다.

흔한 오해 3: "셀렉터는 왼쪽부터 매칭한다"

```css
.menu li a { color: blue; }
```

직관적으로는 `.menu`를 찾고 → 그 안에서 `li`를 찾고 → 그 안에서 `a`를 찾을 것 같다. 실제로는 정반대다. 브라우저는 **모든 `<a>`부터 시작**해서 위로 올라가며 매칭한다.

---

## ✨ 올바른 이해와 패턴

스타일 계산은 다음 4단계로 진행된다.

```
┌──────────────────────────────────────────────────────────────┐
│ 1. 셀렉터 매칭 (Selector Matching)                            │
│    각 노드에 대해 어떤 규칙이 적용되는지 찾는다              │
│                                                              │
│ 2. 캐스케이드 (Cascade)                                       │
│    여러 규칙이 충돌하면 우선순위로 정렬                       │
│    Origin > !important > Specificity > Source Order          │
│                                                              │
│ 3. 상속 (Inheritance)                                         │
│    값이 없는 상속 가능 속성은 부모에서 가져온다              │
│                                                              │
│ 4. 계산 (Computed Value 산출)                                 │
│    em → px, % → 절대값, var() 해소, inherit 처리             │
└──────────────────────────────────────────────────────────────┘
```

캐스케이드 우선순위는 다음 순서로 결정된다.

```
높음 ↑
  1. !important (User Agent)
  2. !important (User)
  3. !important (Author)
  4. Author 일반 규칙
  5. User 일반 규칙
  6. User Agent 일반 규칙
낮음 ↓

같은 Origin 내에서는:
  Specificity → Source Order
```

Specificity 계산은 `(인라인, ID, 클래스/속성/가상클래스, 요소/가상요소)` 4-tuple로 비교한다.

```css
#header .nav li:hover a    /* (0, 1, 2, 2) */
.menu .item a              /* (0, 0, 3, 1) */
/* 첫 번째가 이긴다 */
```

올바른 패턴: **셀렉터를 짧고 구체적으로**

```css
/* 나쁨: 우→좌 매칭 시 모든 a를 검사 */
.sidebar ul li a span { ... }

/* 좋음: 단일 클래스 매칭 */
.sidebar-link-label { ... }
```

---

## 🔬 내부 동작 원리

Blink(Chromium 렌더링 엔진)의 스타일 파이프라인 핵심 컴포넌트:

```
┌─────────────┐    ┌─────────────────┐    ┌──────────────┐
│ StyleSheet  │───▶│ RuleSet         │───▶│ StyleResolver│
│ Contents    │    │ (셀렉터 인덱스)  │    │              │
└─────────────┘    └─────────────────┘    └──────┬───────┘
                                                  │
                                                  ▼
┌─────────────┐    ┌─────────────────┐    ┌──────────────┐
│ DOM Node    │───▶│ MatchedProperties│───▶│ ComputedStyle│
│             │    │ Vector           │    │ (불변 객체)   │
└─────────────┘    └─────────────────┘    └──────────────┘
```

**1. RuleSet 인덱싱**: 파싱된 CSS는 그냥 리스트가 아니라 키별로 인덱싱된 RuleSet에 들어간다. `#id`, `.class`, `tag`, 속성별로 해시 버킷에 분류되어, 노드가 들어왔을 때 **후보 규칙만 빠르게 좁힌다**.

```cpp
// 의사 코드
class RuleSet {
  HashMap<AtomicString, RuleData> id_rules_;
  HashMap<AtomicString, RuleData> class_rules_;
  HashMap<AtomicString, RuleData> tag_rules_;
  Vector<RuleData> universal_rules_;
};
```

**2. StyleResolver**: 노드 하나에 대해
- 해당 노드의 클래스/ID/태그로 후보 규칙을 가져온다
- 각 후보의 셀렉터를 **우→좌**로 매칭 시도
- 매칭된 것들을 `MatchedProperties` 리스트에 모은다
- Cascade 규칙으로 정렬하고 충돌을 해결
- 상속과 단위 변환을 거쳐 `ComputedStyle` 객체 생성

**3. NeedsStyleRecalc 플래그**: DOM이 바뀌거나 클래스가 토글되면 영향받는 노드에 `SetNeedsStyleRecalc()`가 호출된다. 이후 다음 렌더링 프레임에서 `Document::UpdateStyleAndLayoutTree()`가 트리를 순회하며 플래그가 선 노드들만 재계산한다.

**왜 보라색인가**: Chrome DevTools Performance 탭에서 "Recalculate Style"은 보라색(`#9C27B0` 계열)으로 표시된다. 이는 `Document::UpdateStyle()` 호출 구간을 추적한 것으로, 위 파이프라인 전체에서 소요된 시간을 의미한다. JavaScript(노란색), Layout(보라/파랑 계열), Paint(초록)와 색으로 구분된다.

---

## 💻 실험으로 확인하기

**실험 1: Recalc Style 시간 측정**

```html
<style>
  .item { padding: 4px; color: #333; }
  .dark .item { color: #fff; background: #222; }
</style>

<div id="root"></div>
<script>
const root = document.getElementById('root');
for (let i = 0; i < 10000; i++) {
  const d = document.createElement('div');
  d.className = 'item';
  d.textContent = i;
  root.appendChild(d);
}

// 측정 시작
console.time('toggle');
document.body.classList.add('dark');
// getComputedStyle을 호출해 스타일 계산을 강제로 동기화
getComputedStyle(root.firstChild).color;
console.timeEnd('toggle');
</script>
```

Performance 탭을 녹화한 뒤 토글 직후의 **보라색 막대**를 확인. 노드 수에 비례해 늘어나는 것을 볼 수 있다.

**실험 2: Rendering 패널의 Paint Flashing은 도움이 안 됨**

Recalc Style은 Paint가 아니므로 Paint Flashing으로는 안 보인다. 대신 **DevTools > More tools > Rendering > "Layout Shift Regions"** 도 아니다. 정확한 도구는 **Performance Insights** 패널의 "Recalculate Style" 항목.

**실험 3: 셀렉터 매칭 통계**

```
Performance 녹화 후 Recalc Style 막대 클릭
→ Summary 탭에 "Elements affected" 표시
→ Bottom-Up 탭에서 어떤 스타일시트가 비용을 유발했는지 확인
```

---

## ⚡ 성능 임팩트

| 시나리오 | 노드 수 | Recalc 시간 (Apple M1, Chrome 120) |
|---------|--------|-----------------------------------|
| 단순 클래스 토글, 셀렉터 ~50개 | 1,000 | ~1.5 ms |
| 단순 클래스 토글, 셀렉터 ~50개 | 10,000 | ~12 ms |
| 복잡 셀렉터 (`:nth-child`, descendant) | 10,000 | ~35 ms |
| 전역 `body.dark *` 같은 universal | 10,000 | ~80 ms |

60fps 예산은 한 프레임당 **16.67ms**. Recalc Style만으로 절반 이상을 먹으면 다음 프레임은 이미 망한다.

특히 **상속 속성(color, font-*, line-height)** 을 루트 가까이에서 바꾸면 모든 자손이 다시 계산된다. 비상속 속성(background, border)을 같은 위치에서 바꾸는 것보다 훨씬 비싸다.

---

## 🤔 트레이드오프

**✅ 장점 (스타일 계산 단계가 분리된 덕분에)**
- CSS를 선언적으로 작성하면서도 한 번에 모든 노드에 일관 적용
- 캐스케이드/상속/단위 환산이 자동 처리
- ComputedStyle은 불변 객체로 공유되어 메모리 효율 (StyleSharing 최적화)

**❌ 단점**
- DOM이 크고 셀렉터가 복잡하면 한 프레임을 통째로 먹는다
- `getComputedStyle()` 한 줄이 동기 계산을 강제할 수 있다
- 상속 속성을 루트에서 바꾸면 전역 비용

**⚖️ 균형점**
- 셀렉터는 **단일 클래스 위주**, BEM 같은 평탄한 네이밍이 유리
- 토글은 **가능한 한 좁은 서브트리**에 적용 (`.dark-mode`를 body가 아닌 패널에만)
- 빈번한 토글이 필요하면 `contain` 속성으로 무효화 범위 격리 (다음 챕터들)

---

## 📌 핵심 정리

```
[ Style Calculation 핵심 정리 ]

1. 단계
   파싱된 CSS → RuleSet 인덱싱 → 노드별 매칭 →
   Cascade 정렬 → 상속 해소 → Computed Value 산출

2. Computed Style ≠ 작성한 CSS
   em/%, var(), inherit이 모두 절대값으로 환산된 결과

3. Performance 탭의 보라색 막대
   = Document::UpdateStyle() 소요 시간
   = (영향받은 노드 수) × (셀렉터 매칭 비용)

4. 비용을 키우는 요인
   - 깊고 복잡한 셀렉터
   - 루트 가까이에서 토글
   - 상속 속성 변경
   - getComputedStyle() 동기 호출

5. 줄이는 방법
   - 셀렉터를 단일 클래스로 평탄화
   - 토글 범위를 좁은 서브트리로 제한
   - 변경 직전에 읽기 작업을 모두 끝내기
```

---

## 🤔 생각해볼 문제

**Q1.** 다음 두 CSS 중 어느 쪽이 `body.dark` 토글 시 더 비싼가? 이유는?

```css
/* A */
body.dark .panel .content p { color: white; }

/* B */
body.dark p.content-text { color: white; }
```

> 💡 **해설**
> A가 더 비싸다. 우→좌 매칭이므로 둘 다 모든 `<p>`에서 시작하지만, A는 위로 올라가며 `.content` → `.panel` → `body.dark`까지 3단계를 확인해야 한다. B는 `.content-text` 클래스 매칭과 `body.dark` 조상 확인만 필요하다. 또한 Blink의 RuleSet 인덱싱이 B는 클래스 키로 더 좁은 후보군을 만든다.

**Q2.** `element.style.width = '100px'` 직후 `getComputedStyle(element).width`를 호출하면 무엇이 일어나는가?

> 💡 **해설**
> 브라우저는 스타일 변경을 펜딩 상태로 두고 다음 프레임에 한꺼번에 처리하려 한다. 그러나 `getComputedStyle()`은 **최신 값**을 반환해야 하므로, 펜딩된 스타일 재계산을 **즉시 동기적으로** 수행한다. 이를 흔히 "forced style/layout"이라 부르며, 루프 안에서 이런 호출이 반복되면 Layout Thrashing의 원인이 된다. (자세한 내용은 04장)

**Q3.** 10,000개 노드 중 단 1개의 클래스만 바꿨는데도 Recalc Style이 50ms 걸린다. 가능한 원인을 셋 이상 들어보라.

> 💡 **해설**
> (1) 변경한 노드가 자손에게 상속되는 속성을 바꿔서 모든 자손이 재계산 대상이 됐다. (2) 사용 중인 CSS에 `body *` 같은 universal 셀렉터나 `:has()` 같은 형제/부모 의존 셀렉터가 많아 무효화 범위가 트리 전체로 번졌다. (3) 변경된 클래스가 attribute selector(`[data-state=...]`) 같은 광범위한 규칙의 트리거였다. (4) 스타일시트 자체가 매우 크고 인덱싱되지 않은 규칙(예: `:not(...)` 조합)이 많다. 진단은 Performance 탭에서 "Selector Stats" 실험 기능을 활용.

---

<div align="center">

**[다음: 셀렉터 성능 ➡️](./02-selector-performance.md)**

</div>
