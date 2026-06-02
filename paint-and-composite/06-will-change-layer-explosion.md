# will-change와 레이어 폭발 — 양날의 검

---

## 🎯 핵심 질문

- `will-change`는 정확히 어떤 일을 하는가? 단순한 힌트인가, 강제 트리거인가?
- 합성 레이어 1개당 GPU 메모리는 얼마나 들고, 그 비용은 어디로 누적되는가?
- 언제 `will-change`를 켜고 언제 꺼야 하는가? 모범 패턴과 안티패턴은?
- "레이어 폭발(layer explosion)"이 일어나면 어떤 증상이 보이고, 어떻게 진단하는가?
- 모바일에서 합성 레이어의 임계점은 어디쯤이고, 그 너머에서 어떤 일이 일어나는가?

---

## 🔍 왜 이게 존재하는가

이전 문서들에서 배운 것:
- 합성 레이어는 transform/opacity 애니메이션을 거의 공짜로 만들어주는 GPU 텍스처다.
- 하지만 레이어 1개당 GPU 메모리가 들고, 합성 단계의 비용도 늘어난다.

그런데 합성 레이어가 **언제** 만들어지는지 보면 문제가 있다. 브라우저가 자동 승격하는 시점은 보통 애니메이션이 **이미 시작된 후**다.

```
[자동 승격의 stutter 패턴]

  t=0: 사용자가 모달 버튼 클릭
  t=0: JS가 .open 클래스 추가, transition 시작
  t=0~16ms: 첫 프레임 직전, 브라우저가 "어, 이거 transform 애니메이션이네"
            → 합성 레이어 생성, 텍스처 할당, 첫 래스터
  t=16~33ms: 보통 이 시간이 60ms+ 걸려 첫 프레임이 늦거나 누락됨
            → 사용자는 "끊김"으로 인식
  t=33ms~:  이후엔 부드럽게 transform만 갱신
```

이 첫 프레임 stutter를 없애려면 **레이어가 미리 준비되어 있어야** 한다. 그래서 등장한 게 `will-change`다.

`will-change`는 "이 요소의 이 속성이 곧 바뀔 거야"라고 브라우저에 미리 알려주는 CSS 속성이다. 브라우저는 그 힌트를 받아 합성 레이어를 **미리** 만들어둔다. 애니메이션이 시작될 땐 이미 GPU에 텍스처가 준비되어 있어 첫 프레임부터 부드럽다.

하지만 — 이 도구가 너무 강력해서 남용되기 시작했다. "혹시 모르니까 다 걸어두자"는 식으로 `* { will-change: transform }`이 박힌 코드베이스가 등장했고, 결과는 **레이어 폭발**: 수백~수천 개의 합성 레이어, GPU OOM, 컴포지터 자체가 병목.

`will-change`는 양날의 검이다. 적절히 쓰면 stutter를 없애주고, 남용하면 성능을 망친다.

---

## 😱 흔한 오해 또는 잘못된 사용

**오해 1: "Will-change를 모든 곳에 걸어두면 안전하다"**

```css
/* ❌ 전형적인 레이어 폭발 안티패턴 */
* {
  will-change: transform;
}

/* ❌ "안전하게" 모든 카드에 */
.card {
  will-change: transform, opacity;
}

/* ❌ 옛날 모바일 가속 글에서 본 트릭 */
.everything {
  -webkit-transform: translate3d(0, 0, 0);
  transform: translate3d(0, 0, 0);
}
```

이 한 줄이 만들 수 있는 일:
- 모바일 GPU 메모리 100~500MB 점유 → 탭 강제 종료
- 매 프레임 합성 비용 10~20ms 추가 → 60fps 깨짐
- 텍스트 안티앨리어싱 품질 저하 → 흐릿한 글자
- 부모 stacking context 변경으로 인한 z-index 디버그 지옥

**오해 2: "Will-change는 한 번 걸면 끝이다"**

```css
/* ❌ 영구히 켜둠 */
.modal {
  will-change: transform, opacity;
}
```

