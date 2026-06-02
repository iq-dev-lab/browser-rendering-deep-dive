# DevTools Performance 패널 — 프레임을 해부하는 첫 번째 칼

---

## 🎯 핵심 질문

- DevTools Performance 패널에서 보이는 **노랑 / 보라 / 초록** 막대는 정확히 무엇을 의미하는가?
- 메인 스레드의 **플레임 차트(Flame Chart)** 는 어떻게 읽어야 하는가? 위/아래는 무엇을 뜻하는가?
- 빨간 삼각형(▲) 경고 — **Long Task** 와 **Forced Reflow** 는 무엇이 다른가?
- 한 프레임이 16.67ms를 넘었다는 사실을 어떻게 시각적으로 확인하는가?
- Performance 패널에서 jank의 **근본 원인**까지 추적하는 흐름은 어떤 순서인가?

---

## 🔍 왜 이게 존재하는가

브라우저 렌더링은 **숨겨진 상태 머신**이다. JS가 실행되고, 스타일이 재계산되고, 레이아웃이 일어나고, 페인트가 발생하고, GPU가 합성한다 — 그러나 사용자도 개발자도 평소엔 이 과정을 보지 못한다. 보이는 것은 오직 결과: 부드럽거나, 끊기거나.

성능 문제는 거의 항상 **"어디서 시간이 갔는지 모르겠다"** 에서 시작된다. `console.time()` 으로는 한 프레임 안에서 일어나는 수십 개의 미시 이벤트를 잡아낼 수 없다. `setTimeout` 으로 측정해도 브라우저가 언제 페인트하는지는 알 수 없다.

DevTools Performance 패널은 이 모든 단계를 **시간축 위에 색으로 펼쳐** 보여준다. Chrome 내부의 trace 이벤트(`TRACE_EVENT_BEGIN/END`)를 수집해 시각화한 도구다. 즉, V8·Blink·Compositor가 실제로 호출한 함수들의 타임라인 그 자체이다.

이 패널을 읽을 줄 모른다면, 최적화는 사실상 점쟁이 짓이다. 측정 없이는 최적화도 없다 — 이 챕터의 빅 메시지를 가장 직접적으로 구현하는 도구가 바로 Performance 패널이다.

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: 색만 보고 끝내는 진단

```js
// "JS가 너무 느려요" 라는 보고를 받고...
function processData(items) {
  return items.map(item => {
    return {
      ...item,
      computed: heavyCalc(item.value),
    };
  });
}

// Performance 녹화 → 노란 막대가 길다 → "역시 JS 문제"
// 끝.
```

**무엇이 잘못됐나?**

1. 노랑(Scripting)이 길다고 **JS 알고리즘 문제**라고 단정함. 실제로는 `heavyCalc` 안에서 DOM을 읽고 있어 강제 동기 레이아웃이 발생 중일 수도 있다.
2. 플레임 차트의 **세로 깊이**를 보지 않음. 가장 아래 함수가 진짜 범인인데, 위쪽 부모 함수 이름만 보고 끝낸다.
3. **빨간 삼각형 경고**(▲) 를 무시. Long Task와 Forced Reflow 경고는 색깔과 별도로 표시된다.
4. **Frames 트랙**의 빨간/주황 프레임을 확인하지 않음 — 한 프레임이 50ms인지 200ms인지에 따라 사용자 체감이 완전히 다르다.

색은 *카테고리*만 알려준다. **원인**은 플레임 차트 + 경고 + Summary 탭을 종합해야 보인다.

---

## ✨ 올바른 이해와 패턴

### After: 단계별 진단 흐름

