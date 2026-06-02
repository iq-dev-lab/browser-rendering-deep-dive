# CSSOM 구성 — 왜 CSS는 렌더링 차단인가

---

## 🎯 핵심 질문

- CSS 파서는 HTML 파서와 어떻게 다르게 동작하는가? **규칙(rule)** 단위로 파싱한다는 게 무슨 뜻인가?
- 왜 CSS는 **렌더링 차단(render-blocking)** 리소스인가? 부분적으로라도 렌더링하면 안 되는가?
- `<head>`의 모든 `<link rel="stylesheet">`가 다 도착하고 파싱돼야 첫 페인트가 가능한 정확한 이유는?
- **CSSOM**은 DOM과 어떻게 다른 자료구조이며, JS에서 접근할 수 있는가?
- `media="print"` 같은 미디어 쿼리는 차단 동작에 어떻게 영향을 주는가?

---

## 🔍 왜 이게 존재하는가

브라우저가 "스타일 없이 일단 그리고, 나중에 다시 그리자"는 전략을 안 쓰는 이유는 **FOUC(Flash of Unstyled Content)** 의 사용자 경험이 너무 나쁘기 때문이다. 검정 Times New Roman 텍스트가 1초 잠깐 보였다가 디자인된 페이지가 등장하면, 사용자는 "이거 깨졌나?" 하고 뒤로가기를 누른다.

그래서 Blink/Chromium은 다음을 보장한다:
- **첫 페인트(First Paint)는 모든 동기 CSS가 도착 + 파싱 + CSSOM 구축 완료 후에만 가능**

CSSOM(CSS Object Model)은 CSS 규칙을 효율적으로 매칭하기 위한 트리/맵 구조다. DOM이 "문서 구조"라면 CSSOM은 "스타일 사전" 같은 것 — 그러나 단순한 사전이 아니라 **셀렉터 매칭에 최적화된 인덱스**를 포함한다.

CSS가 렌더링 차단인 또 다른 이유:
- **모든 선택자는 후속 규칙으로 덮어쓰일 수 있다.** `h1 { color: red }` 다음에 `h1 { color: blue }`가 오면 blue가 이긴다. 부분 파싱으로 색을 결정할 수 없다.
- **상속 + 캐스케이드 + specificity** 계산이 트리 전체 컨텍스트를 요구한다.
- 일관성 없이 그렸다가 다시 그리는 비용 > 처음부터 기다리는 비용.

---

## 😱 흔한 오해 또는 잘못된 사용

### 오해 1 — "CSS는 비동기 로딩 가능"

```html
<head>
  <!-- 잘못된 시도: link로 그냥 부르면 무조건 차단 -->
  <link rel="stylesheet" href="huge-design-system.css">  <!-- 200KB, 800ms -->
  <link rel="stylesheet" href="theme.css">
  <link rel="stylesheet" href="components.css">
  <!-- 위 셋이 모두 끝나기 전에는 첫 페인트 없음 -->
</head>
```

세 파일이 병렬로 다운로드되더라도, 가장 느린 하나가 끝날 때까지 페인트가 막힌다.

### 오해 2 — `@import`를 좋아함

```css
/* main.css */
@import url('reset.css');
@import url('typography.css');
@import url('components.css');
```

`@import`는 **파서가 main.css를 읽다가 만나야** 발견할 수 있다. 즉, main.css가 다운로드되고 나서야 reset.css 요청이 나간다. **워터폴 시리얼화** — 프리로드 스캐너도 못 도와준다.

### 오해 3 — "media 쿼리도 어차피 차단"

```html
<link rel="stylesheet" href="print.css" media="print">
```

이건 차단이 아니다. **다운로드는 하지만 차단하지 않는다** (낮은 우선순위로). 모바일에서:
```html
<link rel="stylesheet" href="desktop.css" media="(min-width: 1024px)">
```
모바일 사용자에게는 차단되지 않는다. 적극 활용할 수 있는 무료 최적화.

---

## ✨ 올바른 이해와 패턴

### Critical CSS 인라이닝

