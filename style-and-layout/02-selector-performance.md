# 셀렉터 성능 — 우→좌 매칭과 무효화 범위

---

## 🎯 핵심 질문

- 브라우저는 왜 `.menu li a` 같은 셀렉터를 **오른쪽부터** 매칭하는가? 직관과 정반대인 이유는?
- `*`, `:nth-child()`, `:not()`, `:has()` 중 가장 비싼 것은 무엇이고 왜인가?
- 스타일 무효화(Style Invalidation)란 무엇이고, 어떤 셀렉터가 무효화 범위를 트리 전체로 번지게 하는가?
- BEM 같은 단일 클래스 네이밍이 성능에 유리한 이유는?
- CSS-in-JS, Tailwind, CSS Modules는 셀렉터 비용 관점에서 어떤 차이가 있는가?

---

## 🔍 왜 이게 존재하는가

스타일 계산의 비용은 두 차원으로 결정된다.

1. **매칭 비용** — 노드 하나에 셀렉터 N개를 시도하는 비용
2. **무효화 범위** — DOM/속성/클래스 변경 시 "다시 매칭해야 할 노드 수"

CSS 셀렉터는 표현력이 높지만, 그 표현력의 대가는 항상 매칭 비용으로 돌아온다. 예를 들어 `:nth-child(odd)`는 형제 노드의 순서를 알아야 하므로, 형제 하나만 추가/삭제돼도 같은 부모 아래 모든 자식이 재매칭 대상이 된다.

이 챕터는 "어떤 셀렉터가 어떤 변경에 얼마나 민감한가"를 다룬다. 즉 **셀렉터 = 비용 × 무효화 범위** 라는 관점.

---

## 😱 흔한 오해 또는 잘못된 사용

**오해 1: "셀렉터는 왼쪽부터 매칭한다"**

```css
.sidebar ul li a span.label { color: blue; }
```

직관적으로는 `.sidebar` → `ul` → `li` → `a` → `span.label` 순으로 좁혀갈 것 같다. 실제로는 **모든 `<span class="label">` 부터** 시작해서 위로 올라간다. 페이지에 `span.label`이 1000개 있으면 1000번의 조상 추적이 발생한다.

```css
/* 이런 식이 더 나쁘다 */
* { box-sizing: border-box; }      /* universal — 모든 노드 검사 */
div > * + * { margin-top: 1rem; }  /* 형제 셀렉터 — 형제 바뀔 때 재매칭 */
```

**오해 2: `:has()`는 그냥 편한 셀렉터**

```css
/* 부모 선택자 */
article:has(img) { padding: 20px; }

/* 더 복잡해지면 */
.form:has(input:invalid) .submit-btn { opacity: 0.5; }
```

`:has()`는 강력하지만 **자식 변경이 부모 매칭을 무효화**한다. 폼 안에서 input 하나의 valid 상태가 바뀔 때마다 `.form`이 재매칭되고, 거기서 `.submit-btn`까지 다시 평가된다.

**오해 3: "CSS 셀렉터 성능은 무시해도 된다"**

작은 페이지에선 사실이다. 그러나 **수만 노드의 대시보드, 디자인 시스템의 깊은 컴포넌트 트리**에서는 한 프레임을 통째로 먹는다. 더 큰 문제는 무효화 범위다.

```js
// 이 한 줄이 1000개 노드의 재매칭을 트리거할 수 있다
document.querySelector('.row').classList.toggle('selected');
// 만약 CSS에 ".row.selected ~ .row { ... }" 같은 형제 셀렉터가 있다면
```

---

## ✨ 올바른 이해와 패턴

**1. 셀렉터를 짧게, 단일 클래스 위주로**

```css
/* Bad — 깊은 descendant */
.app .main .panel .header .title { font-size: 18px; }

/* Good — BEM 평탄 네이밍 */
.panel__header-title { font-size: 18px; }
```

**2. 우→좌 매칭에 유리한 "key selector" 고르기**

매칭의 시작점은 **셀렉터의 가장 오른쪽 단순 셀렉터**(key selector)다. 이게 좁을수록 후보가 적다.

```css
/* Bad — key가 div (모든 div가 후보) */
.modal div { padding: 8px; }

/* Good — key가 클래스 (해당 클래스 노드만 후보) */
.modal-cell { padding: 8px; }
```

**3. 무효화 범위가 좁은 셀렉터**

```
좁은 무효화 (선호)
├── .foo                    클래스 변경 → 해당 노드만
├── #bar .foo               조상 클래스 + 자기 클래스
└── .foo:hover              hover만 — 자기 노드

넓은 무효화 (주의)
├── .a + .b                 형제 추가/삭제로 재매칭
├── .a ~ .b                 형제 전체 영향
├── :nth-child(n)           형제 순서 변경에 민감
├── :has(...)               자손 변경이 부모 무효화
└── [attr~="..."]           속성 변경에 광범위 영향
```

**4. 다이어그램으로 본 매칭 흐름**

