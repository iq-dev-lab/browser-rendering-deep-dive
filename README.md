<div align="center">

# 🌐 Browser Rendering Deep Dive

**"CSS를 적용하는 것과, 브라우저가 그것을 픽셀로 바꾸는 파이프라인을 아는 것은 다르다"**

<br/>

> *"애니메이션을 만드는 것과, 왜 어떤 애니메이션은 끊기고 어떤 건 60fps로 부드러운지 아는 것은 다르다"*

DOM·CSSOM 파싱부터 Layout / Paint / Composite, GPU 합성, 메인 스레드 병목, 60fps 프레임 예산까지
**왜 이 변경이 reflow를 일으키는가** 라는 질문으로 브라우저 렌더링 파이프라인을 끝까지 파헤칩니다

<br/>

[![GitHub](https://img.shields.io/badge/GitHub-dev--book--lab-181717?style=flat-square&logo=github)](https://github.com/dev-book-lab)
[![Chrome](https://img.shields.io/badge/Chrome-DevTools-4285F4?style=flat-square&logo=googlechrome&logoColor=white)](https://developer.chrome.com/docs/devtools/)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)](https://developer.mozilla.org/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)](https://developer.mozilla.org/docs/Web/CSS)
[![Blink](https://img.shields.io/badge/Engine-Blink_/_WebKit-FF6B35?style=flat-square)](https://www.chromium.org/blink/)
[![Docs](https://img.shields.io/badge/Docs-38개-blue?style=flat-square&logo=readthedocs&logoColor=white)](./README.md)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square&logo=opensourceinitiative&logoColor=white)](./LICENSE)

</div>

---

## 🎯 이 레포에 대하여

CSS와 애니메이션에 관한 자료는 넘쳐납니다. 하지만 대부분은 **"어떻게 스타일을 주나"** 에서 멈춥니다.

| 일반 자료 | 이 레포 |
|----------|---------|
| "`transform: translate`로 움직이세요, 성능이 좋습니다" | `transform`이 Layout과 Paint를 건너뛰고 합성 스레드에서만 처리되는 GPU 파이프라인 전체 |
| "리플로우는 피하세요" | 어떤 속성 읽기/쓰기가 `Document::UpdateStyleAndLayout()`을 즉시 강제하는지, Blink 내부 호출 경로 |
| "`will-change`를 쓰면 빨라집니다" | 합성 레이어 생성의 메모리 비용, 레이어 폭발의 GPU 메모리 트레이드오프, 언제 효과가 없는지 |
| "60fps를 목표로 하세요" | 16.6ms 프레임 예산 안에서 JS / Style / Layout / Paint / Composite가 어떻게 경쟁하는가 |
| "`requestAnimationFrame`을 쓰세요" | 이벤트 루프의 Render Steps 진입 타이밍, vsync 정렬, microtask와의 순서 |
| 이론 나열 | DevTools Performance / Rendering 패널로 직접 측정 + Before/After 프레임타임 비교 |

> **선행 학습 권장**: [GPU Graphics Deep Dive](https://github.com/dev-book-lab/gpu-graphics-deep-dive) — Composite와 Paint가 결국 GPU로 가는 바닥을 이해한 후 이 레포를 학습하면 효과가 배가됩니다.

---

## 🚀 빠른 시작

각 챕터의 첫 문서부터 바로 학습을 시작하세요!

[![Browser Architecture](https://img.shields.io/badge/🔹_Ch1-멀티프로세스_브라우저-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)](./browser-architecture/01-multi-process-browser.md)
[![Parsing](https://img.shields.io/badge/🔹_Ch2-HTML_파싱과_DOM_구성-E34F26?style=for-the-badge&logo=html5&logoColor=white)](./parsing-dom-cssom/01-html-parsing.md)
[![Style Layout](https://img.shields.io/badge/🔹_Ch3-스타일_계산과_Reflow-1572B6?style=for-the-badge&logo=css3&logoColor=white)](./style-and-layout/01-style-calculation.md)
[![Paint Composite](https://img.shields.io/badge/🔹_Ch4-페인트와_합성_레이어-FF6B35?style=for-the-badge)](./paint-and-composite/01-paint-and-draw-calls.md)
[![60fps](https://img.shields.io/badge/🔹_Ch5-16.6ms_프레임_예산-00C853?style=for-the-badge)](./rendering-performance-60fps/01-frame-budget-16ms.md)
[![JS Rendering](https://img.shields.io/badge/🔹_Ch6-메인_스레드_경쟁-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](./javascript-and-rendering/01-main-thread-contention.md)
[![DevTools](https://img.shields.io/badge/🔹_Ch7-DevTools_Performance-9C27B0?style=for-the-badge)](./measurement-and-optimization/01-devtools-performance-panel.md)

---

## 📚 전체 학습 지도

> 💡 각 섹션을 클릭하면 상세 문서 목록이 펼쳐집니다

<br/>

### 🔹 Chapter 1: Browser Architecture

> **핵심 질문:** 브라우저는 어떤 프로세스·스레드로 분리되어 있고, 한 프레임은 어디서 어떻게 만들어지는가?

<details>
<summary><b>멀티프로세스 구조부터 렌더러 내부 스레드, 프레임 생명주기까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 멀티프로세스 브라우저](./browser-architecture/01-multi-process-browser.md) | 브라우저 / 렌더러 / GPU / 네트워크 프로세스 분리 이유, 사이트 격리(Site Isolation), 프로세스 간 IPC(Mojo) 통신, 한 탭이 죽어도 다른 탭이 살아남는 구조 |
| [02. 렌더러 프로세스 내부](./browser-architecture/02-renderer-process-internals.md) | 메인 스레드 / 컴포지터 스레드 / 래스터 스레드의 분업, 어떤 작업이 어느 스레드에서 도는가, 합성 스레드가 메인 스레드 없이 스크롤을 처리할 수 있는 이유 |
| [03. Blink / WebKit 개요](./browser-architecture/03-blink-webkit-overview.md) | Blink 렌더링 엔진의 역할 범위, V8과 Blink의 경계(JS ↔ DOM 바인딩), WebKit과의 분기 역사, Servo / Gecko와의 구조 비교 |
| [04. 픽셀 파이프라인 한눈에](./browser-architecture/04-pixel-pipeline-overview.md) | Loading → Scripting → Rendering → Painting 전체 흐름, 각 단계의 입력·출력·비용, Critical Rendering Path가 LCP와 연결되는 지점 |
| [05. 프레임 생명주기](./browser-architecture/05-frame-lifecycle.md) | vsync 신호, 한 프레임(16.6ms) 안에서 일어나는 일의 시간 순서, `requestAnimationFrame` 콜백이 정확히 언제 실행되는가, BeginFrame → Draw 흐름 |

</details>

<br/>

### 🔹 Chapter 2: 파싱 — DOM과 CSSOM

> **핵심 질문:** 바이트로 들어온 HTML과 CSS가 어떻게 트리가 되고, 왜 `<script>` 하나가 파싱을 멈추는가?

<details>
<summary><b>스트리밍 파싱부터 Render Tree 구성, 파서 차단 메커니즘까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. HTML 파싱](./parsing-dom-cssom/01-html-parsing.md) | 토크나이저 → 트리 빌더의 2단계 구성, 스트리밍 파싱이 가능한 이유, 프리로드 스캐너(Preload Scanner)가 파서와 독립적으로 리소스를 미리 가져오는 방식 |
| [02. DOM 트리 구성](./parsing-dom-cssom/02-dom-tree-construction.md) | DOM 노드의 C++ 내부 표현, 텍스트/엘리먼트/속성 노드 구조, `<script>` 파서 차단이 DOM 구성을 멈추는 이유와 그 비용 |
| [03. CSSOM 구성](./parsing-dom-cssom/03-cssom-construction.md) | CSS 파싱 규칙, CSSOM이 렌더링 차단 리소스(Render-Blocking)인 이유, `<head>`의 CSS가 모두 도착해야 첫 페인트가 가능한 메커니즘 |
| [04. script와 파싱 — async / defer / module](./parsing-dom-cssom/04-script-parsing-blocking.md) | 기본 `<script>` / `async` / `defer` / `type="module"`이 파싱·실행 타이밍에 주는 영향, 다이어그램으로 보는 4가지 로딩 순서 차이 |
| [05. Render Tree](./parsing-dom-cssom/05-render-tree.md) | DOM + CSSOM이 결합되어 LayoutTree(과거 RenderTree)가 만들어지는 과정, `display: none`(트리에서 제외) vs `visibility: hidden`(트리에 포함) 차이 |

</details>

<br/>

### 🔹 Chapter 3: 스타일과 레이아웃

> **핵심 질문:** `width: 100px`을 바꾸면 왜 트리 전체가 영향을 받고, `offsetTop` 한 줄이 왜 그렇게 비싼가?

<details>
<summary><b>스타일 계산부터 Layout Thrashing, contain 격리까지 (6개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 스타일 계산](./style-and-layout/01-style-calculation.md) | 셀렉터 매칭 알고리즘, Cascade와 상속 규칙, 계산된 스타일(Computed Style) 산출 과정, Recalc Style이 Performance 탭에 보라색으로 찍히는 이유 |
| [02. 셀렉터 성능](./style-and-layout/02-selector-performance.md) | 우→좌 매칭이 표준인 이유, 비싼 셀렉터 패턴, 스타일 무효화(Style Invalidation)의 범위 — 한 클래스 변경이 어디까지 다시 계산되는가 |
| [03. 레이아웃(Reflow)](./style-and-layout/03-layout-reflow.md) | 박스 모델 위치·크기 계산, Reflow가 트리 전체로 번지는 조건(상위 노드 영향), 부분 레이아웃이 가능한 케이스와 그 한계 |
| [04. 강제 동기 레이아웃 — Layout Thrashing](./style-and-layout/04-layout-thrashing.md) | 읽기/쓰기 교차가 `forced reflow`를 반복 강제하는 코드 패턴, Performance 탭에서 보라색 경고 식별, FastDOM 패턴으로 읽기·쓰기 일괄 처리 |
| [05. 레이아웃 격리 — contain / content-visibility](./style-and-layout/05-layout-containment.md) | `contain: layout / paint / size`가 무효화 범위를 자식 서브트리로 가두는 원리, `content-visibility: auto`로 화면 밖 요소를 렌더링에서 제외하는 효과 |
| [06. 레이아웃 트리거 속성](./style-and-layout/06-layout-trigger-properties.md) | `offsetWidth` / `getBoundingClientRect` / `scrollTop` 등 즉시 레이아웃을 강제하는 속성 목록, CSS Triggers 표 기반 속성별 트리거 단계(Layout/Paint/Composite) |

</details>

<br/>

### 🔹 Chapter 4: 페인트와 합성

> **핵심 질문:** 왜 `transform`은 싸고 `top`은 비싼가? GPU로 가는 게 정확히 무엇인가?

<details>
<summary><b>Paint 명령 생성부터 GPU 합성, will-change 트레이드오프까지 (6개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 페인트 — Draw Call 목록 생성](./paint-and-composite/01-paint-and-draw-calls.md) | Layout Tree → Paint 명령(Display List)으로 변환되는 과정, 페인트 순서(Stacking Context), Z축 레이어 결정 규칙 |
| [02. 합성 레이어 — Compositing Layers](./paint-and-composite/02-compositing-layers.md) | 합성 레이어란 무엇인가, 레이어 승격(Layer Promotion) 자동 조건, Layers 패널에서 레이어 트리 확인하기 |
| [03. 래스터화 — Rasterization](./paint-and-composite/03-rasterization.md) | Paint 명령을 비트맵으로 변환, 타일링(256×256 tile) 방식, CPU 래스터 vs GPU 래스터(Out-of-Process Rasterization) |
| [04. 합성(Composite) — GPU에서 레이어 합치기](./paint-and-composite/04-composite-gpu.md) | 컴포지터 스레드가 레이어를 GPU 텍스처로 합치는 과정, 메인 스레드 없이도 동작 가능한 작업(스크롤·합성 애니메이션) |
| [05. transform / opacity가 싼 이유](./paint-and-composite/05-transform-opacity-cheap.md) | 합성 단계에서만 처리되므로 Layout · Paint를 건너뛰는 메커니즘, `top` 애니메이션 vs `transform` 애니메이션 프레임타임 비교 실측 |
| [06. will-change와 레이어 폭발](./paint-and-composite/06-will-change-layer-explosion.md) | `will-change`가 레이어를 강제 승격시키는 원리, 레이어 1개당 GPU 메모리 비용, 과용 시 오히려 성능이 떨어지는 임계점 |

</details>

<br/>

### 🔹 Chapter 5: 렌더링 성능 — 60fps

> **핵심 질문:** 한 프레임 16.6ms 안에 무엇을 우선시해야 하고, 어떤 속성이 jank를 만드는가?

<details>
<summary><b>프레임 예산부터 애니메이션 비용 등급, 폰트 로딩까지 (6개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 프레임 예산 — 16.6ms](./rendering-performance-60fps/01-frame-budget-16ms.md) | 60fps에서 한 프레임당 가용 시간, JS + Style + Layout + Paint + Composite의 시간 배분, Long Task(50ms+)가 여러 프레임을 잡아먹는 이유 |
| [02. 애니메이션 비용 등급](./rendering-performance-60fps/02-animation-cost-tiers.md) | Composite-only(최선) vs Paint vs Layout(최악) 3등급 분류, 어떤 속성이 어느 등급에 속하는지, CSS Triggers 기반 속성 선택 가이드 |
| [03. 스크롤 성능](./rendering-performance-60fps/03-scroll-performance.md) | 합성 스크롤(Compositor Scroll)과 메인 스레드 스크롤의 차이, `passive: true` 리스너의 효과, 스크롤 핸들러에서 레이아웃 회피 패턴 |
| [04. requestAnimationFrame vs setTimeout](./rendering-performance-60fps/04-raf-vs-settimeout.md) | rAF가 vsync에 정렬되는 메커니즘, `setTimeout(fn, 16)`이 프레임과 어긋나는 이유, 애니메이션 동기화 베스트 프랙티스 |
| [05. 강제 레이아웃 일괄 처리 — FastDOM 패턴](./rendering-performance-60fps/05-batch-read-write-fastdom.md) | 읽기 모아서 → 쓰기 모아서 패턴, FastDOM 라이브러리 동작 원리, `requestAnimationFrame` 안에서 읽기/쓰기를 나누는 구조 |
| [06. 렌더 차단 최소화 — Critical CSS와 폰트](./rendering-performance-60fps/06-render-blocking-minimization.md) | Critical CSS 인라인 전략, 리소스 우선순위(Priority Hints), `font-display` 4가지 값과 FOIT / FOUT 트레이드오프 |

</details>

<br/>

### 🔹 Chapter 6: JavaScript와 렌더링

> **핵심 질문:** JS 한 줄이 어떻게 렌더링을 멈추고, 어떻게 작업을 쪼개야 프레임이 살아나는가?

<details>
<summary><b>메인 스레드 경쟁부터 Web Worker 오프로딩까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 메인 스레드 경쟁](./javascript-and-rendering/01-main-thread-contention.md) | JS 실행이 렌더링·이벤트 처리를 모두 막는 단일 스레드 구조, Long Task의 정의(50ms+), 사용자 입력 지연(INP)으로 이어지는 경로 |
| [02. 이벤트 루프와 렌더링](./javascript-and-rendering/02-event-loop-and-rendering.md) | Task / Microtask / Render Steps의 실행 순서, `Promise.then`이 다음 프레임 전에 실행되는 이유, microtask 무한 루프가 프레임을 막는 시나리오 |
| [03. 작업 분할 — Long Task 쪼개기](./javascript-and-rendering/03-long-task-splitting.md) | `setTimeout(fn, 0)` / `MessageChannel` / `scheduler.yield()` / `requestIdleCallback`의 우선순위 차이, 시간 슬라이싱 패턴 |
| [04. Web Worker로 오프로딩](./javascript-and-rendering/04-web-worker-offloading.md) | 메인 스레드에서 무거운 연산을 Worker로 옮기는 구조, `postMessage` 복사 비용과 `Transferable Objects`, 어떤 작업이 Worker로 가야 하는가 |
| [05. DOM 변경 비용](./javascript-and-rendering/05-dom-mutation-cost.md) | 1000개 노드 직접 추가 vs `DocumentFragment` 일괄 추가의 프레임타임 비교, 가상 DOM(React)이 푸는 문제와 그 한계, Diff 비용의 본질 |

</details>

<br/>

### 🔹 Chapter 7: 측정과 최적화

> **핵심 질문:** DevTools의 노랑 / 보라 / 초록 막대는 정확히 무엇이고, 어떻게 jank의 원인을 추적하는가?

<details>
<summary><b>Performance 패널 읽기부터 Core Web Vitals, 케이스 스터디까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. DevTools Performance 패널](./measurement-and-optimization/01-devtools-performance-panel.md) | 프레임별 분석 방법, 메인 스레드 플레임 차트 읽기, 색상별 의미(노랑=Scripting / 보라=Rendering / 초록=Painting), Long Task와 Forced Reflow 경고 식별 |
| [02. Rendering 패널 — Paint Flashing / Layer Borders](./measurement-and-optimization/02-rendering-panel.md) | Paint flashing으로 다시 칠해지는 영역 시각화, Layer borders로 합성 레이어 경계 확인, Frame rendering stats로 실시간 FPS · GPU 메모리 모니터링 |
| [03. Core Web Vitals 연결 — LCP / CLS / INP](./measurement-and-optimization/03-core-web-vitals-mapping.md) | 각 지표가 렌더링 파이프라인의 어느 단계와 연결되는가, LCP는 Paint 단계, CLS는 Layout 변동, INP는 메인 스레드 응답성과 직결됨 |
| [04. about:tracing / Perfetto](./measurement-and-optimization/04-about-tracing-perfetto.md) | DevTools보다 더 깊은 프레임 단계 추적, Chrome 내부 이벤트 시각화, BeginFrame / Compositor 작업까지 들여다보는 방법 |
| [05. 케이스 스터디 — 끊기는 애니메이션 진단부터 개선까지](./measurement-and-optimization/05-case-study-jank-to-smooth.md) | 실제 jank가 발생하는 코드를 진단 → 레이어 승격 또는 속성 교체 → before/after 프레임타임 측정, 단계별 의사결정 흐름 정리 |

</details>

---

## 🗺️ 목적별 학습 경로

<details>
<summary><b>🟢 "내 애니메이션이 왜 끊기는지 알고 싶다" — 면접 준비 / 실무 의문 해소 (2주)</b></summary>

<br/>

**Week 1 — 파이프라인 기본기**
```
Ch1-04  픽셀 파이프라인 한눈에
Ch4-05  transform / opacity가 싼 이유
Ch5-01  프레임 예산 — 16.6ms
Ch5-02  애니메이션 비용 등급
```

**Week 2 — 실측과 진단**
```
Ch3-04  강제 동기 레이아웃 — Layout Thrashing (면접 단골)
Ch7-01  DevTools Performance 패널
Ch7-02  Rendering 패널 — Paint Flashing / Layer Borders
Ch7-05  케이스 스터디 — 끊기는 애니메이션 진단부터 개선까지
```

</details>

<details>
<summary><b>🔵 브라우저 렌더링 내부를 원리로 이해하고 싶은 개발자 (6주)</b></summary>

<br/>

```
Week 1  Chapter 1 전체 — 브라우저 아키텍처 / 프로세스 분리 / 프레임 생명주기
Week 2  Chapter 2 전체 — HTML·CSS 파싱 / DOM·CSSOM / Render Tree
Week 3  Chapter 3 전체 — 스타일 계산 / Reflow / Layout Thrashing / contain
Week 4  Chapter 4 전체 — Paint / 합성 레이어 / GPU 합성 / will-change
Week 5  Chapter 5 전체 + Chapter 6 전체 — 60fps 예산 + JS와 렌더링 경쟁
Week 6  Chapter 7 전체 — DevTools / Core Web Vitals / 케이스 스터디
```

</details>

<details>
<summary><b>🔴 성능 최적화가 목표인 개발자 (집중 코스)</b></summary>

<br/>

```
핵심 경로 (프레임타임 · LCP · INP 직접 개선)

Step 1  Ch5-02  애니메이션 비용 등급 → 비싼 속성 즉시 교체
Step 2  Ch3-04  Layout Thrashing 제거 → 읽기/쓰기 분리
Step 3  Ch4-05  transform / opacity로 합성 전용 애니메이션 전환
Step 4  Ch5-03  스크롤 성능 → passive listener + 합성 스크롤
Step 5  Ch6-03  Long Task 쪼개기 → INP 개선
Step 6  Ch3-05  contain / content-visibility로 무효화 범위 축소
Step 7  Ch5-06  Critical CSS + font-display → LCP 단축

각 문서의 "⚡ 성능 임팩트" 섹션에서 Before/After 프레임타임을 확인하세요.
```

</details>

---

## 🔗 레포 연결

이 레포는 **Browser Rendering 파이프라인** 자체에 집중합니다. 인접 영역은 별도 레포에서 다룹니다.

| 관계 | 레포 | 무엇을 다루는가 |
|------|------|----------------|
| ⬆️ 선행 | [GPU Graphics Deep Dive](https://github.com/dev-book-lab/gpu-graphics-deep-dive) | Composite·Paint가 결국 GPU로 가는 바닥 — 셰이더·텍스처·래스터화 |
| ⬆️ 선행 | [Network Deep Dive](https://github.com/dev-book-lab/network-deep-dive) | HTTP·TCP·QUIC — CRP의 시작점인 리소스 로딩 |
| 🤝 시너지 | [V8 Engine Deep Dive](https://github.com/dev-book-lab/v8-engine-deep-dive) | JS 실행이 메인 스레드를 점유하는 방식 — Ch6과 직결 |
| 🤝 시너지 | [CSS Engine & Layout Deep Dive](https://github.com/dev-book-lab/css-engine-layout-deep-dive) | Flexbox · Grid 레이아웃 알고리즘 상세 — Ch3 보강 |
| 🤝 시너지 | [React Internals Deep Dive](https://github.com/dev-book-lab/react-internals-deep-dive) | VDOM Diff 결과가 결국 어떤 DOM 변경을 일으키는가 — Ch6-05와 연결 |
| 🧬 수렴 | [Rendering Pipelines Compared](https://github.com/dev-book-lab/rendering-pipelines-compared) | 브라우저 합성 ↔ Jetpack Compose / SwiftUI / Flutter 비교 |
| 🧬 수렴 | [Web Performance Deep Dive](https://github.com/dev-book-lab/web-performance-deep-dive) | Core Web Vitals · RUM · 실측 도구 종합 |

---

## 🔬 검증 환경

> Docker 불필요. **Chrome DevTools(Performance · Rendering · Layers) + about:tracing**가 검증 도구입니다.
> 모든 실험은 정적 `.html` 파일을 Chrome에서 직접 열어 재현합니다.

```bash
# 환경: Chrome (최신 안정 버전). 빌드 없이 .html 직접 열기.

# 1) Performance 탭 — 프레임 녹화
#    노랑 = Scripting (JS)
#    보라 = Rendering (Recalc Style · Layout)
#    초록 = Painting (Paint · Composite)
#    🔺 빨간 삼각형 = Long Task / Forced Reflow 경고

# 2) Rendering 패널 (DevTools > More tools > Rendering)
#    - Paint flashing: 다시 칠해지는 영역을 초록색으로 점멸
#    - Layer borders: 합성 레이어 경계를 주황색 박스로 표시
#    - Frame rendering stats: 실시간 FPS / GPU 메모리

# 3) Layers 패널: 합성 레이어 트리, 각 레이어의 승격 이유 확인

# 4) 강제 동기 레이아웃 재현 (Ch3-04)
for (const el of list) {
    el.style.width = el.offsetWidth + 1 + 'px';  // 읽기-쓰기 교차
}
# → Performance에 보라색 'Layout' 막대가 반복 출현 + 노란 경고

# 5) transform vs top 애니메이션 프레임타임 비교 (Ch4-05)
# 같은 거리 이동을 transform(합성)과 top(레이아웃)으로 → 끊김 차이 측정
```

---

## 📖 각 문서 구성 방식

모든 문서는 동일한 구조로 작성됩니다.

| 섹션 | 설명 |
|------|------|
| 🎯 **핵심 질문** | 이 문서를 읽고 나면 답할 수 있는 질문 |
| 🔍 **왜 이게 존재하는가** | 문제 상황과 설계 배경 |
| 😱 **흔한 오해 또는 잘못된 사용** | Before — 많은 개발자가 틀리는 방식 |
| ✨ **올바른 이해와 패턴** | After — 파이프라인을 알고 난 후의 올바른 접근 |
| 🔬 **내부 동작 원리** | Blink 내부 동작 + 파이프라인 단계 다이어그램 |
| 💻 **실험으로 확인하기** | DevTools Performance / Rendering 패널로 *눈으로* 재현 |
| ⚡ **성능 임팩트** | Before/After 프레임타임 · 페인트 영역 비교 |
| 🤔 **트레이드오프** | 이 설계의 장단점, 언제 다른 접근을 택할 것인가 |
| 📌 **핵심 정리** | 한 화면 요약 |
| 🤔 **생각해볼 문제** | 개념을 더 깊이 이해하기 위한 질문 + 해설 |

---

## 🙏 Reference

- [web.dev — Rendering Performance](https://web.dev/articles/rendering-performance)
- [Inside look at modern web browser (Chrome 팀, 4부작)](https://developer.chrome.com/blog/inside-browser-part1)
- [Chromium Design Documents](https://www.chromium.org/developers/design-documents/)
- [CSS Triggers — 속성별 트리거 단계 표](https://csstriggers.com/)
- [High Performance Browser Networking — Ilya Grigorik](https://hpbn.co/)
- [Paul Lewis — Rendering Performance 시리즈](https://aerotwist.com/)

---

<div align="center">

**⭐️ 도움이 되셨다면 Star를 눌러주세요!**

Made with ❤️ by [Dev Book Lab](https://github.com/dev-book-lab)

<br/>

**"CSS를 적용하는 것과, 브라우저가 그것을 픽셀로 바꾸는 파이프라인을 아는 것은 다르다"**

</div>
