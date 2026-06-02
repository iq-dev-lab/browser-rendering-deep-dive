# Rendering 패널 — Paint Flashing / Layer Borders로 보이지 않는 것을 보이게 하기

---

## 🎯 핵심 질문

- **Paint Flashing**이 깜빡거리는 초록색은 정확히 무엇을 의미하는가?
- **Layer Borders**의 주황·노랑·빨강 테두리는 각각 어떤 레이어인가?
- **Frame Rendering Stats**의 FPS 그래프는 어떻게 읽어야 하는가?
- Performance 패널이 *사후 분석*이라면, Rendering 패널은 왜 *실시간 진단*에 강한가?
- "리페인트가 너무 잦다"는 직감을 어떻게 시각적으로 증명할 수 있나?

---

## 🔍 왜 이게 존재하는가

Performance 패널은 강력하지만 **녹화 → 정지 → 분석**이라는 비동기 흐름을 강제한다. 마우스를 움직이거나 스크롤하면서 **"바로 지금 무엇이 다시 칠해지고 있는가?"** 를 보려면 다른 도구가 필요하다.

브라우저는 화면을 작은 사각형 단위로 invalidate하고 페인트한다. 어떤 hover 효과가 의도와 다르게 전체 헤더를 다시 칠하고 있다면 — 코드만 봐서는 알 수 없다. **눈으로 깜빡임을 봐야** 한다.

마찬가지로 합성 레이어는 추상적 개념이다. `will-change: transform` 을 걸었는데 정말 레이어로 승격됐을까? `position: fixed` 요소는 자동으로 레이어가 되나? 이런 질문은 **Layer Borders**를 켜 색깔 테두리를 보는 순간 즉답된다.

Rendering 패널은 **실시간 시각 오버레이** 도구다. 페이지 위에 색을 입혀 "보이지 않는 렌더링 상태"를 보여주는 X-ray. Performance 패널이 *법의학 부검*이라면, Rendering 패널은 *수술 중 라이브 모니터*다.

---

## 😱 흔한 오해 또는 잘못된 사용

### Before: "transform 썼으니까 GPU 가속이겠지"

```css
/* 카드 hover 시 살짝 떠오르는 효과 */
.card {
  transition: transform 0.2s ease;
  /* will-change나 transform: translateZ(0) 없음 */
}
.card:hover {
  transform: translateY(-4px);
}
```

```js
// 페이지 곳곳에 이런 카드가 200개 있음
// "transform이니까 GPU 합성이라 60fps 보장된다" 라고 믿음
```

**무엇이 잘못됐나?**

1. `transform` 애니메이션이라고 해서 **반드시 합성 레이어로 승격되는 것은 아니다**. 브라우저는 활성 transition이 진행 중일 때만 일시적으로 레이어를 만든다. hover 시작 순간엔 새 레이어를 만드느라 **첫 프레임에서 paint가 발생**한다.
2. 카드 안에 `box-shadow`, `border-radius`가 있으면 합성 단계에서 비용이 더 든다. 그러나 코드만 봐서는 보이지 않는다.
3. Paint Flashing을 켜지 않으면, 실제로 어떤 영역이 매 hover마다 칠해지는지 모른다. 어쩌면 카드뿐 아니라 그 뒤의 배경 그라데이션도 같이 다시 칠해지고 있을 수 있다.

해결의 첫걸음은 **"내가 안다고 믿는 것을 의심하고, 도구로 확인하기"**.

---

## ✨ 올바른 이해와 패턴

### After: Paint Flashing + Layer Borders로 검증

```
┌──────────────────────────────────────────────────────────────┐
│  DevTools  Cmd+Shift+P  →  "Show Rendering"                  │
├──────────────────────────────────────────────────────────────┤
│  ☑ Paint flashing       │ 다시 칠해진 영역을 초록 사각형으로 │
│  ☑ Layer borders        │ 합성 레이어 테두리 색별로 표시     │
│  ☑ Frame rendering stats│ 우상단에 FPS / GPU memory HUD      │
│  ☐ Scrolling perf issues│ 스크롤 차단 영역 시각화            │
│  ☐ Highlight ad frames  │ 광고 iframe 강조                   │
│  ☐ Core Web Vitals      │ LCP/CLS/INP 오버레이               │
└──────────────────────────────────────────────────────────────┘
```

