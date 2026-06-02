# 픽셀 파이프라인 한눈에 — URL에서 픽셀까지의 4단계 흐름

---

## 🎯 핵심 질문

- 주소창에 URL을 치고 Enter를 누른 뒤, 화면에 첫 픽셀이 뜨기까지 정확히 어떤 단계가 있는가?
- Loading / Scripting / Rendering / Painting 네 단계의 입력과 출력은 각각 무엇인가?
- Critical Rendering Path가 LCP에 영향을 주는 정확한 지점은?
- 같은 페이지인데 CSS 한 줄 바꿨더니 왜 전체가 다시 그려지는가?
- "Layout은 비싸다"라고 말할 때, 정확히 무엇이 얼마나 비싼가?

---

## 🔍 왜 이게 존재하는가

### 문제: HTML/CSS/JS는 모두 텍스트인데, 화면은 픽셀이다

브라우저는 텍스트 → 픽셀이라는 거대한 변환을 한다. 이 변환을 한 덩어리로 처리하면 다음 문제들이 생긴다:

1. **점진적 표시 불가**: 전체 처리 끝까지 빈 화면
2. **부분 업데이트 불가**: 한 글자 바뀌어도 전부 다시
3. **병렬화 불가**: 단계가 안 나뉘면 다른 스레드/프로세스에 못 나눔
4. **캐싱 불가**: 중간 결과를 재활용할 수 없음

그래서 브라우저는 명확히 정의된 **파이프라인 단계**로 쪼개서 처리한다. 각 단계는 입력과 출력이 명확하고, 무효화(invalidation) 단위로 관리된다.

```
[ 픽셀 파이프라인의 4가지 큰 단계 ]

URL
 │
 ▼
┌─────────────┐
│ 1. Loading  │  → 바이트 받아오기
└─────┬───────┘
      ▼
┌─────────────┐
│ 2. Scripting│  → JS 실행, DOM 조작
└─────┬───────┘
      ▼
┌─────────────┐
│ 3. Rendering│  → Style + Layout + Layer
└─────┬───────┘
      ▼
┌─────────────┐
│ 4. Painting │  → Paint + Raster + Composite
└─────┬───────┘
      ▼
   화면 픽셀
```

DevTools Performance 패널의 막대 색깔이 정확히 이 단계들에 매핑된다.

---

## 😱 흔한 오해 또는 잘못된 사용

### 오해 1: "JS만 빠르면 페이지가 빠르다"

```html
<!-- ❌ JS는 1KB지만 LCP는 4초 -->
<head>
  <link rel="stylesheet" href="huge.css"> <!-- 500KB -->
  <link rel="stylesheet" href="webfont.css">
</head>
<body>
  <h1>Hero text</h1>
</body>
```

CSS는 **렌더 차단 리소스**다. CSS가 다 도착하고 파싱되기 전까지 브라우저는 첫 페인트를 안 한다. 4초 동안 흰 화면이라면 JS 최적화는 의미 없다.

### 오해 2: `display: none`은 모든 비용을 0으로 만든다

```css
.modal {
  display: none; /* "그러면 비용이 없겠지" */
}
```

`display: none`은 Layout에서 빠지지만, **Style 계산은 여전히 일어난다**. 또 자식들의 CSSOM은 만들어지고, 클래스 이름 매칭은 돈다. 1000개의 숨겨진 요소가 있으면 Style 단계가 그만큼 느려진다.

### 오해 3: `requestAnimationFrame`에서 측정하면 안전하다

```js
requestAnimationFrame(() => {
  const w = el.offsetWidth; // ❌ 강제 Layout
  el.style.width = (w + 10) + 'px';
});
```

rAF는 Render 단계 직전에 호출되지만, 그 안에서 `offsetWidth`를 읽으면 그 시점에 **즉시 Layout을 동기적으로 강제**한다. 결과적으로 Layout이 2번 돌게 된다 (그 즉시 한 번, 자연스러운 단계에서 또 한 번).

---

## ✨ 올바른 이해와 패턴

### 각 단계의 입력 / 출력 / 비용

