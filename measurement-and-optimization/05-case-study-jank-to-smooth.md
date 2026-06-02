# 케이스 스터디 — 끊기는 애니메이션을 60fps로 되살리기

---

## 🎯 핵심 질문

- 실제 jank가 보이는 코드에서 **첫 번째 측정 도구**로 무엇을 선택할 것인가?
- 진단 결과를 바탕으로 **레이어 승격, 속성 교체, 로직 분리** 중 어떤 해결책을 고를 것인가?
- 개선 후 정말로 60fps가 되었는지 **수치로 검증**하는 방법은?
- 한 번의 최적화로 다른 부분에 **regression**이 생기지 않았는지 어떻게 확인하나?
- 이 챕터 전체(Performance, Rendering, CWV, Perfetto)를 어떻게 한 흐름으로 엮을 것인가?

---

## 🔍 왜 이게 존재하는가

지금까지 우리는 도구를 하나씩 배웠다 — DevTools Performance, Rendering 패널, Core Web Vitals, Perfetto. 그러나 실제 현장에서 jank를 만나면 도구는 따로 쓰이지 않는다. **하나의 사건을 여러 도구로 다각 진단**하고, 가설을 세우고, 수정하고, 다시 측정한다.

이 케이스 스터디는 가상의 시나리오를 따라간다 — **"카드 목록 페이지에서 스크롤할 때 끊기고, hover 효과가 답답하다"**. 디자이너가 보고를 올렸고, 개발자는 "그냥 transform 썼는데 왜?"라고 답답하다.

이 한 사건을 통해 챕터 3(파이프라인 단계), 챕터 4(Layout/Paint/Composite), 챕터 5(60fps 예산과 JS 경쟁), 그리고 챕터 7의 모든 측정 도구가 **하나의 실전 흐름**으로 합쳐진다. 측정 없이 최적화 없다 — 이 챕터의 빅 메시지가 마지막 한 페이지에 응축된다.

---

## 😱 흔한 오해 또는 잘못된 사용

### 사건 발단 (Before)

```html
<style>
  .grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 16px;
  }
  .card {
    background: white;
    border-radius: 12px;
    box-shadow: 0 2px 8px rgba(0,0,0,0.1);
    padding: 16px;
    transition: top 0.2s ease, box-shadow 0.2s ease;
    position: relative;
    top: 0;
  }
  .card:hover {
    top: -4px;
    box-shadow: 0 8px 24px rgba(0,0,0,0.15);
  }
  .card img {
    width: 100%;
    border-radius: 8px;
  }
</style>

<div class="grid" id="grid"></div>

<script>
// 300개 카드 동적 생성
const grid = document.getElementById('grid');
for (let i = 0; i < 300; i++) {
  const card = document.createElement('div');
  card.className = 'card';
  card.innerHTML = `
    <img src="https://picsum.photos/seed/${i}/400/200" />
    <h3>Card ${i}</h3>
    <p>Some description text...</p>
  `;
  grid.appendChild(card);
}

// 스크롤 시 헤더에 그림자
window.addEventListener('scroll', () => {
  const header = document.querySelector('header');
  const scrollY = window.scrollY;
  if (scrollY > 50) {
    header.classList.add('scrolled');
  } else {
    header.classList.remove('scrolled');
  }
  // 각 카드의 viewport 위치도 계산
  document.querySelectorAll('.card').forEach(card => {
    const rect = card.getBoundingClientRect();
    card.dataset.visible = rect.top < window.innerHeight;
  });
});
</script>
```

**개발자가 보는 증상**

- 스크롤이 60fps에서 25-35fps로 뚝뚝 떨어짐
- hover하면 카드가 살짝 떠오르긴 하는데 부드럽지 않음
- 노트북 팬이 돈다

**개발자의 첫 반응**

> "transform 안 썼나? 아 `top` 썼네. transform으로 바꿔야겠다."

