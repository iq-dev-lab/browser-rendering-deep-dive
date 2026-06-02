# DOM 트리 구성 — 노드의 C++ 표현과 `<script>` 차단 비용

---

## 🎯 핵심 질문

- DOM 노드는 JavaScript에서 보이는 `Element` 객체와 다르게, **Blink 내부에서는 어떤 C++ 클래스**로 표현되는가?
- 텍스트 노드, 엘리먼트 노드, 속성 노드는 메모리에서 어떻게 다른가?
- **`<script>` 하나가 왜 DOM 구성 전체를 멈추는가?** 단순히 "JS가 DOM을 바꿀 수 있어서"라는 답은 충분한가?
- 파서 차단(parser-blocking)의 실제 비용은 ms 단위로 얼마인가?
- Shadow DOM, DocumentFragment, ParentNode는 일반 DOM과 어떻게 다른 구조를 가지는가?

---

## 🔍 왜 이게 존재하는가

DOM은 **Document Object Model**의 약자지만, 실제로는 "트리 자료구조 + 변경 통지 메커니즘 + JS 바인딩"의 합성체다. 브라우저가 DOM을 만드는 이유는 단순히 표시를 위해서가 아니라:

1. **JavaScript가 조작할 수 있는 인터페이스** — `document.querySelector()`, `element.appendChild()`
2. **CSS 셀렉터의 매칭 대상** — `.btn`, `nav > a`가 매칭되는 트리
3. **이벤트 캡처/버블링의 경로** — 트리 구조 자체가 이벤트 전파 경로
4. **접근성 트리(AX Tree)의 원천** — 스크린리더가 읽는 구조

이 모든 역할을 한 자료구조가 짊어지기 때문에 DOM 노드는 "단순한 트리 노드"보다 훨씬 무겁다. Blink는 이를 C++의 `Node` 클래스 계층으로 표현하며, JavaScript의 `Node` 객체는 이 C++ 객체에 대한 **wrapper(V8 binding)** 일 뿐이다.

`<script>` 차단의 이유는 두 가지가 얽혀 있다:
- **동기 JS는 `document.write`로 파서가 보고 있는 바이트 스트림에 끼어들 수 있다.** 파서가 다음 토큰을 만들기 전에 스크립트가 끝나야 일관성이 보장된다.
- **JS는 DOM의 현재 상태를 읽거나 바꿀 수 있다.** 트리 빌더가 아직 노드를 추가 중인 상태로 JS가 `document.body.children.length`를 읽으면 race가 된다.

---

## 😱 흔한 오해 또는 잘못된 사용

### 오해 1 — "DOM 노드는 JS 객체다"

```javascript
const div = document.createElement('div');
// 많은 개발자: "이건 JS 객체야"
console.log(div instanceof Object);   // true
console.log(div.__proto__);           // HTMLDivElement.prototype

// 실제로는 V8에 노출된 wrapper
// 진짜 객체는 C++에 있는 blink::HTMLDivElement
div.someCustomProp = { huge: 'data' }; // wrapper에는 붙지만,
                                        // DOM 노드가 분리되면 GC가 이상하게 동작 가능
```

### 오해 2 — 텍스트 노드를 잊는다

```html
<div>
  <span>hello</span>
</div>
```

```javascript
const div = document.querySelector('div');
console.log(div.children.length);     // 1 (span만)
console.log(div.childNodes.length);   // 3! ← 텍스트노드 + span + 텍스트노드
```

`<div>`와 `<span>` 사이의 공백/줄바꿈도 **TextNode 인스턴스**다. 1000개의 자식이 있는 컨테이너에서 공백까지 노드로 만들면 실제로는 2000개 노드가 된다. 미니파이가 중요한 이유.

### 오해 3 — `<script>`를 head 마지막에 두면 안전

```html
<head>
  <link rel="stylesheet" href="theme.css">
  <script src="analytics.js"></script>  <!-- 마지막이니까 괜찮겠지? -->
</head>
<body>
  <h1>제목</h1>
</body>
```

이래도 `analytics.js`가 다운로드되고 실행되는 동안 **트리 빌더는 `<body>`를 만들지 못한다**. h1은 화면에 나타날 수 없다. 위치보다 **defer/async**가 본질이다.

---

## ✨ 올바른 이해와 패턴

### DOM 노드 계층 (단순화)

