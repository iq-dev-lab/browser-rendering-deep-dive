# about:tracing / Perfetto — DevTools보다 더 깊은 곳, 프레임의 해부학

---

## 🎯 핵심 질문

- DevTools Performance 패널로는 보이지 않는 **무엇**을 about:tracing / Perfetto가 보여주는가?
- **BeginFrame, ImplFrame, MainFrame, SubmitFrame** 같은 합성기 내부 이벤트는 무엇이며 어떻게 읽나?
- Compositor thread, Raster worker, GPU thread는 한 프레임에서 어떻게 협력하는가?
- 언제 about:tracing을 쓰고, 언제 Perfetto를 써야 하나?
- Perfetto의 SQL 쿼리 기능은 성능 분석을 어떻게 바꾸나?

---

## 🔍 왜 이게 존재하는가

DevTools Performance 패널은 **개발자 친화적으로 단순화된** 뷰다. Blink, V8, Compositor의 수천 개 trace event 중 일부 카테고리(`devtools.timeline`, `v8`)만 모아 색 입히고 카테고리 묶어 보여준다.

하지만 다음 같은 질문엔 답하기 어렵다:

- "내 프레임이 GPU에서 정확히 언제 swap됐는가?"
- "Compositor가 메인 스레드로부터 commit을 받기까지 얼마나 기다렸는가?"
- "Raster worker가 몇 개의 타일을 병렬로 처리했는가?"
- "VSync 신호와 실제 paint 사이의 phase offset은?"

이런 질문은 Chrome 엔지니어가 디버깅할 때 쓰는 **모든 카테고리 trace**를 봐야 답할 수 있다. `about:tracing`(Chrome 내장)과 **Perfetto**(Google이 만든 차세대 trace UI)가 이를 위해 존재한다.

DevTools가 "주방의 결과물(요리)"을 보여준다면, Perfetto는 "주방 안의 모든 동선(요리사, 화구, 식기세척기까지)"을 보여준다. 측정의 가장 깊은 층 — 이게 5단계 진단의 마지막 도구다.

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: about:tracing을 처음 열고 길을 잃다

```
1. chrome://tracing 을 연다
2. Record 클릭 → 카테고리 그대로 OK
3. 페이지에서 잠깐 인터랙트
4. Stop
5. ...수십만 개의 막대가 화면을 가득 채움
6. 무엇을 봐야 할지 모름 → 그냥 닫음
```

**무엇이 잘못됐나?**

1. **카테고리를 안 좁힘** — 기본 record는 모든 카테고리를 잡아 정보가 폭주한다. 50MB 이상 trace는 분석이 힘들다.
2. **프로세스/스레드 정리 안 함** — Chrome은 멀티프로세스다. 어느 행이 renderer, gpu, browser인지 알아야 한다.
3. **시간 단위 감각 부족** — about:tracing은 마이크로초(µs) 단위. 16ms = 16,000µs임을 인지하고 봐야 한다.
4. **Perfetto 대신 about:tracing만 사용** — Chrome M97+ 이후 about:tracing은 deprecated, Perfetto UI가 후속.

올바른 접근은 *질문을 먼저 정하고* → *그 질문에 필요한 카테고리만* → *해당 프로세스만 보는 것*.

---

## ✨ 올바른 이해와 패턴

### After: 목적 지향 trace 캡처

```
┌──────────────────────────────────────────────────────────┐
│  Step 1. 질문 정의                                       │
│   예: "스크롤 중 frame drop 시 compositor가 뭘 하나?"   │
├──────────────────────────────────────────────────────────┤
│  Step 2. 카테고리 선택                                   │
│   - cc, viz, gpu  (compositing/GPU)                      │
│   - blink, v8  (메인 스레드)                             │
│   - input  (입력 이벤트)                                 │
├──────────────────────────────────────────────────────────┤
│  Step 3. 짧게 캡처 (1-5초)                               │
├──────────────────────────────────────────────────────────┤
│  Step 4. ui.perfetto.dev 에 trace 파일 로드              │
├──────────────────────────────────────────────────────────┤
│  Step 5. 관련 thread만 펼치고 나머지 접기                │
├──────────────────────────────────────────────────────────┤
│  Step 6. SQL 쿼리로 정량 분석                            │
└──────────────────────────────────────────────────────────┘
```

### Frame lifecycle 핵심 이벤트