이 직감은 맞지만 *불완전*하다. 진짜 원인은 여러 겹이고, 한 가지만 고쳐서는 60fps에 도달하지 못한다. 측정 없이 추측만 하면 절반만 개선되고 만족한다 — 챕터 7의 핵심 경고가 여기서 작동한다.

---

## ✨ 올바른 이해와 패턴

### After: 진단 → 가설 → 수정 → 재측정 사이클

```
┌─────────────────────────────────────────────────────────────┐
│  ROUND 1: 큰 그림 파악                                       │
│   도구: DevTools Performance (Cmd+Shift+I → Performance)    │
│   목표: 어느 단계(JS/Layout/Paint/Composite)가 큰가          │
├─────────────────────────────────────────────────────────────┤
│  ROUND 2: 가설 검증                                         │
│   도구: Rendering 패널 (Paint Flashing + Layer Borders)     │
│   목표: 페인트 영역, 합성 레이어 상태 시각 확인              │
├─────────────────────────────────────────────────────────────┤
│  ROUND 3: 깊은 추적                                         │
│   도구: Perfetto (필요 시)                                  │
│   목표: GPU/Compositor 단계까지 정밀 측정                    │
├─────────────────────────────────────────────────────────────┤
│  ROUND 4: 수정 후 검증                                      │
│   도구: Performance + web-vitals.js                         │
│   목표: 정량 비교, regression 체크                          │
└─────────────────────────────────────────────────────────────┘
```

---

## 🔬 내부 동작 원리 — 진단 스토리텔링

### Round 1. DevTools Performance 녹화

5초간 스크롤 → Stop. 다음과 같이 보임:

```
Frames  ┃ ██▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓██
        ┃   ^ 36ms ^ 42ms ^ 38ms ... 거의 모든 프레임 빨강
────────────────────────────────────────────────────────
Main    ┃ ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
        ┃ [scroll event] ▲ Long Task
        ┃   [Function Call: scroll handler]
        ┃     [for loop: 300 cards]
        ┃       [getBoundingClientRect] ← ▲▲▲ Forced reflow ×300
        ┃     [classList.add 'scrolled']
        ┃ [Style/Layout (purple) ━━━━━━]
        ┃ [Update Layer Tree (purple) ━━]
        ┃ [Paint (green) ━━━━━━━━━━━━━━━━━━━━━━━]
────────────────────────────────────────────────────────
Summary │ Scripting 28% │ Rendering 47% │ Painting 22%
```

**해석**

- 보라(Rendering)가 47%로 가장 큼 → Style/Layout 비용 큼
- 노랑(Scripting) 안에 ▲ Forced reflow가 300개 → `getBoundingClientRect()` 가 매 스크롤마다 모든 카드에 호출되며 sync layout 유발
- 초록(Painting) 22% → 페인트 비용도 적지 않음

### Round 2. Rendering 패널로 시각 확인

Paint flashing ON:

```
스크롤하면...
┌──────────────────────────────────────────┐
│ ░░░░ Header 전체 매번 깜빡 (scrolled    │
│ ░░░░ 클래스 변경으로 box-shadow 추가)   │
├──────────────────────────────────────────┤
│ ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░ │
│ ░ Card grid 전체 영역도 거의 매 프레임 ░ │ ← 큰 문제
│ ░ 깜빡임 (이미지 + box-shadow 재페인트) ░│
│ ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░ │
└──────────────────────────────────────────┘
```

Layer borders ON:

```
주황 테두리:
 - body 1개 (root layer)
 - (카드들은 자체 레이어 없음!)
 - hover 중인 카드만 일시적 주황
```

**해석**

- 헤더가 자체 레이어가 아니라 매번 페인트됨
- 카드들도 합성 레이어가 아니라 hover 시 root layer 일부가 다시 페인트됨
- hover 시 일시 레이어 생성/삭제 = 첫 프레임에 layer creation cost

### Round 3. Perfetto로 GPU 단계 확인 (선택적)

