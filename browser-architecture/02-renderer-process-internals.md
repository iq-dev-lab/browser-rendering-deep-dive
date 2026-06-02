# 렌더러 프로세스 내부 — 메인/컴포지터/래스터 스레드의 분업

---

## 🎯 핵심 질문

- 렌더러 프로세스 한 개 안에 왜 여러 스레드가 있는가? 단일 스레드로는 무엇이 안 되는가?
- 메인 스레드가 무한 루프에 빠졌는데 왜 스크롤은 계속 되는가?
- "합성된 스크롤(composited scroll)"과 "메인 스레드 스크롤"의 차이는?
- `will-change: transform`이 왜 마법처럼 빠른가? 어느 스레드로 일을 떠넘기는가?
- 래스터(raster) 스레드는 왜 별도로 존재하며, GPU 프로세스와의 경계는 어디인가?

---

## 🔍 왜 이게 존재하는가

### 문제: 메인 스레드가 모든 걸 하면 60fps가 불가능하다

브라우저가 60fps를 유지하려면 **한 프레임당 16.6ms** 안에 모든 일을 끝내야 한다. 그런데 메인 스레드가 해야 할 일은 너무 많다:

```
[ 메인 스레드의 업무 목록 (16.6ms 안에) ]

1. JS 실행 (이벤트 핸들러, setTimeout, Promise)
2. requestAnimationFrame 콜백
3. DOM 변경 처리
4. Style 재계산 (Recalculate Style)
5. Layout (Reflow)
6. Paint (페인트 명령 기록)
7. Intersection Observer, ResizeObserver 콜백
8. GC pause (V8)
```

JS 함수 하나가 100ms 걸리면 그 동안 메인 스레드는 다른 모든 일을 못 한다. 스크롤도, 애니메이션도, 클릭도 멈춘다.

### 해법: "사용자가 보는 시각적 변화"는 별도 스레드로 분리

스크롤은 본질적으로 **"이미 그려진 픽셀을 화면에서 이동시키는 일"**이다. DOM도 JS도 필요 없다. 그렇다면 메인 스레드를 거치지 말고 별도 스레드에서 처리하자 — 이게 **컴포지터 스레드(Compositor Thread)** 의 존재 이유다.

```
[ Renderer Process 내부 ]

┌────────────────────────────────────────────────────────┐
│  Renderer Process                                       │
│                                                         │
│  ┌──────────────┐  ┌──────────────┐  ┌─────────────┐  │
│  │ Main Thread  │  │ Compositor   │  │ Raster      │  │
│  │              │  │ Thread       │  │ Threads     │  │
│  │ - JS (V8)    │  │              │  │ (Pool)      │  │
│  │ - DOM/CSSOM  │  │ - Input      │  │             │  │
│  │ - Style      │  │ - Scroll     │  │ - Paint     │  │
│  │ - Layout     │  │ - Composite  │  │   record →  │  │
│  │ - Paint rec. │  │ - vsync sync │  │   bitmap    │  │
│  └──────┬───────┘  └──────┬───────┘  └──────┬──────┘  │
│         │ commit          │ draw            │ tiles   │
│         └─────────────────┴─────────────────┘         │
│                           │                            │
└───────────────────────────┼────────────────────────────┘
                            ▼
                     GPU Process
```

---

## 😱 흔한 오해 또는 잘못된 사용

### 오해 1: "모든 스크롤은 메인 스레드를 거친다"

```js
// "스크롤이 안 부드러우면 JS 최적화부터 해야지"라는 잘못된 접근
window.addEventListener('scroll', () => {
  // 무거운 작업
  recalculateLayout();
  doExpensiveCalculation();
});
// ❌ 이 핸들러가 등록되는 순간 "메인 스레드 스크롤"로 강등됨
```

이벤트 핸들러가 없으면 컴포지터 스레드만으로 스크롤이 굴러간다. `addEventListener('scroll', ..., {passive: true})`로 명시하면 강등을 피할 수 있다.

### 오해 2: `top`/`left` 애니메이션도 transform과 비슷한 성능

```css
/* ❌ Bad: 메인 스레드에서 Layout + Paint 발생 */
.box {
  transition: left 1s;
}
.box.move { left: 500px; }

/* ✅ Good: 컴포지터 스레드에서 합성만 */
.box {
  transition: transform 1s;
}
.box.move { transform: translateX(500px); }
```

