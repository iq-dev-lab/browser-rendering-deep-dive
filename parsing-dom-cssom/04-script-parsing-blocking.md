# script와 파싱 — async / defer / module 완벽 비교

---

## 🎯 핵심 질문

- 기본 `<script>`, `async`, `defer`, `type="module"`은 **다운로드 시점**과 **실행 시점**이 각각 어떻게 다른가?
- 왜 `defer`는 **DOMContentLoaded 이전**에 실행되고 `async`는 아닌가?
- ES 모듈(`type="module"`)은 어떻게 자동으로 defer처럼 동작하는가? `async`까지 붙이면?
- 4가지 케이스를 다이어그램으로 정확히 그릴 수 있는가?
- 어떤 상황에 무엇을 써야 하는가? "그냥 다 defer" 안 되는 이유는?

---

## 🔍 왜 이게 존재하는가

처음 HTML에 `<script>`가 들어왔을 때(1995)는 단순했다. 파서가 만나면 **즉시 다운로드 + 즉시 실행**, 그동안 모든 파싱 정지. 이유는 `document.write` 때문이었다. 스크립트가 마크업을 즉석에서 만들어 낼 수 있으니, 파서는 그 결과까지 보고서야 다음을 읽을 수 있다.

이 모델은 페이지가 점점 커지면서 치명적인 약점이 됐다:
- 300KB JS = 300KB 동안 화면에 아무것도 안 그려짐
- analytics 같은 비핵심 스크립트가 LCP를 망가뜨림

해결책으로 **3가지 키워드**가 단계적으로 추가됐다:

1. **`defer` (HTML4, 2006~)** — "다운로드는 지금 시작하되, 실행은 파싱 끝난 후"
2. **`async` (HTML5)** — "다운로드도 비동기, 실행도 즉시. 순서 보장 없음"
3. **`type="module"` (ES2015)** — 모듈 그래프 + import 의존성 해결 + 자동 defer 동작

오늘날 4가지 케이스(default / async / defer / module)는 각자 다른 트레이드오프를 가진다.

---

## 😱 흔한 오해 또는 잘못된 사용

### 오해 1 — "async는 빠르니까 다 async로"

```html
<head>
  <script async src="jquery.js"></script>
  <script async src="bootstrap.js"></script>  <!-- jquery 의존 -->
  <script async src="app.js"></script>        <!-- 둘 다 의존 -->
</head>
```

`async`는 **다운로드 끝나는 즉시 실행**되며 **순서를 보장하지 않는다**. bootstrap이 jquery보다 먼저 실행되면 `$ is not defined` 에러가 난다.

### 오해 2 — defer면 무조건 안전

```html
<head>
  <script defer src="huge-300kb.js"></script>
</head>
<body>
  <!-- defer는 DOM 파싱 끝나야 실행됨. 그 사이 사용자가 버튼을 누르면? -->
  <button onclick="doSomething()">클릭</button>
</body>
```

`doSomething`이 huge-300kb.js 안에 있다면, 사용자는 페인트는 됐는데 클릭이 동작하지 않는 **TTI 갭**을 경험한다. defer는 파싱 차단을 없애주지만 실행은 여전히 메인 스레드에서 동기로 일어난다.

### 오해 3 — module과 async/defer 혼동

```html
<script type="module" defer src="app.mjs"></script>
<!-- defer는 무시됨. 어차피 module은 기본 defer -->

<script type="module" async src="app.mjs"></script>
<!-- async는 의미 있음! -->
```

### 오해 4 — `document.write`를 async/defer에서 사용

```html
<script async>
  document.write('<div>hi</div>');  // 무시되거나 페이지 통째로 덮어씀
</script>
```

async/defer 스크립트의 `document.write`는 명세상 무시되거나 콘솔 경고를 띄운다. 의미상 "이미 파싱이 어디까지 갔는지 모르는데 어디에 쓸지?" 문제.

---

## ✨ 올바른 이해와 패턴

### 4가지 케이스 다이어그램

```
범례:  ███ HTML 파싱   ▓▓▓ 스크립트 다운로드   ▒▒▒ 스크립트 실행

(1) 기본 <script src=...> ───────────────────────────────────
   파싱:  ████████ [정지 ──────────] ████████
   다운로드:        ▓▓▓▓▓▓▓▓
   실행:                    ▒▒▒▒▒
   특징: 다운로드+실행 동안 파싱 완전 정지

(2) <script async src=...> ──────────────────────────────────
   파싱:  ████████████ [정지] ████████████
   다운로드:    ▓▓▓▓▓▓▓
   실행:               ▒▒▒▒▒
   특징: 다운로드는 병렬, 실행만 파싱 잠깐 차단
        다운로드 끝난 순서대로 실행 → 순서 비결정

(3) <script defer src=...> ──────────────────────────────────
   파싱:  █████████████████████████████
   다운로드:    ▓▓▓▓▓▓▓
   실행:                            ▒▒▒▒▒
   특징: 다운로드 병렬, 파싱 완료 후 순서대로 실행
        DOMContentLoaded 직전

(4) <script type="module" src=...> ──────────────────────────
   파싱:  █████████████████████████████
   다운로드(엔트리): ▓▓▓▓▓
   다운로드(deps):       ▓▓▓ ▓▓▓ ▓▓▓
   실행:                              ▒▒▒▒▒
   특징: import 그래프 해결, 기본 defer
        ESM CORS 적용, strict mode 기본
```