```sql
-- Perfetto SQL
SELECT AVG(dur)/1000000.0 AS avg_ms, MAX(dur)/1000000.0 AS max_ms
FROM slice WHERE name = 'Paint';
```

```
avg_ms: 14.2   max_ms: 38.7
```

→ Paint 평균 14ms (전체 frame budget 16.67ms의 85%!) — paint 단계만으로도 거의 예산을 다 씀.

```sql
SELECT name, COUNT(*) AS n FROM slice 
WHERE thread_name = 'CrRendererMain' 
  AND name IN ('Layout','Paint','UpdateLayerTree')
GROUP BY name;
```

```
Layout            156
Paint             142
UpdateLayerTree    12
```

5초간 Layout이 156번 = 거의 매 프레임 + 강제 동기 호출.

### 진단 요약

| 문제 | 원인 | 측정 근거 |
|------|------|-----------|
| Scroll handler에서 layout thrash | `getBoundingClientRect()` 반복 호출 | Performance ▲ Forced reflow ×300 |
| Header 매번 페인트 | 자체 레이어 없음 + box-shadow 변경 | Rendering: 깜빡임, Layer borders 없음 |
| 카드 hover 첫 프레임 jank | `top` 속성 → layout 유발 | Performance: hover 후 첫 frame paint 큼 |
| 카드 grid 전체 페인트 | hover 카드가 root layer에 속해 인근 모두 invalidate | Rendering: 큰 영역 깜빡임 |
| Paint 자체가 무거움 | 큰 이미지 + box-shadow + border-radius | Perfetto: Paint avg 14ms |

---

## 💻 실험으로 확인하기 — 단계별 수정

### Fix 1. 스크롤 핸들러 — Layout thrash 제거

```js
// AFTER
let ticking = false;
let cachedViewportHeight = window.innerHeight;
window.addEventListener('resize', () => {
  cachedViewportHeight = window.innerHeight;
});

window.addEventListener('scroll', () => {
  if (ticking) return;
  ticking = true;
  requestAnimationFrame(() => {
    const scrollY = window.scrollY;
    const header = document.querySelector('header');
    header.classList.toggle('scrolled', scrollY > 50);
    // 카드 visibility는 IntersectionObserver로 이미 처리됨
    ticking = false;
  });
}, { passive: true });

// 카드 visibility: scroll handler 대신
const io = new IntersectionObserver((entries) => {
  for (const entry of entries) {
    entry.target.dataset.visible = entry.isIntersecting;
  }
});
document.querySelectorAll('.card').forEach(c => io.observe(c));
```

**왜:**
- `requestAnimationFrame` throttling — 스크롤이 빨라도 프레임당 1회만
- `getBoundingClientRect` 제거 → IntersectionObserver로 위임 (브라우저가 compositor thread에서 처리)
- `{ passive: true }` — scroll을 메인 스레드에서 차단하지 않음

### Fix 2. Hover — top 대신 transform

```css
.card {
  /* top 제거 */
  transition: transform 0.2s ease, box-shadow 0.2s ease;
  /* 미리 레이어 승격 힌트 */
  will-change: transform;
}
.card:hover {
  transform: translateY(-4px);  /* layout 안 일으킴 */
  box-shadow: 0 8px 24px rgba(0,0,0,0.15);
}
```

**왜:**
- `transform: translateY` 는 composite-only — Layout과 Paint 건너뜀
- `will-change: transform` 으로 미리 레이어 생성 → hover 첫 프레임 jank 제거

### Fix 3. Header — 자체 레이어

```css
header {
  position: fixed;
  /* 자체 레이어로 분리 */
  will-change: transform;
  /* 또는 transform: translateZ(0); */
}
header.scrolled {
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
}
```

**왜:**
- 헤더가 자기 합성 레이어가 되어, 클래스 변경 시 자기 영역만 페인트
- 다른 콘텐츠 페인트 영역에 안 섞임

### Fix 4. 카드 이미지 — 명시 크기 + lazy

