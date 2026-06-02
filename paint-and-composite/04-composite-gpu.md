# 합성(Composite) — GPU에서 레이어 합치기

---

## 🎯 핵심 질문

- "합성(Compositing)"은 정확히 어떤 일을 하는가? Skia? OpenGL? 어떤 명령이 GPU로 가는가?
- 컴포지터 스레드는 메인 스레드와 어떻게 분리되어 있고, 무엇을 독자적으로 할 수 있는가?
- 왜 스크롤이 메인 스레드 없이도 부드러운가? "Threaded scrolling"의 실체는 무엇인가?
- 합성 단계의 비용은 어디서 오는가? (텍스처 업로드? GPU draw call? 셰이더?)
- "메인 스레드 없이 동작하는 애니메이션"의 정확한 목록과 깨지는 조건은?

---

## 🔍 왜 이게 존재하는가

여기까지의 파이프라인을 정리해보자.

```
JS → Style → Layout → Paint(Display List) → Rasterize(텍스처) → ??? → 화면
```

마지막 단계가 **합성(Composite)**. 여러 개의 GPU 텍스처(합성 레이어)를 받아서, 각각의 transform 행렬, 클립, opacity, blend mode를 적용해 **하나의 프레임 버퍼**에 그려넣는 단계다. 이 결과가 디스플레이로 출력된다.

이 단계를 별도 스레드(컴포지터 스레드)에서 돌리는 이유:

1. **메인 스레드 보호.** JS가 무거운 계산으로 메인 스레드를 점유해도, 컴포지터는 이미 가지고 있는 텍스처들을 새 transform 행렬로 다시 합성해 새 프레임을 만들 수 있다. → 스크롤이 끊기지 않음.

2. **합성 비용이 작다.** 텍스처는 이미 GPU 메모리에 있고, GPU가 잘하는 일(쿼드를 행렬 변환해 그리기)이므로 매 프레임 1~3ms면 충분.

3. **입력 응답성.** 사용자 입력(터치, 스크롤 휠)을 컴포지터가 직접 받아 즉시 transform을 갱신해 응답. 메인 스레드를 거치지 않으니 지연이 짧다.

이 분리가 "메인 스레드 없이 부드러운 60fps 스크롤"의 핵심이자, "transform/opacity는 거의 공짜"라는 다음 문서의 결론으로 이어진다.

---

## 😱 흔한 오해 또는 잘못된 사용

**오해 1: "스크롤은 항상 메인 스레드 없이 동작한다"**

```html
<!-- ❌ 스크롤이 메인 스레드를 타게 만드는 패턴들 -->
<body onscroll="updateThings()">
<div onwheel="customScroll(event)">
```

`onscroll`은 비교적 가볍지만, `wheel`/`touchstart`/`touchmove` 핸들러가 있고 그게 **passive: false**거나 `preventDefault()`를 호출할 가능성이 있으면, 컴포지터는 메인 스레드의 결정을 기다려야 한다. → "non-fast scrollable region"이 생기고 스크롤이 메인 스레드에 묶임.

**오해 2: "Composite 단계는 항상 1ms 미만이다"**

레이어가 수백 개 있거나, 큰 영역의 backdrop-filter / mix-blend-mode가 걸려있거나, GPU 메모리가 부족해서 텍스처를 매 프레임 다시 업로드해야 한다면 합성만으로 5~15ms 걸린다. 합성이 항상 싼 건 아니다 — **합성이 싸지려면 레이어 수와 효과를 통제해야** 한다.

**오해 3: "GPU 가속이면 다 빠르다"**

GPU 가속은 무한한 마법이 아니다. fill rate(픽셀 채우기 속도)는 모바일 GPU에서 제한적이고, 반투명 픽셀이 여러 레이어에 걸쳐 누적되면 overdraw로 fill rate를 빠르게 소모한다. 4K 디스플레이의 전체 화면을 4개 레이어로 4번 그리면 33M pixel × 4 = 132M pixel/frame, 60fps 기준 8G pixel/s — 중급 모바일 GPU의 한계에 가깝다.

---

## ✨ 올바른 이해와 패턴