### 의사결정 트리

```
이 스크립트는...

├─ DOM과 무관하고 다른 스크립트와도 독립적인가?
│   (analytics, ad, A/B testing)
│   └─► async 사용
│
├─ DOM 의존, 순서 중요, 첫 페인트 전에 필요 없음?
│   └─► defer 사용 (대부분의 앱 코드)
│
├─ import/export 사용하고 모듈 그래프인가?
│   └─► type="module" (자동 defer)
│       └─ 매우 작고 즉시 실행? 추가로 async
│
└─ 인라인이고 초기 화면 critical?
    └─► <script> 그대로 (단, 짧게)
```

### 권장 템플릿

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <link rel="preload" href="/app.js" as="script">
  <script defer src="/app.js"></script>            <!-- 메인 앱 -->
  <script defer src="/vendors.js"></script>        <!-- 라이브러리, 순서 보장 -->
  <script async src="/analytics.js"></script>     <!-- 독립적 -->
</head>
<body>
  ...
</body>
</html>
```

---

## 🔬 내부 동작 원리

### Blink의 `HTMLParserScriptRunner`

```cpp
// third_party/blink/renderer/core/script/html_parser_script_runner.h
class HTMLParserScriptRunner {
  // 파서를 정지시켜야 하는 script (default, defer가 아직 도착 안 함 등)
  Member<PendingScript> parser_blocking_script_;

  // defer 스크립트들 (도착 순서 무관, 등장 순서대로 보관)
  HeapDeque<Member<PendingScript>> scripts_to_execute_after_parsing_;

  void ProcessScriptElement(HTMLScriptElement* script,
                            TextPosition position) {
    PendingScript* pending = script->PrepareScript(position);
    if (!pending) return;  // src 없거나 비실행

    switch (script->GetScriptType()) {
      case kClassic:
        if (script->HasAttribute(kAsyncAttr)) {
          // async: 별도 큐, 다운로드 끝나는 대로 실행
          host_->NotifyScriptLoaded(pending);
        }
        else if (script->HasAttribute(kDeferAttr) && parser_inserted) {
          // defer: 끝까지 모아뒀다가 파싱 후 순서대로
          scripts_to_execute_after_parsing_.push_back(pending);
        }
        else {
          // default: 파서 차단
          parser_blocking_script_ = pending;
          parser_->PauseParsing();
        }
        break;
      case kModule:
        // 모듈: 항상 defer 동작 + 그래프 fetch
        ...
    }
  }

  // 파싱 다 끝났을 때
  void ExecuteScriptsWaitingForParsing() {
    while (!scripts_to_execute_after_parsing_.empty()) {
      PendingScript* p = scripts_to_execute_after_parsing_.TakeFirst();
      if (!p->IsReady()) {
        // 아직 다운로드 안 끝났으면 대기
        p->WatchForLoad(this);
        return;
      }
      p->ExecuteScriptBlock();
    }
    // 모두 끝나면 DOMContentLoaded 발사
    document_->FinishedParsing();
  }
};
```

### 모듈은 다른 경로

```cpp
// 모듈은 ModuleScript / ModuleMap 사용
class Modulator {
  ModuleMap module_map_;  // url -> ModuleScript