```
┌──────────────────────────────────────────────────────────────────┐
│ 단계        │ 입력            │ 출력            │ 평균 비용      │
├──────────────────────────────────────────────────────────────────┤
│ 1. Loading  │ URL             │ Response bytes  │ 네트워크 의존  │
│             │                 │                 │ 50~수천 ms     │
├──────────────────────────────────────────────────────────────────┤
│ 2. Parsing  │ HTML/CSS bytes  │ DOM, CSSOM      │ 5~50ms         │
│ + Scripting │ + JS bytes      │ + JS Heap       │ JS 크기 의존   │
├──────────────────────────────────────────────────────────────────┤
│ 3. Rendering│ DOM + CSSOM     │ Layout Tree     │ 노드 수 의존   │
│   - Style   │                 │ Render Tree     │ 1~20ms         │
│   - Layout  │ Render Tree     │ Box geometry    │ 1~100ms        │
│   - Layer   │ Render Tree     │ Layer Tree      │ 1~5ms          │
├──────────────────────────────────────────────────────────────────┤
│ 4. Painting │ Layer Tree      │ Paint records   │ 5~30ms         │
│   - Paint   │ Paint records   │ Bitmap tiles    │ 10~50ms        │
│   - Raster  │ Bitmap tiles    │ Final frame     │ 2~10ms (GPU)   │
│   - Compose │                 │                 │                │
└──────────────────────────────────────────────────────────────────┘
```

### Critical Rendering Path와 LCP의 만남

```
[ Time → ]

Network: |==HTML==|     |==CSS==|       |==webfont==|  |==hero.jpg==|
                  ↓             ↓                              ↓
Parse:           [HTML parser ▶▶▶▶▶▶▶▶▶▶▶▶▶▶▶]
                                ↓
Style:                         [Style]
                                  ↓
Layout:                          [Layout]
                                    ↓
Paint:                             [Paint]
                                      ↓
                                   FCP ★
                                              ↓
                                           [Paint + hero.jpg]
                                              ↓
                                           LCP ★
```

LCP를 줄이려면:
1. 히어로 이미지를 가능한 빨리 시작 (preload)
2. CSS 차단을 줄임 (critical CSS inline)
3. 폰트 렌더를 막지 않음 (`font-display: swap`)
4. JS가 메인 스레드를 막지 않도록 (defer/async)

---

## 🔬 내부 동작 원리

### Loading 단계: Network Service → Blink

```
[ Network Process ]
  ┌──────────────────┐
  │ URL Loader       │
  │ - DNS            │
  │ - TCP/TLS        │
  │ - HTTP/2 frames  │
  │ - Cache lookup   │
  └────────┬─────────┘
           │ Mojo IPC (URLLoaderClient)
           ▼
[ Renderer: Main Thread ]
  ┌──────────────────┐
  │ DocumentLoader   │
  │ → HTMLParser     │
  └──────────────────┘
```

### Scripting + Parsing이 얽혀있는 이유

HTML 파서는 `<script>`를 만나면 **기본적으로 멈춘다**. 왜? `document.write()`가 DOM 트리를 바꿀 수 있기 때문이다.

```html
<div>A</div>
<script>document.write('<div>B</div>');</script>
<div>C</div>
<!-- 결과: A, B, C -->
```

이걸 모르는 채로 파싱을 진행하면 트리 모양이 틀어진다. 그래서 `<script>` 만나면 JS 다 받아서 다 실행할 때까지 파싱 중단. `async`/`defer`/`type="module"`은 이 규칙을 깬다.

### Rendering 세부 단계

```cpp
// Blink 의사코드
// third_party/blink/renderer/core/frame/local_frame_view.cc
void LocalFrameView::UpdateLifecyclePhases() {
  // 1. Style: 어떤 요소에 어떤 스타일이 적용되나
  document_->UpdateStyle();

  // 2. Layout: 각 요소의 위치와 크기는?
  layout_view_->UpdateLayout();

  // 3. PrePaint: 페인트할 layer와 transform 결정
  PrePaintTreeWalk().Walk(*layout_view_);

  // 4. Paint: SkPicture 같은 페인트 명령 생성
  PaintArtifactCompositor::Update(paint_artifact_);

  // 5. Commit: 컴포지터 스레드로 layer tree 보냄
  compositor_->CommitChanges();
}
```

각 단계는 **무효화 비트**를 갖는다. Style 변경이 layout에 영향을 미치는지(예: `width`), 아니면 paint만 다시 하면 되는지(예: `background-color`)를 판단해 필요한 단계만 다시 실행한다.

### Painting → Compositing의 분리

```
[ Main Thread ]
  Paint Records
  (DisplayItemList: DrawRect, DrawText, ...)
       │ commit
       ▼
[ Compositor Thread ]
  Layer Tree (with paint records per layer)
       │ schedule raster
       ▼
[ Raster Threads ]
  Bitmap Tiles (512x512)
       │ upload
       ▼
[ GPU Process ]
  DrawQuads → glDrawElements
       │
       ▼
  Display
```

**Paint = "그릴 명령을 적는다"**, **Raster = "비트맵을 만든다"**, **Composite = "비트맵들을 합쳐 최종 프레임을 만든다"**. 세 개는 다른 단계, 다른 스레드.

