# Blink/WebKit 개요 — 렌더링 엔진의 경계와 분기의 역사

---

## 🎯 핵심 질문

- "브라우저 엔진"과 "JS 엔진"은 같은 것인가, 다른 것인가? 어디서 경계가 갈리는가?
- Google은 왜 2013년 WebKit을 포크해서 Blink를 만들었는가?
- JS에서 `document.body.appendChild(div)`를 호출하면 V8과 Blink는 어떻게 협력하는가?
- Mozilla의 Gecko, Apple의 WebKit, Servo와 비교했을 때 Blink의 구조적 특징은?
- "DOM은 V8 객체가 아니다"라는 말의 의미와, 그게 성능에 미치는 영향은?

---

## 🔍 왜 이게 존재하는가

### 문제: 하나의 거대 엔진은 협업이 안 된다

2013년 이전, Chrome과 Safari는 모두 WebKit을 썼다. 같은 엔진이라 호환성은 좋았지만 두 회사의 요구가 너무 달랐다:

- **Apple**: WebKit2의 멀티프로세스 모델 — `WebContent` 프로세스 + UI 프로세스
- **Google**: Chromium의 자체 멀티프로세스 모델 — `Renderer` 프로세스 + `Browser`

두 모델은 호환되지 않았다. 게다가 WebKit은 V8이 아닌 **JavaScriptCore(JSC)** 를 가정하고 만들어졌고, V8과 결합하려면 어댑터 레이어를 거쳐야 했다. 빌드 시스템도 달랐다(Xcode + autotools vs. GN + Ninja).

```
[ WebKit (2013년 4월 이전) ]
┌────────────────────────────────────┐
│ WebCore (HTML/CSS/Layout)          │
├────────────────────────────────────┤
│ JavaScriptCore | V8 bindings layer │
├────────────────────────────────────┤
│ WebKit1 API (Apple) | WebKit2 API  │
└────────────────────────────────────┘
   ↑           ↑           ↑
   Safari   Chromium    GTK 등
   (멀티프로세스 모델 충돌)
```

### 해법: 포크해서 각자 갈 길 간다

2013년 4월, Google은 WebKit을 포크해 **Blink**를 만들었다. 첫 날 30,000개 파일을 삭제했다 — 자기들이 안 쓰는 빌드 시스템, 포트, 어댑터. 코드베이스가 2/3 크기로 줄었다.

```
[ Blink (2013년~) ]
┌────────────────────────────────────┐
│ core/    — HTML, CSS, DOM         │
│ modules/ — IndexedDB, WebRTC 등   │
│ platform/ — 그래픽, 폰트          │
│ bindings/ — V8 ↔ DOM             │
└────────────────────────────────────┘
   ↑
   Chromium 전용, V8 전용
```

### 왜 V8과 Blink가 분리되어야 하는가

V8은 ECMAScript 표준만 구현한다. `document`, `window`, `setTimeout` 같은 건 표준 ECMAScript에 없다 — 모두 **DOM/Web API**고, Blink가 구현한다. 둘은 다른 팀, 다른 코드베이스, 다른 GC를 가진다.

---

## 😱 흔한 오해 또는 잘못된 사용

### 오해 1: "DOM 객체는 그냥 JS 객체다"

```js
const div = document.createElement('div');
console.log(typeof div); // "object"
console.log(div instanceof HTMLDivElement); // true

// 실제로 div는 C++로 만들어진 Blink::HTMLDivElement
// 여기서 보이는 JS 객체는 그것의 "V8 wrapper"
```

`div.appendChild(child)` 호출은 V8에서 Blink C++로 넘어가는 **바인딩 경계**를 건넌다. 이 경계는 공짜가 아니다.

### 오해 2: DOM 접근이 빠를 거라는 가정

```js
// ❌ 매번 바인딩 경계 횡단
for (let i = 0; i < 10000; i++) {
  document.body.children[i].style.color = 'red';
}

// ✅ 한 번에 묶기
const fragment = document.createDocumentFragment();
for (let i = 0; i < 10000; i++) {
  const el = document.createElement('div');
  el.style.color = 'red';
  fragment.appendChild(el);
}
document.body.appendChild(fragment);
```

DOM 호출은 V8 객체 접근의 10~100배 비용이다. 매번 wrapper를 거치고, C++ 객체로 변환하고, Blink 로직을 호출하기 때문.

### 오해 3: "Safari도 Blink를 쓴다"

```
Chrome, Edge, Opera, Brave, Vivaldi, Samsung Internet → Blink + V8
Safari                                                   → WebKit + JavaScriptCore
Firefox                                                  → Gecko + SpiderMonkey
```