`will-change`는 **곧** 바뀔 거란 약속이다. 모달이 평소엔 닫혀있어서 한 시간에 한 번 열린다면, 그동안 GPU 메모리를 계속 잡고 있을 이유가 없다. 동적으로 켜고 끄는 패턴이 필요하다.

**오해 3: "Will-change: contents는 최고 옵션이다"**

```css
/* ❌ 너무 광범위 */
.area {
  will-change: contents;
}
```

`will-change: contents`는 "콘텐츠 전체가 곧 바뀐다"는 매우 광범위한 힌트로, 브라우저가 광범위한 최적화를 시도(예: 캐싱 회피)하므로 오히려 손해일 수 있다. 정확히 무엇이 바뀌는지(`transform`, `opacity`, `top` 등) 명시하는 게 항상 낫다.

**오해 4: "Will-change는 트랜스폼만의 일이다"**

```css
will-change: top, left, width, height;
```

이런 식으로 Layout 트리거 속성에 will-change를 걸어도 도움이 되지 않는다(브라우저가 "그 속성은 합성으로 처리 못 함"이라고 보고 그냥 무시하거나 다른 최적화를 시도). `will-change`는 합성 친화 속성에 걸 때 의미가 있다.

---

## ✨ 올바른 이해와 패턴

```
[Will-change 결정 트리]

                "곧 transform이나 opacity가 바뀔까?"
                            │
                ┌───────────┴───────────┐
              Yes                       No
                │                        │
        "곧 = 다음 100ms 안?"        will-change 쓰지 마라
                │
        ┌───────┴───────┐
       Yes              No (몇 초 후, 또는 사용자 행동에 의해서만)
        │                │
   CSS로 미리 켜기   JS로 동적 토글 (인터랙션 직전 켜고, 끝나면 해제)
```

**모범 패턴 1: 인터랙션 직전 동적 토글**

```js
const modal = document.querySelector('.modal');

function openModal() {
  modal.style.willChange = 'transform, opacity';
  // 한 프레임 양보 — 브라우저가 레이어 준비
  requestAnimationFrame(() => {
    modal.classList.add('open');
  });
  modal.addEventListener('transitionend', () => {
    modal.style.willChange = 'auto';
  }, { once: true });
}

function closeModal() {
  modal.style.willChange = 'transform, opacity';
  modal.classList.remove('open');
  modal.addEventListener('transitionend', () => {
    modal.style.willChange = 'auto';
  }, { once: true });
}
```

**모범 패턴 2: hover 직전에 미리 켜기**

```css
.card {
  /* will-change 없음 */
}
.card-container:hover .card {
  /* hover된 컨테이너 안의 카드만 곧 움직일 가능성 */
  will-change: transform;
}
.card:hover {
  transform: scale(1.05);
  transition: transform 200ms;
}
```

`.card-container:hover` 시점에 will-change가 켜져, 실제 `.card:hover`가 트리거되기 전에 레이어가 준비된다. mouseleave하면 다시 will-change가 빠진다.

**모범 패턴 3: 가시 영역만**

```js
// IntersectionObserver로 화면에 들어온 카드만 will-change
const io = new IntersectionObserver((entries) => {
  entries.forEach((e) => {
    e.target.style.willChange = e.isIntersecting ? 'transform' : 'auto';
  });
});
document.querySelectorAll('.card').forEach((el) => io.observe(el));
```

**모범 패턴 4: 정말 항상 움직이는 것에만**

```css
/* ✅ 비디오 플레이어의 시크 핸들 — 사용자가 자주 잡고 끄는 */
.scrubber-thumb {
  will-change: transform;
}

/* ✅ 무한 스크롤 컨테이너의 헤더 (sticky) */
.sticky-header {
  will-change: transform;
}
```

이런 "항상 움직일 준비가 되어 있어야 할" 요소엔 영구 will-change가 정당화된다.

---

## 🔬 내부 동작 원리

```
[Will-change 처리 흐름]

  CSS Parser
        │
        ▼
  ComputedStyle.will_change_properties_ 설정
        │
        ▼
  Style 재계산 시 CompositingReasonFinder
   ├─ kWillChangeTransform
   ├─ kWillChangeOpacity
   ├─ kWillChangeFilter
   └─ kWillChangeOther
        │
        ▼
  PaintLayer가 "should be composited"로 표시됨
        │
        ▼
  PaintArtifactCompositor가 cc::Layer 생성
        │
        ▼
  Compositor가 텍스처 할당, 첫 래스터
```

