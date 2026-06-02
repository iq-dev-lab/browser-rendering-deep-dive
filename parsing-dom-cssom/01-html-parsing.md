# HTML 파싱 — 토크나이저, 트리 빌더, 그리고 프리로드 스캐너

---

## 🎯 핵심 질문

- HTML 파서는 왜 **토크나이저(Tokenizer)**와 **트리 빌더(Tree Builder)**의 2단계로 분리되어 있는가?
- 네트워크에서 바이트가 조금씩 도착하는데도 어떻게 **스트리밍 파싱(streaming parsing)**이 가능한가?
- `<script>`가 파싱을 멈춘 사이에도 왜 이미지·CSS는 미리 다운로드되는가? **프리로드 스캐너(Preload Scanner)**의 정체는?
- HTML5 파서가 **상태 기반(state machine)** 으로 설계된 이유는?
- 파서가 "관용적(forgiving)"이라는 말은 무슨 뜻이고, 이게 왜 웹 호환성의 핵심인가?

---

## 🔍 왜 이게 존재하는가

브라우저는 서버에서 HTML을 한 번에 받지 않는다. TCP 세그먼트 단위로 잘려서 수십~수백 ms에 걸쳐 조각조각 들어온다. 만약 파서가 "전체 문서가 다 와야 시작할 수 있다"는 구조였다면, **TTFB 후 첫 바이트가 도착해도 화면에는 아무 변화가 없을 것**이다. 그래서 HTML 파서는 처음부터 **들어오는 바이트 스트림을 즉시 소비**하도록 설계됐다.

이 스트리밍을 가능하게 하는 핵심 분리가 바로:

1. **HTMLTokenizer** — 바이트 → 토큰(StartTag, EndTag, Character, Comment, Doctype)
2. **HTMLTreeBuilder** — 토큰 → DOM 노드

토크나이저는 "지금까지 본 문자만으로 다음 상태를 결정"하는 순수 상태 기계다. 트리 빌더는 토큰을 받아 **DOM 트리에 노드를 삽입**하는 역할만 한다. 두 단계가 분리돼 있으니 토크나이저는 1바이트라도 들어오면 일을 시작할 수 있고, 트리 빌더도 토큰 하나가 완성되는 즉시 DOM에 반영한다.

또 하나의 설계 배경 — **HTML은 깨져 있어도 렌더링되어야 한다**. 닫는 태그가 빠지거나, `<table>` 안에 잘못된 요소가 들어와도 브라우저는 절대 파싱을 포기하지 않는다. HTML5 명세는 모든 "오류"에 대한 정확한 복구 알고리즘을 규정하고 있다. XML 파서처럼 첫 에러에 stop하는 구조였다면 웹의 90%는 빨간 에러 화면이 됐을 것이다.

---

## 😱 흔한 오해 또는 잘못된 사용

### 오해 1 — "HTML 파싱은 한 번에 끝난다"

```html
<!-- 많은 개발자가 이렇게 상상함 -->
<!DOCTYPE html>
<html>
  <head>
    <title>...</title>
    <script src="huge-3mb-bundle.js"></script>
    <link rel="stylesheet" href="critical.css">
  </head>
  <body>
    <img src="hero.jpg">
    <!-- 위 script가 끝날 때까지 hero.jpg 다운로드도 안 될 거라고 생각함 -->
  </body>
</html>
```

실제로는 **프리로드 스캐너**가 `<script>` 파싱이 차단된 동안에도 문서 뒤쪽을 훑어서 `critical.css`, `hero.jpg`를 먼저 다운로드 시작한다. 하지만 이걸 모르고 "script가 head에 있으니까 어차피 다 막힌다"고 생각하면 최적화 기회를 놓친다.

### 오해 2 — `innerHTML`은 가벼운 작업

```javascript
// 안티패턴: 매 프레임마다 innerHTML 갱신
function updateList(items) {
  const html = items.map(i => `<li>${i.name}</li>`).join('');
  document.getElementById('list').innerHTML = html;
  // 이 한 줄이 토크나이저 + 트리 빌더 + 기존 DOM 폐기 + 새 DOM 구성을 모두 트리거
}
```

`innerHTML = '...'`은 **문자열을 다시 HTML 파서에 통과시킨다**. 작은 문자열이라도 토크나이저 상태 기계가 한 글자씩 돌아가고, 트리 빌더는 fragment 컨텍스트를 만들어 노드를 생성한 뒤 기존 자식들을 모두 폐기한다. 1000개 짜리 리스트면 수 ms가 그냥 사라진다.

### 오해 3 — "잘 닫힌 HTML이 빠르다"

```html
<p>첫 번째 문단
<p>두 번째 문단
<p>세 번째 문단
```