```
[Composite 단계의 일]

  입력: cc::LayerTree (각 레이어 = GPU 텍스처 + 속성)
  ┌──────────────┐
  │ Layer A      │ transform=T_A, opacity=0.8, clip=...
  └──────────────┘
  ┌──────────────┐
  │ Layer B      │ transform=T_B, opacity=1.0
  └──────────────┘
        │
        ▼ GPU 컴포지터(Viz Compositor + Skia/GL)
  각 레이어를 사각형(쿼드)으로 GPU에 그리고
  버텍스 셰이더에서 transform 적용
  프래그먼트 셰이더에서 opacity/blend 적용
        │
        ▼
  Frame Buffer
        │
        ▼
  디스플레이 (V-Sync에 맞춰 swap)
```

**메인 스레드 없이 가능한 작업** (컴포지터 스레드 단독):

```
✅ 스크롤 (passive 핸들러만 있을 때)
✅ transform 애니메이션 (translate/rotate/scale/translate3d)
✅ opacity 애니메이션
✅ filter 애니메이션 (일부 — blur 등은 셰이더로)
✅ CSS Transitions/Animations 위 속성들
✅ Web Animations API의 위 속성들
✅ 핀치 줌 (page scale)
```

**메인 스레드를 깨우는 작업**:

```
❌ top, left, width, height, margin, padding 변경 (Layout)
❌ background-color, color, box-shadow 변경 (Paint)
❌ scroll 이벤트 리스너 (의도된 호출이지만 메인 스레드에 통지)
❌ requestAnimationFrame 콜백 안의 모든 작업
❌ wheel/touch passive: false 핸들러
```

**좋은 패턴**:

```js
// ✅ passive 핸들러로 컴포지터가 즉시 스크롤
window.addEventListener('touchstart', handler, { passive: true });
window.addEventListener('wheel', handler, { passive: true });

// ✅ 합성 친화 애니메이션
element.animate(
  [{ transform: 'translateX(0)' }, { transform: 'translateX(300px)' }],
  { duration: 300, easing: 'ease-out' }
);

// ❌ 매 스크롤마다 메인 스레드 깨우기
window.addEventListener('scroll', () => { doExpensiveThing(); });
// → throttle, rAF로 묶거나 IntersectionObserver로 대체
```

---

## 🔬 내부 동작 원리

Chromium의 합성 아키텍처는 멀티프로세스다.

```
[Renderer Process]                  [GPU Process]
┌───────────────────┐               ┌─────────────────┐
│  Main Thread      │               │  Viz Compositor │
│   ├─ Blink        │               │   ├─ Display    │
│   ├─ V8           │               │   │   Compositor│
│   └─ ...          │               │   ├─ Skia/Dawn  │
│                   │ ─ Commit ───► │   └─ GL/Metal/  │
│  Compositor       │               │       Vulkan    │
│  Thread           │               │                 │
│   ├─ cc::LayerTreeHostImpl        │  SharedImage    │
│   ├─ Input handling               │  (텍스처)        │
│   └─ Property updates             │                 │
└───────────────────┘               └─────────────────┘
        │                                    ▲
        └─ IPC (Mojo) ──────────────────────┘
```

**용어 정리**:

- **Main thread**: JS, Style, Layout, Paint(Display List 기록), Commit 트리거.
- **Compositor thread** (in renderer): 입력 받기, transform/opacity 보간, cc::LayerTreeHostImpl 관리, 래스터 스케줄링.
- **Raster workers**: 컴포지터 스레드가 띄우는 워커들. Display List → 비트맵.
- **GPU process / Viz**: 모든 렌더러의 합성 결과를 모아 최종 프레임 버퍼에 합성, V-Sync에 맞춰 디스플레이로 swap.

**한 프레임이 만들어지는 흐름**:

```
0. V-Sync 신호 도착 (보통 16.67ms 주기)
1. Compositor 스레드가 BeginFrame 받음
2. 입력 처리 (스크롤 델타, 터치 이벤트 등)
3. Active tree(현재 사용 중인 레이어 트리) 위에 input 적용
   → transform/opacity만 바뀐 경우 여기서 끝낼 수 있음
4. 필요하면 메인 스레드에 BeginMainFrame 요청
   ├─ JS rAF 콜백
   ├─ Style/Layout/Paint
   └─ Commit (Display List 전달)
5. Raster 워커가 새 타일 래스터
6. Compositor가 새 프레임의 DrawQuad 리스트 만들어 Viz로 submit
7. Viz가 GPU에 명령 → SwapBuffers
8. 디스플레이가 새 프레임 표시
```

