# 프레임 생명주기 — 16.6ms 안에서 일어나는 모든 일의 시간 순서

---

## 🎯 핵심 질문

- 60fps는 정확히 무엇을 의미하는가? "16.6ms"는 어디서 나온 숫자인가?
- vsync는 누가 보내고, 누가 받는가? BeginFrame은 어디서 어디로 가는가?
- `requestAnimationFrame` 콜백은 한 프레임 사이클 안에서 정확히 어느 시점에 실행되는가?
- `setTimeout(fn, 0)`과 `requestAnimationFrame(fn)`은 같은 프레임에 실행될까?
- 한 프레임을 놓치면 (jank) 화면에는 정확히 무슨 일이 벌어지는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 디스플레이는 일정한 주기로 화면을 갱신한다

LCD/OLED 디스플레이는 **고정 주파수(보통 60Hz)** 로 화면을 새로 그린다. 60Hz = 초당 60번 = **16.66ms마다 1번**. 이 갱신 신호가 **vsync(vertical sync)**.

만약 브라우저가 vsync와 무관하게 자기 페이스로 프레임을 만들면:

```
[ 비동기 (Tearing 발생) ]

Display:  |===frame A===|===frame B===|===frame C===|
Browser:        |==frame X==||==frame Y==||==frame Z==|
                            ↑
                  frame B의 절반이 X, 절반이 Y →
                  화면에 "찢어진 선" (Screen Tearing)
```

해법: 브라우저도 vsync에 맞춰서 프레임을 만든다. 디스플레이가 "지금 그릴 거야"라고 신호를 보내면, 그 직후부터 다음 vsync 전까지를 한 프레임 사이클로 본다.

### 16.6ms의 의미: 예산

```
1초 / 60fps = 16.66ms per frame
```

이 16.6ms 안에:
- JS 실행
- requestAnimationFrame 콜백
- Style + Layout + Paint
- Composite + Draw to GPU

이 모든 게 끝나야 한다. 하나라도 늦으면 그 프레임은 "drop"되고, 화면은 이전 프레임을 한 번 더 보여준다 → 사용자는 끊김(jank)을 느낀다.

---

## 😱 흔한 오해 또는 잘못된 사용

### 오해 1: `setInterval(fn, 16)`으로 60fps 만들기

```js
// ❌ Bad
setInterval(() => {
  el.style.left = (parseInt(el.style.left) + 1) + 'px';
}, 16);
// 문제 1: vsync와 동기화 안 됨 → tearing 또는 미세 jank
// 문제 2: 백그라운드 탭에서도 계속 실행 → 배터리 낭비
// 문제 3: 16ms는 60fps의 근사치, 실제로는 16.6ms
```

```js
// ✅ Good
function tick() {
  el.style.left = (parseInt(el.style.left) + 1) + 'px';
  requestAnimationFrame(tick);
}
requestAnimationFrame(tick);
// vsync 동기화 + 백그라운드 자동 중단
```

### 오해 2: requestAnimationFrame은 16.6ms 후에 실행된다

```js
// ❌ 잘못된 가정
const start = performance.now();
requestAnimationFrame((t) => {
  console.log(t - start, 'ms');
  // 사용자 기대: 16ms
  // 실제: 0~16ms (다음 vsync까지의 남은 시간)
});
```

rAF는 "다음 프레임 시작 직전"에 호출된다. 호출 시점이 vsync 직후라면 거의 16ms를 기다리고, 호출 시점이 vsync 직전이라면 거의 즉시 실행된다.

### 오해 3: rAF 안에서 DOM 측정해도 안전하다

```js
requestAnimationFrame(() => {
  // rAF 콜백은 Render 단계 직전이라 측정해도 안전?
  const w = el.offsetWidth; // ❌ 여전히 강제 Layout
  el.style.width = (w + 10) + 'px';
});
```

rAF 콜백 시점은 **아직 그 프레임의 Style/Layout이 안 돌았다**. 따라서 측정하면 *이전 프레임* 상태이거나 강제 Layout이 일어난다. 측정은 ResizeObserver처럼 "Layout 이후" 콜백을 쓰는 게 정석.

