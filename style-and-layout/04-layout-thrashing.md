# 강제 동기 레이아웃 — Layout Thrashing

---

## 🎯 핵심 질문

- "Forced Reflow"는 정확히 무엇이고, 왜 한 줄의 JS가 16ms 예산을 다 먹는가?
- 읽기/쓰기를 어떤 순서로 섞으면 N번의 강제 레이아웃이 발생하는가?
- Performance 탭에서 어떻게 Layout Thrashing을 식별하는가? 보라색 경고 삼각형의 의미는?
- FastDOM 패턴이 어떻게 N번을 1번으로 줄이는가?
- React/Vue 같은 프레임워크는 이 문제를 어떻게 다루는가?

---

## 🔍 왜 이게 존재하는가

브라우저는 똑똑하다. 우리가 `style.width`, `style.height`, `style.padding`을 연달아 바꿔도 **즉시 레이아웃하지 않는다**. 대신 변경 사항을 큐에 모아뒀다가 다음 프레임(또는 강제 시점)에 **한 번에** 처리한다. 이게 정상적인 배칭이다.

문제는 우리가 **결과를 묻는 순간** 발생한다.

```js
element.style.width = '200px';
const h = element.offsetHeight;  // ← 여기서 멈춤
```

`offsetHeight`는 정확한 값을 돌려줘야 한다. 펜딩된 `width: 200px`을 무시하면 거짓말이 된다. 그래서 브라우저는 **그 자리에서 동기적으로** Recalc Style → Layout을 돌린다. 이게 **Forced Synchronous Layout (Forced Reflow)** 다.

이게 루프 안에서 일어나면 **Layout Thrashing**: 매 반복마다 쓰기 → 강제 읽기 → 또 쓰기 → 또 강제 읽기 → ... N번의 풀 레이아웃이 직렬로 실행된다. 60fps 예산 16ms를 한 함수가 통째로 먹는 가장 흔한 원인이다.

이 챕터가 챕터 3 전체에서 가장 실용적인 이유: **이 한 가지 패턴만 알고 고쳐도 실무에서 가장 자주 만나는 성능 문제를 해결한다.**

---

## 😱 흔한 오해 또는 잘못된 사용

**최악의 패턴: 읽기/쓰기 교차**

```js
// ❌ Bad — Layout Thrashing 교과서적 예시
function resizeAll(items) {
  for (const item of items) {
    const width = item.offsetWidth;        // 읽기 (강제 동기 레이아웃)
    item.style.width = (width * 1.5) + 'px';  // 쓰기 (dirty)
    // 다음 반복:
    // - 다음 item.offsetWidth는 펜딩 쓰기를 강제로 계산시킴
    // - 100개 아이템 = 100번의 풀 레이아웃
  }
}
```

Performance 녹화하면 보라색 Layout 막대가 100개 빼곡히 찍힌다. 각 막대 좌상단에 **빨간 경고 삼각형**이 붙는다 — "Forced reflow is a likely performance bottleneck".

**또 다른 흔한 케이스**

```js
// ❌ jQuery 시절부터 살아남은 패턴
$('.box').each(function() {
  $(this).width($(this).parent().width() / 2);
  $(this).height($(this).width());  // width 방금 set한 거 다시 읽음
});
```

```js
// ❌ "스크롤 위치 동기화" 흔한 실수
elements.forEach(el => {
  el.style.transform = `translateY(${window.scrollY}px)`;  // 쓰기
  console.log(el.getBoundingClientRect().top);              // 강제 읽기
});
```

```js
// ❌ 리사이즈 핸들러 — 60fps에 N번 트리거
window.addEventListener('resize', () => {
  document.querySelectorAll('.responsive').forEach(el => {
    el.style.width = window.innerWidth + 'px';
    el.style.fontSize = (el.offsetWidth / 20) + 'px';  // 방금 쓴 width 읽음
  });
});
```

**오해: "측정만 하면 안전하다"**

```js
// 읽기만 하니까 괜찮다고 생각하지만...
items.forEach(item => {
  console.log(item.offsetTop);  // 첫 호출만 강제 레이아웃
                                 // 이후엔 캐시된 레이아웃 재사용
});
```

이건 실제로 한 번만 강제 레이아웃 후 나머지는 캐시 히트. 그러나 중간에 어떤 코드라도 DOM을 변경(다른 핸들러, async 콜백)하면 다시 강제됨. **읽기 자체보다 "읽기 + 쓰기 교차"가 문제**다.

---

## ✨ 올바른 이해와 패턴

핵심 규칙: **읽기를 먼저 다 끝내고, 쓰기를 한꺼번에**