**핵심 통찰**: 3단계에서 끝낼 수 있으면 4~6은 스킵되고, 메인 스레드가 점유 중이어도 60fps 유지된다. 이게 "메인 스레드 없이 동작"의 실체.

---

## 💻 실험으로 확인하기

**1) Compositor-only animation 확인**

DevTools → Performance → 녹화 시작 → 애니메이션 실행 → 정지.
- Main 트랙이 비어있고 Compositor 트랙만 활동이 있으면 → 메인 스레드 없이 합성만으로 진행됨
- Main 트랙에 Layout/Paint가 매 프레임 보이면 → 합성 친화가 아님

**2) Rendering 패널에서 scroll 영역 시각화**

DevTools → `Cmd+Shift+P` → "Show scroll performance issues". 화면에 "Repaints on scroll", "Touch-action region", "Wheel event listener" 영역이 색으로 표시된다.

**3) 인위적으로 메인 스레드 점유 후 스크롤**

```js
// 메인 스레드를 5초간 점유
const start = performance.now();
while (performance.now() - start < 5000) {}
```

이걸 실행한 직후 스크롤해보면:
- 합성 친화 페이지: 부드럽게 계속 스크롤됨 (단, JS rAF는 멈춤)
- non-fast scroll 영역: 스크롤이 통째로 멈춤

**4) GPU 합성 비용 측정**

```js
// long composite 감지
const observer = new PerformanceObserver((list) => {
  list.getEntries().forEach((entry) => {
    if (entry.entryType === 'frame' && entry.duration > 16.67) {
      console.warn('Slow frame:', entry);
    }
  });
});
observer.observe({ type: 'frame' });
```

또는 Performance 탭의 Frames 트랙에서 빨간 막대(과한 프레임)를 클릭하면 어디서 시간이 갔는지 분해된다.

---

## ⚡ 성능 임팩트

| 시나리오 | 메인 스레드 | 컴포지터 | 총 프레임 시간 |
|---|---|---|---|
| 정적 페이지 스크롤 | 0 ms | 1.5 ms | 1.5 ms |
| transform 애니메이션 1개 | 0 ms | 2 ms | 2 ms |
| top 애니메이션 1개 | 8 ms (Layout+Paint) | 2 ms | 10 ms |
| `scroll` 리스너 무거운 작업 | 12 ms | 2 ms | 14 ms |
| backdrop-filter 풀스크린 | 0 ms | 8~12 ms | 12 ms |
| 합성 레이어 500개 | 0 ms | 10~15 ms | 15 ms |

60fps 예산은 16.67ms. 메인 스레드 없이 합성만 도는 케이스가 가장 안전하고, 효과 추가는 fill rate를 갉아먹는다는 점에 유의.

**fill rate**가 부족할 때의 증상: 큰 backdrop-blur나 mix-blend-mode를 넣었을 때 60fps가 30fps로 떨어지는데 메인 스레드는 한가한 경우. 모바일 GPU는 데스크톱의 10~30% 수준이라 더 민감하다.

---

## 🤔 트레이드오프

**컴포지터 스레드 분리**
- ✅ 메인 스레드 점유와 무관하게 스크롤·합성 애니메이션 부드러움
- ✅ 입력 응답성 향상 (input → composite 직결)
- ❌ 메인 스레드의 최신 상태와 컴포지터의 상태가 잠시 다를 수 있음(staleness)
- ❌ 컴포지터에서 보이는 게 메인의 DOM과 미세하게 어긋날 수 있음(드물게 hit-test 부정확)

**메인 스레드 없이 동작하는 애니메이션**
- ✅ JS가 막혀도 진행
- ❌ 애니메이션 중간에 JS로 값을 정확히 알기 어려움 (`getComputedStyle`은 비싼 동기 호출)
- ❌ 합성 가능한 속성으로 제한 — transform/opacity/filter 위주

**non-fast scrollable region**
- ❌ touch/wheel passive: false 핸들러 하나로 스크롤이 메인 스레드에 묶임
- ✅ passive: true 명시 또는 핸들러 제거로 회피 가능
- ⚠️ 일부 라이브러리(특히 캐러셀, 차트)는 기본적으로 active 핸들러 — 점검 필요

---

## 📌 핵심 정리