### Paint Flashing 색의 의미

- **초록색 깜빡임**: 해당 사각형이 **방금 다시 페인트됨**. 짧게 한 번 보이고 사라진다.
- **계속 초록**: 그 영역이 **계속 페인트되고 있음** = 매 프레임마다 다시 그려짐 = 강한 경고

### Layer Borders 색 코드

| 테두리 색 | 의미 |
|-----------|------|
| 🟠 주황색 | 합성 레이어 (composited layer) |
| 🟡 노랑 | 타일 (256×256 픽셀 단위로 분할된 raster 단위) |
| 🔵 파랑 격자 | 타일 격자선 |
| 🟢 초록 | 비디오 / 캔버스 같은 hardware-accelerated 콘텐츠 |
| 🟣 보라/자주 | 스크롤러 |

### 올바른 진단 흐름

```
1. Rendering 패널 열기 (Cmd+Shift+P → "Rendering")
2. Paint flashing 켜기
3. 의심되는 인터랙션 수행 (hover, scroll, click)
4. 깜빡임 영역이 의도한 곳인지 확인
5. 너무 넓거나 의외의 영역이면 → Layer borders 추가로 켬
6. 레이어 승격이 안 됐다면 → 코드에 will-change/transform 적용
7. 다시 측정 → 깜빡임이 사라졌는지 확인
```

---

## 🔬 내부 동작 원리

### Paint Flashing은 어떻게 그려지는가

```
┌─────────────────────────────────────────────────────┐
│  Blink: PaintLayer가 InvalidateRect를 호출          │
│         → dirty region 누적                         │
└──────────────────┬──────────────────────────────────┘
                   ▼
┌─────────────────────────────────────────────────────┐
│  Compositor: dirty region을 타일 단위로 raster      │
└──────────────────┬──────────────────────────────────┘
                   ▼
┌─────────────────────────────────────────────────────┐
│  DevTools overlay (별도 process):                   │
│    dirty rect 좌표를 받아 화면 위에 반투명 초록     │
│    사각형을 ~300ms간 페이드아웃하며 그림            │
└─────────────────────────────────────────────────────┘
```

핵심: Paint Flashing은 **합성 후 단계**에서 오버레이로 덧칠된다. 즉, 페이지 자체의 페인트 비용에는 거의 영향이 없다 (오버레이 자체의 그리기 비용만 추가).

### Layer Borders의 출처

레이어 정보는 Blink의 `PaintLayerCompositor` 가 유지하는 **GraphicsLayer tree** 에서 나온다. 각 GraphicsLayer는 다음 조건 중 하나로 만들어진다:

- `will-change: transform | opacity | filter`
- 활성 CSS transition/animation (transform/opacity)
- `transform: translateZ(0)` 등 3D 변환
- `position: fixed`, `position: sticky` (일부 조건)
- `<video>`, `<canvas>`, WebGL
- `overflow: hidden` + `border-radius` + 자식이 합성 레이어
- iframe, plugin

DevTools는 이 GraphicsLayer 경계를 받아 주황 테두리로 그린다. 노랑 사각형은 그 안의 **타일링 결과** — Chrome은 큰 레이어를 256×256(데스크탑) 또는 512×512 픽셀 타일로 쪼개 GPU 메모리에 업로드한다.

### Frame Rendering Stats의 데이터 소스

우상단 HUD는 다음을 표시:

```
┌───────────────────────────────┐
│ Frame Time: 12.3 ms / 16.67ms │  ← compositor frame interval
│ FPS:        60                │  ← 직전 1초 평균
│ GPU memory: 142 MB / 256 MB   │  ← 타일/텍스처 합계
└───────────────────────────────┘
```

Compositor가 각 프레임의 `BeginFrame → SwapBuffers` 시간을 측정해 보고하고, GPU process가 텍스처 메모리 통계를 보내준다.

---

## 💻 실험으로 확인하기