```
┌─────────────────────────────────────────────────────────────┐
│  VSync 신호 (display refresh, ~16.67ms 주기)               │
│        │                                                    │
│        ▼                                                    │
│  ┌───────────────────────┐                                  │
│  │ BeginFrame (viz)      │  ← Display Compositor가 시작 알림│
│  └───────────────────────┘                                  │
│        │                                                    │
│        ├──→ Compositor thread:                              │
│        │      • BeginImplFrame                              │
│        │      • ProcessInput                                │
│        │      • Animate                                     │
│        │      • Layout (impl-side scroll 등)                │
│        │                                                    │
│        ├──→ Main thread (commit 필요시):                    │
│        │      • BeginMainFrame                              │
│        │      • UpdateAllLifecyclePhases                    │
│        │        - Style, Layout, Paint                      │
│        │      • Commit (메인 → compositor)                  │
│        │                                                    │
│        ├──→ Raster workers:                                 │
│        │      • RasterTask × N (병렬)                       │
│        │                                                    │
│        ├──→ Compositor thread:                              │
│        │      • Activate                                    │
│        │      • Draw                                        │
│        │      • SubmitCompositorFrame (→ viz)               │
│        │                                                    │
│        └──→ GPU thread:                                     │
│               • Aggregate (display compositor)              │
│               • SwapBuffers                                 │
│        │                                                    │
│        ▼                                                    │
│  ┌───────────────────────┐                                  │
│  │ Frame on screen       │                                  │
│  └───────────────────────┘                                  │
└─────────────────────────────────────────────────────────────┘
```

### Perfetto의 강점

- **트랙 정리** — 프로세스/스레드별로 깔끔하게 분리
- **검색** — 이벤트 이름으로 빠르게 찾기 (`/` 키)
- **선택 범위 분석** — 드래그 선택 후 자동 통계
- **SQL 쿼리** — `SELECT * FROM slice WHERE name = 'Draw'`
- **트레이스 비교** — 두 trace를 같은 UI에 로드해 before/after 분석

---

## 🔬 내부 동작 원리

### Tracing 시스템 아키텍처

```
┌─────────────────────────────────────────────────────┐
│  Browser Process                                     │
│   • Tracing Controller                              │
│   • Coordinates start/stop across all processes     │
└──────────────┬──────────────────────────────────────┘
               │ IPC (Mojo)
       ┌───────┴───────┬─────────────┬──────────────┐
       ▼               ▼             ▼              ▼
┌─────────────┐ ┌─────────────┐ ┌──────────┐ ┌────────────┐
│  Renderer 1 │ │  Renderer 2 │ │   GPU    │ │  Network   │
│             │ │             │ │  Process │ │   Service  │
│  V8         │ │  V8         │ │          │ │            │
│  Blink      │ │  Blink      │ │ Display  │ │            │
│  Compositor │ │  Compositor │ │ Compostr │ │            │
│  Workers    │ │  Workers    │ │          │ │            │
└─────────────┘ └─────────────┘ └──────────┘ └────────────┘
       │               │             │              │
       └───────────────┴─────────────┴──────────────┘
                       │
                       ▼
            ┌──────────────────────────┐
            │ Per-process ring buffers │
            │ (chrome::TracingService) │
            └──────────────────────────┘
                       │ on Stop
                       ▼
            ┌──────────────────────────┐
            │ Aggregated trace file    │
            │ (.json or .pftrace)      │
            └──────────────────────────┘
                       │ load
                       ▼
            ┌──────────────────────────┐
            │ Perfetto UI              │
            │  ui.perfetto.dev         │
            └──────────────────────────┘
```

### 카테고리 시스템

Trace 이벤트는 카테고리 태그가 붙는다:

```cpp
TRACE_EVENT0("cc", "LayerTreeHostImpl::DrawLayers");
TRACE_EVENT0("blink", "FrameView::PaintTree");
TRACE_EVENT0("v8", "Compile");
TRACE_EVENT0("gpu", "CommandBuffer::Flush");
TRACE_EVENT0("input", "InputHandler::HandleInputEvent");
TRACE_EVENT0("viz", "Display::DrawAndSwap");
```

녹화 시 어느 카테고리를 켤지 선택한다. 좁히면 buffer가 덜 차서 더 긴 시간 캡처 가능.

### Frame phases의 정밀 측정

Perfetto는 각 프레임에 **Frame ID**를 붙여 메인/compositor/gpu 작업을 묶어 보여준다. 한 프레임이 어디서 막혔는지 단번에 알 수 있다:

```
Frame #1234:
  BeginFrame              0 µs
  ProcessInput          120 µs
  BeginMainFrame      1,200 µs  ← 1.2ms 후 메인 시작
  Style + Layout      5,800 µs
  Paint              11,200 µs
  Commit             11,800 µs  ← compositor가 받음
  RasterTask × 8     14,500 µs  ← 병렬 raster
  Draw               15,100 µs
  Submit             15,300 µs
  GPU Aggregate      16,200 µs
  SwapBuffers        16,600 µs  ← deadline 임박
```

→ 이 프레임은 raster + GPU에서 비용이 큼. 메인 스레드만 보면 놓치는 정보.