```html
<img 
  src="https://picsum.photos/seed/${i}/400/200" 
  width="400" height="200"
  loading="lazy"
  decoding="async"
/>
```

**왜:**
- `width/height` 로 CLS 0 보장 (Layout shift 안 일어남)
- `loading="lazy"` 로 화면 밖 이미지는 fetch 안 함
- `decoding="async"` 로 decode가 메인 스레드 블록 안 함

### Fix 5. ⚠ will-change 남용 주의

`.card { will-change: transform }` 를 300개 카드 모두에 적용하면 — GPU 메모리 폭발. 보통 hover 가능한 카드만 적용하거나, JS로 mouseenter 시점에 추가.

```js
// 더 안전한 방식
document.querySelectorAll('.card').forEach(card => {
  card.addEventListener('mouseenter', () => {
    card.style.willChange = 'transform';
  });
  card.addEventListener('mouseleave', () => {
    card.style.willChange = 'auto';
  });
});
```

---

## ⚡ 성능 임팩트 — Before / After 정량 비교

### 5초 스크롤 + 10회 hover 시나리오

| 지표 | Before | After | 개선 |
|------|--------|-------|------|
| 평균 FPS | 28 | 60 | 2.1× |
| 95th percentile frame time | 52 ms | 14 ms | -73% |
| Long Tasks 수 | 23 | 0 | -100% |
| Forced reflows | 1,540 | 0 | -100% |
| Layout events | 156 | 18 | -88% |
| Paint events | 142 | 24 | -83% |
| GPU memory | 38 MB | 96 MB | +152% (트레이드오프) |
| INP (worst) | 480 ms | 95 ms | -80% |
| CLS | 0.14 | 0.02 | -86% |
| LCP | 2.8 s | 2.7 s | 거의 동일 (이미지 lazy로 약간) |

### Frames 트랙 비교 (ASCII)

```
Before:
████▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓██▓▓▓▓
  ^거의 모든 프레임 빨강/주황

After:
████████████████████████████████████████████████████
  ^전부 초록, 16ms 미만
```

### 사용자 체감

- 스크롤이 마치 손가락에 붙은 듯 따라옴
- hover 효과가 즉각 부드럽게 떠오름
- 노트북 팬이 더 이상 안 돔

### 트레이드오프 인지

GPU 메모리가 38 → 96 MB로 늘었다. hover 가능한 카드를 모두 will-change로 승격했기 때문. 이는:

- 데스크탑/노트북: 무시 가능
- 모바일 저사양 디바이스: 메모리 압박 가능 → JS로 동적 적용 (Fix 5)

---

## 🤔 트레이드오프

✅ **얻은 것**

- 평균 FPS 2배, 95p frame time 73% 단축
- Long task, forced reflow 0
- INP, CLS도 함께 개선됨
- 사용자가 체감하는 부드러움

❌ **잃은 것**

- GPU 메모리 +152% (will-change 남발 시)
- 코드 복잡도 약간 증가 (IntersectionObserver, rAF throttle)
- 디버깅 시 layer borders 켜야 의도한 레이어 구조 확인 가능

❌ **함정**

- "transform으로 바꿨으니 끝" 이라고 생각하기 — 헤더 페인트 문제는 별개
- will-change를 모든 요소에 — 효과 사라지고 메모리만 잡아먹음
- 한 번 측정으로 만족 — 매 릴리즈마다 regression 체크 필요

---

## 📌 핵심 정리