닫는 태그가 없어도 HTML5 파서는 정확히 3개의 `<p>` 형제 노드를 만든다. 이건 "버그를 봐주는" 게 아니라 **명세에 규정된 정상 동작**이다. 명시적으로 `</p>`를 닫는다고 파싱이 빨라지지 않는다. 다만 가독성과 다른 개발자의 정신 건강에는 좋다.

---

## ✨ 올바른 이해와 패턴

HTML 파싱 파이프라인을 정확하게 그리면 이렇게 된다.

```
Network                Decoder              Tokenizer            TreeBuilder         DOM
─────────              ────────             ──────────           ───────────         ────
[bytes]   ──UTF-8──>  [code points] ──>   [tokens]      ──>     [insertion]   ──>  Document
                                            │                      │
                                            └──► Preload Scanner   │
                                                  (별도 스레드)     │
                                                  src/href 추출    │
                                                  ↓                │
                                                ResourceFetcher    │
                                                  ↓                │
                                                Network ◄──────────┘
                                                                   │
                                                <script> 만나면    │
                                                  ├─ 동기 script   │
                                                  │   다운로드+실행│
                                                  │   완료까지     │
                                                  │   TreeBuilder  │
                                                  │   정지         │
                                                  └─ Tokenizer는   │
                                                     계속 돌면서   │
                                                     프리로드 스캔 │
```

핵심 패턴은 **"파서는 막혀도, 네트워크는 막지 마라"**.

```html
<!DOCTYPE html>
<html>
<head>
  <!-- 1) 중요한 CSS는 link로 먼저 선언 -->
  <link rel="stylesheet" href="/critical.css">

  <!-- 2) 큰 JS는 defer로 -> 파서 차단 없음 -->
  <script defer src="/app.js"></script>

  <!-- 3) 프리로드 힌트로 스캐너에 명시 -->
  <link rel="preload" href="/hero.jpg" as="image">
  <link rel="preconnect" href="https://cdn.example.com">
</head>
<body>
  <img src="/hero.jpg" alt="..." fetchpriority="high">
  ...
</body>
</html>
```

---

## 🔬 내부 동작 원리

Blink의 `HTMLDocumentParser` 구조를 단순화하면 다음과 같다.

```cpp
// third_party/blink/renderer/core/html/parser/html_document_parser.h
class HTMLDocumentParser : public ScriptableDocumentParser {
  HTMLTokenizer tokenizer_;          // 상태 기계
  HTMLTreeBuilder tree_builder_;     // 토큰 -> DOM 삽입
  HTMLPreloadScanner preload_scanner_; // 별도로 동작
  HTMLParserScriptRunner script_runner_;

  void Append(const String& input) {
    input_.Append(input);
    PumpTokenizer();          // 가능한 한 많은 토큰 생성
  }

  void PumpTokenizer() {
    while (CanTakeNextToken()) {
      HTMLToken token;
      if (!tokenizer_.NextToken(input_, token))
        break;                // 더 이상 완성된 토큰 없음 (스트림 대기)

      tree_builder_.ConstructTree(token);  // DOM에 삽입

      if (tree_builder_.HasParserBlockingScript()) {
        RunScriptsForPausedTreeBuilder();  // <script> 동기 실행
        // 이 동안 PreloadScanner는 별도로 계속 진행
      }
    }
  }
};
```

`HTMLTokenizer::NextToken`은 명세에 정의된 약 **80개의 상태(state)** 를 따른다. 예를 들어 `Data` 상태에서 `<`를 만나면 `TagOpen`으로, 거기서 알파벳을 만나면 `TagName`으로 전이한다. 각 상태는 **순수 함수**처럼 동작 — 입력 한 글자와 현재 상태만 보고 다음 상태와 출력 토큰을 결정한다. 이것이 스트리밍을 가능하게 하는 수학적 근거다.

```cpp
// 단순화된 토크나이저 루프
enum State { Data, TagOpen, TagName, AttributeName, ... };

bool HTMLTokenizer::NextToken(SegmentedString& source, HTMLToken& token) {
  while (!source.IsEmpty()) {
    UChar c = source.CurrentChar();
    switch (state_) {
      case Data:
        if (c == '<') { state_ = TagOpen; source.Advance(); continue; }
        token.AppendCharacter(c); source.Advance();
        if (TokenComplete()) return true;
        break;
      case TagOpen:
        if (IsAlpha(c)) { state_ = TagName; token.BeginStartTag(c); ... }
        ...
    }
  }
  return false;  // 더 이상 입력 없음. 다음 chunk 기다림
}
```