```
┌─────────────────────────────────────────────────────────────┐
│  STEP 1 │ Frames 트랙에서 빨간/주황 프레임 찾기 (>16.67ms)  │
├─────────────────────────────────────────────────────────────┤
│  STEP 2 │ 그 시간대에 가장 큰 색 막대 식별                  │
│         │   노랑=JS  보라=Layout/Style  초록=Paint/Composite│
├─────────────────────────────────────────────────────────────┤
│  STEP 3 │ Main 트랙 플레임 차트를 위→아래로 따라가며         │
│         │ 가장 깊은 곳의 자기 시간(Self time) 큰 함수 찾기   │
├─────────────────────────────────────────────────────────────┤
│  STEP 4 │ 빨간 삼각형(▲) 경고 클릭 → Summary에서 원인 확인  │
│         │   • Long task                                     │
│         │   • Forced reflow / Layout thrashing              │
├─────────────────────────────────────────────────────────────┤
│  STEP 5 │ Bottom-Up / Call Tree 탭으로 hot path 검증        │
└─────────────────────────────────────────────────────────────┘
```

색상 의미를 다시 정리하면:

| 색상 | 카테고리 | 대표 이벤트 |
|------|----------|-------------|
| 🟡 노랑 | Scripting | `Function Call`, `Evaluate Script`, `Compile Code`, `GC` |
| 🟣 보라 | Rendering | `Recalculate Style`, `Layout`, `Update Layer Tree` |
| 🟢 초록 | Painting | `Paint`, `Composite Layers`, `Rasterize` |
| 🔵 파랑 | Loading | `Parse HTML`, `Send Request`, `Receive Data` |
| ⚪ 회색 | System / Idle | `Task`, `Other` |

핵심은 **"색은 단계, 막대 길이는 시간, 깊이는 호출 스택"** 이라는 3축 사고이다.

---

## 🔬 내부 동작 원리

Performance 패널이 보여주는 모든 막대는 Chrome 내부의 **trace event** 시스템에서 나온다. C++/JS 코드 곳곳에 `TRACE_EVENT0("blink", "Layout")` 같은 매크로가 박혀 있고, 녹화 버튼을 누르는 순간 이들이 in-memory ring buffer에 기록된다.

```
[ User clicks Record ]
        │
        ▼
┌───────────────────────────────┐
│  Tracing controller (browser) │
│  category filter: devtools.*  │
└───────────────────────────────┘
        │ enables
        ▼
┌──────────────┬──────────────┬──────────────┐
│  Renderer    │  GPU process │  Network svc │
│  V8 / Blink  │  Compositor  │              │
│  Layout      │  Raster      │              │
│  Paint       │              │              │
└──────────────┴──────────────┴──────────────┘
        │ TRACE_EVENT_BEGIN/END
        ▼
┌───────────────────────────────┐
│   Per-thread ring buffer      │
└───────────────────────────────┘
        │ on Stop
        ▼
┌───────────────────────────────┐
│  DevTools frontend            │
│   → Flame chart                │
│   → Summary pie chart          │
│   → Frames track               │
│   → Warnings (▲)               │
└───────────────────────────────┘
```

### 플레임 차트의 좌표계

- **X축**: 시간 (왼→오)
- **Y축**: 호출 스택 깊이 (위쪽=호출자, 아래쪽=호출된 함수)
- **막대 길이**: 그 함수가 점유한 wall-clock 시간 (Total time)
- **그 함수 밑에 다른 막대가 없는 구간**: Self time (실제 그 함수가 직접 소비한 시간)

### 경고(▲)는 어떻게 생기는가

- **Long Task**: PerformanceObserver의 `longtask` 엔트리와 동일한 기준. 메인 스레드가 50ms 이상 블로킹된 Task에 자동으로 표시된다.
- **Forced Reflow**: Blink가 `FrameView::UpdateLifecyclePhasesInternal` 를 JS 실행 도중 강제로 호출했을 때. 즉, JS가 `offsetHeight` 같은 값을 읽으려는 순간 pending layout invalidation 이 있어 동기 layout이 발생하면 경고가 찍힌다.

---

## 💻 실험으로 확인하기

### 실험: 의도적 jank 만들고 진단하기