```
┌──────────────────────────────────────────────────────┐
│  Jank 진단 → 개선 전체 흐름                          │
│                                                      │
│  ROUND 1: DevTools Performance                       │
│    → Frames에서 빨간 프레임                          │
│    → 색 분포 (Scripting/Rendering/Painting)          │
│    → ▲ 경고 식별 (Long Task, Forced Reflow)         │
│                                                      │
│  ROUND 2: Rendering 패널                             │
│    → Paint flashing으로 영역 시각화                  │
│    → Layer borders로 합성 구조 확인                  │
│                                                      │
│  ROUND 3: Perfetto (선택)                            │
│    → GPU/Compositor 단계 정밀 추적                   │
│    → SQL로 정량 분석                                 │
│                                                      │
│  수정 패턴                                            │
│    1. Scroll handler → rAF + IntersectionObserver    │
│    2. Hover → transform (composite-only)             │
│    3. 자주 바뀌는 요소 → will-change로 레이어        │
│    4. 이미지 → width/height + lazy + async           │
│                                                      │
│  검증                                                 │
│    Before/After frame time, FPS, INP, CLS 비교       │
│    Regression 체크                                   │
│                                                      │
│  ⭐ 빅 메시지                                        │
│   "측정 없이 최적화 없다.                            │
│    DevTools 색과 경고가 모든 진단의 시작이다."       │
└──────────────────────────────────────────────────────┘
```

이 챕터의 모든 도구가 모인 자리에서, jank는 더 이상 미스터리가 아니다. **무엇이 일어났는가**를 보는 눈을 가지면, **무엇을 고쳐야 하는가**는 자연스럽게 따라온다.

---

## 🤔 생각해볼 문제

**Q1.** 같은 수정을 적용했는데 모바일에서는 여전히 jank가 보인다. 데스크탑에선 60fps. 무엇을 더 측정해야 하나?

> 💡 **해설**
> (1) Remote debugging으로 실제 모바일 Chrome에 연결 → DevTools Performance 재녹화. 모바일은 CPU/GPU가 데스크탑의 1/4~1/10. (2) GPU 메모리 압박 확인 — will-change로 만든 레이어가 모바일에선 raster · upload가 느림. 일부 will-change 제거 또는 mouseenter 시 동적 적용. (3) 모바일은 touch event도 INP에 잡힘 — `touchstart`, `touchmove` 핸들러도 passive 검토. (4) 데스크탑 throttle 4×와 모바일 실측은 다름 — 항상 실디바이스로 한 번은 측정.

**Q2.** 한 달 후 새 기능이 들어왔는데 다시 jank가 나타났다. Regression을 빠르게 잡으려면 어떤 시스템을 세팅해야 하나?

> 💡 **해설**
> (1) **CI에 Lighthouse-CI 통합** — PR마다 LCP/CLS/INP 측정, 임계값 초과 시 fail. (2) **web-vitals.js + analytics** — 프로덕션 실사용자 CWV를 백분위로 모니터링. p75 회귀 시 알림. (3) **Performance budget** — webpack-bundle-analyzer 등으로 JS 크기 예산, 초과 시 빌드 경고. (4) **주요 인터랙션 시나리오의 Performance trace 자동 캡처** — Puppeteer/Playwright로 스크롤·hover 자동 실행 후 trace 저장. 매 릴리즈 trace를 보관해 비교. (5) **Perfetto trace를 PR에 첨부** 문화 — 큰 변경엔 reviewer가 trace로 검증.

**Q3.** 이 케이스 스터디 외에, 챕터 1~6의 어떤 개념이 이 진단에 결정적으로 작동했는가? 한 문장으로 답하라.

> 💡 **해설**
> **챕터 3(파이프라인 단계)** 가 보라/초록 색의 의미를 알게 했고, **챕터 4(Layout/Paint/Composite)** 가 transform과 top의 차이를 알게 했고, **챕터 5(60fps 예산과 JS 경쟁)** 가 메인 스레드에서 getBoundingClientRect가 왜 위험한지 알게 했고, **챕터 6(레이어와 합성)** 가 will-change의 트레이드오프를 알게 했다 — 챕터 7의 측정 도구는 이 모든 지식의 *검증 장치*다. 지식 없는 측정은 데이터의 바다이고, 측정 없는 지식은 추측의 안개다. 둘이 만나야 비로소 진짜 최적화가 시작된다.

---

<div align="center">

**[⬅️ 이전: about:tracing / Perfetto](./04-about-tracing-perfetto.md)** | **[홈으로 🏠](../README.md)**

</div>