---

## ✨ 올바른 이해와 패턴

한 프레임의 시간 순서를 정확히 펼치면:

```
[ Frame N의 16.6ms 타임라인 ]

vsync(N)                                            vsync(N+1)
  │                                                    │
  │ ① BeginFrame (Browser → Renderer Compositor)      │
  │   │                                                │
  │   ▼                                                │
  │ ② Compositor Thread:                               │
  │   - input event 처리 (스크롤 등)                   │
  │   - 컴포지터-only 애니메이션 진행                 │
  │   │                                                │
  │   ▼                                                │
  │ ③ BeginMainFrame (Compositor → Main)              │
  │   │                                                │
  │   ▼                                                │
  │ ④ Main Thread:                                     │
  │   a. Input event handlers (click 등)               │
  │   b. requestAnimationFrame callbacks               │
  │   c. Style recalculation                           │
  │   d. Layout                                        │
  │   e. ResizeObserver, IntersectionObserver         │
  │   f. Paint (record DisplayItems)                   │
  │   │                                                │
  │   ▼                                                │
  │ ⑤ Commit (Main → Compositor)                       │
  │   │                                                │
  │   ▼                                                │
  │ ⑥ Compositor Thread:                               │
  │   - Raster scheduling                              │
  │   - DrawQuads 생성                                 │
  │   │                                                │
  │   ▼                                                │
  │ ⑦ Submit to GPU                                    │
  │                                                    │
  │                                                    │
  │                                  ⑧ GPU Draw + Display
  ▼                                                    ▼
```

### 각 단계 누가 책임지나

```
┌────────────────────────────────────────────────────┐
│ 단계                  │ 어느 스레드/프로세스       │
├────────────────────────────────────────────────────┤
│ vsync 신호 발생       │ OS / Display              │
│ BeginFrame 라우팅     │ Browser Process           │
│ Input 라우팅          │ Renderer: Compositor     │
│ rAF 콜백              │ Renderer: Main           │
│ Style/Layout/Paint    │ Renderer: Main           │
│ Commit                │ Main → Compositor        │
│ Raster                │ Renderer: Raster pool    │
│ DrawQuads             │ Renderer: Compositor     │
│ Final GPU draw        │ GPU Process              │
└────────────────────────────────────────────────────┘
```

---

## 🔬 내부 동작 원리

### vsync → BeginFrame 흐름

```cpp
// 1. OS가 vsync 신호 발생 (Linux: DRM, macOS: CVDisplayLink, Win: DWM)
// 2. GPU/Browser Process가 받음

// Browser Process: BeginFrameSource (의사코드)
class BeginFrameSource {
  void OnVSync(BeginFrameArgs args) {
    // args = { frame_time, deadline, interval }
    for (auto* observer : observers_) {
      observer->OnBeginFrame(args); // ← Renderer로 IPC
    }
  }
};
```

```cpp
// Renderer: CompositorFrameSink가 받음
void CompositorFrameSink::OnBeginFrame(const BeginFrameArgs& args) {
  // 1. Compositor 작업 (input handling, scroll, animation)
  compositor_->BeginFrame(args);

  // 2. Main thread에 BeginMainFrame 요청
  if (needs_main_frame_) {
    PostTaskToMainThread([=]() {
      DispatchBeginMainFrame(args);
    });
  }
}
```

### Main thread의 BeginMainFrame 순서

HTML spec에 정의된 "rendering update steps"는 명확한 순서다.

```
[ HTML Spec: Update the rendering ]

1. Flush autofocus candidates
2. Run resize steps  ← ResizeObserver와 다름. window resize 이벤트
3. Run scroll steps  ← scroll 이벤트 dispatch
4. Evaluate media queries and report changes
5. Update animations and send events  ← Web Animations API
6. Run the fullscreen steps
7. Run the animation frame callbacks  ← requestAnimationFrame ★
8. Run the update intersection observations steps  ← IntersectionObserver
9. (Implementation): Layout, Paint
10. Update the rendering or user interface  ← 화면에 표시
```