---

## 💻 실험으로 확인하기

### 실험 1: Performance 패널로 단계 색깔 보기

```
1. DevTools → Performance
2. 녹화 시작 → 페이지 리로드 → 정지
3. 색깔 의미:
   - 보라색: Rendering (Style + Layout)
   - 녹색:  Painting (Paint + Composite)
   - 노란색: Scripting (JS)
   - 파란색: Loading
4. "Bottom-Up" 탭에서 어느 단계가 가장 무거운지 확인
```

### 실험 2: 강제 동기 레이아웃 만들기

```html
<div id="box" style="width: 100px;"></div>
<script>
  const box = document.getElementById('box');
  performance.mark('start');
  for (let i = 0; i < 1000; i++) {
    box.style.width = (i + 100) + 'px';
    const w = box.offsetWidth; // 매번 Layout 강제
  }
  performance.mark('end');
  performance.measure('thrash', 'start', 'end');
  console.log(performance.getEntriesByName('thrash')[0].duration, 'ms');
  // 보통 30~100ms
</script>
```

vs.

```html
<script>
  for (let i = 0; i < 1000; i++) {
    box.style.width = (i + 100) + 'px';
  }
  const w = box.offsetWidth; // 끝에 한 번만
  // ~3ms
</script>
```

### 실험 3: 어떤 CSS가 어느 단계를 트리거하는지