`will-change` 값에 따른 합성 결정:

| 값 | 효과 |
|---|---|
| `transform` | TransformPaintPropertyNode 분리 + 합성 레이어 |
| `opacity` | EffectPaintPropertyNode 분리 + 합성 레이어 |
| `filter` | EffectPaintPropertyNode 분리 + 합성 레이어 |
| `top`, `left`, `width` 등 | 합성 안 됨 (그 속성은 Layout이므로). 다른 최적화 힌트 |
| `contents` | 강력한 캐싱 회피 힌트. 거의 쓰지 말 것 |
| `scroll-position` | 스크롤 컨테이너 최적화 힌트 |
| `auto` | 힌트 없음 (기본값) |

**GPU 메모리 계산**:

```
한 레이어 메모리 (byte)
  = width × height × 4 × DPR² × (백킹 스토어 수)

  보통 백킹 스토어 1개 (텍스처 1장)
  애니메이션 중에는 2개일 수도 (front + back buffer)

  예시:
  - 200×200 카드, DPR 2: 200×200×4×4 = 640KB
  - 100개 카드: 64MB
  - 같은 카드, 모바일 DPR 3: 200×200×4×9 = 1.44MB
  - 100개: 144MB → 모바일에서 위험 수준
```

**텍스처 풀과 evict**:

cc::ResourcePool이 텍스처를 관리한다. 메모리 예산을 넘으면:
- 화면 밖 타일부터 evict
- 다시 보이면 재래스터 (첫 등장 시 흰 화면 깜빡임 가능)
- 같은 사이즈의 텍스처는 재사용 풀에 보관

**임계점 신호**:

```
console.log(performance.memory);
// {
//   usedJSHeapSize: ...,
//   totalJSHeapSize: ...,
//   jsHeapSizeLimit: ...
// }
// JS 힙이지 GPU는 아님. GPU는 about:gpu-memory(Canary)에서 확인
```

크롬 내부 트레이싱(`chrome://tracing`)에서 `gpu.memory` 카테고리로 GPU 메모리 실시간 추적 가능.

---

## 💻 실험으로 확인하기

**실험 1: will-change 토글 전후 GPU 메모리 비교**

```html
<!DOCTYPE html>
<html>
<head><style>
  .card { width: 200px; height: 200px; background: tomato; display: inline-block; margin: 4px; }
  .promote .card { will-change: transform; }
</style></head>
<body>
  <button onclick="document.body.classList.toggle('promote')">Toggle promote</button>
  <div id="grid"></div>
  <script>
    const grid = document.getElementById('grid');
    for (let i = 0; i < 200; i++) {
      grid.appendChild(Object.assign(document.createElement('div'), { className: 'card' }));
    }
  </script>
</body>
</html>
```

DevTools → Rendering → "Show FPS meter" (GPU memory 표시). 버튼 토글하며 GPU 메모리 변화 관측.

전형적인 결과 (DPR 2):
- before: 8 MB
- after promote 200 cards: 128 MB
- after un-promote: 8 MB (텍스처 evict)

**실험 2: 레이어 수 vs 컴포지트 시간**

```js
// 동적으로 레이어 수 늘리며 측정
async function measure(n) {
  const cards = document.querySelectorAll('.card');
  for (let i = 0; i < n; i++) cards[i].style.willChange = 'transform';
  // 5초 측정 후
  await new Promise(r => setTimeout(r, 5000));
  // Performance 탭에서 Compositor 트랙의 평균 시간 확인
}
```

전형적 모바일 측정:

| 레이어 수 | Composite 평균 | 비고 |
|---|---|---|
| 10 | 1.5 ms | 정상 |
| 50 | 3 ms | 정상 |
| 100 | 5 ms | 주의 |
| 300 | 12 ms | 60fps 위태 |
| 500+ | 20 ms+ | 30fps 또는 OOM |