이 순서를 알면 왜 rAF 안에서 ResizeObserver가 안 트리거되는지, 왜 IntersectionObserver는 rAF 이후 호출되는지 이해된다.

### Commit: Main과 Compositor의 동기화

```cpp
// Blink: LocalFrameView (의사코드)
void RunRenderingUpdate(BeginFrameArgs args) {
  // ... 위의 1~8 단계 ...

  // 9. Layout + Paint
  document_->UpdateStyleAndLayout();
  PaintArtifactCompositor::Update();

  // 10. Commit to Compositor
  if (compositor_->NeedsCommit()) {
    compositor_->CommitMainFrame();
    // ← 여기서 Main이 Compositor에 layer tree를 복사 전달
    // 이 동안 Main은 잠시 블록
  }
}
```

### Compositor의 마무리

```cpp
// cc::LayerTreeHostImpl (의사코드)
void LayerTreeHostImpl::SubmitCompositorFrame(BeginFrameArgs args) {
  // 1. 활성화된 layer tree 기반으로 DrawQuads 생성
  CompositorFrame frame = GenerateCompositorFrame();

  // 2. GPU Process에 제출 (Mojo)
  frame_sink_->SubmitCompositorFrame(std::move(frame));

  // 3. Deadline 안에 끝났는지 체크
  if (now > args.deadline) {
    TRACE_EVENT0("cc", "Frame missed deadline");
    // → 다음 vsync에 표시될 것
  }
}
```

### 한 프레임을 놓치면

```
[ Jank ]

vsync:     |   16.6ms   |   16.6ms   |   16.6ms   |
Frame A:   |▶▶▶▶▶▶|                 (제때 끝남)
Frame B:   |▶▶▶▶▶▶▶▶▶▶▶▶▶▶▶▶▶▶▶| (40ms — deadline 초과)
Display:   |    A       |    A       |    B       |
                ↑           ↑
              새 프레임   같은 프레임 또 표시 → 사용자 끊김 인지
```

화면에는 이전 프레임이 두 번 표시된다. 사용자는 "탁탁탁" 끊김을 느낀다.

---

## 💻 실험으로 확인하기

### 실험 1: rAF 실제 호출 시점

```js
let prev = performance.now();
function tick(t) {
  const delta = t - prev;
  prev = t;
  console.log(delta.toFixed(2), 'ms'); // 16.66 근처
  requestAnimationFrame(tick);
}
requestAnimationFrame(tick);
// 결과: 대부분 16.6ms, 가끔 33.3ms (놓친 프레임)
```

### 실험 2: rAF vs setTimeout 순서

```js
console.log('A');
setTimeout(() => console.log('setTimeout 0'), 0);
requestAnimationFrame(() => console.log('rAF'));
queueMicrotask(() => console.log('microtask'));
console.log('B');

// 출력:
// A
// B
// microtask     ← 현재 task 끝나자마자
// setTimeout 0  ← 다음 task
// rAF           ← 다음 frame begin (다음 vsync까지 대기 가능)
```

`setTimeout(0)`은 보통 1~4ms 후에 즉시 실행되지만, rAF는 다음 vsync(최대 16ms)까지 기다린다.

### 실험 3: DevTools Performance에서 프레임 보기

```
1. DevTools → Performance
2. 녹화 시작
3. 페이지에서 스크롤이나 애니메이션 진행
4. 정지 후 상단의 "Frames" 트랙 관찰:
   - 녹색: 60fps 유지
   - 노란색: 30~60fps
   - 빨간색: 30fps 이하 (jank)
5. 각 프레임 클릭 → 그 프레임의 main thread / compositor 활동 펼침
```

### 실험 4: 강제로 프레임 빠뜨리기

```js
function janky() {
  const end = performance.now() + 50; // 50ms 메인 블록
  while (performance.now() < end) {}
  requestAnimationFrame(janky);
}
requestAnimationFrame(janky);
// Performance 패널에서 빨간 막대 줄줄이 등장
```