```
CSS: .menu li.active a { color: red; }

매칭 시도 (어떤 <a> 노드에 대해):
    <a>                ← key selector "a"부터 시작
     ↑ (parent)
    <li class="active">  ← .active 매칭?
     ↑ (ancestor)
    <ul class="menu">    ← .menu 매칭?
     ↑
    ...

각 <a>마다 위로 올라가며 확인 → 페이지 모든 <a> 수에 비례
```

---

## 🔬 내부 동작 원리

Blink는 셀렉터 매칭을 다음 메커니즘으로 최적화한다.

**1. RuleSet 인덱싱**

```cpp
// 매우 단순화한 의사 코드
struct RuleSet {
  HashMap<AtomicString, RuleVector> id_rules;
  HashMap<AtomicString, RuleVector> class_rules;
  HashMap<AtomicString, RuleVector> tag_rules;
  HashMap<AtomicString, RuleVector> attr_rules;
  RuleVector universal_rules;     // *, [attr]
  RuleVector shadow_host_rules;
};
```

노드에 매칭 시도할 때, key selector의 종류에 따라 해당 버킷만 본다. `div.foo#bar`라면 `#bar` 인덱스에서 후보를 가져오고 → 클래스 → 태그 순으로 좁힌다.

**2. Bloom Filter로 조상 빠른 거부**

`.menu li a`에서 `<a>`의 조상에 `.menu`가 있는지 확인할 때, 매번 부모를 거슬러 올라가지 않는다. 각 노드는 조상의 클래스/태그 집합을 **Bloom Filter**로 캐시한다. 필터에서 빠르게 "없음"으로 거부할 수 있으면 더 이상 올라가지 않는다.

**3. Style Invalidation Set**

이게 핵심이다. Blink는 CSS 파싱 시점에 각 규칙을 분석해 **"이 클래스/속성이 바뀌면 어떤 자손이 영향받는가"** 를 미리 계산해 둔다.

```cpp
// 의사 코드
class InvalidationSet {
  HashSet<AtomicString> classes;       // 이 클래스 변경 시 무효화
  HashSet<AtomicString> attributes;
  HashSet<AtomicString> tag_names;
  bool whole_subtree_invalid_ = false; // 서브트리 전체?
};
```

```css
.foo .bar { color: red; }
/* → .foo의 InvalidationSet에 ".bar"가 들어감
   → 어떤 노드가 .foo 클래스를 얻거나 잃으면
     그 서브트리에서 .bar 노드만 다시 매칭 */
```

```css
.foo * { color: red; }
/* → whole_subtree_invalid_ = true
   → .foo 변경 시 서브트리 전체 재매칭 (매우 비쌈) */
```

**4. NeedsStyleRecalc 플래그 전파**

클래스 토글 → InvalidationSet 조회 → 영향받는 자손에 `SetNeedsStyleRecalc()` → 다음 프레임의 `UpdateStyleAndLayoutTree()`에서 해당 노드만 재계산.

**Performance 탭에서 보기**: DevTools "Experiments"에서 "Selector Stats"를 켜면 Recalc Style 막대를 클릭했을 때 어떤 셀렉터가 몇 번 매칭됐는지 표로 볼 수 있다.

---

## 💻 실험으로 확인하기

**실험 1: 셀렉터 종류별 비용 비교**

```html
<style id="rules"></style>
<div id="root"></div>
<script>
const root = document.getElementById('root');
for (let i = 0; i < 5000; i++) {
  root.insertAdjacentHTML('beforeend',
    `<div class="a"><div class="b"><span class="c">${i}</span></div></div>`);
}

function measure(label, css) {
  document.getElementById('rules').textContent = css;
  performance.mark('s');
  document.body.classList.toggle('on');
  // 강제 계산
  getComputedStyle(root).color;
  performance.mark('e');
  const m = performance.measure(label, 's', 'e');
  console.log(label, m.duration.toFixed(2), 'ms');
}

measure('단일 클래스', '.on .c { color: red; }');
measure('descendant 3단', '.on .a .b .c { color: red; }');
measure('nth-child', '.on .a:nth-child(odd) .c { color: red; }');
measure('universal',    '.on * { color: red; }');
measure(':has()',       '.on .a:has(.c) { color: red; }');
</script>
```

DevTools 콘솔에 출력된 ms를 비교하면 셀렉터 종류별로 수 배~수십 배 차이가 난다.

**실험 2: Selector Stats 활성화**

```
DevTools 설정(F1) → Experiments
→ "Selector stats" 체크
→ Performance 녹화
→ Recalc Style 막대 클릭
→ 하단 "Selector Stats" 탭
```

각 셀렉터의 매칭 시도 횟수, 매칭 성공 횟수, 거부 횟수, 누적 시간이 표시된다. **거부 비율이 높은 셀렉터가 비싼 셀렉터**다.

---

## ⚡ 성능 임팩트

5000 노드 페이지에서 클래스 1개 토글 시 (Apple M1, Chrome 120 측정 예시):

| 셀렉터 패턴 | Recalc 시간 |
|------------|------------|
| `.on .target` | ~0.8 ms |
| `.on .a .b .c` (3단 descendant) | ~2.1 ms |
| `.on .a:nth-child(odd) .c` | ~5.4 ms |
| `.on .a:has(.c)` | ~12 ms |
| `.on *` (universal) | ~18 ms |
| `.on [data-state] [data-active]` | ~9 ms |