### 실험 1: 의외의 페인트 영역 발견하기

```html
<style>
  .header { 
    position: fixed; top: 0; width: 100%; height: 60px;
    background: linear-gradient(to right, #4a90e2, #50e3c2);
  }
  .clock { position: absolute; right: 20px; top: 20px; }
</style>
<div class="header">
  <div class="clock" id="clock"></div>
</div>
<script>
setInterval(() => {
  document.getElementById('clock').textContent = new Date().toLocaleTimeString();
}, 1000);
</script>
```

**Rendering 패널 → Paint flashing 켬**

```
의도: 시계 텍스트만 매초 다시 칠해짐
실제: ▼

┌──────────────────────────────────────────────┐
│ █████ ← 헤더 전체가 매초 초록 깜빡임!         │
│                                              │
│                          [12:34:56 ←작은 부분│
│                                  만 바뀜)    │
└──────────────────────────────────────────────┘
```

원인: `header`가 합성 레이어가 아니라서, 시계 텍스트의 invalidate가 부모 paint layer 전체를 더럽힘.

**개선**: `.clock { will-change: contents; }` 또는 `.header { transform: translateZ(0); }` → 다시 측정 → 시계 영역만 깜빡임.

### 실험 2: Layer Borders로 합성 여부 확인

```
Before:
┌─────────────────────────────┐
│  (테두리 없음)               │  ← 합성 안 됨, 부모와 같이 페인트
│   .card                      │
└─────────────────────────────┘

After (will-change: transform 추가):
┏━━━━━━━━━━━━━━━━━━━━━━━━━━━┓   ← 주황 테두리
┃ ┌─┬─┬─┬─┐                  ┃   ← 노랑 타일 분할
┃ ├─┼─┼─┼─┤                  ┃
┃  .card (own layer)         ┃
┗━━━━━━━━━━━━━━━━━━━━━━━━━━━┛
```

### 실험 3: Frame Rendering Stats로 스크롤 jank 잡기

1. Rendering 패널 → Frame rendering stats 켬
2. 페이지 빠르게 스크롤
3. 우상단 HUD의 FPS가 60에서 30 이하로 떨어지는 순간 포착
4. 그때 어떤 영역이 깜빡이는지 Paint flashing으로 동시 관찰

---

## ⚡ 성능 임팩트

### 오버레이 자체의 비용

| 오버레이 | 추가 비용 | 비고 |
|----------|----------|------|
| Paint flashing | +1~3% paint time | 거의 무시 가능 |
| Layer borders | +0.5% | 정적 테두리 |
| Frame rendering stats | +2% | HUD 업데이트 |
| Scrolling perf issues | +1% | 스크롤 이벤트 핸들러 분석 |
| Core Web Vitals overlay | +3~5% | LCP candidate 추적 |

### 실제 개선 사례 수치

위 실험 1의 시계 헤더:

```
Before (헤더 전체 페인트):
  - Paint area per second:  1280 × 60 = 76,800 px²
  - Paint duration:         ~3.8 ms/frame
  - GPU upload:             큰 텍스처 매초 갱신

After (시계만 레이어로):
  - Paint area per second:  120 × 30 = 3,600 px²
  - Paint duration:         ~0.4 ms/frame
  - GPU upload:             작은 타일만 갱신
  → Paint 비용 약 9.5배 감소
```

---

## 🤔 트레이드오프

✅ **장점**

- 실시간 시각 피드백 — 코드 수정 → 즉시 검증 사이클이 빠름
- 비전문가도 "깜빡임 = 페인트" 라는 직관적 이해 가능
- Performance 녹화 없이 가벼움
- 합성 레이어 여부를 색으로 즉답

❌ **단점**

- 정량적 측정값(ms, %) 제공 안 함 — Performance 패널과 병행 필요
- 모바일 디바이스에서는 remote debugging 통해서만 사용 가능
- Paint flashing이 너무 짧게 깜빡여 빠른 변화 놓치기 쉬움 (HEIC 화면 녹화 권장)

❌ **함정**