### 실험 5: 가변 주사율 화면 (120Hz)

```js
// 120Hz 모니터에서는 8.33ms마다 vsync
// rAF도 그 주기로 호출됨
let prev = performance.now();
requestAnimationFrame(function tick(t) {
  console.log((t - prev).toFixed(2)); // 8.33
  prev = t;
  requestAnimationFrame(tick);
});
```

따라서 `transform: translateX(velocity * delta)` 같이 **시간 기반 애니메이션**이 옳다. `+= 1px` 식의 프레임 기반은 120Hz에서 2배 빨라진다.

---

## ⚡ 성능 임팩트

### 프레임 예산 분배 (60fps 기준 16.6ms)

```
┌──────────────────────────────────────────┐
│ 일반적 예산 (브라우저 자체 비용 제외)    │
├──────────────────────────────────────────┤
│ JS 실행 (rAF + 이벤트)    │  ≤  5ms     │
│ Style + Layout            │  ≤  4ms     │
│ Paint                     │  ≤  3ms     │
│ Composite + Submit        │  ≤  2ms     │
│ 여유분                    │   ~2ms      │
└──────────────────────────────────────────┘
```

### 모니터 주사율별 예산

| 주사율 | 프레임 시간 | 비고 |
|---|---|---|
| 60Hz | 16.66ms | 기본 |
| 90Hz | 11.11ms | 일부 폰 |
| 120Hz | 8.33ms | ProMotion, 고급 모니터 |
| 144Hz | 6.94ms | 게이밍 |

120Hz에선 예산이 절반이 된다. 60fps에선 멀쩡한 애니메이션도 120Hz에선 jank가 될 수 있다.

### Long Task의 영향

| Long Task 길이 | 영향 |
|---|---|
| < 16ms | 영향 없음 |
| 16~50ms | 1프레임 drop |
| 50~100ms | 2~6 프레임 drop (눈에 띔) |
| 100ms+ | 명확한 끊김 |
| 1000ms+ | "응답 없음" 경고 가능 |

PerformanceObserver의 `longtask` 엔트리는 50ms 이상 작업을 감지한다.

---

## 🤔 트레이드오프

### ✅ vsync 동기 프레임 모델의 장점
- **Tearing 없음**: 합성된 프레임만 한 번에 표시
- **배터리 절약**: 디스플레이가 그릴 때만 작업
- **백그라운드 자동 중단**: 안 보이는 탭은 rAF 정지
- **정확한 타이밍**: 모든 변경이 한 vsync 경계로 정렬

### ❌ 단점
- **지연**: 변경이 즉시 화면에 안 보이고 다음 vsync 대기
- **All-or-nothing**: 16ms 0.1ms 초과해도 한 프레임 drop
- **Main 의존성**: Main이 무거우면 BeginMainFrame이 늦어 commit이 밀림
- **동기 측정 함정**: rAF 안에서 측정하면 강제 Layout

### 황금률
- 시간 기반 애니메이션 (`delta * velocity`)
- rAF 콜백 안에서 DOM 측정 금지 (ResizeObserver/IntersectionObserver 활용)
- 50ms 넘는 작업은 분할 (`isInputPending`, `scheduler.yield`)
- compositor-only 속성 우선

---

## 📌 핵심 정리

```
┌─────────────────────────────────────────────────────────────┐
│ FRAME LIFECYCLE — 5초 요약                                  │
├─────────────────────────────────────────────────────────────┤
│ 60fps = 16.66ms per frame, vsync 신호에 정렬                │
│                                                             │
│ 한 프레임의 순서:                                           │
│   vsync → BeginFrame → Input/Scroll                        │
│         → BeginMainFrame                                   │
│         → rAF → Style → Layout → IO → Paint                │
│         → Commit → Raster → DrawQuads → GPU                │
│                                                             │
│ requestAnimationFrame:                                      │
│   - 다음 vsync 직전 호출 (0~16ms 후)                       │
│   - Style/Layout 전에 호출됨 → 변경은 자연스럽게 반영      │
│   - 안에서 offsetWidth 등 측정하면 강제 Layout              │
│                                                             │
│ Frame drop = "이번 vsync 안에 못 끝남"                      │
│   → 디스플레이는 이전 프레임 한 번 더 표시                  │
│   → 사용자가 끊김(jank) 인지                                │
│                                                             │
│ 황금률: 시간 기반 애니메이션, compositor-only 속성,         │
│         Long Task 분할, ResizeObserver로 측정              │
└─────────────────────────────────────────────────────────────┘
```