**프리로드 스캐너**는 별도의 가벼운 HTMLTokenizer 인스턴스를 사용한다. 트리 빌더가 `<script>`에 막혀 있는 동안, 프리로드 스캐너는 같은 입력 스트림을 따로 토크나이즈하면서 `<link rel="stylesheet" href>`, `<script src>`, `<img src>`, `srcset` 등을 찾아 즉시 `ResourceFetcher`에 요청을 던진다. **트리 빌더 없이도** 동작하므로 DOM에 노드가 추가되지는 않지만, 리소스 다운로드는 미리 시작된다.

```cpp
// HTMLPreloadScanner의 컨셉
class HTMLPreloadScanner {
  void Scan(const SegmentedString& source) {
    HTMLToken token;
    while (preload_tokenizer_.NextToken(source, token)) {
      if (token.IsStartTag()) {
        if (token.TagName() == "link" || token.TagName() == "script" ||
            token.TagName() == "img") {
          PreloadRequest request = ExtractPreloadFrom(token);
          if (request.IsValid())
            resource_fetcher_->PreloadRequest(request);  // 즉시 fetch
        }
      }
    }
  }
};
```

---

## 💻 실험으로 확인하기

### 실험 1 — 프리로드 스캐너 효과 측정

```html
<!-- slow-script-test.html -->
<!DOCTYPE html>
<html>
<head>
  <title>Preload Scanner Test</title>
  <!-- 의도적으로 느린 스크립트 (서버에서 2초 sleep) -->
  <script src="/slow-2s.js"></script>
</head>
<body>
  <img src="/hero.jpg">  <!-- 1MB 이미지 -->
  <link rel="stylesheet" href="/style.css">
</body>
</html>
```

DevTools **Network** 탭을 열고 "Waterfall"을 보면:
- `slow-2s.js` — 0ms 시작, 2000ms 종료
- `hero.jpg` — **약 5~10ms 시작** (스캐너가 미리 발견!)
- `style.css` — 마찬가지로 거의 동시에 시작

만약 프리로드 스캐너가 없었다면 `hero.jpg`는 2000ms 이후에야 다운로드를 시작했을 것이다.

### 실험 2 — 토크나이저 상태 시각화

`chrome://tracing`에서 "Loading" 카테고리를 켜고 페이지를 로드하면 `HTMLDocumentParser::PumpTokenizer`, `HTMLTreeBuilder::ConstructTreeFromToken` 이벤트가 ms 단위로 보인다. 대형 페이지(MDN, 위키피디아 메인)는 파싱이 **수십 번의 작은 청크**로 쪼개져 일어나는 것을 직접 볼 수 있다.

### 실험 3 — innerHTML vs createElement

```javascript
console.time('innerHTML');
const div1 = document.createElement('div');
div1.innerHTML = '<ul>' + Array(10000).fill('<li>x</li>').join('') + '</ul>';
console.timeEnd('innerHTML');

console.time('createElement');
const div2 = document.createElement('div');
const ul = document.createElement('ul');
for (let i = 0; i < 10000; i++) {
  const li = document.createElement('li');
  li.textContent = 'x';
  ul.appendChild(li);
}
div2.appendChild(ul);
console.timeEnd('createElement');
```

흔히 `createElement`가 더 빠를 거라 생각하지만, 최신 V8/Blink에서는 **innerHTML이 거의 비슷하거나 빠를** 때가 많다. C++ 토크나이저가 JS 루프보다 빠르기 때문이다.

---

## ⚡ 성능 임팩트

| 시나리오 | 파싱 시간 | 비고 |
|---|---|---|
| 50KB HTML, 외부 리소스 없음 | ~5ms | 토크나이저+트리빌더 |
| 50KB HTML + head에 동기 script (다운로드 200ms) | **+200ms** | 파서 차단 |
| 위와 동일 + 프리로드 스캐너 동작 | +200ms이지만 CSS/이미지는 병렬 | 실질 FCP 개선 100~500ms |
| 1MB HTML (긴 article 페이지) | ~30~80ms | 청크 단위 인터리브 |
| `innerHTML`로 1만 노드 생성 | ~20~40ms | 메인 스레드 점유 |

**메모리** — DOM 노드 1개당 약 200~400 bytes (Blink 내부 표현 기준). 1만 노드면 약 2~4MB. 모바일 저사양 기기에서는 GC pressure 원인이 된다.

프리로드 스캐너의 효과는 측정상 **FCP를 평균 1.6초, LCP를 1.9초 단축**시킨다고 알려져 있다 (Chrome 팀 내부 측정).

---

## 🤔 트레이드오프

### 스트리밍 파싱 (토크나이저 + 트리빌더 분리)
- ✅ 첫 바이트가 도착하자마자 일 시작 → TTI 단축
- ✅ 메모리 효율적 (전체 문서를 버퍼링하지 않음)
- ✅ 프리로드 스캐너와 자연스럽게 결합
- ❌ 구현 복잡도 폭증 (상태 기계 80개+)
- ❌ 에러 복구 알고리즘이 명세에 수십 페이지