- Layer borders를 켜둔 채로 측정하면 *실제 사용자가 보지 못하는 오버레이*가 화면 캡처에 섞임
- "주황 테두리 = 무조건 좋다"는 오해 — 레이어가 많을수록 GPU 메모리 압박
- 너무 자주 깜빡인다고 무조건 나쁜 것은 아님 (비디오 영역은 매 프레임 페인트가 정상)

---

## 📌 핵심 정리

```
┌────────────────────────────────────────────────────┐
│  Rendering 패널 = 실시간 시각 오버레이              │
│                                                    │
│  Paint flashing                                    │
│   초록 깜빡임 = 그 영역이 방금 다시 페인트됨        │
│   계속 초록 = 매 프레임 다시 그려짐 (경고)          │
│                                                    │
│  Layer borders                                     │
│   🟠 주황 테두리 = 합성 레이어                     │
│   🟡 노랑 격자  = 타일 (raster 단위)               │
│   🟢 초록       = 비디오 / canvas / WebGL          │
│                                                    │
│  Frame rendering stats                             │
│   우상단 HUD = FPS, frame time, GPU memory         │
│                                                    │
│  사용 시점                                         │
│   Performance = 부검 (녹화 후 분석)                │
│   Rendering   = 라이브 모니터 (조작 중 관찰)       │
│                                                    │
│  핵심 메시지                                       │
│   "보이지 않는 페인트와 레이어를 눈으로 보라"      │
└────────────────────────────────────────────────────┘
```

---

## 🤔 생각해볼 문제

**Q1.** Paint flashing을 켰더니 페이지 전체가 매초 초록색이 된다. 그런데 보이는 변화는 시계 한 곳뿐. 무엇이 일어나고 있고, 어떻게 고치나?

> 💡 **해설**
> 시계 요소가 자기 자신의 합성 레이어가 아니라, 부모(또는 조부모)의 paint layer에 속해 있다는 뜻이다. 시계 텍스트 invalidation이 paint layer 경계까지 확장돼 큰 영역이 다시 페인트된다. 해결: 시계 요소에 `transform: translateZ(0)` 또는 `will-change: transform/contents` 를 적용해 자기 레이어로 분리. 다시 측정하면 시계 주변 작은 사각형만 깜빡인다. 단, 모든 작은 요소를 레이어로 만들면 GPU 메모리가 폭발하므로 *자주 바뀌는 것만* 승격.

**Q2.** Layer borders에 노랑 격자가 매우 촘촘하게 나타난다. 무엇을 의미하나?

> 💡 **해설**
> 그 합성 레이어가 매우 크다는 뜻 — Chrome이 256×256(또는 512×512) 픽셀 타일로 잘게 쪼개 GPU에 올리고 있다. 타일 하나하나가 노란 사각형이다. 큰 레이어일수록 raster · upload 비용이 커지고 GPU 메모리도 많이 점유. 만약 그 레이어가 화면 밖까지 뻗어 있다면 (예: 매우 긴 스크롤 영역을 통째로 will-change 처리) → 화면 안에 보이는 부분만 레이어가 되도록 분리해야 한다.

**Q3.** Frame rendering stats에서 FPS는 60으로 안정적인데, 사용자는 "끊겨 보인다"고 한다. Rendering 패널 외에 무엇을 더 봐야 하나?

> 💡 **해설**
> FPS 평균이 60이라도 **frame time 분산**이 크면 사람 눈에는 끊겨 보인다 (예: 8ms, 25ms, 8ms, 25ms 가 반복되면 평균은 60에 가깝지만 jank). Performance 패널로 녹화해 Frames 트랙의 **개별 프레임 길이**를 확인해야 한다. 또 INP(Interaction to Next Paint) 같은 응답성 지표는 FPS와 별개로 측정 — 인터랙션 후 첫 paint까지의 latency가 길면 fps와 무관하게 답답하게 느껴진다. (다음 문서 Core Web Vitals 참조)

---

<div align="center">

**[⬅️ 이전: DevTools Performance 패널](./01-devtools-performance-panel.md)** | **[다음: Core Web Vitals 연결 — LCP / CLS / INP ➡️](./03-core-web-vitals-mapping.md)**

</div>
