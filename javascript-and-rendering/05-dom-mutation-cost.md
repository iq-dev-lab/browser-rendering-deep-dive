# DOM 변경 비용 — 1000개 노드와 가상 DOM의 진실

---

## 🎯 핵심 질문

- `appendChild`를 1000번 직접 호출하는 것과 `DocumentFragment`로 한 번에 추가하는 것의 비용 차이는?
- 가상 DOM(React)이 실제로 푸는 문제는 무엇이고, 무엇은 못 푸는가?
- Diff 알고리즘의 비용은 정확히 어디서 나오는가?
- `innerHTML = ...`은 왜 빠른가, 그리고 왜 위험한가?
- 실제 DOM 조작 비용의 본질은 노드 생성인가, 레이아웃인가, 페인트인가?

---

## 🔍 왜 이게 존재하는가

DOM 조작은 비싸다 — 이 말은 자주 인용되지만 실제로 무엇이 비싼지는 모호하다. 비용은 여러 단계로 분해된다.

1. **JS → C++ 경계 비용**: 모든 `element.appendChild()` 호출은 V8에서 Blink C++로의 IPC 비슷한 비용을 가진다 (보통 마이크로초 단위지만 누적되면 큼)
2. **노드 생성/할당**: C++ 객체 생성, 메모리 할당
3. **트리 무효화**: DOM tree 변경 → Style tree 무효화 → Layout tree 무효화
4. **재계산 트리거**: 다음 paint 단계에서 Style → Layout → Paint → Composite (Ch3, Ch4 참조)
5. **GC 압박**: 떼낸 노드들의 메모리 회수

이 챕터에서 다루는 핵심은 "변경을 어떻게 묶어야 4번(특히 Layout)을 최소화하는가"이다. 가상 DOM은 1번과 3번의 빈도를 줄이는 도구이지, 4번을 마법처럼 없애지는 않는다.

---

## 😱 흔한 오해 또는 잘못된 사용

**오해 1: "DOM 조작은 모두 똑같이 느리다"**

```js
// ❌ 1000번 직접 추가 — 매번 Layout 무효화
for (let i = 0; i < 1000; i++) {
  const li = document.createElement('li');
  li.textContent = `Item ${i}`;
  list.appendChild(li);
}
```

직접 추가는 매 반복마다 트리를 변경한다. 다음 paint까지 무효화 상태가 누적되긴 하지만, **JS-Blink 경계를 1000번 횡단**하는 비용이 크다.

**오해 2: "강제 동기 레이아웃은 안 일어난다"**

```js
// ❌ 매 반복마다 reflow 트리거
for (let i = 0; i < 1000; i++) {
  const li = document.createElement('li');
  list.appendChild(li);
  console.log(list.offsetHeight);  // ← 동기 레이아웃 강제!
}
```

`offsetHeight`, `getBoundingClientRect()`, `clientWidth` 같은 읽기는 그 시점까지의 변경을 모두 적용한 layout을 강제 계산한다. 쓰기-읽기-쓰기-읽기 패턴이 최악 (layout thrashing).

**오해 3: "innerHTML이 가장 빠르고 안전하다"**

```js
// ❌ 사용자 입력을 그대로 innerHTML — XSS 취약
list.innerHTML = items.map(i => `<li>${i.name}</li>`).join('');
// 만약 i.name === '<img src=x onerror=alert(1)>' 라면?
```

`innerHTML`은 파서가 한 번에 처리해 빠르긴 하지만, 신뢰할 수 없는 데이터엔 절대 금물이다. 또한 기존 노드의 이벤트 핸들러를 모두 잃는다.

**오해 4: "React를 쓰면 DOM 비용은 신경 안 써도 된다"**

```jsx
// ❌ key 없이 큰 리스트 렌더링 — diff가 모든 노드를 새로 만듦
{items.map(item => <Row data={item} />)}
// 정렬이나 삽입 시 N개 노드가 모두 재생성/재마운트
```

가상 DOM은 diff 비용을 만든다. 키가 없거나 잘못되면 diff가 최악이 되어 직접 조작보다 더 느릴 수 있다.

---