`left`는 Layout을 다시 돌려야 하고, 그 결과 Paint가 다시 돈다. `transform`은 이미 만들어진 레이어를 그냥 옮긴다.

### 오해 3: `will-change`를 모든 곳에 붙이면 좋다

```css
/* ❌ 안티패턴 */
* {
  will-change: transform;
}
```

`will-change`는 **별도의 합성 레이어**를 생성한다. 레이어가 많아지면 GPU 메모리가 폭증하고, 합성 비용도 늘어난다. 필요한 곳에만 핀포인트로 써야 한다.

---

## ✨ 올바른 이해와 패턴

각 스레드의 책임을 명확히 가르자.

```
┌──────────────────────────────────────────────────────────────────┐
│ 스레드별 책임 매트릭스                                            │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│  작업                       │ Main │ Compositor │ Raster │ GPU  │
│  ───────────────────────────┼──────┼────────────┼────────┼────  │
│  JS 실행                    │  ✓   │            │        │      │
│  DOM 조작                   │  ✓   │            │        │      │
│  Style 계산                 │  ✓   │            │        │      │
│  Layout                     │  ✓   │            │        │      │
│  Paint (명령 기록)          │  ✓   │            │        │      │
│  Raster (비트맵 생성)       │      │            │   ✓    │      │
│  Compositing (레이어 합성)  │      │     ✓      │        │      │
│  Scroll (composited)        │      │     ✓      │        │      │
│  transform/opacity 애니메   │      │     ✓      │        │      │
│  Final draw to screen       │      │            │        │  ✓   │
└──────────────────────────────────────────────────────────────────┘
```

### 컴포지터 스레드가 메인 없이 처리 가능한 것 = "Compositor-only properties"

- `transform` (translate, scale, rotate)
- `opacity`
- `filter` (일부)
- `clip-path` (일부)

이 속성들은 **이미 만들어진 레이어의 메타데이터만 변경**하므로 Layout/Paint 없이 GPU에서 합성만 다시 하면 된다.

---

## 🔬 내부 동작 원리

### 렌더링 파이프라인의 데이터 흐름

```
[ Main Thread ]                          [ Compositor Thread ]
                                                │
HTML → DOM Tree                                 │
CSS  → CSSOM                                    │
       │                                        │
       ▼                                        │
   Style Tree                                   │
       │                                        │
       ▼                                        │
   Layout Tree ─────────────────────────────────┤
       │                                        │
       ▼                                        │
   Paint Records (SkPicture 비슷)               │
       │                                        │
       ▼                                        │
   Layer Tree ──────── commit ────────────────► Layer Tree (copy)
                                                │
                                                ├──► Raster Threads
                                                │    (paint records → bitmaps)
                                                │         │
                                                │         ▼
                                                │    GPU Tiles
                                                │         │
                                                ◄─────────┘
                                                │
                                                ▼
                                          DrawQuads → GPU Process
                                                │
                                                ▼
                                            화면 합성
```

### Commit: 메인과 컴포지터의 동기화 지점

```cpp
// Blink 내부 (의사코드)
// third_party/blink/renderer/core/frame/local_frame_view.cc
void LocalFrameView::RunPostLifecycleSteps() {
  // 메인 스레드에서 layer tree 갱신 완료
  if (compositor_->NeedsCommit()) {
    compositor_->BeginMainFrame();
    compositor_->UpdateLayers();
    compositor_->Commit(); // ← 컴포지터 스레드로 layer tree 복사
  }
}
```

**Commit이 일어나는 동안 메인 스레드는 잠시 블록**된다. 이게 메인 스레드가 무거우면 합성도 느려지는 이유다. 하지만 commit 이후로는 컴포지터가 독립적으로 프레임을 그릴 수 있다.

### 입력 이벤트 처리: 컴포지터가 먼저 받는다

```
[ User scrolls (휠/터치) ]
        │
        ▼
[ Browser Process: input event ]
        │
        ▼ (Mojo IPC)
[ Renderer: Compositor Thread ]
        │
        ├─ 스크롤 가능한 레이어? (메인 스레드 스크롤 영역에 안 걸림?)
        │   ├─ YES → 컴포지터에서 즉시 처리 → 다음 프레임에 합성
        │   └─ NO  → 메인 스레드로 포워딩 → JS 핸들러 실행 대기
```

### Raster Thread Pool