  void FetchTree(const KURL& url) {
    // 1) 엔트리 모듈 fetch
    // 2) 파싱 후 import 추출
    // 3) 각 import를 재귀 fetch (병렬)
    // 4) 그래프 완성되면 evaluation
  }
};
```

모듈은 `import` 문이 정적이므로 (동적 `import()` 제외) **빌드 타임에 가까운 정적 분석**이 가능하고, 그래프 전체를 미리 fetch한 뒤 한 번에 실행한다.

### 실행 순서 보장 규칙

Blink가 보장하는 것:
- **defer**: 등장 순서대로 (HTML에 쓰인 순서)
- **async**: 다운로드 끝난 순서 (비결정적)
- **module**: 의존성 위상 정렬 후 등장 순서
- **default**: 등장 순서, 동기

### CSSOM 의존

이전 문서에서 본 것처럼, 동기 `<script>`는 **앞선 CSS의 CSSOM 완료**를 기다린다.

```cpp
// PendingScript::IsReady()
bool IsReady() const {
  return ResourceIsLoaded() && CSSOMReady();
  //                            ^^^^^^^^^^^
  //   script가 CSS 의존 API 호출할 수도 있으므로 CSSOM 대기
}
```

`async`도 실행 직전에 CSSOM 대기 — 즉 다운로드는 일찍 끝나도 실행은 CSS가 막을 수 있다.

---

## 💻 실험으로 확인하기

### 실험 1 — 4가지 케이스 동시 비교

`base.html`을 4개 복사해서 각각 default/async/defer/module로 만든 뒤 같은 더미 script(3MB, 2초)를 로딩.

```html
<!DOCTYPE html>
<html>
<head>
  <script>performance.mark('parse-start')</script>

  <!-- 케이스 1: 그냥 -->
  <script src="/heavy.js"></script>
  <!-- 케이스 2: <script async src="/heavy.js"></script> -->
  <!-- 케이스 3: <script defer src="/heavy.js"></script> -->
  <!-- 케이스 4: <script type="module" src="/heavy.mjs"></script> -->

  <script>performance.mark('after-script-tag')</script>
</head>
<body>
  <h1 id="h">제목</h1>
  <script>
    requestAnimationFrame(() => {
      performance.mark('first-rAF');
      const e = performance.getEntriesByType('mark');
      console.table(e.map(m => ({name: m.name, t: m.startTime.toFixed(1)})));
    });
  </script>
</body>
</html>
```

| 케이스 | parse-start | after-script-tag | first-rAF |
|---|---|---|---|
| default | 0 | **2000+** | 2000+ |
| async | 0 | 0~2 | **다운로드 끝나는 시점** |
| defer | 0 | 0~2 | ~10 (파싱 끝) |
| module | 0 | 0~2 | ~10 |

### 실험 2 — async 순서 비결정성

```html
<script async src="/a.js"></script>  <!-- 100ms 다운로드 -->
<script async src="/b.js"></script>  <!-- 50ms 다운로드 -->
```

`b.js`가 먼저 실행된다. `a.js`에서 정의한 변수를 `b.js`가 쓰면 ReferenceError.

### 실험 3 — defer 순서 보장

```html
<script defer src="/late-arrival.js"></script>   <!-- 500ms -->
<script defer src="/quick.js"></script>          <!-- 50ms -->
```

`quick.js`가 먼저 도착해도 실행은 `late-arrival.js` 이후. DevTools에서 명확히 보임.

### 실험 4 — DOMContentLoaded 타이밍

```html
<script>
  document.addEventListener('DOMContentLoaded', () =>
    console.log('DCL at', performance.now()));
  window.addEventListener('load', () =>
    console.log('load at', performance.now()));