---

## 💻 실험으로 확인하기

### Perfetto로 trace 캡처하기

#### 방법 1: DevTools에서 직접

```
1. DevTools → Performance 패널
2. ⚙ Settings → "Capture additional Web Vitals" 또는
   더 깊게는 chrome://tracing 사용
3. Stop 후 "Save profile" → JSON 다운로드
4. ui.perfetto.dev 열고 파일 드롭
```

#### 방법 2: chrome://tracing 직접

```
1. 주소창에 chrome://tracing 입력
2. Record → 카테고리 프리셋 선택:
   - "Frame Viewer" (cc, viz, input, gpu)
   - "Web developer" (blink, v8, devtools.timeline)
3. 페이지에서 인터랙트
4. Stop → Save → ui.perfetto.dev 에 로드
```

### Perfetto UI 화면 구조 (ASCII)

```
┌────────────────────────────────────────────────────────────┐
│ Perfetto                            [/search]  [SQL] [...] │
├────────────────────────────────────────────────────────────┤
│ ▼ Browser process                                          │
│   ▶ CrBrowserMain                                          │
│ ▼ Renderer 12345                                           │
│   ▼ CrRendererMain                                         │
│     ━━━━[BeginMainFrame]━━━━[Layout]━━[Paint]━━[Commit]   │
│   ▼ Compositor                                             │
│     ━[BeginImplFrame]━━[Animate]━━━━━━━━[Draw]━[Submit]   │
│   ▼ CompositorTileWorker1                                  │
│     ━━[Raster]━[Raster]━[Raster]                          │
│   ▼ CompositorTileWorker2                                  │
│       ━━[Raster]━━[Raster]━[Raster]                       │
│ ▼ GPU process                                              │
│   ▶ CrGpuMain                                              │
│     ━━━━━━━━[GLES2Decoder::Draw]━━[SwapBuffers]           │
│ ▼ Viz                                                      │
│     ━━[BeginFrame]━━━━━━━[Aggregate]                       │
├────────────────────────────────────────────────────────────┤
│ Selected: [SwapBuffers]  duration: 1.2ms                   │
│ Args: { swap_id: 1234, presentation_time: ... }           │
└────────────────────────────────────────────────────────────┘
```

### SQL 쿼리 예시

Perfetto 우상단 SQL 아이콘 → 쿼리:

```sql
-- 모든 프레임의 SwapBuffers 시간 평균
SELECT AVG(dur)/1000000.0 AS avg_ms
FROM slice
WHERE name = 'SwapBuffers';

-- 가장 긴 BeginMainFrame top 10
SELECT ts, dur/1000000.0 AS dur_ms, name
FROM slice
WHERE name = 'BeginMainFrame'
ORDER BY dur DESC
LIMIT 10;

-- 메인 스레드에서 16ms 넘은 task
SELECT ts, dur/1000000.0 AS dur_ms, name
FROM slice
WHERE thread_name = 'CrRendererMain'
  AND dur > 16000000
ORDER BY ts;
```

→ DevTools에서 눈으로 세던 일을 한 줄로 끝낸다.

---

## ⚡ 성능 임팩트

### Trace 캡처 자체의 비용

| 모드 | 오버헤드 | 비고 |
|------|---------|------|
| 좁은 카테고리 (cc, viz만) | +3~5% | 권장 |
| 표준 (blink, v8, cc, viz) | +10~15% | DevTools와 비슷 |
| 전체 카테고리 + debug | +30~50% | 분석 어려움 |
| Long-mode (>30초) | buffer overflow 위험 | snapshot mode 사용 |

### Trace 파일 크기

- DevTools Performance 5초: ~5 MB
- about:tracing 5초 표준: ~20 MB
- about:tracing 5초 전체: ~80 MB

Perfetto의 `.pftrace` 포맷은 protobuf 기반으로 JSON보다 3-5배 작음.

### DevTools와의 정보량 비교

```
DevTools Performance:
  - 카테고리:        ~10개 (요약됨)
  - 이벤트 수:       ~3,000 / 초
  - 트랙:           Main, GPU, Frames, Network 등
  - 진입장벽:        낮음

Perfetto:
  - 카테고리:        ~80개 (raw)
  - 이벤트 수:       ~30,000 / 초
  - 트랙:           모든 스레드 (보통 20-50개)
  - 진입장벽:        높음
  - 강점:           SQL, frame ID 추적, GPU detail
```

---

## 🤔 트레이드오프

✅ **장점**

- Chrome 내부 동작 전체를 가시화 — 어디서 막혔는지 명확
- Compositor / GPU / raster worker 같은 보조 스레드까지 추적
- SQL 쿼리로 정량 분석 자동화 가능
- 두 trace 비교로 before/after 검증
- DevTools 정보로 부족할 때 마지막 진단 도구