페인트 레코드(SkPicture)는 GPU가 직접 못 그린다. 비트맵 타일(예: 512×512)로 변환해야 한다. Chromium은 보통 **4개 정도의 래스터 스레드 풀**을 두고, 화면에 보이는 타일부터 우선순위로 래스터한다.

```cpp
// cc/raster/raster_buffer_provider.h (의사코드)
class RasterBufferProvider {
  virtual void PlaybackAndCopyOnWorkerThread(
      const RasterSource* raster_source,
      const gfx::Rect& raster_full_rect,
      const gfx::AxisTransform2d& transform);
  // → 별도 워커 스레드에서 SkPicture를 비트맵으로 변환
};
```

GPU 래스터(GPU Process로 직접 명령 전송) 모드도 있고, 이때는 SkiaRenderer가 GPU 컨텍스트에서 직접 그린다.

---

## 💻 실험으로 확인하기

### 실험 1: 메인 스레드 블록해도 스크롤 되는지

```html
<!DOCTYPE html>
<html>
<body style="height: 5000px; background: linear-gradient(red, blue);">
  <button onclick="block()">메인 스레드 5초 블록</button>
  <script>
    function block() {
      const end = Date.now() + 5000;
      while (Date.now() < end) {} // 메인 스레드 정지
    }
  </script>
</body>
</html>
```

버튼 클릭 후 즉시 스크롤 → **여전히 스크롤된다** (컴포지터가 처리). 단, 새 JS는 5초 동안 안 돌고, 만약 페이지가 너무 빨리 스크롤되어 컴포지터가 가진 타일을 벗어나면 빈 영역(체커보드)이 보인다.

### 실험 2: passive listener 차이

```js
// non-passive: 컴포지터가 메인 응답을 기다림 → 메인 블록 시 스크롤도 멈출 수 있음
window.addEventListener('wheel', () => {}, { passive: false });

// passive: 컴포지터 즉시 진행
window.addEventListener('wheel', () => {}, { passive: true });
```

DevTools → Performance 탭에서 "Scroll" 이벤트가 Main Thread에 잡히는지 Compositor Thread에 잡히는지 확인.

### 실험 3: Layers 패널로 합성 레이어 보기

```
1. DevTools 열기
2. Cmd+Shift+P → "Show Layers"
3. will-change: transform이 붙은 요소는 별도 박스로 표시됨
4. 메모리 사용량(Memory estimate)도 표시
```

### 실험 4: Rendering 패널로 페인트 시각화

```
DevTools → 우측 점 3개 → More tools → Rendering
- "Paint flashing": 다시 페인트되는 영역이 녹색으로 깜빡임
- "Layer borders": 합성 레이어 경계 표시
- "Frame Rendering Stats": FPS, GPU 메모리 실시간
```

`transform: translateX()` 애니메이션은 paint flashing이 안 뜸 (컴포지터만 동작). `left` 애니메이션은 매 프레임 녹색으로 깜빡.

---

## ⚡ 성능 임팩트

| 시나리오 | 메인 스레드 스크롤 | 컴포지터 스크롤 |
|---|---|---|
| 평균 처리 시간 | 5~50ms/frame | 0.5~2ms/frame |
| 메인 스레드 100ms 블록 시 | 스크롤도 정지 | 정상 작동 |
| GPU 메모리 | 적음 | 레이어당 ~수 MB |
| 60fps 유지 난이도 | 어려움 | 쉬움 |

| 애니메이션 속성 | Layout | Paint | Composite | 비용 |
|---|---|---|---|---|
| `width`, `height` | ✓ | ✓ | ✓ | 매우 큼 |
| `left`, `top` | ✓ | ✓ | ✓ | 큼 |
| `color`, `background` | | ✓ | ✓ | 중간 |
| `transform`, `opacity` | | | ✓ | 작음 (GPU) |

**실측**: 1080p 화면, 1000개 div가 `left`로 움직이면 ~25ms/frame, `transform`으로 바꾸면 ~2ms/frame (구글 측정).

---

## 🤔 트레이드오프

### ✅ 장점 (멀티스레드 렌더러)
- **부드러운 스크롤/애니메이션**: 메인 스레드 상태와 독립적
- **GPU 활용**: 래스터·합성을 GPU에 위임
- **응답성**: 입력 이벤트가 컴포지터에서 즉시 라우팅됨
- **병렬 래스터**: 타일을 동시에 비트맵화