```
Node (abstract)
 ├─ Document
 │   └─ HTMLDocument
 ├─ DocumentFragment
 │   └─ ShadowRoot
 ├─ Element
 │   ├─ HTMLElement
 │   │   ├─ HTMLDivElement, HTMLSpanElement, ...
 │   │   ├─ HTMLImageElement (src, srcset, currentSrc 등 특수 필드)
 │   │   └─ HTMLScriptElement (async, defer, type, src)
 │   └─ SVGElement
 ├─ CharacterData
 │   ├─ Text          ← 가장 흔한 노드 (공백 포함)
 │   ├─ Comment
 │   └─ CDATASection
 ├─ Attr               ← 속성도 노드. (다만 트리 자식은 아님)
 └─ DocumentType
```

### 안전한 패턴

```html
<head>
  <link rel="stylesheet" href="critical.css">
  <!-- 모든 script는 defer로. 실행 순서도 보장됨 -->
  <script defer src="app.js"></script>
  <script defer src="analytics.js"></script>
</head>
<body>
  <!-- body의 DOM은 head 파싱 직후 즉시 구성 시작 -->
  <h1>제목</h1>
  ...
</body>
```

### DOM 변경은 한 번에

```javascript
// 나쁨: 1000번 reflow trigger
for (let i = 0; i < 1000; i++) {
  list.appendChild(document.createElement('li'));
}

// 좋음: DocumentFragment로 묶어서 한 번에
const frag = document.createDocumentFragment();
for (let i = 0; i < 1000; i++) {
  frag.appendChild(document.createElement('li'));
}
list.appendChild(frag);   // 단 한 번의 insertion notification
```

DocumentFragment는 **부모가 없는 "임시 컨테이너"** 라서, 자식을 추가해도 메인 DOM에 알림이 나가지 않는다. 마지막에 appendChild할 때 자식들만 옮겨가고 fragment 자체는 비워진다.

---

## 🔬 내부 동작 원리

### Blink의 `Node` 클래스 (단순화)

```cpp
// third_party/blink/renderer/core/dom/node.h
class Node : public EventTarget {
 protected:
  uint32_t node_flags_;       // 비트 플래그 (IsConnected, NeedsStyleRecalc 등)
  TreeScope* tree_scope_;     // 어떤 Document/ShadowRoot에 속해 있나
  Node* parent_or_shadow_host_node_;
  Node* previous_;            // 형제 더블 링크드 리스트
  Node* next_;
  NodeRareData* rare_data_;   // 자주 안 쓰는 필드는 별도 할당
  // ...
};

// Element는 Node를 상속
class Element : public ContainerNode {
  AtomicString tag_name_;
  ElementData* element_data_;  // 속성 + 클래스 + 인라인 스타일
  // ...
};

// HTMLImageElement 등은 추가 필드를 가짐
class HTMLImageElement : public HTMLElement {
  ImageLoader image_loader_;   // 자체 다운로드 관리
  // ...
};
```

핵심 포인트:
- **자식은 더블 링크드 리스트**로 관리. 배열이 아님. → 중간 삽입/삭제가 O(1).
- **속성은 `ElementData`** 라는 공유 가능한 구조에 저장. 같은 속성 셋을 가진 노드들끼리 공유 가능 (HTML 파서가 만든 immutable 버전).
- **`NodeRareData`** — `dataset`, `tabIndex` 같은 잘 안 쓰는 필드는 별도 객체로 분리해 메모리 절약.

### 텍스트 노드는 얼마나 큰가

```cpp
class Text : public CharacterData {
  String data_;  // 보통 UTF-16, 짧으면 inline 저장
};
```

빈 텍스트 노드 1개 ≈ 약 80~120 bytes (포인터들 + 플래그). 1000개의 공백 노드면 100KB.

### `<script>` 차단 메커니즘

```cpp
void HTMLTreeBuilder::ProcessScriptStartTag(AtomicHTMLToken& token) {
  HTMLScriptElement* script = CreateElement(token);
  script_to_process_ = script;
  pause_parsing_ = true;  // 파서 정지!
  // PumpTokenizer 루프가 다음 반복에서 멈춤
}

void HTMLDocumentParser::PumpTokenizer() {
  while (!pause_parsing_) {
    if (!tokenizer_.NextToken(input_, token)) break;
    tree_builder_.ConstructTree(token);
  }
  if (pause_parsing_) {
    ExecuteScriptsWaitingForParser();  // 동기 실행
    // 끝나면 pause_parsing_ = false
  }
}
```

여기서 "동기 실행"이 의미하는 바:
1. **외부 script면 네트워크 다운로드 완료까지 대기** (이게 가장 큰 비용)
2. **이전 CSSOM이 완성될 때까지 대기** (script가 CSS를 읽을 수 있으므로!)
3. **컴파일 + 실행 시간**
4. 그동안 메인 스레드는 **다른 일을 못 함** (paint도 멈춤)