## ✨ 올바른 이해와 패턴

**패턴 1: DocumentFragment로 일괄 추가**

```js
// ✅ Fragment 안에서 트리 구축 — 메인 트리는 1번만 변경
const frag = document.createDocumentFragment();
for (let i = 0; i < 1000; i++) {
  const li = document.createElement('li');
  li.textContent = `Item ${i}`;
  frag.appendChild(li);
}
list.appendChild(frag);  // ← 단 1번의 트리 무효화
```

Fragment는 DOM tree에 연결되지 않은 임시 컨테이너다. Fragment 내부의 변경은 Layout을 트리거하지 않는다.

**패턴 2: 읽기-쓰기 분리 (FastDOM 패턴)**

```js
// ✅ 모든 읽기를 먼저, 모든 쓰기를 나중에
const heights = items.map(el => el.offsetHeight);  // 읽기 일괄
items.forEach((el, i) => el.style.height = heights[i] * 2 + 'px');  // 쓰기 일괄
```

또는 `requestAnimationFrame` 안에서 처리:

```js
requestAnimationFrame(() => {
  // 이 안의 모든 쓰기는 한 번의 paint로 묶임
  for (const el of items) el.style.transform = 'translateY(10px)';
});
```

**패턴 3: cloneNode + replaceChildren**

```js
// ✅ 한 번에 갈아치우기 (modern)
const newList = list.cloneNode(false);  // 빈 ul 복제
for (const item of items) {
  const li = document.createElement('li');
  li.textContent = item;
  newList.appendChild(li);
}
list.replaceWith(newList);
```

`replaceChildren()`은 더 모던한 API:

```js
list.replaceChildren(...newNodes);  // 기존 자식 제거 + 새 자식 추가, 1번의 변경
```

**비교 다이어그램**

```
1000개 노드 추가 — 4가지 방법

[1] 직접 appendChild 1000번
    Main: [V8↔Blink × 1000][Layout invalidate × 1000][1 Paint]
          소요: ~50ms (브라우저/하드웨어 의존)

[2] DocumentFragment
    Main: [V8↔Blink × 1000][Layout invalidate × 1][1 Paint]
          소요: ~8ms

[3] innerHTML
    Main: [HTML parser 1회][Layout invalidate × 1][1 Paint]
          소요: ~5ms (XSS 위험)

[4] React (key 정상)
    Main: [reconcile O(N)][DOM ops × N][Layout invalidate × 1][1 Paint]
          소요: ~12ms (오버헤드 있지만 안전)
```

---

## 🔬 내부 동작 원리

**가상 DOM의 본질**

React/Vue/Preact의 가상 DOM은 사실 "DOM 변경을 묶기 위한 버퍼"다. 컴포넌트가 다시 그려질 때:

```
1. render() 호출 → 새 JSX/VDOM tree 생성 (메모리에)
2. 이전 VDOM과 diff
3. 차이만 모아서 commit 단계에서 실제 DOM에 적용
```

Diff 알고리즘의 비용 본질:

```
순진한 트리 diff: O(N³)  ← 너무 비싸 사용 불가
React의 휴리스틱: O(N)   ← 두 가정으로 단순화
  가정 1: 다른 타입 컴포넌트는 다른 트리 만든다 (subtree 전체 교체)
  가정 2: 같은 위치의 자식은 안정적 key로 식별 가능
```

따라서 key가 잘못되면:

```
[before]  <li>A</li> <li>B</li> <li>C</li>
[after]   <li>Z</li> <li>A</li> <li>B</li> <li>C</li>
            ↑ 앞에 Z 삽입

key 없음: 
  index 0: A → Z (텍스트 교체)
  index 1: B → A (텍스트 교체)
  index 2: C → B (텍스트 교체)
  index 3: 새 li C 생성
  = 3 mutation + 1 create

key 사용 ('A', 'B', 'C' → 'Z', 'A', 'B', 'C'):
  새 li Z 생성 → 앞에 insertBefore
  = 1 create + 1 insert
```

**Blink 내부의 invalidation**

