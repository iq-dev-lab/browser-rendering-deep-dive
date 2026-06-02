# 렌더 차단 최소화 — Critical CSS와 폰트

---

## 🎯 핵심 질문

- 왜 `<link rel="stylesheet">`는 첫 페인트를 막는가? 막지 않는 방법은?
- Critical CSS 인라인 전략은 정확히 어떤 문제를 풀고, 어떤 새 문제를 만드는가?
- Priority Hints(`fetchpriority`)는 언제, 무엇에 쓰는가?
- `font-display`의 4가지 값(auto/block/swap/fallback/optional)은 각각 어떤 트레이드오프?
- FOIT vs FOUT — 사용자 경험상 어느 게 덜 나쁜가?

---

## 🔍 왜 이게 존재하는가

브라우저가 페이지를 그리려면 **CSSOM이 완성돼야** 한다. CSS는 cascade 때문에 부분 적용이 위험하다 — 마지막에 더 specific한 규칙이 올 수 있으니까. 그래서 브라우저는 보수적으로, 모든 CSS가 로드/파싱될 때까지 첫 페인트를 미룬다. 이게 **render-blocking**.

`<link rel="stylesheet" href="big.css">`가 head에 있으면, 그 파일이 다운로드되고 파싱될 때까지 화면은 빈 흰색이다. 큰 SPA에서 50KB CSS가 4G 모바일에 200ms 걸린다 — 그만큼 FCP가 늦어진다.

폰트는 더 미묘하다. 텍스트 노드가 화면에 그려질 때 사용 폰트가 로드 안 됐으면, 브라우저는 두 가지 중 하나를 선택해야 한다:
- 폰트 올 때까지 텍스트 숨기기 → **FOIT** (Flash of Invisible Text)
- 폴백 폰트로 일단 보여주고 나중에 swap → **FOUT** (Flash of Unstyled Text)

각각이 LCP, CLS, 사용자 인지에 다른 영향을 미친다. `font-display`는 이 선택을 개발자가 제어하게 해주는 디스크립터다.

이 챕터의 모든 기법은 **첫 프레임을 화면에 더 빨리 보여주기 위한 트레이드오프 게임**이다.

---

## 😱 흔한 오해 또는 잘못된 사용

### 잘못된 예 1: 모든 CSS를 head에 동기 로드

```html
<!-- ❌ 100KB CSS가 모두 render-blocking -->
<head>
  <link rel="stylesheet" href="reset.css">
  <link rel="stylesheet" href="vendor.css">
  <link rel="stylesheet" href="main.css">
  <link rel="stylesheet" href="components.css">
  <link rel="stylesheet" href="utilities.css">
</head>
```

모든 파일이 다 와야 첫 페인트. 모바일에서 LCP 3초+.

### 잘못된 예 2: 폰트 default 설정

```css
/* ❌ font-display 미지정 = "auto" = 사실상 "block" */
@font-face {
  font-family: 'CustomFont';
  src: url('font.woff2') format('woff2');
  /* font-display 없음 → 최대 3초 동안 텍스트 안 보임 (FOIT) */
}
body { font-family: 'CustomFont', sans-serif; }
```

폰트 안 오면 3초 동안 빈 페이지. LCP 폭망.

### 잘못된 예 3: 폰트도 그냥 link로 받기

```html
<!-- ❌ 우선순위 낮음, 발견 늦음 -->
<link rel="stylesheet" href="main.css">
<!-- main.css 안에서 @font-face → 폰트 발견은 CSS 파싱 후 -->
```

폰트는 CSS 파싱 후, 그 폰트를 사용하는 텍스트가 layout에 들어간 시점에야 다운로드 시작. LCP 텍스트에 사용되는 폰트라면 LCP가 1초+ 늦어짐.

### 잘못된 예 4: Critical CSS 도구로 자동 추출 후 방치

```html
<!-- ❌ 자동 추출된 critical CSS가 50KB → HTML이 무거워짐 -->
<style>
  /* 50KB worth of "critical" styles ...
     실제 above-the-fold는 8KB면 충분한데 */
</style>
```