[csstriggers.com](https://csstriggers.com/) 같은 레퍼런스를 보면, 각 CSS 속성이 Layout/Paint/Composite 중 어디까지 트리거하는지 정리되어 있다.

```css
/* Layout + Paint + Composite */
width, height, margin, padding, top, left

/* Paint + Composite */
color, background, box-shadow

/* Composite only */
transform, opacity, filter (일부)
```

### 실험 4: critical CSS inline 효과

```html
<!-- Before: 외부 CSS 다 받기 전까지 빈 화면 -->
<link rel="stylesheet" href="big.css">

<!-- After: critical만 인라인, 나머진 비동기 -->
<style>/* above-the-fold critical styles */</style>
<link rel="preload" href="big.css" as="style" onload="this.rel='stylesheet'">
```

WebPageTest로 FCP가 200~800ms 단축됨을 확인할 수 있다.

---

## ⚡ 성능 임팩트

### 단계별 일반적 비용 (중간 크기 페이지 기준)

| 단계 | 시간 | 주요 변수 |
|---|---|---|
| Loading (HTML) | 50~500ms | 네트워크, 캐시 |
| HTML Parse | 5~30ms | HTML 크기 |
| CSS Parse + CSSOM | 5~20ms | CSS 크기, 셀렉터 복잡도 |
| JS Compile + Execute | 50~500ms | JS 번들 크기 |
| Style Recalc | 1~20ms | 노드 수 × 셀렉터 복잡도 |
| Layout | 1~100ms | 노드 수, 트리 깊이 |
| Paint (record) | 5~30ms | 페인트 영역 크기 |
| Raster | 2~50ms | 비트맵 영역 크기 |
| Composite | 0.5~3ms | 레이어 수 |

### LCP에 가장 영향 큰 것

1. **TTFB** (서버 응답): 500ms 줄이면 LCP 500ms 줄어듦 (선형)
2. **렌더 차단 CSS**: 차단 자원 1초 = LCP 1초
3. **히어로 이미지 시점**: 너무 늦게 fetch되면 LCP 직접 지연
4. **메인 스레드 블로킹 JS**: Layout/Paint 못 도는 동안 LCP 지연

### Layout 비용의 비선형성

Layout은 노드 수에 거의 선형이지만, **트리 깊이**와 **flex/grid 같은 복잡한 레이아웃 모델**이 비용을 폭증시킨다. 같은 1000개 div라도 flat list면 ~5ms, 깊은 중첩 flex면 ~50ms.

---

## 🤔 트레이드오프

### ✅ 파이프라인 분리의 장점
- **점진적 표시**: HTML 일부만 받아도 표시 시작
- **무효화 단위**: 변경된 부분만 다시 처리
- **병렬화 가능**: Paint/Raster/Composite를 다른 스레드로
- **캐싱**: 중간 결과(CSSOM, Layer tree)를 재사용
- **측정 가능**: 각 단계 시간을 DevTools로 분리해서 봄

### ❌ 단점
- **복잡성**: 단계 사이 무효화 규칙이 직관적이지 않음
- **강제 동기 이슈**: JS가 잘못 호출하면 단계 순서가 깨짐
- **메모리**: 각 단계의 중간 결과 보관
- **첫 페인트 지연**: 파이프라인 전체를 한 번은 돌려야 첫 픽셀

### 💡 균형의 황금률
- **Loading**: TTFB + critical 자원 우선
- **Scripting**: 메인 스레드 점유 시간 줄이기 (Long Task 회피)
- **Rendering**: Layout-trigger 속성 애니메이션 금지
- **Painting**: 합성 레이어로 GPU 활용, 단 폭발 주의

---

## 📌 핵심 정리

```
┌─────────────────────────────────────────────────────────────┐
│ PIXEL PIPELINE — 5초 요약                                   │
├─────────────────────────────────────────────────────────────┤
│ URL → Loading → Parse → Style → Layout → Paint → Composite  │
│                                                             │
│ 각 단계의 입력/출력이 명확하므로                            │
│   - 변경 영향 범위를 좁힐 수 있고                           │
│   - 다른 스레드로 위임할 수 있다                            │
│                                                             │
│ Rendering = Style + Layout (메인 스레드)                    │
│ Painting  = Paint(record) + Raster + Composite              │
│            (Paint는 메인, Raster는 풀, Composite는 별도)    │
│                                                             │
│ LCP의 적:                                                   │
│   - 렌더 차단 CSS                                          │
│   - 늦게 발견되는 히어로 이미지                            │
│   - 메인 스레드를 막는 JS                                  │
│                                                             │
│ 황금률: Layout-trigger 피하기, paint 영역 줄이기,           │
│         transform/opacity로 합성 레이어 활용                │
└─────────────────────────────────────────────────────────────┘
```

---

## 🤔 생각해볼 문제

**Q1.** 한 페이지에 `<style>.box { color: red; }</style>`만 바꿔도 왜 Layout이 다시 돌 수 있는가?

> 💡 **해설**
> `color`는 Paint 속성이라 Layout이 안 돌아야 정상이다. 하지만 스타일시트가 변경되면 Blink는 어느 셀렉터가 영향받는지 모르기 때문에, 일부 경우 전체 노드의 Style 재계산이 일어난다. Style 재계산 결과가 `display: none`이나 `width: auto` 같은 layout-affecting 속성을 바꾸지 않았다는 걸 확인하기 전까지는 Layout 무효화 비트를 끄지 못한다. 또 CSS Containment(`contain: layout`)가 없으면 어느 자식이 부모 레이아웃에 영향을 줄지 알 수 없어 보수적으로 다시 돌 수 있다. 그래서 `contain: layout paint` 같은 힌트가 중요하다.

**Q2.** `requestAnimationFrame` 안에서 DOM을 변경하는 건 안전한데, 왜 그 안에서 `offsetWidth`를 읽으면 위험한가?

> 💡 **해설**
> rAF 콜백은 매 프레임의 Render 단계 직전에 호출된다. 이 시점에 DOM을 변경하면 그 변경이 자연스럽게 다음 Render 단계에 반영된다 — 추가 비용 없음. 그러나 `offsetWidth`는 "지금 즉시 정확한 값"을 요구하므로, 변경이 누적된 상태에서 Layout을 강제로 실행시켜야 한다. 즉 자연스러운 Render 전에 임시 Layout이 한 번 더 돌고, 그 후 또 Render에서 정식 Layout이 돈다. 결과적으로 한 프레임에 Layout이 2번. 더 나쁜 패턴은 write→read→write→read 반복으로 매 iteration마다 Layout이 터지는 "Layout thrashing"이다.

**Q3.** 같은 페이지를 HTTP/1.1과 HTTP/2로 받았을 때 LCP가 다른 이유는? 파이프라인 어느 단계가 영향받는가?

> 💡 **해설**
> HTTP/1.1은 도메인당 동시 연결 6개로 제한된다. CSS, JS, 이미지가 많으면 큐가 쌓여 Loading 단계가 길어진다. HTTP/2는 한 연결로 멀티플렉싱하므로 동시에 수십 개의 리소스가 흐를 수 있다. 결과적으로 Loading 단계가 단축되고, 그게 곧 첫 Render 시작 시점을 앞당겨 LCP가 줄어든다. 단, HTTP/2 push가 잘못 쓰이면 캐시된 리소스도 다시 보내 오히려 손해다. 또 TCP head-of-line 블로킹은 여전해서 패킷 손실 시 HTTP/3(QUIC)이 더 빠를 수 있다. 파이프라인 자체는 안 바뀌고, 그 입력인 바이트가 도착하는 타이밍이 바뀌면서 모든 후속 단계가 함께 당겨진다.

---

<div align="center">

**[⬅️ 이전: Blink/WebKit 개요](./03-blink-webkit-overview.md)** | **[다음: 프레임 생명주기 ➡️](./05-frame-lifecycle.md)**

</div>