### 관용적(forgiving) 파싱
- ✅ 웹 호환성 — 90년대 HTML도 동작
- ✅ 인간 친화적 (닫는 태그 빼먹어도 OK)
- ❌ XSS 패턴이 다양해짐 (파서가 "복구"해서 의도치 않은 노드 생성)
- ❌ 명세 학습 비용 증가

### 프리로드 스캐너
- ✅ 파서 차단 중에도 리소스 다운로드 병렬화
- ✅ 별도 구현 없이 모든 페이지가 자동 혜택
- ❌ `document.write`로 동적 삽입된 리소스는 미리 못 찾음
- ❌ JS로 생성된 `<img>` 등은 스캐너 영역 밖

---

## 📌 핵심 정리

```
┌─ HTML 파싱 = Tokenizer + TreeBuilder 2단계
│   • Tokenizer: 바이트 -> 토큰 (순수 상태 기계, 80여개 상태)
│   • TreeBuilder: 토큰 -> DOM 노드 삽입
│
├─ 스트리밍 파싱
│   • TCP 세그먼트마다 PumpTokenizer 호출
│   • 토큰 1개 완성되는 즉시 트리 빌더로 전달
│
├─ Preload Scanner
│   • 별도 HTMLTokenizer 인스턴스
│   • <script>가 파서를 막아도 독립적으로 동작
│   • <link>, <script src>, <img>, srcset 미리 fetch
│   • FCP/LCP 1초+ 단축 효과
│
├─ 관용성(forgiving)
│   • HTML5 명세에 모든 에러 복구 알고리즘 규정
│   • 깨진 HTML도 "정확히 정해진 방식으로" 복구
│
└─ 최적화 규칙
    • <head>에 critical CSS link 먼저
    • <script>는 defer 또는 async
    • <link rel="preload">로 스캐너에 힌트
    • innerHTML 남용 금지 (파서 재호출)
```

---

## 🤔 생각해볼 문제

**Q1.** `document.write('<script src="x.js"></script>')`를 페이지 로드 중에 호출하면, 프리로드 스캐너가 `x.js`를 미리 가져올 수 있을까?

> 💡 **해설**
> 못 가져온다. 프리로드 스캐너는 **이미 네트워크로 받은 원시 HTML 바이트 스트림**을 토크나이즈해서 리소스를 찾는다. `document.write`는 스크립트 실행 시점에 동적으로 마크업을 삽입하는 것이므로, 스캐너가 미리 볼 수 있는 정보가 아니다. Chrome은 이를 감지해서 콘솔에 경고를 띄우고 **"Intervention"** 으로 차단하기도 한다. 이것이 `document.write`가 사실상 금기시되는 핵심 이유 중 하나다.

**Q2.** HTML 파서가 토크나이저와 트리 빌더로 나뉘어 있지 않고 한 덩어리였다면 어떤 문제가 생길까?

> 💡 **해설**
> 가장 큰 문제는 **프리로드 스캐너 같은 부수 작업을 끼워 넣기 어렵다**는 점이다. 토크나이저가 독립된 순수 함수이기 때문에 같은 입력 스트림에 대해 별도 인스턴스를 만들어 가볍게 스캔할 수 있다. 또한 **에러 복구 로직이 트리 빌더에 집중**되어 있어 토크나이저는 단순하게 유지된다. 한 덩어리였다면 상태 폭발과 테스트 불가능성에 직면했을 것이다. 마지막으로 **점진적 파싱**에서 토큰 경계가 명확하지 않으면 어디까지 안전하게 처리했는지 알기 어려워진다.

**Q3.** 다음 HTML이 파싱되면 DOM 트리가 어떻게 구성될까?
```html
<table><div>hello</div><tr><td>cell</td></tr></table>
```

> 💡 **해설**
> `<table>` 안에는 `<div>`가 올 수 없다는 게 HTML5 명세 규칙이다. 트리 빌더는 **"foster parenting"** 이라는 복구 알고리즘을 적용해 `<div>hello</div>`를 `<table>`의 **이전 형제**로 끌어낸다. 결과는 `<div>hello</div><table><tbody><tr><td>cell</td></tr></tbody></table>`가 된다. 또한 `<tr>`이 직접 `<table>` 자식으로 오면 자동으로 `<tbody>`가 삽입된다. 이런 "조용한 재배치"는 디버깅을 어렵게 하는 원인이 되기도 하므로, 마크업은 가능한 명세를 따라 작성하는 게 좋다.

---

<div align="center">

**[다음: DOM 트리 구성 ➡️](./02-dom-tree-construction.md)**

</div>