HTML 자체가 무거워지면 TTFB/FCP 역효과. CDN 캐시 효율도 떨어짐.

### 잘못된 예 5: fetchpriority 남발

```html
<!-- ❌ 모두가 우선순위면 아무도 우선순위가 아님 -->
<img src="hero.jpg" fetchpriority="high">
<img src="sidebar.jpg" fetchpriority="high">
<img src="footer.jpg" fetchpriority="high">
<link rel="preload" href="font.woff2" fetchpriority="high">
```

---

## ✨ 올바른 이해와 패턴

### 패턴 1: Critical CSS 인라인 + 나머지는 비동기

```html
<head>
  <!-- 1. above-the-fold용 작은 CSS 인라인 (5~10KB) -->
  <style>
    /* hero, header, 첫 화면 컴포넌트만 */
    body{margin:0;font:16px/1.5 system-ui}
    .header{height:60px;background:#fff;...}
    .hero{padding:80px 20px;...}
  </style>
  
  <!-- 2. 나머지는 비동기 로드 (load되면 stylesheet로 승격) -->
  <link rel="preload" href="rest.css" as="style"
        onload="this.rel='stylesheet'">
  <noscript><link rel="stylesheet" href="rest.css"></noscript>
</head>
```

### 패턴 2: 폰트 preload + font-display: swap

```html
<head>
  <!-- LCP 텍스트에 쓰이는 폰트는 preload -->
  <link rel="preload" href="/fonts/inter-700.woff2"
        as="font" type="font/woff2" crossorigin
        fetchpriority="high">
</head>
<style>
  @font-face {
    font-family: 'Inter';
    src: url('/fonts/inter-700.woff2') format('woff2');
    font-weight: 700;
    font-display: swap; /* FOUT 채택 — 일단 폴백으로 보여주고 swap */
  }
</style>
```

### 패턴 3: 우선순위 명시

```html
<!-- LCP 이미지: highest -->
<img src="hero.jpg" fetchpriority="high">

<!-- 중요한 hero 폰트 -->
<link rel="preload" href="brand.woff2" as="font" crossorigin
      fetchpriority="high">

<!-- 백그라운드 정보 (지연 OK) -->
<link rel="preload" href="analytics.js" as="script"
      fetchpriority="low">
<script src="analytics.js" defer fetchpriority="low"></script>
```

### 다이어그램 — Critical Rendering Path 단축

```
[Before: 단순 CSS 링크]

HTML 받음 ─► CSS 받음 (200ms) ─► CSSOM ─► 첫 페인트
              ↑↑↑ render blocking

타임라인:
  0ms     100ms     300ms        500ms     800ms
  |  HTML |   CSS   | parse+render |   FCP=500ms

[After: Critical 인라인 + Async]

HTML+Critical 받음 ─► 즉시 paint
                    ─► 나머지 CSS는 백그라운드 로드

타임라인:
  0ms     100ms        250ms     800ms (rest)
  |HTML+CSS| paint=250ms |  ...  | swap

FCP 500ms → 250ms (250ms 개선)
```

### font-display 결정 트리

```
이 폰트가 LCP/주요 텍스트에 쓰이나?
  │
  ├─ Yes → swap (FOUT) — LCP 빨리
  │        + preload + fetchpriority="high"
  │
  └─ No  → 브랜드 일관성 vs 속도?
            │
            ├─ 브랜드 우선 → block (단, 3초 timeout)
            ├─ 속도 우선 → swap
            ├─ 폰트 늦으면 포기 → fallback (100ms 후 폴백 고정)
            └─ 빠른 네트워크에서만 → optional (UA 결정)
```

---

## 🔬 내부 동작 원리

### 브라우저의 Critical Rendering Path

```
HTML 다운로드
   ↓
HTML 파서 ─┬─► DOM 트리 구축
            │
            └─► <link rel="stylesheet"> 발견
                   ↓
                CSS 다운로드 (병렬, 그러나 paint blocking)
                   ↓
                CSS 파싱 → CSSOM
                   
DOM + CSSOM ──► Render Tree ──► Layout ──► Paint
                                              ↑
                            폰트가 안 왔으면 텍스트 노드 paint 지연
                            (font-display에 따라)
```