```html
<button id="bad">Bad: Layout Thrash</button>
<div id="list"></div>
<script>
document.getElementById('bad').addEventListener('click', () => {
  const list = document.getElementById('list');
  list.innerHTML = '';
  for (let i = 0; i < 500; i++) {
    const d = document.createElement('div');
    d.textContent = 'item ' + i;
    list.appendChild(d);
    // 매 반복마다 강제 동기 레이아웃!
    const h = d.offsetHeight;
    d.style.height = (h + 1) + 'px';
  }
});
</script>
```

### DevTools에서 보이는 풍경 (ASCII)

```
Frames  ┃ ████ ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓ ██ ██     ← 빨간 큰 프레임 1개
        ┃        ^ 250ms frame
─────────────────────────────────────────────
Main    ┃ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
        ┃ [Click]                       ▲   ← Long Task 경고
        ┃   [Event: click]                  ▲ ← Forced reflow ×500
        ┃     [Function Call: handler]
        ┃       [for loop body]
        ┃         [appendChild]
        ┃         [Layout]  ← 보라 막대가 톱니처럼 반복
        ┃         [offsetHeight read]
─────────────────────────────────────────────
Summary │ Scripting 80ms │ Rendering 165ms │ Painting 5ms
```

### 단계별 클릭 흐름

1. **Cmd+Shift+I** → Performance 탭
2. 좌상단 ⚫ Record → 버튼 클릭 → ⏹ Stop
3. **Frames 트랙**: 빨갛게 표시된 긴 프레임을 클릭 → 자동 줌
4. **Main 트랙**: 그 시간대의 플레임 차트에서 가장 폭 넓은 노란/보라 막대 클릭
5. 하단 Summary 탭 → "**Forced reflow is a likely performance bottleneck.**" 메시지 확인
6. **Bottom-Up** 탭으로 전환 → Self Time 기준 정렬 → 진짜 hot function 식별
7. 우측의 **Related Node** 링크 → Elements 패널로 점프, 원인 DOM 확인

---

## ⚡ 성능 임팩트

### Performance 녹화 자체의 비용

| 모드 | 오버헤드 | 비고 |
|------|----------|------|
| 기본 녹화 | 약 +10~15% CPU | 권장 |
| Screenshots ON | +20~30% | UI 변화 추적 시 |
| Memory ON | +30~50% | heap snapshot 동반 |
| JS Samples 최대 빈도 | +40% | 짧은 함수 식별엔 유용 |

→ **CPU throttling 4× slowdown** 옵션을 같이 켜면 저사양 디바이스 재현 가능. 단, 절대 시간 비교용이 아니라 *상대적 hotspot* 식별용으로만 사용.

### Before/After 수치 예시 (위 실험)

```
Before (offsetHeight 반복 읽기):
  - Frame duration: 247 ms
  - Layout events:  500 개
  - Long Task:      1 개 (247ms)

After (write-then-read 분리):
  for (...) { append + style.height; }   // 모두 쓰기
  requestAnimationFrame(() => list.offsetHeight); // 읽기는 다음 프레임
  - Frame duration: 18 ms
  - Layout events:  2 개
  - Long Task:      0 개
```

13배 단축 — 코드 알고리즘은 그대로, 단지 **언제 읽는가**만 바꿨다.

---

## 🤔 트레이드오프

✅ **장점**

- Chrome 내부 trace를 그대로 보여줘 가장 신뢰도 높음
- 색상 카테고리로 직관적 분류
- 자동 경고로 안티패턴 식별이 쉬움
- Network · Main · Frames · GPU 트랙 동시 정렬

❌ **단점**

- 녹화 자체가 측정값을 왜곡할 수 있음 (특히 짧은 task)
- 매우 짧은 함수(<1ms)는 샘플링 누락 가능
- Production 빌드의 minified 함수명은 가독성 떨어짐 (source map 필수)
- Cross-process 이벤트(GPU, Network service)의 시간축 동기화는 ±수ms 오차

❌ **함정**

- 색만 보고 단정 짓기 — 노랑이 길어도 진짜 범인이 Layout인 경우 잦음
- Self time과 Total time 혼동
- 1회 녹화로 결론 — 항상 3~5회 측정해 중앙값을 봐야 함