</script>
<script defer src="/heavy-defer.js"></script>
<script async src="/heavy-async.js"></script>
```

defer는 DCL **이전**, async는 DCL **이후/이전 비결정**. 이미지 같은 리소스가 다 끝나면 `load`.

---

## ⚡ 성능 임팩트

가상 페이지: HTML 50KB, CSS 30KB, JS 200KB(2s 다운로드), 이미지 1MB

| 시나리오 | FCP | LCP | TTI |
|---|---|---|---|
| default `<script>` head | 2050ms | 2100ms | 2100ms |
| async | 100ms | 150ms | 2100ms |
| defer | 100ms | 150ms | 2100ms |
| module | 100ms | 150ms | 2200ms (그래프 fetch) |

**핵심** — async/defer/module은 FCP/LCP를 크게 개선하지만, **TTI는 결국 스크립트 실행이 끝나야 도달**한다. 무거운 스크립트는 코드 스플리팅으로 줄이는 게 본질적 해결.

| 항목 | 비용 |
|---|---|
| `<script>` 다운로드 차단 (300KB, 3G) | ~1500ms FCP 지연 |
| `<script>` 파싱·컴파일 (200KB) | ~100~300ms 메인 스레드 |
| `defer` 전환만으로 FCP 개선 | 평균 -1.5s (느린 네트워크) |
| async 잘못 써서 race | 디버깅 비용 수 시간~수 일 |

---

## 🤔 트레이드오프

### default `<script>`
- ✅ 단순. 명시적 순서.
- ❌ FCP/LCP 직접 악화
- ❌ 인라인 외에는 거의 안티패턴

### async
- ✅ 가장 일찍 실행 가능 (다운로드 끝나는 즉시)
- ✅ 독립 스크립트에 이상적 (analytics, RUM)
- ❌ 순서 비결정 → 의존 있으면 안 됨
- ❌ 실행 시점이 비결정적이라 측정/디버깅 어려움

### defer
- ✅ FCP/LCP 영향 최소
- ✅ 등장 순서 보장
- ✅ DCL 이전 보장 → 대부분 앱 코드 적합
- ❌ TTI는 여전히 스크립트 실행에 종속
- ❌ 인라인 script에는 적용 불가 (`src` 있어야 동작)

### module
- ✅ 의존성 그래프 자동 해결
- ✅ Tree shaking 친화 (정적 import)
- ✅ Strict mode + 스코프 격리
- ❌ CORS 필수 (`crossorigin`)
- ❌ 그래프 fetch 워터폴 가능성 (HTTP/2 push 또는 modulepreload 필요)
- ❌ 구형 브라우저 (IE11) 미지원 → `nomodule` fallback

---

## 📌 핵심 정리

```
┌─ 4가지 케이스의 다운로드/실행 매트릭스
│
│             다운로드 차단?   실행 차단?    순서 보장?
│   default    O                 O            O (등장 순)
│   async      X                 O            X (도착 순)
│   defer      X                 O*           O (등장 순)
│   module     X                 O*           O (위상 정렬 + 등장 순)
│   * 파싱은 안 막지만 실행은 메인 스레드 동기
│
├─ 실행 시점
│   default: 만나는 즉시 (다운로드 + CSSOM 대기 후)
│   async:   다운로드 끝나는 즉시 (CSSOM 대기)
│   defer:   파싱 끝난 후, DCL 직전
│   module:  그래프 완성 후, defer와 비슷
│
├─ 사용 가이드
│   • 앱 코드 → defer (또는 module)
│   • analytics/광고 → async
│   • critical 인라인 → 그냥 <script>
│   • 절대 안 쓰는 게 좋은 패턴: head의 동기 <script src>
│
└─ 주의
    • async + 의존 있는 라이브러리 = race
    • document.write는 async/defer/module에서 동작 안 함
    • module + defer 동시 사용 시 defer 무시
    • script는 모두 CSSOM 대기 (앞선 CSS 차단 영향 받음)
```

---

## 🤔 생각해볼 문제

**Q1.** 다음 두 코드의 실행 결과가 다른 이유는?
```html
<!-- A -->
<script defer src="lib.js"></script>
<script defer src="app.js"></script>

<!-- B -->
<script async src="lib.js"></script>
<script async src="app.js"></script>
```
`app.js`가 `lib.js`의 전역 변수를 사용한다.

> 💡 **해설**
> A의 `defer`는 **등장 순서 실행을 보장**하므로 `lib.js`가 먼저, `app.js`가 다음에 실행돼 정상 동작한다. B의 `async`는 **다운로드 끝나는 순서대로 실행**하므로 `app.js`가 더 작아 먼저 도착하면 lib의 전역이 없는 상태에서 실행되어 `ReferenceError`가 발생한다. 캐시 상태나 네트워크 조건에 따라 가끔만 깨지는 hard-to-reproduce 버그가 되기 쉽다. 의존성 있는 스크립트는 항상 defer 또는 module로 묶어야 한다.

**Q2.** `<script type="module">`은 왜 자동으로 defer처럼 동작하도록 명세에 정해졌을까?

> 💡 **해설**
> 모듈은 `import`로 다른 모듈을 fetch해야 하므로 **본질적으로 비동기 그래프 해결**이 필요하다. 동기 차단으로 만들면 import 한 줄마다 네트워크 RTT만큼 파서를 정지시켜야 하는데, 이는 받아들일 수 없는 비용이다. 또한 모듈은 strict mode와 독립 스코프 등 **현대적 코드 작성을 전제**하므로, 동기 `document.write` 같은 레거시 호환성을 신경 쓸 필요가 없다. 그래서 처음부터 defer 의미를 기본으로 채택했고, 더 일찍 실행하고 싶으면 `async`를 명시하도록 했다.

**Q3.** `defer`가 등장하기 전에는 어떤 트릭으로 비슷한 효과를 냈을까?

> 💡 **해설**
> 가장 일반적인 방법은 `<script>`를 **`</body>` 직전에 두는 것**이었다. 파서가 본문을 모두 다 읽은 후에야 스크립트를 만나니 파싱 차단 영향이 없고, DOM도 이미 준비된 상태에서 실행됐다. 또 다른 트릭은 JS로 `<script>` 엘리먼트를 동적 생성해 `appendChild`하는 방법으로, 이 경우 자동으로 async 의미를 갖는다. 그러나 둘 다 프리로드 스캐너 혜택을 못 받거나 순서가 깨지는 단점이 있어, `defer` 도입 후 모범 답안이 명확해졌다.

---

<div align="center">

**[⬅️ 이전: CSSOM 구성](./03-cssom-construction.md)** | **[다음: Render Tree ➡️](./05-render-tree.md)**

</div>