### Preload Scanner

브라우저는 메인 파서와 별개로 **preload scanner**가 HTML을 미리 스캔해서 리소스 다운로드를 일찍 시작한다. 발견되는 것:
- `<link>`, `<script>`, `<img>` (특히 src/srcset)
- `<link rel="preload">`

JS 안에서 `document.createElement` 같은 동적 삽입은 발견 못 함 → preload 힌트 필요.

### font-display 5가지 값의 동작

각 폰트 로딩은 세 단계: **Block period → Swap period → Failure period**.

| 값 | Block 기간 | Swap 기간 | 결과 |
|----|-----------|----------|------|
| `auto` | UA 기본 (보통 block 3s) | 무한 | FOIT 위험 |
| `block` | 짧음 (~3s) | 무한 | 최대 3초 FOIT |
| `swap` | 0 | 무한 | 즉시 FOUT, 폰트 오면 swap |
| `fallback` | 짧음 (~100ms) | 짧음 (~3s) | 100ms FOIT 후 폴백 고정 |
| `optional` | 짧음 (~100ms) | 0 | 100ms 안에 안 오면 폴백 고정 |

```
swap:
  [폴백 폰트로 텍스트] ─────► [폰트 도착] ─► [커스텀 폰트로 swap]
  0                          800ms              (CLS 발생 가능)

block:
  [텍스트 안 보임] ─────► [폰트 도착] ─► [커스텀 폰트로 표시]
  0                       800ms

optional:
  [텍스트 안 보임] ─► [100ms 타임아웃] ─► [폴백 고정, swap 없음]
  0                  100ms                  
  (다음 페이지 로드 때 캐시된 폰트로 표시)
```

### `font-display: optional`의 영리함

- 100ms 안에 폰트가 캐시에서 오면 → 즉시 사용 (FOIT 거의 없음)
- 100ms 안에 못 오면 → 폴백으로 영구 사용, swap 없음 → **CLS 0**
- 다음 페이지 로드 시 캐시에서 즉시 사용 가능
- 결과: 첫 방문은 폴백, 재방문은 커스텀 폰트. 점진적 향상.

### Resource Hints 종류

| 힌트 | 동작 |
|-----|------|
| `dns-prefetch` | DNS만 미리 해결 |
| `preconnect` | DNS + TCP + TLS handshake |
| `preload` | 실제 리소스 다운로드 (이번 페이지에서 사용) |
| `prefetch` | 다음 페이지용 — 우선순위 낮음 |
| `modulepreload` | ES 모듈 그래프까지 미리 |

### fetchpriority의 효과

기본 우선순위 (Chrome):
- CSS: Highest
- Sync JS: High
- Async/defer JS: Low
- Images (in viewport): Medium
- Images (off-screen): Low
- Fonts: High

`fetchpriority="high|low"`로 한 단계씩 조정 가능. 가장 큰 효과: LCP 이미지에 `high`를 박으면 자동 발견(IntersectionObserver처럼 viewport 내 판단)보다 빨리 다운로드 시작.

---

## 💻 실험으로 확인하기

### DevTools — Network 패널

1. **Disable cache** + **Slow 4G** 시뮬레이션
2. 페이지 로드
3. 우측에 **Priority** 컬럼 활성화
4. 워터폴에서 render-blocking 리소스(빨간 막대) 확인

### Coverage 패널

`Cmd+Shift+P` → "Show Coverage" → Reload
- 어떤 CSS의 몇 %만 실제로 사용되는지
- 보통 SPA는 80%+ unused → critical CSS 추출 후보

### Lighthouse 진단

- "Eliminate render-blocking resources"
- "Preload key requests"
- "Ensure text remains visible during webfont load"
- "Avoid enormous network payloads"

### Performance 패널 — LCP 마커

녹화하면 "LCP" 마커와 함께 어떤 요소가 LCP였는지, 그리고 그 요소의 로딩 단계가 표시됨. 폰트가 LCP 이미지 텍스트라면 폰트 도착 시점이 LCP.

### 측정 코드