특히 **CSS와 script의 의존성**이 핵심 — `<link rel="stylesheet">` 뒤에 `<script>`가 오면, 스크립트가 `getComputedStyle()`을 부를 가능성이 있으므로 CSS 다운로드+파싱이 끝날 때까지 **둘 다** 막는다.

```
시간축:
  [HTML 파싱] ──┬─ <link css> 발견 → CSS 다운로드 시작 (계속 파싱)
                ├─ <script> 발견 → 파서 정지
                │     └─ CSS 다운로드 대기 (의존)
                │     └─ JS 다운로드 대기
                │     └─ JS 실행
                └─ 파서 재개
```

---

## 💻 실험으로 확인하기

### 실험 1 — `<script>` 차단 비용 측정

```html
<!DOCTYPE html>
<html>
<head><title>Block test</title></head>
<body>
  <h1>위쪽 콘텐츠</h1>

  <script>
    performance.mark('before-block');
  </script>

  <!-- 의도적으로 느린 동기 스크립트 -->
  <script src="https://httpbin.org/delay/2"></script>

  <script>
    performance.mark('after-block');
    performance.measure('block', 'before-block', 'after-block');
    console.log(performance.getEntriesByName('block')[0].duration);
    // 약 2000ms — 그 시간 동안 아래 콘텐츠는 화면에 안 나옴
  </script>

  <h1>아래쪽 콘텐츠</h1>
</body>
</html>
```

Performance 탭에서 보면 **메인 스레드가 빨갛게 막힌 구간**이 명확히 보인다.

### 실험 2 — DOM 노드 수 측정

```javascript
function countNodes(root = document) {
  let count = 0;
  const walk = (node) => {
    count++;
    for (const child of node.childNodes) walk(child);
  };
  walk(root);
  return count;
}
console.log(countNodes());

// 또는 DevTools Performance Monitor (Cmd+Shift+P → "Show Performance Monitor")
// → "DOM Nodes" 그래프
```

Google 메인: ~700 노드, Twitter 타임라인: ~5000~15000 노드, JIRA 같은 SPA: 흔히 5만+.

### 실험 3 — DocumentFragment 효과

```javascript
const N = 5000;

console.time('direct');
const ul1 = document.createElement('ul');
for (let i = 0; i < N; i++) {
  const li = document.createElement('li');
  li.textContent = i;
  ul1.appendChild(li);  // 부모 아직 detached -> 통지 없음 (사실 똑같음)
}
document.body.appendChild(ul1);
console.timeEnd('direct');

console.time('fragment');
const frag = document.createDocumentFragment();
for (let i = 0; i < N; i++) {
  const li = document.createElement('li');
  li.textContent = i;
  frag.appendChild(li);
}
document.body.appendChild(frag);
console.timeEnd('fragment');
```

둘 다 마지막에 한 번만 attach하므로 비슷하다. 진짜 차이는 **이미 DOM에 붙은 컨테이너에 자식을 추가할 때** 나타난다.

---

## ⚡ 성능 임팩트

| 항목 | 비용 |
|---|---|
| `Element` 노드 1개 메모리 | ~250 bytes |
| `Text` 노드 1개 메모리 | ~80~120 bytes |
| `appendChild` 1회 | ~3~10 μs (이미 attached된 부모에) |
| `getElementById` (1만 노드) | ~5~20 μs (해시테이블 캐시) |
| `querySelector('.x')` (1만 노드) | ~50~200 μs |
| 동기 외부 `<script>` 1개 (200ms 다운로드) | **+200ms 파서 차단** |
| 동기 인라인 `<script>` (1ms 실행) | +1ms + CSSOM 대기 |
| `innerHTML`로 1000 노드 파싱 | ~3~8 ms |

**경험칙** — DOM 노드가 1500개를 넘어가면 Lighthouse가 경고를 띄운다. 3000개 넘으면 모바일에서 스크롤이 끊기기 시작한다.

`<script>` 차단의 LCP 영향:
- head에 동기 script (50KB, 다운로드 100ms) → **LCP +150~300ms**
- async로 바꾸면 → **거의 0ms** (단, 실행 시점은 비결정적)
- defer로 바꾸면 → **DOMContentLoaded까지 미뤄짐, LCP 영향 없음**

---

## 🤔 트레이드오프

### DOM이 "JS에서 보이는 객체"인 점
- ✅ 강력한 동적 조작 가능
- ✅ 일관된 인터페이스 (`querySelector`, `addEventListener`)
- ❌ JS wrapper와 C++ 객체 사이 바인딩 비용
- ❌ V8 hidden class와 C++ 메모리가 별도 GC → 누수 패턴 다양