WebKit과 Blink는 2013년 이후 빠르게 다른 길을 갔다. 이제 둘은 "비슷한 사촌"이다.

---

## ✨ 올바른 이해와 패턴

### Blink의 디렉터리 구조

```
third_party/blink/renderer/
├── core/              ← DOM, CSS, HTML, Layout, Paint
│   ├── dom/
│   ├── css/
│   ├── html/
│   ├── layout/
│   ├── paint/
│   └── frame/
├── modules/           ← 표준 Web API 모듈
│   ├── indexeddb/
│   ├── webrtc/
│   ├── webgl/
│   └── service_worker/
├── platform/          ← 그래픽, 네트워킹, 폰트 (OS 추상화)
└── bindings/          ← V8 ↔ Blink 바인딩 (자동 생성)
    └── core/v8/
```

### V8-Blink 바인딩의 경계

```
┌─────────────────────────────────────────────────────────┐
│           V8 World (JS 객체, GC, JIT)                    │
│                                                          │
│   div (JS object)                                        │
│   ├─ __proto__: HTMLDivElement.prototype                 │
│   └─ [[InternalSlot]]: pointer to Blink::HTMLDivElement  │
└────────────────────┬─────────────────────────────────────┘
                     │  V8 wrapper (Web IDL 자동생성)
┌────────────────────▼─────────────────────────────────────┐
│           Blink World (C++ 객체, Oilpan GC)              │
│                                                          │
│   HTMLDivElement (C++)                                   │
│   ├─ Element 상속                                        │
│   ├─ Document* document_                                 │
│   └─ Real DOM tree pointer                               │
└──────────────────────────────────────────────────────────┘
```

---

## 🔬 내부 동작 원리

### Web IDL → 자동 생성 바인딩

Blink는 모든 DOM API를 **Web IDL** 파일로 정의한다. 빌드 시 이를 V8 바인딩 C++로 자동 변환한다.

```idl
// third_party/blink/renderer/core/dom/element.idl
[Exposed=Window]
interface Element : Node {
    [CEReactions] Element? appendChild(Node node);
    [CEReactions] attribute DOMString id;
    DOMRect getBoundingClientRect();
};
```

빌드 시 생성되는 코드(의사):

```cpp
// V8Element.cpp (자동 생성, 의사코드)
void V8Element::appendChildMethodCallback(
    const v8::FunctionCallbackInfo<v8::Value>& info) {
  // 1. V8 값 → Blink 객체로 변환
  Element* impl = V8Element::ToImpl(info.Holder());
  Node* node = V8Node::ToImplWithTypeCheck(info.GetIsolate(), info[0]);

  // 2. Blink 메서드 호출
  ExceptionState exception_state(info.GetIsolate(), ...);
  Element* result = impl->appendChild(node, exception_state);

  // 3. 결과를 V8 값으로 변환해서 반환
  V8SetReturnValueFast(info, result, impl);
}
```

이 변환 과정 자체가 비용이다. `appendChild` 한 번에 수십 개의 명령이 실행된다.

### Oilpan: Blink 전용 GC

V8은 자체 GC를 가지지만, Blink C++ 객체도 가비지 컬렉션이 필요하다(순환 참조 때문). Blink는 **Oilpan**이라는 mark-sweep GC를 자체 운영한다.

```cpp
// Blink C++ (의사코드)
class HTMLDivElement : public GarbageCollected<HTMLDivElement> {
  Member<Element> parent_;  // ← Oilpan이 추적
  HeapVector<Member<Element>> children_;

  void Trace(Visitor* visitor) const {
    visitor->Trace(parent_);
    visitor->Trace(children_);
  }
};
```

V8 GC와 Oilpan은 cross-heap reference를 통해 협력한다. 한쪽이 다른 쪽의 객체를 참조하면 양쪽 다 그것을 살아있다고 판단해야 한다.

### Servo / Gecko / WebKit과의 구조 비교

```
┌─────────┬───────────┬──────────────┬────────────┬─────────────┐
│ 엔진    │ 언어      │ JS 엔진      │ 병렬화     │ 특징        │
├─────────┼───────────┼──────────────┼────────────┼─────────────┤
│ Blink   │ C++       │ V8           │ 스레드     │ 가장 큰     │
│         │           │              │ 단위       │ 사용자 베이스│
│ WebKit  │ C++       │JavaScriptCore│ 스레드     │ Apple OS    │
│         │           │              │ 단위       │ 통합        │
│ Gecko   │ C++ + Rust│ SpiderMonkey │ 일부 Rust  │ Stylo (CSS  │
│         │           │              │ 병렬       │ 병렬 계산)  │
│ Servo   │ Rust      │ SpiderMonkey │ 거의 전부  │ Layout도    │
│         │ (only)    │              │ 병렬       │ 병렬, 실험적│
└─────────┴───────────┴──────────────┴────────────┴─────────────┘
```