```cpp
// 의사코드 - Node::appendChild 단순화
void ContainerNode::AppendChild(Node* child) {
  child->RemoveFromOldParent();
  children_.push_back(child);
  child->SetParent(this);
  
  // Style invalidation
  GetDocument().GetStyleEngine().NodeWillBeRemoved(child);
  child->SetNeedsStyleRecalc(kSubtreeStyleChange);
  
  // Layout invalidation
  if (GetLayoutObject())
    GetLayoutObject()->SetNeedsLayoutAndFullPaintInvalidation();
  
  // 다음 frame에서 Style/Layout/Paint 재계산
  GetDocument().ScheduleVisualUpdate();
}
```

여기서 핵심: **Layout 재계산은 다음 paint frame 1번만 일어난다**. 그래서 fragment 사용 시 큰 차이가 나는 건 사실 "C++ 경계 비용 + GC 압박"이 주된 원인이다. Layout 자체는 batched된다.

**read-write 패턴의 진실**

```js
list.appendChild(node);     // 무효화만 표시
const h = list.offsetHeight; // ← 여기서 동기 Layout 강제!
list.appendChild(node2);     // 다시 무효화
const h2 = list.offsetHeight; // ← 또 동기 Layout!
```

`offsetHeight` 같은 reading API는 "지금까지의 무효화를 모두 처리한 최신 layout이 필요해" 신호다. Blink는 즉시 Layout을 돌린다. 이게 "강제 동기 레이아웃(forced synchronous layout)" 또는 "Layout Thrashing"이다.

**DevTools에서 "Forced reflow" 경고**

```
[Violation] Forced reflow while executing JavaScript took 35ms
```

이 경고가 보이면 무조건 read-write 패턴 점검.

---

## 💻 실험으로 확인하기

```html
<button id="direct">Direct appendChild × 1000</button>
<button id="frag">DocumentFragment</button>
<button id="html">innerHTML</button>
<button id="thrash">Layout Thrashing</button>
<ul id="list"></ul>

<script>
function reset() { document.getElementById('list').replaceChildren(); }

document.getElementById('direct').onclick = () => {
  reset();
  const list = document.getElementById('list');
  performance.mark('start');
  for (let i = 0; i < 1000; i++) {
    const li = document.createElement('li');
    li.textContent = `Item ${i}`;
    list.appendChild(li);
  }
  performance.mark('end');
  console.log('direct:', performance.measure('m', 'start', 'end').duration.toFixed(2), 'ms');
};

document.getElementById('frag').onclick = () => {
  reset();
  const list = document.getElementById('list');
  performance.mark('start');
  const frag = document.createDocumentFragment();
  for (let i = 0; i < 1000; i++) {
    const li = document.createElement('li');
    li.textContent = `Item ${i}`;
    frag.appendChild(li);
  }
  list.appendChild(frag);
  performance.mark('end');
  console.log('fragment:', performance.measure('m', 'start', 'end').duration.toFixed(2), 'ms');
};

document.getElementById('html').onclick = () => {
  reset();
  const list = document.getElementById('list');
  performance.mark('start');
  const html = Array.from({ length: 1000 }, (_, i) => `<li>Item ${i}</li>`).join('');
  list.innerHTML = html;
  performance.mark('end');
  console.log('innerHTML:', performance.measure('m', 'start', 'end').duration.toFixed(2), 'ms');
};

document.getElementById('thrash').onclick = () => {
  reset();
  const list = document.getElementById('list');
  performance.mark('start');
  for (let i = 0; i < 1000; i++) {
    const li = document.createElement('li');
    li.textContent = `Item ${i}`;
    list.appendChild(li);
    void list.offsetHeight;  // ← 강제 reflow
  }
  performance.mark('end');
  console.log('thrashing:', performance.measure('m', 'start', 'end').duration.toFixed(2), 'ms');
};
</script>
```

**예상 결과 (M1 MacBook, Chrome)**

| 방법 | 소요 시간 |
|------|----------|
| innerHTML | ~3ms |
| DocumentFragment | ~5ms |
| Direct appendChild × 1000 | ~30ms |
| Layout Thrashing | ~800ms (!!) |

Layout Thrashing이 26배 이상 느린 게 핵심. 이건 1000번의 동기 layout이 누적된 결과다.