### ❌ 단점
- **GPU 메모리**: 합성 레이어마다 비트맵 필요
- **복잡성**: 레이어 promotion 규칙이 직관적이지 않음
- **commit 비용**: 메인 → 컴포지터 동기화 시 짧은 블록
- **메인 스레드 회피의 함정**: 모든 걸 컴포지터로 보내려다 레이어 폭발로 역효과
- **non-passive 리스너 1개로 전체 스크롤 강등**: 무심코 등록한 핸들러가 60fps를 깰 수 있음

---

## 📌 핵심 정리

```
┌─────────────────────────────────────────────────────────────┐
│ RENDERER PROCESS INTERNALS — 5초 요약                       │
├─────────────────────────────────────────────────────────────┤
│ Renderer = Main + Compositor + Raster pool (+ Worker)      │
│                                                             │
│ Main Thread:                                                │
│   JS, DOM, Style, Layout, Paint(record)                    │
│   ← 가장 바쁜 스레드, 모든 병목의 근원                      │
│                                                             │
│ Compositor Thread:                                          │
│   입력 라우팅, 스크롤, 레이어 합성, vsync 동기화           │
│   ← 메인이 죽어도 스크롤은 살아있음                         │
│                                                             │
│ Raster Threads:                                             │
│   Paint records → 비트맵 타일 (병렬)                       │
│                                                             │
│ 황금률:                                                     │
│   - transform/opacity로 애니메이션 (compositor-only)       │
│   - 스크롤 리스너는 passive: true                          │
│   - will-change는 핀포인트로                                │
└─────────────────────────────────────────────────────────────┘
```

---

## 🤔 생각해볼 문제

**Q1.** `transform: translateX(100px)`로 박스를 옮길 때 Layout이 정말로 안 일어나는가? 어떤 경우에는 일어날 수 있는가?

> 💡 **해설**
> 박스 자체에 대한 Layout은 일어나지 않는다. transform은 합성 단계에서 변환 행렬만 곱해진다. 하지만 자식 요소가 `position: fixed`이거나, transform된 요소가 다른 요소의 레이아웃에 영향을 주는 (예: `getBoundingClientRect()` 호출) 경우엔 강제 동기 레이아웃이 발생할 수 있다. 또 transform이 처음 적용되어 **레이어 promotion**이 발생하는 순간엔 페인트가 한 번 새로 일어난다. 즉 "transform = 무료"가 아니라 "transform = 합성 단계에서만 처리되는 cheap한 작업"이 정확하다.

**Q2.** non-passive 휠 리스너 하나가 어떻게 전체 스크롤을 메인 스레드로 끌어내리는가? 컴포지터는 왜 그냥 무시할 수 없는가?

> 💡 **해설**
> JS 리스너가 `preventDefault()`를 호출할 가능성이 있기 때문이다. 만약 컴포지터가 먼저 스크롤을 진행시킨 다음 메인 스레드가 `preventDefault()`를 호출하면, 이미 움직인 픽셀을 되돌려야 하는데 그건 사용자에게 점프로 보인다. 따라서 컴포지터는 메인의 응답을 기다리며 안전하게 멈춘다. `passive: true`는 "나는 preventDefault 안 합니다"를 명시적으로 약속하는 것이고, 그러면 컴포지터가 메인을 기다리지 않고 즉시 스크롤한다. Chrome은 `wheel`/`touchstart`/`touchmove` 리스너의 기본값을 `passive: true`로 바꾼 적도 있다(2017년).

**Q3.** GPU에 더 많이 위임하면 항상 빠를까? 어느 시점에 GPU 래스터가 CPU 래스터보다 느려질 수 있는가?

> 💡 **해설**
> 작은 페인트, 단순한 도형, 텍스트가 많은 페이지는 CPU 래스터가 더 빠를 수 있다. GPU로 보내려면 텍스처 업로드, 셰이더 컴파일, 명령 큐 동기화 비용이 든다. 이 셋업 비용이 실제 그리기 비용보다 크면 손해다. 모바일 저사양 기기에서 GPU 메모리가 부족하면 텍스처가 자주 evict되어 다시 업로드해야 하는데, 이게 누적되면 CPU보다 한참 느려진다. Chromium은 휴리스틱으로 GPU/CPU 래스터를 동적으로 선택하며, `chrome://gpu`에서 현재 모드를 확인할 수 있다.

---

<div align="center">

**[⬅️ 이전: 멀티프로세스 브라우저](./01-multi-process-browser.md)** | **[다음: Blink/WebKit 개요 ➡️](./03-blink-webkit-overview.md)**

</div>