```html
<head>
  <!-- 1) Above-the-fold 스타일 5~10KB는 인라인 -->
  <style>
    body { font-family: system-ui; margin: 0 }
    .hero { background: #111; color: #fff; padding: 80px 24px }
    .hero h1 { font-size: 48px }
    /* ... 첫 화면 렌더링에 필요한 최소 CSS */
  </style>

  <!-- 2) 나머지는 비차단 로딩 -->
  <link rel="preload" href="full.css" as="style"
        onload="this.onload=null;this.rel='stylesheet'">
  <noscript><link rel="stylesheet" href="full.css"></noscript>
</head>
```

### 렌더링 차단 흐름

```
Time →
  HTML 파싱 ────────────────────────────────────────────────
       │
       └─ <link href="a.css"> 발견 ─► a.css 다운로드 시작
       └─ <link href="b.css"> 발견 ─► b.css 다운로드 시작 (병렬)
       │                                  │
       │                            ┌─────┴─────┐
       │                            ▼           ▼
       │                          파싱        파싱
       │                            │           │
       │                            └─────┬─────┘
       │                                  ▼
       │                            CSSOM 완성
       │                                  │
       └──── DOM 완성 (또는 충분히 진행) ──┤
                                          ▼
                                    Style Recalc
                                          ▼
                                    Layout
                                          ▼
                                    Paint  ← 여기서 첫 픽셀
```

핵심: **둘 중 늦은 쪽**(DOM이거나 CSSOM이거나)이 결정한다. CSS가 빠르면 DOM 대기, DOM이 빠르면 CSS 대기.

---

## 🔬 내부 동작 원리

### Blink의 CSS 파서

```cpp
// third_party/blink/renderer/core/css/parser/css_parser_impl.h
class CSSParserImpl {
 public:
  // 가장 자주 호출되는 진입점
  static StyleSheetContents* ParseStyleSheet(
      const String& text,
      const CSSParserContext* context);

 private:
  // 토큰 스트림 (CSS Tokenizer가 만들어 줌)
  CSSParserTokenStream stream_;

  // 규칙 단위로 파싱
  StyleRuleBase* ConsumeQualifiedRule(CSSParserTokenStream&);
  StyleRuleBase* ConsumeAtRule(CSSParserTokenStream&, AllowedRulesType);
  // ...
};
```

CSS 파싱은 두 단계:
1. **CSS Tokenizer** — 텍스트를 토큰화 (`<ident-token>`, `<delim-token>`, `<string-token>` 등). HTML과 다르게 **공백도 토큰**이다.
2. **CSS Parser** — 토큰 스트림에서 규칙을 하나씩 만든다.

만들어지는 자료구조:

```cpp
class StyleSheetContents {
  HeapVector<Member<StyleRuleBase>> child_rules_;  // 모든 규칙
  HeapVector<Member<StyleRuleImport>> import_rules_;
  // ...
};

class StyleRule : public StyleRuleBase {
  CSSSelectorList selector_list_;      // h1, .btn, nav > a 등
  Member<CSSPropertyValueSet> properties_;
  // ...
};
```

### CSSOM과 셀렉터 인덱스

스타일 매칭을 빠르게 하기 위해 Blink는 셀렉터를 **여러 인덱스**로 쪼개 저장한다:

```cpp
class RuleSet {
  // ID 셀렉터별 인덱스: "#header" -> [규칙들]
  RuleMap id_rules_;
  // 클래스 셀렉터별: ".btn" -> [규칙들]
  RuleMap class_rules_;
  // 태그 셀렉터별: "div" -> [규칙들]
  RuleMap tag_rules_;
  // 속성, 가상클래스 등...
  HeapVector<Member<RuleData>> universal_rules_;
};
```

엘리먼트가 `<button class="btn primary">`이면 `tag_rules_["button"]`, `class_rules_["btn"]`, `class_rules_["primary"]`만 검사하면 된다. 전체 규칙을 순회하지 않는다. 이 인덱스 덕분에 수만 개 규칙의 디자인 시스템도 빠르다.

### 왜 부분 CSSOM으로는 렌더링 못하는가

다음 시나리오를 생각해보자:

```html
<head>
  <link rel="stylesheet" href="reset.css">       <!-- 100ms 도착 -->
  <link rel="stylesheet" href="overrides.css">   <!-- 500ms 도착 -->
</head>
<body>
  <h1>제목</h1>
</body>
```