```js
// ✅ Good — 읽기/쓰기 분리
function resizeAll(items) {
  // 1단계: 모든 읽기
  const widths = items.map(item => item.offsetWidth);
  // 2단계: 모든 쓰기
  items.forEach((item, i) => {
    item.style.width = (widths[i] * 1.5) + 'px';
  });
}
```

흐름 비교:

```
❌ Thrashing
  read → write → LAYOUT → read → write → LAYOUT → ... → read → write → LAYOUT
  (100 items = 100 layouts, 직렬)

✅ Batched
  read read read read read read ... write write write write write → LAYOUT
  (100 items = 1 layout, 다음 프레임에)
```

**FastDOM 패턴**

[FastDOM](https://github.com/wilsonpage/fastdom) 같은 라이브러리는 이걸 큐로 강제한다.

```js
import fastdom from 'fastdom';

items.forEach(item => {
  fastdom.measure(() => {
    const w = item.offsetWidth;
    fastdom.mutate(() => {
      item.style.width = (w * 1.5) + 'px';
    });
  });
});
// 내부적으로 모든 measure 콜백을 먼저 실행 → 그 다음 mutate 콜백 일괄 실행
// → 풀 레이아웃 1회로 끝
```

**requestAnimationFrame 활용**

```js
// 더 단순한 패턴
function update() {
  // measure phase
  const measurements = items.map(item => ({
    width: item.offsetWidth,
    height: item.offsetHeight,
  }));
  
  // mutate phase
  requestAnimationFrame(() => {
    items.forEach((item, i) => {
      item.style.width = measurements[i].width * 1.5 + 'px';
    });
  });
}
```

**다이어그램: 호출 순서가 만드는 차이**

```
시간 →

❌ Thrashing (각 칸 = 한 프레임의 일부)
[R][W]🟪[R][W]🟪[R][W]🟪[R][W]🟪...   (보라 = Layout)
  ↑ 각 R이 펜딩 W를 즉시 강제 계산

✅ Batched
[R][R][R][R][R][W][W][W][W][W]🟪
  ↑ 모든 R이 캐시된 레이아웃 사용
              ↑ W는 dirty 마킹만, 실제 Layout은 마지막에 1회
```

---

## 🔬 내부 동작 원리

Blink에서 forced layout이 일어나는 정확한 경로:

```cpp
// element.offsetHeight 접근 시
LayoutUnit Element::offsetHeight() {
  // 펜딩된 스타일/레이아웃이 있는지 확인
  GetDocument().UpdateStyleAndLayoutForNode(this, ...);
  //               ↑ 여기서 동기적으로 풀 파이프라인 실행
  
  if (LayoutBoxModelObject* box = GetLayoutBoxModelObject())
    return AdjustForAbsoluteZoom(box->PixelSnappedOffsetHeight());
  return 0;
}

void Document::UpdateStyleAndLayoutForNode(Node* node, ...) {
  UpdateStyleAndLayoutTreeForNode(node);  // Recalc Style
  UpdateLayout();                          // Layout
}
```

**1. 동기 강제는 어디서 발생하나**

다음 호출들은 모두 펜딩 변경을 즉시 계산시킨다:

```
[기하학적 정보 읽기]
  offsetTop / offsetLeft / offsetWidth / offsetHeight / offsetParent
  clientTop / clientLeft / clientWidth / clientHeight
  scrollTop / scrollLeft / scrollWidth / scrollHeight
  getBoundingClientRect()
  getClientRects()
  innerText (텍스트 measure)
  
[전역 스크롤/뷰포트]
  window.innerWidth/Height
  window.scrollX/Y, scrollTo, scrollBy
  document.elementFromPoint()
  document.scrollingElement
  
[계산된 스타일]
  getComputedStyle(el).<property>
  
[기타]
  IntersectionObserver / ResizeObserver 콜백 (관측 후)
  HTMLInputElement.focus() (포커스 가능 여부 계산)
  range.getBoundingClientRect()
  SVGSVGElement.computeCTM()
```

**2. 왜 "강제"인가**

브라우저는 평소엔 `style.X = Y`를 dirty 플래그만 세우고 끝낸다. 실제 레이아웃은 `BeginMainFrame` 시점(보통 vsync에 맞춰)에 한 번에 처리. 그러나 위 호출들은 **정확한 현재 값**을 약속한 API이므로 펜딩을 다 계산해야 답할 수 있다.

**3. Performance 탭의 시각화**

```
Main thread row:
  ┌─────────────┐  ┌────────────────────────────────────┐
  │ JS function │  │ 🟪 Layout (Forced)                 │
  │             │  │ ⚠️ Forced reflow is a likely       │
  │             │  │    performance bottleneck.         │
  └─────────────┘  └────────────────────────────────────┘
                              ↑
                  보라색 막대 + 빨간 경고 삼각형
                  Summary 탭에 호출 스택과 ms 표시
```

JS 함수 안에 보라색 막대가 끼어 있으면 forced reflow다. 그게 여러 개 연속이면 thrashing.

**4. Microtask와의 관계**

```js
// Promise 콜백 안에서도 동일하게 발생
Promise.resolve().then(() => {
  el.style.width = '200px';
  el.offsetHeight;  // 강제 동기 레이아웃
});
```

ResizeObserver 콜백 안에서 다시 크기를 바꾸면 무한 루프가 될 수도 있어 브라우저가 다음 프레임으로 미루는 메커니즘이 있다(loop detection). 그래도 비용 자체는 발생.

---

## 💻 실험으로 확인하기

**실험 1: Thrashing 직접 재현**

```html
<style>.item { width: 100px; height: 20px; background: #eee; margin: 2px; }</style>
<div id="root"></div>
<script>
const root = document.getElementById('root');
for (let i = 0; i < 500; i++) {
  const d = document.createElement('div');
  d.className = 'item';
  d.textContent = i;
  root.appendChild(d);
}
const items = Array.from(root.children);

function thrash() {
  console.time('thrash');
  for (const it of items) {
    const w = it.offsetWidth;            // 강제 읽기
    it.style.width = (w + 1) + 'px';     // 쓰기
  }
  console.timeEnd('thrash');
}

function batched() {
  console.time('batched');
  const widths = items.map(it => it.offsetWidth);  // 읽기 일괄
  items.forEach((it, i) => {
    it.style.width = (widths[i] + 1) + 'px';        // 쓰기 일괄
  });
  console.timeEnd('batched');
}

thrash();    // 예: 80ms
batched();   // 예: 3ms
</script>
```

직접 실행하면 20~30배 차이가 난다.

**실험 2: Performance 탭 확인**

```
1. DevTools → Performance 녹화 시작
2. 위 thrash() 호출
3. 녹화 중지
4. Main thread에서 thrash 함수 찾기
5. 보라색 막대들 확인 — 각 막대에 ⚠️ 마크
6. 막대 클릭 → Summary 탭에서 호출 스택 확인
   "Forced reflow is a likely performance bottleneck"
```

**실험 3: Performance Insights 패널**

Chrome의 Performance Insights는 자동으로 "Forced reflow" 인사이트를 띄워준다.

```
DevTools → Performance Insights (베타)
→ "Forced reflow" 카드
→ 어떤 함수가, 어떤 줄에서, 몇 번 강제했는지 표시
```

---

## ⚡ 성능 임팩트

500개 아이템 처리 시 (Apple M1, Chrome 120):

| 패턴 | 시간 | 풀 레이아웃 횟수 |
|------|------|------------------|
| 읽기/쓰기 교차 (thrash) | ~80 ms | 500 |
| 읽기/쓰기 분리 (batched) | ~3 ms | 1 |
| FastDOM 큐 | ~3 ms | 1 |
| `requestAnimationFrame` 분리 | ~3 ms | 1 (다음 프레임) |

**비율로 보면 약 25배**. 페이지 노드 수가 늘수록 차이는 더 벌어진다.

실무 케이스:
- 드래그 앤 드롭: 매 mousemove에서 좌표 읽기 + 위치 설정 → thrashing 1순위
- 무한 스크롤: 가시 영역 측정 + 아이템 마운트 → 교차 빈번
- 차트 라이브러리: 축 텍스트 measure + 위치 결정 → 내부에서 thrashing 발생 가능

---

## 🤔 트레이드오프

**✅ 읽기/쓰기 분리의 장점**
- 풀 레이아웃 N회 → 1회 (보통 10~50배 성능)
- 코드 구조가 명확해짐 (measure phase / mutate phase)
- 프레임 예산 16ms 안에 안정적으로 들어옴

**❌ 단점**
- 중간 단계의 정확한 값을 못 봄 (배칭이라 어쩔 수 없음)
- 측정 결과를 저장할 임시 변수/배열 필요
- 의존성이 있는 경우 (A의 결과로 B를 계산) 로직이 복잡해짐

**✅ FastDOM 같은 라이브러리의 장점**
- 큐가 강제되므로 실수 방지
- 컴포넌트가 자기 책임만 알면 됨

**❌ 단점**
- 비동기적이라 디버깅 약간 까다로움
- 의존성 라이브러리 추가

**⚖️ 균형점**
- 짧은 루프라면 직접 분리
- 컴포넌트 다수가 측정/변경에 참여한다면 FastDOM 패턴
- React/Vue 사용 시: 가능한 한 **선언적 props로 표현** → 프레임워크가 배칭 처리

---

## 📌 핵심 정리

```
[ Layout Thrashing 핵심 정리 ]

1. 정의
   읽기(geometry) ↔ 쓰기(style) 교차가
   한 프레임 안에 N번의 동기 레이아웃을 강제

2. 트리거 호출
   offsetXxx, clientXxx, scrollXxx, getBoundingClientRect,
   getComputedStyle, innerText
   → 펜딩 변경을 즉시 동기로 계산시킴

3. 해결 패턴 (Read → Write)
   모든 측정을 먼저, 모든 변경을 나중에
   for (read) {} → for (write) {}
   풀 레이아웃 N회 → 1회

4. 도구 / 라이브러리
   FastDOM: measure / mutate 큐
   requestAnimationFrame: 다음 프레임으로 미루기
   ResizeObserver: resize 이벤트보다 안전

5. 진단
   Performance 탭 → 보라색 막대 + ⚠️ 삼각형
   Performance Insights → "Forced reflow" 카드

6. 면접 한 줄
   "offsetHeight 한 줄은 단순 게터가 아니라
    펜딩 스타일/레이아웃을 동기로 강제 계산하는 호출이다"
```

---

## 🤔 생각해볼 문제

**Q1.** 다음 코드의 forced reflow 횟수는?

```js
const els = document.querySelectorAll('.row');
els.forEach(el => {
  const top = el.offsetTop;
  el.style.transform = `translateY(${top + 10}px)`;
});
```

> 💡 **해설**
> 정답은 **1회**. `transform`은 레이아웃을 트리거하지 않는다(Composite만). 따라서 각 반복의 `el.offsetTop`은 첫 호출에서만 강제 레이아웃하고, 이후엔 캐시된 값을 사용. 만약 `style.top`이었다면 매 반복 forced reflow → N회. 이 미묘한 차이가 transform 사용을 권장하는 핵심 이유.

**Q2.** 다음 코드를 thrashing 없이 고쳐라.

```js
// 모든 .card의 높이를 가장 큰 카드에 맞추기
const cards = document.querySelectorAll('.card');
cards.forEach(c => c.style.height = 'auto');
let max = 0;
cards.forEach(c => {
  if (c.offsetHeight > max) max = c.offsetHeight;
});
cards.forEach(c => c.style.height = max + 'px');
```

> 💡 **해설**
> 실제로 위 코드는 이미 비교적 좋은 편이다 — 첫 forEach 후 두 번째 forEach에서 measure만 하고, 세 번째에서 write만 한다. 강제 레이아웃은 두 번째 시작 시 1회 발생. 더 개선한다면 measure를 배열에 저장하지 말고(이미 max만 필요) 그대로 두되, `style.height = 'auto'` 설정을 measure 직전에 묶어 두는 패턴을 유지하면 OK. 진짜 나쁜 버전은:
> ```js
> cards.forEach(c => {
>   c.style.height = 'auto';            // 쓰기
>   if (c.offsetHeight > max) max = c.offsetHeight;  // 강제 읽기
> });
> cards.forEach(c => c.style.height = max + 'px');
> ```
> 이건 첫 forEach 안에서 매 반복 forced reflow가 발생한다. phase 분리가 핵심.

**Q3.** React에서 ref를 통해 `ref.current.offsetHeight`를 useEffect 안에서 읽는다. 안전한가? Layout Thrashing 위험은?

> 💡 **해설**
> `useEffect`는 commit phase 이후, paint 이후에 비동기로 실행되므로 한 컴포넌트 안에서는 안전. 그러나 여러 컴포넌트의 useEffect가 측정과 변경을 섞으면 위험. React 18의 `useLayoutEffect`는 paint 전 동기 실행이고, 거기서 측정→setState→리렌더링 패턴은 thrashing 유발 가능. 안전한 방법: (1) `useLayoutEffect`에서는 측정만 모으기. (2) 측정값 기반 스타일은 가능하면 CSS로 표현. (3) 측정 후 setState로 다음 렌더에 반영(읽기와 쓰기를 React render cycle로 분리). 라이브러리 수준에선 `use-measure`, `react-use-measure` 같은 패키지가 ResizeObserver로 처리.

---

<div align="center">

**[⬅️ 이전: 레이아웃(Reflow)](./03-layout-reflow.md)** | **[다음: 레이아웃 격리 ➡️](./05-layout-containment.md)**

</div>