```js
// 폰트 로드 완료 측정
document.fonts.ready.then(() => {
  console.log('All fonts loaded at:', performance.now());
});

// 개별 폰트
const f = new FontFace('Inter', 'url(/inter.woff2)');
f.load().then(() => {
  document.fonts.add(f);
  console.log('Inter loaded');
});

// LCP 관찰
new PerformanceObserver(list => {
  for (const e of list.getEntries()) {
    console.log('LCP:', e.startTime, e.element);
  }
}).observe({ type: 'largest-contentful-paint', buffered: true });
```

---

## ⚡ 성능 임팩트

가상의 e-commerce 페이지 (모바일 4G, P50):

| 전략 | FCP | LCP | CLS |
|-----|-----|-----|-----|
| Baseline (모든 CSS 동기, 폰트 기본) | 1.8s | 3.2s | 0.05 |
| Critical inline + async rest | 0.9s | 2.4s | 0.05 |
| + font-display: swap | 0.9s | 1.4s | 0.15 (swap 시 폰트 metric 차이) |
| + font preload + fetchpriority | 0.9s | 1.1s | 0.04 |
| + size-adjust로 metric 매칭 | 0.9s | 1.1s | 0.01 |

폰트 metric 매칭:

```css
@font-face {
  font-family: 'Inter';
  src: url('inter.woff2') format('woff2');
  font-display: swap;
  /* 폴백 폰트와 metric 차이 보정 → CLS 거의 0 */
  size-adjust: 100.06%;
  ascent-override: 90%;
  descent-override: 22%;
  line-gap-override: 0%;
}
```

또는 새 표준:

```css
@font-face {
  font-family: 'fallback-for-inter';
  src: local('Arial');
  ascent-override: 90%;
  descent-override: 22%;
  size-adjust: 107%;
}
body { font-family: 'Inter', 'fallback-for-inter', sans-serif; }
```

실제 사례:
- 한 뉴스 사이트: critical CSS 도입 → LCP 4.1s → 2.3s
- SaaS 대시보드: 폰트 preload + swap → LCP 3.2s → 1.8s
- 블로그 플랫폼: font-display: optional → 첫 방문 CLS 0.18 → 0.02

---

## 🤔 트레이드오프

### Critical CSS 인라인

- ✅ FCP 단축 (HTML과 동시에 도착)
- ✅ 단일 RTT 절약
- ❌ HTML 크기 증가 → TTFB 약간 늘 수도
- ❌ HTML 캐싱 효율 낮아짐 (CDN edge)
- ❌ CSS 변경 시마다 HTML 무효화
- ❌ 자동 추출 도구 유지보수 필요

### font-display: swap

- ✅ FOIT 없음 → 텍스트 항상 보임 → LCP 좋음
- ❌ 폰트 교체 시 CLS 발생 (metric 차이)
- ❌ "깜빡임" UX 비호감

### font-display: optional

- ✅ CLS 0 보장
- ✅ 100ms FOIT만
- ❌ 첫 방문자는 거의 폴백을 봄 (브랜딩 약화)

### Priority Hints

- ✅ LCP 이미지 자동 발견 의존 → 명시적 제어
- ❌ 잘못 박으면 더 중요한 리소스가 밀림
- ❌ Safari 17 미만 미지원 (무시됨, 작동에 영향 없음)

### Preload

- ✅ 발견 시점 앞당김 → 다운로드 일찍 시작
- ❌ 사용 안 되면 낭비
- ❌ 너무 많으면 우선순위 의미 없어짐

---

## 📌 핵심 정리