### `<script>` 동기 차단
- ✅ `document.write` 같은 동기 API의 의미를 보장
- ✅ 스크립트 실행 순서 결정적
- ❌ FCP/LCP 직접 악화
- ❌ 그래서 async/defer/module이 추가됐고, 이제 동기 script는 사실상 안티패턴

### 텍스트 노드를 모두 표현하는 점
- ✅ 공백도 의미가 있을 수 있으므로 정확성 (`<pre>`)
- ❌ 메모리 낭비. 미니파이 압박
- ❌ `childNodes`와 `children`이 다르다는 혼동의 원인

---

## 📌 핵심 정리

```
┌─ Blink의 Node 계층
│   • Node → Element/Text/Comment/Attr/Document
│   • Element 자식은 더블 링크드 리스트
│   • 속성은 ElementData (공유 가능)
│   • 잘 안 쓰는 필드는 NodeRareData로 분리
│
├─ JS의 DOM은 wrapper
│   • 실제 객체는 C++ blink::Element
│   • V8 바인딩이 wrapper를 매핑
│
├─ 텍스트 노드
│   • 공백/줄바꿈도 Text 노드
│   • childNodes vs children 차이의 원인
│
├─ <script> 차단 (parser-blocking)
│   • document.write 가능성 → 동기성 보장
│   • CSSOM 대기 (getComputedStyle 가능성)
│   • 외부 script면 다운로드 시간만큼 파서 정지
│   • async / defer / module로 회피
│
└─ DocumentFragment
    • 부모가 없는 임시 컨테이너
    • 자식 변경에 대한 mutation observer 미발화
    • appendChild 시 자식만 옮겨감
```

---

## 🤔 생각해볼 문제

**Q1.** 다음 코드에서 첫 번째와 두 번째 `console.log`가 출력하는 값이 다르다. 이유는?

```javascript
const ul = document.createElement('ul');
ul.appendChild(document.createElement('li'));
ul.appendChild(document.createTextNode('hello'));
ul.appendChild(document.createElement('li'));
console.log(ul.childNodes.length);  // ?
console.log(ul.children.length);    // ?
```

> 💡 **해설**
> `childNodes`는 `NodeList`로 **모든 종류의 자식 노드**(Element + Text + Comment 등)를 포함하므로 **3**이다. `children`은 `HTMLCollection`으로 **Element 노드만** 포함하므로 **2**이다. 이 차이는 HTML 파서가 공백/줄바꿈도 모두 Text 노드로 만들기 때문에 실제 페이지에서도 매우 자주 등장한다. 트리 순회 시 어떤 컬렉션을 쓰는지에 따라 결과와 성능이 달라진다.

**Q2.** `<head>`에 `<link rel="stylesheet">` 다음에 동기 `<script>`를 둔 페이지에서, 스크립트는 인라인이고 1ms도 안 걸리는데도 파서가 200ms 동안 정지했다. 왜일까?

> 💡 **해설**
> 스크립트가 **`getComputedStyle()`이나 `offsetHeight` 같은 CSS 의존 API를 호출할 가능성**이 있기 때문에, Blink는 동기 script 직전의 CSS가 완전히 다운로드되고 CSSOM이 구성될 때까지 스크립트 실행을 보류한다. 따라서 스크립트 본문이 짧아도 **앞의 CSS 다운로드 시간만큼 파서가 멈춘다**. 이를 피하려면 CSS를 더 빨리 받거나, script를 defer로 만들거나, CSS 의존 script를 head에서 빼야 한다.

**Q3.** Vue/React 같은 가상 DOM 라이브러리는 왜 실제 DOM을 직접 다루지 않고 자체 트리를 만들어 diff하는가?

> 💡 **해설**
> 실제 DOM 조작은 C++ 객체 변경 + 스타일 무효화 + 레이아웃 트리 동기화 + 페인트 무효화로 이어지는 비싼 연산이다. 가상 DOM은 **JS 객체 비교**로 변경점을 먼저 계산한 뒤, 실제 DOM 변경은 최소 횟수로 batch한다. 또한 선언적 UI 모델을 유지할 수 있다는 개발 경험상의 이점도 크다. 단, 가상 DOM 자체의 diff 비용이 무시할 수 없으므로 Svelte, Solid 같은 컴파일 기반 프레임워크는 가상 DOM 없이 직접 DOM 조작을 컴파일 타임에 결정한다.

---

<div align="center">

**[⬅️ 이전: HTML 파싱](./01-html-parsing.md)** | **[다음: CSSOM 구성 ➡️](./03-cssom-construction.md)**

</div>