---

## 📌 핵심 정리

```
┌────────────────────────────────────────────────────┐
│  Performance 패널 = Chrome trace의 시각화          │
│                                                    │
│  색의 의미                                          │
│   🟡 Scripting   = JS 실행, V8, GC                 │
│   🟣 Rendering   = Style + Layout                  │
│   🟢 Painting    = Paint + Composite               │
│   🔵 Loading     = HTML/CSS/JS fetch + parse       │
│                                                    │
│  플레임 차트 좌표                                   │
│   가로 = 시간, 세로 = 호출 깊이                    │
│   아래로 갈수록 실제 실행 함수                     │
│                                                    │
│  진단 5단계                                         │
│   1. Frames에서 빨간 프레임 찾기                   │
│   2. 그 시간대의 가장 긴 색 막대 식별              │
│   3. 플레임 차트 깊이 따라 hotspot 추적            │
│   4. ▲ 경고 클릭 → 원인 분류                       │
│   5. Bottom-Up으로 self time 검증                  │
│                                                    │
│  교훈                                              │
│   "측정 없이 최적화 없다"                          │
│   "색만 보고 단정 짓지 말 것"                      │
└────────────────────────────────────────────────────┘
```

---

## 🤔 생각해볼 문제

**Q1.** 한 프레임이 80ms 걸렸고, 그 안에서 노랑 60ms, 보라 15ms, 초록 5ms 이다. 그런데 빨간 삼각형(▲) 으로 "Forced reflow" 경고가 보라 막대 시작 지점에 있다. 진짜 범인은 무엇이며, 왜 노랑이 더 긴가?

> 💡 **해설**
> 진짜 범인은 **노랑 안에서 발생한 강제 동기 레이아웃**이다. JS 코드가 `offsetTop` 같은 레이아웃 값을 읽는 순간 Blink가 pending layout invalidation을 처리하느라 layout을 동기적으로 실행한다. 이때 layout 시간은 부모 함수(Scripting)의 wall-clock에 포함된다. 즉, 노랑 60ms 중 상당 부분이 실제로는 layout 비용. ▲ 경고는 "여기서 동기 layout이 일어났다"는 표식이고, 보라 막대 15ms는 그 외 정상 layout이다. 해결은 read/write 분리 — JS 알고리즘 최적화가 아니다.

**Q2.** Bottom-Up 탭에서 `(anonymous)` 함수가 self time 1위로 나타났다. 어떻게 추적할 것인가?

> 💡 **해설**
> 첫째, source map이 적용됐는지 확인 — minified 빌드는 종종 함수명이 사라진다. 둘째, Bottom-Up 행을 펼쳐 호출 경로(caller chain)를 따라가면 어디서 부르는지 보인다. 셋째, 그 행을 우클릭 → "Reveal in Sources panel" 로 원본 위치로 점프 가능. 넷째, Performance 녹화 시 좌상단 "JavaScript samples" 설정을 끄지 말 것 — 끄면 익명 함수 추적이 더 어려워진다.

**Q3.** 측정을 했더니 매번 결과가 다르다 (어떨 땐 30ms, 어떨 땐 120ms). 어떻게 신뢰할 만한 측정을 할까?

> 💡 **해설**
> (1) 다른 탭/확장 닫기, 시크릿 모드로 측정. (2) 최소 5회 녹화해 중앙값(median) 사용. (3) CPU throttling을 고정값(예: 4×)으로 항상 같이 적용. (4) Production-like 환경(서비스 워커, gzip 등)에서 측정. (5) `performance.measure()` 로 코드 안에 명시적 마커를 박아두면 매번 같은 구간을 비교 가능. (6) 시스템 부하(다른 빌드 중인지 등)도 변수임을 인지.

---

<div align="center">

**[다음: Rendering 패널 — Paint Flashing / Layer Borders ➡️](./02-rendering-panel.md)**

</div>