`reset.css`만 가지고 100ms 시점에 `<h1>`을 그리면 — 만약 `overrides.css`에 `h1 { display: none }`이 있다면? 사용자는 한 번 봤다가 사라지는 깜빡임을 본다. 그래서 모든 차단 CSS가 도착할 때까지 페인트를 보류한다.

### Constructable StyleSheets (모던 API)

```javascript
const sheet = new CSSStyleSheet();
sheet.replaceSync(`h1 { color: red }`);
document.adoptedStyleSheets = [sheet];
```

이건 CSSOM을 JS에서 직접 만들어 DOM에 붙이는 API. CSS 파서가 메인 스레드에서 동작하지만, 텍스트가 작아 빠르다.

---

## 💻 실험으로 확인하기

### 실험 1 — 차단 시각화

DevTools **Performance** 탭에서 기록:
- 보라색 "Parse Stylesheet" 이벤트가 보인다
- 그 뒤 회색 빈 구간 = 모든 CSS 대기 중
- 분홍색 "Paint" 이벤트는 그 후에야 발생

```html
<!-- block-test.html -->
<!DOCTYPE html>
<html>
<head>
  <link rel="stylesheet" href="https://httpbin.org/delay/3"
        onerror="console.log('css errored after delay')">
</head>
<body>
  <h1 style="color:red">3초 동안 안 보임</h1>
</body>
</html>
```

심지어 인라인 `style`도 무시되고 첫 페인트가 3초 지연된다.

### 실험 2 — CSSOM 크기 확인

```javascript
// 모든 스타일시트의 규칙 개수
let total = 0;
for (const sheet of document.styleSheets) {
  try { total += sheet.cssRules.length; }
  catch (e) {} // CORS 막힌 시트
}
console.log('total rules:', total);
```

대형 디자인 시스템(Tailwind 풀빌드, Material-UI 등): 5만~10만 규칙. 빌드 타임 purge가 중요한 이유.

### 실험 3 — `media` 차단 회피

```html
<link rel="stylesheet" href="big.css" media="print">
```

Network 탭에서 `big.css`가 **Lowest priority**로 다운로드되며 페인트를 막지 않는 것을 확인. 그 다음 JS로 미디어를 바꾸면:
```javascript
document.querySelector('link[href="big.css"]').media = 'all';
```
이제 차단 리소스가 되어 스타일이 적용된다.

### 실험 4 — `@import`의 워터폴

Coverage 탭과 Network 탭으로 `@import`를 사용한 페이지와 사용하지 않은 페이지의 폭포를 비교해보면, `@import` 케이스는 명확히 직렬화돼 있다.

---

## ⚡ 성능 임팩트

| 시나리오 | FCP 영향 |
|---|---|
| 50KB CSS 1개, 100ms 다운로드 | FCP = max(DOM, 100ms) |
| 50KB CSS 5개 병렬, 가장 느린 게 300ms | FCP = max(DOM, 300ms) |
| `@import` 3단계 (각 100ms) | FCP ≥ 300ms (직렬화) |
| Critical CSS 인라인 (8KB) + 나머지 비동기 | FCP = max(DOM, 8KB 인라인 파싱 ≈ 5~10ms) |
| `media="print"` 분리 | 화면 FCP에 영향 없음 |

| CSS 파싱 자체 | 시간 |
|---|---|
| 10KB CSS | ~1~2 ms |
| 100KB CSS (Bootstrap) | ~10~20 ms |
| 500KB CSS (Tailwind 풀빌드) | ~50~100 ms + RuleSet 인덱싱 |

**경험칙** — Critical CSS는 인라인 14KB(첫 TCP CWND) 이하로 유지. 이걸 넘기면 첫 패킷을 받기 전에 끝나지 않는다.

---

## 🤔 트레이드오프

### CSS = 렌더링 차단
- ✅ FOUC 방지 (사용자 경험)
- ✅ 캐스케이드 일관성 보장
- ❌ FCP/LCP 직접 결정 요인
- ❌ Critical CSS 추출 같은 빌드 도구가 필요해짐

### CSSOM의 인덱스 구조
- ✅ 수만 규칙도 빠른 매칭 (O(1) 후보 추출)
- ✅ 디자인 시스템 확장에 유리
- ❌ RuleSet 구축 비용 (큰 CSS면 수십 ms)
- ❌ JS로 동적 추가 시 인덱스 무효화