**Performance 패널에서 본 모습**

- Direct: 짧은 노란 JS 블록 + 짧은 보라 Layout/Paint
- Fragment: 더 짧은 JS 블록 + 동일한 Layout/Paint
- Thrashing: JS와 Layout이 1000번 번갈아 나타나는 톱니 패턴
- "Layout shift count: 1000" 같은 메트릭이 표시될 수 있음

---

## ⚡ 성능 임팩트

**실서비스 사례**

- 채팅 UI: 메시지마다 직접 append + scrollHeight 읽기 → 100 메시지 도착 시 5초 멈춤 → fragment + rAF 안에서 scrollTop 조정 → 60ms로 단축
- 데이터 그리드: 10,000 행 렌더링 1.8초 → 가상 스크롤(viewport에 보이는 30개만 DOM) → 50ms
- 폼 validation: 입력마다 setState로 전체 폼 재렌더 → 입력 지연 200ms → memoization + 필드별 분리 → 16ms

**가상 DOM의 손익분기**

| 시나리오 | 직접 DOM | 가상 DOM |
|---------|---------|---------|
| 100개 노드 단순 추가 | 빠름 | 비슷 (오버헤드 약간) |
| 1000개 노드 부분 업데이트 | 코드 복잡, 빠름 | 코드 단순, 약간 느림 |
| 깊은 트리에서 일부 변경 | 직접 추적 어려움 | diff가 이김 |
| 정렬/필터 (key 사용) | 손계산 어려움 | 효율적 |
| 단순 텍스트 업데이트 1개 | 매우 빠름 | 컴포넌트 overhead |

가상 DOM은 **추적 비용을 줄이는 추상화**다. 절대적 빠름이 아니라 "올바르게 빠른 코드를 쓰기 쉬움"이 본질이다.

**프레임타임 비교 (1000 노드 추가 시)**

```
직접:        [▓▓▓▓▓▓ JS 30ms ▓▓▓▓▓▓][▓ S/L/P 3ms ▓]   = 33ms
Fragment:    [▓ JS 5ms ▓][▓ S/L/P 3ms ▓]                = 8ms
Thrashing:   [▓ JS 1ms ▓▓ L 1ms ▓ × 1000] = 약 800ms
```

---

## 🤔 트레이드오프

**DocumentFragment / 일괄 변경**

- ✅ Layout 무효화 1회로 묶음
- ✅ JS-C++ 경계 횡단 횟수 그대로지만 cache 친화적
- ❌ 코드 구조 약간 복잡 (build → commit)
- ❌ Fragment 안에 있는 동안엔 DOM API 일부 동작 안 함 (e.g. getElementById)

**innerHTML**

- ✅ HTML 파서 사용 — 매우 빠름
- ✅ 코드 짧음
- ❌ XSS 취약 (untrusted 데이터 금지)
- ❌ 기존 노드 모두 파괴, 이벤트 핸들러 잃음
- ❌ 부분 업데이트 불가

**가상 DOM (React 등)**

- ✅ 선언적 코드, 추적 부담 줄임
- ✅ 컴포넌트 재사용, 생태계
- ✅ Diff가 안전한 batching 자동 제공
- ❌ Diff/reconcile 비용 (보통 5~10ms)
- ❌ 메모리 사용량 증가 (VDOM 2벌)
- ❌ Key 실수로 성능 폭망 가능

**Layout Thrashing 회피**

- ✅ FastDOM 같은 라이브러리로 자동 read/write 분리
- ✅ rAF 안에서 일괄 처리
- ❌ 코드 분기 추적 어려움 — 무심코 offsetHeight 읽는 순간 끝장
- ❌ 디버깅 도구 익숙해져야 함

---

## 📌 핵심 정리