Servo의 야심: "Layout도 멀티스레드로 한다." Blink/WebKit은 Layout이 단일 스레드다. Mozilla는 Servo의 Stylo 컴포넌트만 Gecko에 이식해서 Firefox Quantum(2017)에서 **CSS 매칭을 멀티코어 병렬화**해 성능을 끌어올렸다.

---

## 💻 실험으로 확인하기

### 실험 1: DOM 호출 비용 측정

```js
// pure JS object access vs DOM access
const obj = { value: 0 };
const div = document.createElement('div');
div.dataset.value = '0';

console.time('JS object');
for (let i = 0; i < 1_000_000; i++) {
  obj.value = i;
}
console.timeEnd('JS object'); // ~5ms

console.time('DOM dataset');
for (let i = 0; i < 1_000_000; i++) {
  div.dataset.value = i; // 바인딩 경계 횡단
}
console.timeEnd('DOM dataset'); // ~200~500ms (40~100배 느림)
```

### 실험 2: 강제 동기 레이아웃 (V8 → Blink 왕복)

```js
const div = document.querySelector('#box');

// ❌ Layout thrashing
for (let i = 0; i < 100; i++) {
  div.style.width = (div.offsetWidth + 1) + 'px';
  // offsetWidth는 즉시 Layout을 강제함
  // → V8에서 Blink로 가서 Layout 끝날 때까지 기다림
}

// DevTools Performance → "Layout" 막대가 100번 찍힘
```

### 실험 3: User-Agent로 엔진 구분

```js
// 사용자 에이전트로 엔진 추정 (정확하진 않지만 참고용)
const ua = navigator.userAgent;
console.log({
  isBlink: /Chrome|Edg|OPR/.test(ua) && !/Safari\/(?!.*Chrome)/.test(ua),
  isWebKit: /Safari/.test(ua) && !/Chrome|Edg/.test(ua),
  isGecko: /Firefox/.test(ua),
});
```

### 실험 4: Blink 전용 기능 감지

```js
// CSS Houdini는 처음엔 Blink에만 있었다
if ('paintWorklet' in CSS) {
  console.log('Blink-family browser');
}

// -webkit-* prefix는 Blink/WebKit 모두 지원
// -moz-* prefix는 Gecko
```

---

## ⚡ 성능 임팩트

| 작업 | 비용 (대략) | 비고 |
|---|---|---|
| 순수 JS 속성 접근 | ~5ns | V8 인라인 캐시 |
| DOM attribute 읽기 | ~50~200ns | V8 → Blink 바인딩 |
| `getBoundingClientRect()` | ~수 us~수 ms | Layout 강제 |
| `appendChild` | ~수 us | DOM tree 변경 + invalidation |
| `innerHTML = ...` | ~수십 us~수 ms | HTML 파서 호출 |

| 엔진 별 페이지 로드 (실측, 동일 사이트) | LCP |
|---|---|
| Chrome (Blink + V8) | ~1.2s |
| Safari (WebKit + JSC) | ~1.3s |
| Firefox (Gecko + SpiderMonkey) | ~1.4s |

(사이트마다 결과는 천차만별. JetStream/Speedometer 벤치마크가 더 의미 있음)

**Blink 코드베이스 통계 (2024 기준)**:
- 약 8백만 LOC C++
- `core/` 디렉터리에만 1500+ IDL 파일
- 매주 ~300건 커밋

---

## 🤔 트레이드오프

### ✅ Blink의 장점
- **V8과 강하게 통합**: 다른 JS 엔진과의 어댑터 레이어 제거로 성능
- **빠른 표준 구현**: Google 인력 + Chromium 합의로 빠른 실험과 출시
- **OOPIF, Site Isolation 등 보안 기능 선도**
- **CSS Houdini, Container Query 등 신기능 선도 구현**

### ❌ Blink의 단점
- **단일 스레드 Layout**: Servo/Stylo 같은 병렬화 없음
- **V8 종속**: 다른 JS 엔진을 끼우기 매우 어려움
- **Apple/Mozilla와의 표준 협상 비용**: 같은 사양도 다르게 구현될 수 있음
- **거대한 코드베이스**: 신규 기여자 진입 장벽