### Critical CSS 인라이닝
- ✅ FCP 200~500ms 단축
- ❌ HTML 크기 증가 → 캐시 효율 ↓
- ❌ 페이지마다 다른 critical 추출 필요 (빌드 복잡도)
- ❌ 디자인 변경 시 stale 위험

### `media` 분리
- ✅ 차단 없이 다운로드
- ✅ 추가 빌드 도구 없이 가능
- ❌ 미디어 매칭이 바뀌면 (resize) 차단으로 승격

---

## 📌 핵심 정리

```
┌─ CSS는 렌더링 차단 리소스
│   • 모든 동기 <link rel="stylesheet">가 끝나야 첫 페인트
│   • 부분 CSSOM으로 그리면 FOUC + 깜빡임 → 안 그림
│
├─ CSS 파싱은 2단계
│   • CSS Tokenizer (공백도 토큰)
│   • CSS Parser → StyleSheetContents + StyleRule들
│
├─ CSSOM은 인덱스
│   • RuleSet: id_rules, class_rules, tag_rules 별도 맵
│   • 셀렉터 매칭이 O(전체 규칙)가 아님
│
├─ @import는 워터폴
│   • main.css 파싱 후에야 발견됨
│   • 절대 사용 금지 (성능 안티패턴)
│
├─ media 분리
│   • media="print", media="(min-width:...)"는 비차단
│   • 다운로드는 하지만 페인트를 막지 않음
│
└─ 최적화
    • Critical CSS 인라인 (≤14KB)
    • 나머지는 preload+onload trick
    • Constructable StyleSheets (모던 컴포넌트)
    • 디자인 시스템은 purge로 트리 쉐이킹
```

---

## 🤔 생각해볼 문제

**Q1.** `<body>` 안에 있는 `<link rel="stylesheet">`는 어떻게 동작하는가?

> 💡 **해설**
> HTML 명세상 `<link>`는 `<head>`에 두는 것이 원칙이지만, body 안에 있어도 동작한다. 단 Blink는 body 안의 stylesheet를 만나면 **이미 그려진 부분을 무효화하고 다시 그릴 가능성** 때문에 그 시점부터 새로운 렌더링 차단을 발생시킨다. 결과적으로 점진적 페인트가 깨지고 사용자는 화면이 잠깐 사라졌다 다시 나오는 경험을 한다. 그래서 명세도 best practice도 모든 차단 CSS를 `<head>`에 두라고 권한다.

**Q2.** `getComputedStyle(el).color`를 호출했을 때, 만약 페이지의 CSS가 아직 모두 도착하지 않았다면 무엇이 반환되는가?

> 💡 **해설**
> 일반적으로 `getComputedStyle`은 **동기 호출**이고 호출 시점의 CSSOM 기준 계산값을 반환한다. 그런데 동기 `<script>`는 앞선 모든 차단 CSS가 완성된 후에야 실행되도록 보장되므로, JS 코드 안에서 `getComputedStyle`을 호출하면 정의상 CSSOM은 완성된 상태다. 따라서 "CSS가 안 왔는데도 값이 반환되는" 상황은 정상 흐름에서는 발생하지 않는다. 다만 비동기 fetch로 동적으로 stylesheet를 주입한 직후에는 그 시트가 적용되기 전 값일 수 있다.

**Q3.** Tailwind CSS 풀빌드(약 5MB, 25만 규칙)를 그대로 배포하면 무슨 일이 일어나는가? Purge가 왜 필수인가?

> 💡 **해설**
> 다운로드 시간이 폭증해 FCP가 수 초 지연되고, CSS 파싱 자체도 수백 ms 메인 스레드를 점유한다. 더 큰 문제는 **RuleSet 인덱스 구축 비용**과 **메모리** — 25만 규칙을 메모리에 올리는 것만으로 모바일에서는 위험하다. 또한 모든 엘리먼트의 스타일 매칭마다 더 큰 후보 풀을 검사해야 한다. Purge는 실제 사용된 클래스만 남겨 보통 10~50KB로 줄이고, 이로써 CSS 파싱·매칭·메모리 모두 정상화된다.

---

<div align="center">

**[⬅️ 이전: DOM 트리 구성](./02-dom-tree-construction.md)** | **[다음: script와 파싱 — async/defer/module ➡️](./04-script-parsing-blocking.md)**

</div>