```
┌─ Chapter 6-5 정리 ────────────────────────────────────────┐
│                                                            │
│ 1. DOM 변경 비용 = JS-C++ 경계 × 무효화 × 다음 Layout    │
│    - Layout은 보통 batched (다음 paint frame에 1번)       │
│    - 강제 동기 layout(thrashing)이 진짜 적                │
│                                                            │
│ 2. 1000개 추가 비교 (대략):                               │
│    innerHTML:        ~3ms (XSS 위험)                     │
│    DocumentFragment: ~5ms (안전, 권장)                    │
│    Direct append:    ~30ms                                │
│    Thrashing:        ~800ms (재앙)                        │
│                                                            │
│ 3. 가상 DOM의 본질:                                       │
│    - Diff로 최소 변경만 추출                              │
│    - 자동 batching                                        │
│    - O(N) 휴리스틱 (가정 2개)                             │
│    - Key 실수 시 O(N²)에 가까워짐                         │
│                                                            │
│ 4. Layout Thrashing 회피:                                 │
│    [BAD]  write read write read ...                       │
│    [GOOD] read read ... write write ...                   │
│                                                            │
│ 5. 모던 API:                                              │
│    - replaceChildren()                                    │
│    - DocumentFragment                                     │
│    - rAF로 쓰기 묶기                                      │
│    - IntersectionObserver로 viewport 외 노드 안 만들기   │
│                                                            │
│ 6. 진짜 큰 리스트 → 가상 스크롤 (visible만 렌더)         │
│                                                            │
└────────────────────────────────────────────────────────────┘
```

---

## 🤔 생각해볼 문제

**Q1.** Layout Thrashing 예시에서 1000번의 `offsetHeight` 읽기가 ~800ms나 걸리는 이유는? 한 번의 layout이 1ms 이내일 텐데 왜 1000ms 가까이 되는가?

> 💡 **해설**
> 매 반복에서 layout 대상이 점점 커지기 때문이다. 첫 반복엔 li 1개, 마지막엔 1000개의 layout을 계산한다. 합산하면 1+2+3+...+1000 ≈ 50만 단위의 작업 — O(N²) 비용이다. 또한 각 layout마다 페인트는 안 일어나지만 layout tree 전체를 traverse하고 cache invalidate 등 부수 비용이 있다. 한 번에 묶었다면 마지막 한 번의 layout만 비용을 치른다 (~1ms).

**Q2.** React에서 `key={Math.random()}`를 쓰면 어떤 일이 일어나는가? 왜 이게 성능 재앙인가?

> 💡 **해설**
> 매 렌더마다 key가 바뀌므로 React diff는 모든 노드를 "다른 것"으로 판단한다. 결과적으로 전체 subtree가 unmount + remount된다. 그러면 (a) 컴포넌트 state 모두 잃음, (b) DOM 노드 N개 제거 + N개 생성 — 직접 조작보다 훨씬 비싸짐, (c) effect들이 cleanup + 재실행, (d) 이미지나 iframe 같은 자원이 다시 로드됨. Key는 안정적이어야 — 보통 item.id를 쓴다.

**Q3.** "가상 DOM은 실제 DOM 조작보다 항상 빠르다"는 주장은 왜 잘못된 신화인가? 가상 DOM의 진짜 장점은 무엇인가?

> 💡 **해설**
> 가상 DOM은 항상 실제 DOM과 같은 양의 DOM 조작을 한다 — 단지 그 결정을 자동화할 뿐이다. 게다가 diff 비용이 추가된다. 손으로 최적 조작 시퀀스를 짠다면 가상 DOM보다 항상 같거나 빠를 수 있다. 가상 DOM의 진짜 장점은 (a) 선언적 모델로 버그가 줄고, (b) 자동 batching이 보장되어 thrashing 같은 실수가 안 생기고, (c) 컴포넌트 재사용/조합이 자연스럽고, (d) 변경 추적 코드(addEventListener/setState/직접 DOM 갱신)의 인지 부담이 사라지는 것이다. 즉 "올바르게 빠른 코드를 쓰기 쉬운 추상화"가 본질이다. 익숙한 비유로 "GC vs 수동 메모리 관리" — GC가 항상 빠르진 않지만 거의 항상 충분히 빠르고 훨씬 안전하다.

---

<div align="center">

**[⬅️ 이전: Web Worker로 오프로딩](./04-web-worker-offloading.md)** | **[홈으로 🏠](../README.md)**

</div>