**실험 3: Layers 패널로 폭발 시각화**

DevTools → `Cmd+Shift+P` → "Show Layers". `* { will-change: transform; }` 토글해보면, 패널이 수천 개 레이어로 가득 차고 DevTools 자체가 무거워진다. 그 자체로 경고 신호.

**실험 4: First-paint stutter 측정**

```js
// will-change 없이 모달 등장
function openColdModal() {
  performance.mark('start');
  modal.classList.add('open');
  modal.addEventListener('transitionstart', () => {
    performance.mark('first-frame');
    performance.measure('cold-modal', 'start', 'first-frame');
    console.log(performance.getEntriesByName('cold-modal')[0].duration);
  });
}

// will-change 미리 켠 후 모달 등장
function openWarmModal() {
  modal.style.willChange = 'transform, opacity';
  requestAnimationFrame(() => {
    performance.mark('start');
    modal.classList.add('open');
    modal.addEventListener('transitionstart', () => {
      performance.mark('first-frame');
      performance.measure('warm-modal', 'start', 'first-frame');
      console.log(performance.getEntriesByName('warm-modal')[0].duration);
    });
  });
}
```

전형적 결과: cold 30~60ms, warm 16~20ms.

---

## ⚡ 성능 임팩트

```
[GPU 메모리 예산과 임계점]

  데스크톱 (16GB RAM 가정):
    Chrome GPU 프로세스 예산 ~1~2 GB
    여유로움. 1000+ 레이어도 OOM 안 남.

  중급 모바일 (4GB RAM):
    탭당 GPU 메모리 권장 ~200 MB
    합성 레이어 100~200개 안전
    300+ 위험, 500+ 탭 강제 종료 가능

  저가 모바일 (2GB RAM):
    탭당 GPU 메모리 ~80 MB
    50~100 레이어가 한계
    150+ 위험
```

```
[Will-change 토글 패턴별 메모리/타이밍]

  ❌ 영구 will-change (200 카드):
     상시 메모리 128MB, 첫 페인트 비용 한 번 + 영구 점유

  ✅ 동적 토글 (필요 시만):
     평소 0, 인터랙션 시 +5MB(1 카드), 끝나면 0
     첫 프레임 stutter ~16ms로 감소 (vs cold 50ms)

  ❌ 자동 승격 의존:
     평소 0, 인터랙션 첫 프레임 50~80ms stutter
```

---

## 🤔 트레이드오프

**Will-change 사용**
- ✅ 첫 프레임 stutter 제거
- ✅ 합성 레이어 미리 준비 → 인터랙션 즉시 부드러움
- ❌ GPU 메모리 비용
- ❌ 영구 사용 시 비용도 영구
- ❌ 텍스트 AA 품질 영향 가능

**동적 토글 패턴**
- ✅ 평소 메모리 비용 0
- ✅ 인터랙션 시점에만 비용 발생
- ❌ 코드가 약간 복잡 (이벤트 핸들러)
- ❌ 토글 자체에 한 프레임 양보 필요(레이어 생성 시간)
- ❌ 매우 빈번한 토글은 오히려 비용

**영구 will-change (시크 핸들, sticky 헤더 등)**
- ✅ 항상 부드러움
- ✅ 단일 요소면 메모리 부담 적음
- ❌ 다수 요소에 적용하면 폭발
- ❌ "정말 항상 움직이는가?"를 정직하게 답해야 함

---

## 📌 핵심 정리

```
[Will-change 황금률]

  쓰기 전에 자문:
    1. 이 속성이 합성 친화인가? (transform/opacity/filter)
    2. 곧(다음 100ms~몇 초 안) 정말 바뀔 것인가?
    3. 영구로 켜둘 가치가 있는 빈도인가?

  답이 "다 Yes"가 아니면 → 동적 토글 패턴 사용

  체크리스트:
    □ 100개 이상 요소에 한꺼번에 안 걸었는가?
    □ 인터랙션 시작 전 / 끝난 후 토글하는가?
    □ * 셀렉터에 안 걸었는가?
    □ Layers 패널 열어봐도 폭발하지 않았는가?
    □ 모바일에서 GPU 메모리 확인했는가?

  GPU 메모리 공식:
    레이어 메모리 = W × H × 4 × DPR²
    100개 작은 카드도 합치면 100MB+ 가능

  임계점:
    모바일: 100~200 합성 레이어가 안전선
    300+ 부터 컴포지터 자체가 병목
    500+ 또는 메모리 예산 초과 시 OOM/탭 종료

  최후의 보루:
    "성능을 위해 마법을 거는 게 아니라,
     마법의 비용을 이해하고 의도적으로 거는 것"
```