대규모 SPA에서는 한 번에 여러 셀렉터가 토글되므로, 평소 보이지 않던 비용이 누적 50~100ms로 폭증할 수 있다.

---

## 🤔 트레이드오프

**✅ 짧고 평탄한 셀렉터의 장점**
- 매칭 비용 최소
- 무효화 범위가 노드 단위로 좁음
- BEM/Atomic CSS와 자연스럽게 결합
- Bloom Filter / 인덱스 활용 극대화

**❌ 단점**
- HTML이 클래스 이름으로 길어짐
- "구조적 의미"가 CSS에 안 보임 → 가독성 저하

**✅ 표현력 있는 셀렉터(:has, :nth, ~)의 장점**
- HTML을 안 건드리고 복잡한 패턴 처리
- 디자인 시스템에서 콘텐츠 적응형 스타일링

**❌ 단점**
- 매칭 비용과 무효화 범위가 동시에 커짐
- 디버깅 난도 상승

**⚖️ 균형점**
- "거의 모든 규칙"은 단일/이중 클래스 위주
- 표현력 셀렉터는 **드물게**, **격리된 컴포넌트 내부**에서만
- CSS-in-JS, Tailwind, CSS Modules는 자연스럽게 평탄 셀렉터로 떨어짐

---

## 📌 핵심 정리

```
[ Selector Performance 핵심 정리 ]

1. 매칭은 우→좌
   key selector(가장 오른쪽)부터 시작 → 조상으로 올라감
   key가 좁을수록 후보 수가 적다

2. 비용 = 매칭 비용 × 무효화 범위
   - 매칭 비용: 셀렉터 깊이, pseudo class 복잡도
   - 무효화 범위: 어떤 변경에 얼마나 많은 노드가 재계산되나

3. 비싼 패턴 (피하기)
   *, .a > * + *, :nth-child, :has, [attr~="..."]
   descendant 깊이 3단 이상

4. 안전한 패턴 (선호)
   단일 클래스, BEM 평탄 네이밍
   key selector는 클래스 또는 ID

5. 진단 도구
   DevTools Experiments → "Selector stats"
   Recalc Style 막대 클릭 → 매칭 통계
```

---

## 🤔 생각해볼 문제

**Q1.** 다음 두 셀렉터 중 어떤 게 더 좋은가? 이유는?

```css
/* A */ nav ul li a { color: blue; }
/* B */ .nav-link { color: blue; }
```

> 💡 **해설**
> B가 압도적으로 좋다. A는 key selector가 `a`라 페이지의 모든 `<a>`에서 매칭이 시작되고, 4단계 조상 추적이 필요하다. B는 key가 클래스 `.nav-link`라 해당 클래스 노드 후보만 보고 매칭이 끝난다. 무효화 범위도 B는 해당 노드 자신뿐이다. 모든 `<a>`가 네비게이션 안에 있는 게 아닌 한 A는 낭비.

**Q2.** 다음 코드의 문제는?

```js
// 사이드바 폴딩 토글
sidebar.addEventListener('click', () => {
  document.body.classList.toggle('sidebar-collapsed');
});
```

```css
body.sidebar-collapsed .main-content { margin-left: 60px; }
body.sidebar-collapsed .header h1 { font-size: 14px; }
body.sidebar-collapsed .footer { padding: 4px; }
/* ...수십 개의 body.sidebar-collapsed 규칙 */
```

> 💡 **해설**
> `body`에 클래스를 붙이는 패턴은 전체 페이지의 무효화를 유발한다. 모든 노드가 잠재적으로 `body.sidebar-collapsed`의 자손이므로 Blink는 광범위한 재매칭을 트리거할 수 있다. 더 나은 방법은 **상태 클래스를 가장 좁은 공통 조상에 붙이기**. 예를 들어 `<div class="app sidebar-collapsed">`를 토글하면 무효화 범위가 그 서브트리로 제한된다. 더 좋은 방법은 `contain: layout style` (다음 챕터들).

**Q3.** `:has()` 사용 시 성능 함정을 피하려면?

> 💡 **해설**
> (1) 가능한 한 **선택 대상(key selector)에만 :has를 쓰지 말고**, 그 결과를 더 좁히는 클래스를 함께 사용한다. 예: `.form:has(input:invalid)` 보다 `.form.has-invalid` 클래스를 JS로 토글. (2) :has 안의 셀렉터는 **자식 변경에 민감**하므로, 자식이 자주 바뀌는 컴포넌트(타이핑, 애니메이션)에는 피한다. (3) Blink는 `:has()`에 대해 별도의 invalidation tracking을 하지만, 비용이 0은 아니다. 필요한 곳에만 신중히 사용.

---

<div align="center">

**[⬅️ 이전: 스타일 계산](./01-style-calculation.md)** | **[다음: 레이아웃(Reflow) ➡️](./03-layout-reflow.md)**

</div>