```
[Composite의 본질]

  합성 = 여러 GPU 텍스처(레이어)를 transform/opacity/clip 적용해
         하나의 프레임 버퍼에 그려넣기

  실행 주체: Compositor 스레드 + GPU 프로세스(Viz)

  메인 스레드 없이 가능한 일:
    • 스크롤 (passive 핸들러만)
    • transform / opacity / filter 애니메이션
    • 핀치 줌

  메인 스레드를 깨우는 일:
    • Layout/Paint를 일으키는 속성 변경
    • passive: false 입력 핸들러
    • requestAnimationFrame 콜백

  비싼 합성을 만드는 것:
    • 레이어 수 폭발
    • backdrop-filter, mix-blend-mode (fill rate 소모)
    • overdraw (반투명 레이어 누적)
    • 텍스처 evict 후 재업로드

  관찰:
    DevTools Performance > Main vs Compositor 트랙
    Rendering > Show scroll performance issues
    Rendering > Frame Rendering Stats

  핵심:
    "메인 스레드와 컴포지터 스레드의 분리가
     '부드러운 60fps'의 절반 이상을 책임진다"
```

---

## 🤔 생각해볼 문제

**Q1.** 모달이 열릴 때 배경에 `backdrop-filter: blur(20px)`를 줬더니, 모달이 열린 동안 페이지 스크롤이 느려졌다. 메인 스레드는 한가하다. 무엇이 병목이고 어떻게 풀까?

> 💡 **해설**
> backdrop-filter는 합성 단계에서 GPU 셰이더로 처리되지만, 매 프레임 큰 영역의 픽셀을 읽어와 블러를 계산하는 비용이 크다(fill rate × shader 비용). 메인 스레드는 한가해도 GPU 컴포지터가 매 프레임 8~15ms 쓰면 60fps가 깨진다. 해법: (a) blur 반경을 줄이거나, (b) backdrop-filter 대신 모달 뒤에 미리 블러된 정적 이미지를 깔거나, (c) 블러 영역 크기를 모달 주변으로 한정(`contain: paint`로 영역 제한), (d) 저성능 디바이스에선 `@media (prefers-reduced-motion)` 또는 디바이스 감지로 비활성화.

**Q2.** 스크롤이 일부 영역에서만 끊긴다. DevTools Rendering의 "Show scroll performance issues"를 켜보니 그 영역에 "Wheel event listener" 마커가 보인다. 어디를 고쳐야 할까?

> 💡 **해설**
> 그 영역(또는 상위 요소)에 `wheel` 또는 `mousewheel` 이벤트 리스너가 등록되어 있는데 passive 옵션이 명시되지 않아 기본값(false)로 처리됐을 가능성이 크다. 컴포지터는 메인 스레드가 `preventDefault()`를 호출할지 모르니 기다린다. 해법: `addEventListener('wheel', handler, { passive: true })` 명시. 만약 정말 preventDefault가 필요한 경우(예: 커스텀 스크롤 휠 동작)라면 그 부분만 좁게 처리하고 나머지는 passive 처리. 라이브러리가 원인이면 그 라이브러리의 옵션 또는 패치 필요. 또 `touch-action: none` 같은 CSS도 비슷한 영역을 만들 수 있으니 함께 점검.

**Q3.** "메인 스레드 없이 동작"이라는데, JS의 `requestAnimationFrame` 안에서 `element.style.transform = ...`을 매 프레임 갱신하면 메인 스레드 위인가 아래인가?

> 💡 **해설**
> 그 갱신 자체는 메인 스레드 위다. rAF 콜백이 메인 스레드에서 실행되고, 거기서 스타일 값을 바꾸므로. 따라서 메인 스레드가 막히면 그 애니메이션은 멈춘다. "메인 스레드 없이 동작"하는 진짜 케이스는 (a) CSS `@keyframes` / `transition`으로 선언한 합성 친화 속성 애니메이션, (b) Web Animations API(`element.animate(...)`)로 등록한 합성 친화 속성 애니메이션. 이 둘은 등록 후 컴포지터가 보간을 맡으므로 메인 스레드와 독립적이다. JS에서 매 프레임 값을 갱신해야 한다면 메인 스레드 의존이 생긴다.

---

<div align="center">

**[⬅️ 이전: 래스터화 — Rasterization](./03-rasterization.md)** | **[다음: transform / opacity가 싼 이유 ➡️](./05-transform-opacity-cheap.md)**

</div>