### WebKit과의 분기는 옳았나?
- ✅ 양쪽 다 빠르게 진화 (Chromium은 Site Isolation, WebKit은 ITP 같은 차별화)
- ❌ Web 호환성 이슈가 미묘하게 늘어남 (특히 모바일 Safari)

---

## 📌 핵심 정리

```
┌─────────────────────────────────────────────────────────────┐
│ BLINK / WEBKIT — 5초 요약                                   │
├─────────────────────────────────────────────────────────────┤
│ Blink = Chromium의 렌더링 엔진 (HTML/CSS/DOM/Layout/Paint)  │
│ V8    = Chromium의 JS 엔진 (ECMAScript만)                   │
│ 둘은 별개. bindings/v8/이 다리.                             │
│                                                             │
│ 2013년 WebKit에서 포크. 멀티프로세스 모델 충돌과 V8 결합   │
│ 이 분기의 직접적 원인.                                      │
│                                                             │
│ DOM = C++ Blink 객체 + V8 wrapper                          │
│   → DOM 호출은 매번 바인딩 경계 횡단 → 비쌈                │
│                                                             │
│ 경쟁 엔진:                                                  │
│   - WebKit (Safari, JavaScriptCore)                        │
│   - Gecko + Stylo (Firefox, SpiderMonkey, CSS 병렬)        │
│   - Servo (Rust, 거의 모든 단계 병렬, 실험)                │
│                                                             │
│ 황금률: DOM 조작은 모아서, 측정은 묶어서.                   │
└─────────────────────────────────────────────────────────────┘
```

---

## 🤔 생각해볼 문제

**Q1.** `for (let i = 0; i < array.length; i++)`와 `for (let i = 0; i < domNodes.length; i++)`는 같아 보이지만, 후자는 종종 훨씬 느리다. 왜?

> 💡 **해설**
> `domNodes`가 HTMLCollection이나 NodeList(live)라면, `.length` 접근 자체가 바인딩 경계를 넘어 Blink에 현재 자식 수를 물어본다. 더 나쁜 건 매 iteration마다 이걸 다시 한다는 점이다. 또 `domNodes[i]` 인덱싱도 Blink에 가서 wrapper를 만들어 돌려준다. JS 배열은 V8 내부의 PackedSmiElements 같은 최적 표현을 쓰지만, DOM 컬렉션은 매번 바인딩을 거친다. 그래서 `const len = domNodes.length`로 캐시하거나, 한 번에 `[...domNodes]`로 배열화하는 게 빠르다.

**Q2.** Firefox가 Servo의 Stylo만 가져와서 CSS 매칭을 병렬화했는데, 왜 Layout도 같이 병렬화하지는 않았을까?

> 💡 **해설**
> CSS 매칭은 각 요소가 독립적으로 (어떤 셀렉터에 매칭되는지) 계산될 수 있어 임베어러싱하게 병렬화된다. 하지만 Layout은 부모-자식-형제 관계가 강하게 얽혀 있다 — float, flexbox, grid는 형제들끼리 공간을 나누고, 자식 크기가 부모를 늘릴 수 있다. 이걸 데이터 레이스 없이 병렬화하려면 layout 트리를 락 없이 분할할 알고리즘이 필요한데, 기존 C++ 코드를 그대로 두고는 거의 불가능하다. Servo가 Rust로 처음부터 다시 쓴 이유다. Stylo는 비교적 자기충족적이라 통합이 쉬웠고, Layout 병렬화는 여전히 미해결 영역이다.

**Q3.** 만약 Google이 V8과 Blink를 합쳐서 한 코드베이스로 만들었다면 어떤 이득과 손실이 있었을까?

> 💡 **해설**
> 이득: 바인딩 경계가 사라져 DOM 호출이 V8 객체 호출만큼 빨라질 수 있다. JIT가 Blink 코드까지 인라이닝하면 `element.appendChild()` 같은 자주 쓰이는 패턴을 1~2 명령으로 압축할 수도 있다. 손실: V8을 Node.js, Cloudflare Workers, Electron 같은 곳에서 독립적으로 못 쓰게 된다. 지금 V8은 ECMA-262만 알고 DOM은 모르기 때문에 어떤 호스트 환경에든 끼울 수 있다. 또 Blink 변경이 V8에 영향을 미치고, V8 변경이 Blink에 영향을 미쳐 양쪽 팀의 개발 속도가 느려진다. 모듈성과 성능의 고전적 트레이드오프.

---

<div align="center">

**[⬅️ 이전: 렌더러 프로세스 내부](./02-renderer-process-internals.md)** | **[다음: 픽셀 파이프라인 한눈에 ➡️](./04-pixel-pipeline-overview.md)**

</div>