---

## 🤔 생각해볼 문제

**Q1.** 무한 스크롤 피드의 모든 카드에 `will-change: transform`을 걸었다. 100개쯤 스크롤하니 페이지가 점점 느려지더니 모바일에선 탭이 죽는다. 진단 순서와 해결책은?

> 💡 **해설**
> 진단: (1) DevTools Layers 패널을 열어 레이어 수 확인 — 수백~수천 개일 것. (2) Rendering > FPS Meter로 GPU 메모리 확인 — 수백 MB일 것. (3) Performance 녹화로 Composite 시간 확인 — 10ms 이상일 것. 해결: (a) `will-change`를 모든 카드에서 제거하고, 인터랙션이 임박한 카드(예: hover, 화면 중앙에 있는 카드)만 IntersectionObserver로 동적 토글. (b) 가상 스크롤(react-window, virtua 등)로 DOM 자체를 줄임 — 화면 밖 카드는 DOM에서 제거되므로 레이어도 없음. (c) `content-visibility: auto`로 화면 밖 콘텐츠의 레이아웃/페인트 비용 자체를 없앰. (d) 카드 크기를 검토 — 정말 그렇게 클 필요가 있는지.

**Q2.** 모달 등장 시 stutter가 있어 `.modal { will-change: transform; }`를 CSS에 박았다. stutter는 사라졌는데, 페이지 진입 직후 1~2초간 다른 부분이 느려졌다는 보고가 들어왔다. 무슨 일?

> 💡 **해설**
> 페이지 진입 시점에 모달의 합성 레이어가 즉시 생성된다 — 그 레이어를 위한 텍스처 할당, 첫 래스터가 페이지 진입 시점의 다른 작업(다른 콘텐츠 페인트, JS 초기화)과 경합한다. 즉, stutter를 모달 등장 시점에서 페이지 진입 시점으로 옮긴 셈. 해결: CSS will-change를 빼고 JS에서 동적으로 토글. 또는 모달이 정말 자주 열리고 페이지 진입 후 약간의 여유가 있다면, 페이지 로드 완료 후 `requestIdleCallback`에서 will-change를 추가하는 방법도 있다. 결국 "비용은 사라지지 않고 시점이 옮겨갈 뿐"이라는 점을 이해해야 한다.

**Q3.** 팀의 디자인 시스템 라이브러리가 모든 컴포넌트의 hover 효과에 `will-change`를 추가하라고 권장한다. 100개 카드가 있는 페이지에서 이 권장을 따라야 할까?

> 💡 **해설**
> 그대로 따르지 말고 패턴을 바꾼다. (a) `will-change`를 `:hover` 셀렉터에 걸면 hover 시점에야 켜지므로 이미 늦다 — 첫 hover 프레임은 여전히 stutter 가능. (b) 부모 컨테이너의 `:hover`에 자식의 `will-change`를 다는 형태가 더 낫다 (이 문서의 "hover 직전에 미리 켜기" 패턴). (c) 100개 카드 모두에 영구 will-change는 안 된다 — 한 번에 한 카드만 hover되니 메모리 99%가 낭비. (d) 라이브러리 권장을 그대로 적용하기 전에 Layers 패널과 GPU 미터로 측정하고, 디자인 시스템 팀에 피드백을 보내 권장사항 자체를 동적 토글 패턴으로 바꾸는 게 장기적으로 옳다. 도구의 권장보다 측정이 항상 우선.

---

<div align="center">

**[⬅️ 이전: transform / opacity가 싼 이유](./05-transform-opacity-cheap.md)** | **[홈으로 🏠](../README.md)**

</div>