❌ **단점**

- 학습 곡선 가파름 — 카테고리/이벤트 의미를 알아야 쓸 만함
- UI가 복잡, 처음엔 길 잃기 쉬움
- about:tracing은 deprecated — Perfetto로 이동 중이라 자료가 흩어짐
- 모바일 캡처는 adb + chrome://inspect 거쳐야 함

❌ **함정**

- 너무 많은 카테고리 켜면 buffer overflow → 일부 이벤트 누락
- 마이크로초 단위라 단순 ms 환산 실수 잦음
- "Compositor가 느려 보인다"고 단정 — 실제로는 GPU가 backpressure 주는 경우 많음

---

## 📌 핵심 정리

```
┌────────────────────────────────────────────────────┐
│  about:tracing / Perfetto = 가장 깊은 측정 계층     │
│                                                    │
│  언제 쓰나                                          │
│   - DevTools로는 안 보이는 GPU/Compositor 단계     │
│   - Frame lifecycle 전체 추적                      │
│   - 정량 분석 (SQL)                                │
│                                                    │
│  Frame lifecycle                                   │
│   VSync → BeginFrame                               │
│      ├ Compositor: ImplFrame, Animate              │
│      ├ Main: Style/Layout/Paint/Commit             │
│      ├ Raster workers: 병렬 raster                 │
│      ├ Compositor: Draw, Submit                    │
│      └ GPU: Aggregate, SwapBuffers                 │
│                                                    │
│  Perfetto 사용 흐름                                │
│   1. 질문 정의                                     │
│   2. 카테고리 좁히기                               │
│   3. 짧게 캡처                                     │
│   4. ui.perfetto.dev 로드                          │
│   5. 관련 thread만 펼침                            │
│   6. SQL로 정량 분석                               │
│                                                    │
│  핵심 메시지                                       │
│   "DevTools = 일상 진단, Perfetto = 정밀 부검"     │
└────────────────────────────────────────────────────┘
```

---

## 🤔 생각해볼 문제

**Q1.** DevTools Performance에서 메인 스레드는 매 프레임 5ms만 쓰는데, FPS는 30밖에 안 나온다. Perfetto로 무엇을 봐야 하나?

> 💡 **해설**
> 메인 스레드가 한가하다면 병목은 다른 곳: (1) **GPU process** — texture upload, shader compile, GPU가 backpressure를 주면 compositor가 SubmitCompositorFrame 못 함. (2) **Raster workers** — 큰 레이어가 들어와 raster가 시간 끔. (3) **Display compositor (viz)** — Aggregate 단계에서 다른 surface 기다림. (4) **Vsync 정렬** — 실제 화면이 60Hz가 아닌 30Hz 모드일 수도. Perfetto에서 viz/gpu 트랙을 펼쳐 SwapBuffers 간격을 측정, 어느 단계가 16.67ms를 넘기는지 frame ID 단위로 추적.

**Q2.** Perfetto에서 같은 이름의 slice가 너무 많아 눈으로 못 본다. 가장 긴 20개만 보고 싶다면?

> 💡 **해설**
> SQL 쿼리: `SELECT ts, dur/1000.0 AS dur_us, name, thread.name AS thread FROM slice JOIN thread USING(utid) WHERE slice.name = 'TargetEvent' ORDER BY dur DESC LIMIT 20;` 결과 행을 더블클릭하면 해당 slice로 점프. 또는 검색창에 이벤트명 입력 후 Tab으로 정렬 옵션을 duration으로 바꾸는 방법도 있음. 시각적으로 보고 싶다면 시간 범위를 좁혀 줌인.

**Q3.** about:tracing이 deprecated된다고 한다. Perfetto로 옮겨야 하는 실용적 이유 3가지는?

> 💡 **해설**
> (1) **SQL 분석 엔진** — 수십만 이벤트를 정량적으로 집계할 수 있는 유일한 도구. 평균, 분포, 비교 등 자동화. (2) **더 나은 시각화** — frame ID 추적, 메모리 카운터, async event tracking, 마우스 줌이 매끄럽고 빠름. (3) **크로스 플랫폼** — Perfetto는 Android, Linux trace도 같은 UI로 본다. 앱-브라우저 통합 trace 분석 가능. 또 Chrome 엔지니어 자체가 Perfetto로 이주했기 때문에 새 기능과 문서가 Perfetto 중심.

---

<div align="center">

**[⬅️ 이전: Core Web Vitals 연결](./03-core-web-vitals-mapping.md)** | **[다음: 케이스 스터디 — 끊기는 애니메이션 ➡️](./05-case-study-jank-to-smooth.md)**

</div>