```
┌─ 렌더 차단 최소화 체크리스트 ────────────────────────┐
│                                                      │
│  CSS 전략:                                           │
│    1. above-the-fold CSS는 <style>로 인라인 (8KB↓) │
│    2. 나머지는 preload + onload=stylesheet           │
│    3. Unused CSS는 Coverage로 찾아 제거              │
│    4. critical CSS 도구: Critters, Penthouse         │
│                                                      │
│  폰트 전략:                                          │
│    1. WOFF2만 사용 (작고 잘 지원)                    │
│    2. self-hosted (Google Fonts 직접 호스팅)         │
│    3. <link rel="preload"> for LCP 폰트              │
│    4. font-display: swap (기본), optional (브랜드<속도)│
│    5. size-adjust/ascent-override로 CLS 보정         │
│    6. 폰트 subset (한글이면 KS X 1001 기반 분리)     │
│                                                      │
│  Priority Hints:                                     │
│    - LCP image: fetchpriority="high"                 │
│    - 위 fold 폰트 preload: fetchpriority="high"      │
│    - analytics, beacon: fetchpriority="low"          │
│                                                      │
│  Resource Hints 순서:                                │
│    1. dns-prefetch (third-party 도메인)              │
│    2. preconnect (자주 쓰는 origin)                  │
│    3. preload (이번 페이지 critical)                 │
│    4. prefetch (다음 페이지)                         │
│                                                      │
│  목표 수치:                                          │
│    - FCP < 1.8s (mobile)                             │
│    - LCP < 2.5s                                      │
│    - CLS < 0.1                                       │
│    - render-blocking < 2 (CSS 1개 + Critical inline) │
│                                                      │
└──────────────────────────────────────────────────────┘
```

---

## 🤔 생각해볼 문제

**Q1.** `<link rel="preload" as="style" onload="this.rel='stylesheet'">` 패턴이 왜 안전한가? 그냥 `<link rel="stylesheet" media="print" onload="...">` 같은 trick보다 무엇이 나은가?

> 💡 **해설**
> preload는 "이 리소스 곧 쓸 거니 미리 가져와"라는 의도가 명시적이라 우선순위가 높게 잡힌다(`as=style`이면 stylesheet급). onload에서 rel을 stylesheet로 바꾸면 그 시점에 적용. media=print 트릭은 "print용으로 다운로드 → onload에서 media를 all로"인데, 비표준적이고 우선순위가 낮다(non-render-blocking이라 low로 잡힘). preload 방식이 표준이고 빠르다. 단, preload 후 사용 안 되면 콘솔 경고 발생(of course, 우리는 사용한다).

**Q2.** `font-display: optional`을 채택하면 첫 방문자는 거의 폴백 폰트를 본다. 그런데도 이걸 권장하는 시나리오는?

> 💡 **해설**
> (1) 본문 가독성이 폰트 디자인보다 중요한 사이트 (뉴스, 위키, 블로그) — 첫 방문엔 시스템 폰트로 빠르게, 재방문 때 브랜드 폰트로. (2) CLS가 비즈니스에 critical한 사이트 (검색 결과 클릭 페이지) — Google Core Web Vitals 점수가 SEO에 영향. (3) 폰트 크기가 큰데 LCP 압박이 심한 경우. (4) 폰트가 진짜 미세한 디자인 차이만 주는 경우. 반대로 브랜드 폰트가 정체성의 핵심이면 `swap` + size-adjust로 CLS 보정이 낫다.

**Q3.** Critical CSS를 자동 추출하는 도구(Critters, Penthouse)는 viewport size를 기준으로 above-the-fold를 판단한다. 어떤 케이스에서 잘못된 결과가 나오나?

> 💡 **해설**
> (1) **A/B 테스트로 첫 화면이 동적으로 바뀌는 경우** — 추출 시점과 실제 표시가 다름. (2) **로그인/비로그인 상태에 따른 UI 차이** — 추출은 보통 비로그인. (3) **다국어 사이트의 RTL/LTR 차이**. (4) **반응형 디자인에서 추출 시 사용한 viewport 외 사이즈**. (5) **JS hydration 후 즉시 노출되는 모달/배너** — 추출에 안 잡힘. 해결: 여러 viewport로 추출 후 union, 또는 사용자 추적으로 실제 critical 영역 학습(예: Vercel의 sizing 기반 분석). 또는 그냥 살짝 여유 있게(over-include) 추출하고 압축 효율을 믿는다.

---

<div align="center">

**[⬅️ 이전: 강제 레이아웃 일괄 처리 FastDOM](./05-batch-read-write-fastdom.md)** | **[홈으로 🏠](../README.md)**

</div>