---

## 🤔 생각해볼 문제

**Q1.** 동일한 코드인데 60Hz 모니터에선 부드럽고 120Hz 모니터에선 jank가 발생할 수 있다. 왜이고, 어떻게 해결해야 하는가?

> 💡 **해설**
> 60Hz에선 16.6ms가 예산이지만 120Hz에선 8.33ms로 절반이 된다. 이전엔 통과되던 12ms짜리 작업이 120Hz에선 매번 프레임을 놓친다. 또 프레임 기반 애니메이션(`x += 1`)을 쓰면 120Hz에선 두 배 빨라져 시각적으로도 이상하다. 해결: ① rAF 콜백이 받는 `timestamp`를 이용한 시간 기반 애니메이션(`x = velocity * elapsedTime`). ② 무거운 작업은 작은 청크로 쪼개 여러 프레임에 분산. ③ `screen.refreshRate` 또는 측정된 delta로 주사율 인식하고 시각 효과를 거기에 맞춤. 결국 "프레임 수"가 아니라 "경과 시간"으로 사고하는 게 정답.

**Q2.** `setTimeout(fn, 0)`과 `requestAnimationFrame(fn)`을 동시에 등록하면 누가 먼저 실행되는가? 그리고 왜 그 순서가 그런가?

> 💡 **해설**
> 대부분의 경우 `setTimeout(0)`이 먼저 실행된다. `setTimeout(0)`은 다음 task로 즉시 큐잉되어 보통 1~4ms 안에 실행되고, rAF는 다음 vsync(최대 16.6ms) 전까지 기다린다. 단, 호출 시점이 이미 BeginMainFrame 진행 중이라면 rAF가 그 프레임 사이클의 일부로 즉시 실행될 수도 있다. 더 중요한 차이는 **목적**이다. `setTimeout`은 "다음에 빨리 실행해줘", rAF는 "다음 프레임 그리기 직전에 실행해줘"다. 시각적 변경은 rAF, 시각과 무관한 작업은 task/microtask가 옳다. 둘을 헷갈리면 한 프레임 안에 변경이 2번 들어가거나, 화면 갱신과 동기화 안 된 변경이 발생한다.

**Q3.** 사용자가 페이지를 백그라운드 탭으로 보냈다. 그 탭의 rAF, setTimeout, Web Workers는 각각 어떻게 동작하는가?

> 💡 **해설**
> rAF는 거의 완전히 멈춘다 — 백그라운드 탭은 vsync 신호를 받지 않거나 매우 낮은 주기(1Hz 이하)로 받기 때문이다. 이게 의도된 동작이며 배터리/CPU 절약에 결정적이다. setTimeout/setInterval은 보통 최소 1000ms로 throttle된다(Chrome). Web Workers는 보통 정상 속도로 계속 실행되지만, Chrome의 인텐시브 thottling 정책으로 5분 후 throttle될 수 있다. 그래서 백그라운드에서 정밀한 작업이 필요하면 Worker를 쓰되, 시각 업데이트는 무의미하므로 rAF가 멈추는 게 오히려 도움이 된다. 또 다시 포그라운드로 돌아왔을 때 누적된 setTimeout이 한꺼번에 실행되지 않게 visibility 이벤트로 상태를 리셋하는 게 좋다.

---

<div align="center">

**[⬅️ 이전: 픽셀 파이프라인 한눈에](./04-pixel-pipeline-overview.md)** | **[홈으로 🏠](../README.md)**

</div>
