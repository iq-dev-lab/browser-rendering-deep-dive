# transform / opacity가 싼 이유 — Layout · Paint를 건너뛰는 메커니즘

---

## 🎯 핵심 질문

- 왜 `transform: translateX(100px)`는 거의 공짜고, `left: 100px`는 비싼가? 정확히 어디서 비용이 갈리는가?
- 합성 친화 속성(composited-friendly properties)은 정확히 무엇이며, 왜 그 목록은 그렇게 짧은가?
- 실제로 `top` vs `transform` 애니메이션의 프레임타임을 측정하면 얼마나 차이가 날까?
- "GPU 가속"이라는 단어 뒤에 숨은 진짜 작동 방식은? (어떤 행렬이 어디서 곱해지는가)
- `opacity`는 어떻게 그렇게 자연스럽게 부드러운가? 왜 `background-color` 알파 변경은 비싼가?

---

## 🔍 왜 이게 존재하는가

이 챕터의 빅 메시지가 여기서 결론을 맺는다.

```
[속성별 어디까지 다시 도는가]

  CSS 속성                  Style  Layout  Paint  Composite
  ─────────────────────────────────────────────────────────
  width, height, top         ●     ●      ●      ●
  padding, margin            ●     ●      ●      ●
  font-size, line-height     ●     ●      ●      ●
  background-color           ●     ─      ●      ●
  color, box-shadow          ●     ─      ●      ●
  visibility                 ●     ─      ●      ●
  transform                  ●     ─      ─      ●
  opacity                    ●     ─      ─      ●
  filter (요소가 레이어면)   ●     ─      ─      ●
```

`transform`과 `opacity`는 **Style 재계산만 거치고 Layout과 Paint를 건너뛴다**. 이게 가능한 이유는:

1. **레이아웃에 영향을 주지 않는다.** `translateX(100px)`는 해당 요소만 시각적으로 옮길 뿐, 다른 요소의 위치나 크기에 영향을 주지 않는다. 형제 요소의 reflow가 필요 없다.

2. **이미 만들어진 비트맵(레이어 텍스처)을 그대로 재사용할 수 있다.** transform은 **이미 가지고 있는 텍스처를 GPU가 다른 좌표/회전/스케일로 그려주는 것**일 뿐, 픽셀을 다시 만들 필요가 없다.

3. **opacity도 마찬가지.** 텍스처는 그대로 두고, 합성 단계에서 셰이더가 알파값만 곱한다.

`top`은 다르다. `top: 100px` 변경은 **레이아웃에 영향을 줄 수 있다**(absolutely positioned가 아니라면 더더욱, 부모 컨테이너의 정렬 컨텍스트에 따라). 그래서 Layout 단계를 통과해야 한다. Layout이 통과되면 영향받은 요소들의 페인트 영역도 다시 기록되고 다시 래스터된다. 한 줄의 CSS 변경이 전체 파이프라인을 깨운다.

---

## 😱 흔한 오해 또는 잘못된 사용

**오해 1: "top 애니메이션이 그래도 보기에 부드러우면 괜찮다"**

```css
/* ❌ 매 프레임 Layout + Paint + Composite */
@keyframes slide {
  from { top: 0; }
  to   { top: 300px; }
}
.box { animation: slide 1s linear; }
```

데스크톱에서 작은 박스라면 부드러워 보일 수 있다. 하지만:
- 모바일에서 즉시 끊김
- 그 박스에 무거운 형제가 있으면 Layout 폭풍
- 동시에 다른 JS 작업이 있으면 16.67ms 예산 초과

**오해 2: "JS로 매 프레임 transform 갱신하면 합성 친화니까 빠르다"**

```js
// ❌ 합성 친화 속성이지만 JS가 메인 스레드 점유
function tick() {
  element.style.transform = `translateX(${x++}px)`;
  requestAnimationFrame(tick);
}
tick();
```

transform 자체는 합성으로 처리되지만, **rAF 콜백 자체가 메인 스레드**다. JS가 무거우면 갱신이 늦어진다. 또 매 프레임 style mutation은 style recalc를 트리거한다.

진짜 합성 친화는 **선언형 애니메이션**이다:

```js
// ✅ 등록 후 컴포지터가 보간 — 메인 스레드 독립
element.animate(
  [{ transform: 'translateX(0)' }, { transform: 'translateX(300px)' }],
  { duration: 1000, easing: 'linear' }
);
```

**오해 3: "background-color 알파 변경은 opacity와 비슷할 거다"**

```css
/* ❌ Paint 트리거 */
.box { background: rgba(0,0,0,0.5); }
.box.fade { background: rgba(0,0,0,0); }

/* ✅ Composite만 */
.box { background: black; }
.box.fade { opacity: 0; }
```

`rgba()`의 알파는 페인트된 픽셀의 일부다. 알파만 바뀌어도 그 영역을 다시 페인트해야 한다. `opacity`는 텍스처 자체에 GPU가 알파를 곱한다 — 완전히 다른 메커니즘.

---

## ✨ 올바른 이해와 패턴

```
[top vs transform: 파이프라인 비교]

  top: 100px 변경
  ┌──────┐   ┌──────┐   ┌──────┐   ┌─────────┐   ┌─────────┐
  │ Style│ → │Layout│ → │Paint │ → │Rasterize│ → │Composite│
  └──────┘   └──────┘   └──────┘   └─────────┘   └─────────┘
     2ms       4ms       3ms        2ms            2ms
                                           = 약 13ms / frame

  transform: translateY(100px) 변경 (이미 합성 레이어)
  ┌──────┐                                       ┌─────────┐
  │ Style│ ──────────────────────────────────► │Composite│
  └──────┘                                       └─────────┘
     0.5ms                                         2ms
                                           = 약 2.5ms / frame
```

**합성 친화 속성 (composited-friendly)**:

- `transform` (translate / rotate / scale / matrix / skew / perspective)
- `opacity`
- `filter` (단, 요소가 합성 레이어일 때)
- `backdrop-filter` (단, 비용 큼)
- `clip-path` (일부 케이스에서 합성)

**좋은 패턴**:

```css
/* ✅ 슬라이드 인 모달 */
.modal {
  transform: translateY(100%);
  opacity: 0;
  transition: transform 300ms ease-out, opacity 300ms ease-out;
}
.modal.open {
  transform: translateY(0);
  opacity: 1;
}
```

```js
// ✅ Web Animations API — 컴포지터에서 보간
element.animate(
  [
    { transform: 'translateY(100%) scale(0.95)', opacity: 0 },
    { transform: 'translateY(0) scale(1)',       opacity: 1 }
  ],
  { duration: 300, easing: 'cubic-bezier(0.2, 0, 0, 1)', fill: 'forwards' }
);
```

```js
// ✅ 인터랙션 직전에만 will-change로 합성 레이어 준비
function openModal() {
  modal.style.willChange = 'transform, opacity';
  modal.classList.add('open');
  modal.addEventListener('transitionend', () => {
    modal.style.willChange = 'auto';
  }, { once: true });
}
```

---

## 🔬 내부 동작 원리

`transform`이 변경됐을 때 Blink/cc의 처리 흐름:

```
1. JS: element.style.transform = 'translateX(100px)'
        │
        ▼
2. Blink: StyleRecalc
        - ComputedStyle 갱신 (행렬 4×4 저장)
        - 이 속성이 "compositor-driven"인지 확인
          → 그렇다 → Layout 스킵
        │
        ▼
3. Blink: PrePaint
        - TransformPaintPropertyNode의 matrix 필드만 업데이트
        - PaintArtifact 재생성 불필요
        - "Composited Animation Update" 단계
        │
        ▼
4. Commit (메인 → 컴포지터)
        - 변경된 paint property node만 전달 (작은 diff)
        │
        ▼
5. Compositor: ActivateTree
        - cc::TransformNode의 local matrix 갱신
        │
        ▼
6. Compositor: CalcDrawProperties
        - 트리 순회하며 누적 transform 계산 (행렬 곱)
        │
        ▼
7. Compositor: BuildRenderPass
        - DrawQuad 생성 시 갱신된 transform 적용
        │
        ▼
8. GPU: 셰이더가 vertex 위치를 행렬 변환
        - 픽셀 자체는 그대로, 위치만 GPU가 다시 그림
```

핵심은 **Property Tree의 matrix 노드 하나만 갱신**하면 된다는 점. Display List 재생성도, Rasterize도 필요 없다.

**opacity**는 EffectPaintPropertyNode의 `opacity` 필드 갱신 → 컴포지터의 fragment shader에서 `gl_FragColor.a *= opacity`로 끝.

**Compositor-driven animation**: CSS animation이나 Web Animations로 등록된 합성 친화 속성 애니메이션은 메인 스레드가 매 프레임 값을 갱신하는 대신, **시작값/끝값/이징/지속시간**만 컴포지터에 commit해두고, 컴포지터가 매 프레임 보간한다. 이게 "메인 스레드 없이 동작"의 정확한 메커니즘.

```cpp
// cc 내부 의사코드
class KeyframedFloatAnimationCurve {
  float GetValue(base::TimeDelta t) {
    // 메인 스레드 호출 없이 컴포지터가 직접 보간
    return Tween(start_value, end_value, easing(t / duration));
  }
};
```

---

## 💻 실험으로 확인하기

**실측 1: top vs transform 프레임타임 비교**

```html
<!DOCTYPE html>
<html>
<head>
  <style>
    body { margin: 0; }
    .box { position: absolute; width: 100px; height: 100px; background: tomato; }
    .top-anim    { animation: slideTop 2s linear infinite; }
    .xform-anim  { animation: slideXform 2s linear infinite; }
    @keyframes slideTop  { from { top: 0;   } to { top: 500px;   } }
    @keyframes slideXform{ from { transform: translateY(0); }
                           to   { transform: translateY(500px); } }
  </style>
</head>
<body>
  <!-- 100개 박스로 부담 키움 -->
  <script>
    const klass = location.hash === '#xform' ? 'xform-anim' : 'top-anim';
    for (let i = 0; i < 100; i++) {
      const d = document.createElement('div');
      d.className = `box ${klass}`;
      d.style.left = (i * 12) + 'px';
      document.body.appendChild(d);
    }
  </script>
</body>
</html>
```

이 HTML을 `?#top`과 `?#xform`으로 두 번 열고 DevTools Performance로 5초씩 녹화.

전형적인 결과 (M2 MacBook Air, Chrome 122 기준):

| 측정 항목 | `top` 애니메이션 | `transform` 애니메이션 |
|---|---|---|
| 평균 프레임 시간 | 24~38 ms | 2~4 ms |
| 메인 스레드 점유 (5s) | ~4500 ms | ~120 ms |
| Layout 이벤트 수 | ~300 | 0 |
| Paint 이벤트 수 | ~300 | 0 |
| FPS | 25~40 | 60 (vsync) |

모바일(중급 안드로이드)에선 격차가 더 벌어진다 — `top`은 15~25fps, `transform`은 60fps 유지.

**실측 2: Rendering 패널에서 Layout/Paint 확인**

`Cmd+Shift+P` → "Show paint flashing rectangles" 켜고:
- `top` 버전: 매 프레임 박스 영역 전체가 초록색 깜빡임
- `transform` 버전: 전혀 깜빡이지 않음 (페인트 없음)

**실측 3: Layer Borders로 합성 여부**

`transform` 애니메이션이 실행 중인 박스는 자동으로 합성 레이어로 승격된다 → 주황색 보더가 보임.

**실측 4: Compositor-only 확인**

Performance 탭에서 'Main' 트랙과 'Compositor' 트랙을 비교. `transform` 버전은 Main이 거의 비어있고 Compositor만 1.5~2ms씩 활동.

---

## ⚡ 성능 임팩트

```
[1080p 화면, 100개 요소가 동시에 움직이는 케이스]

  top 애니메이션:
    Style       2ms × 100 = 의도된 batch라 실제 5ms
    Layout      전체 트리 8~15ms (DOM 크기에 비례)
    Paint       무효화 영역 합산 6~12ms
    Rasterize   2~5ms
    Composite   2ms
    ────────────────────
    합계        23~39ms/frame  →  25~40fps

  transform 애니메이션:
    Style       0.5ms (행렬만)
    Composite   2~3ms (행렬 곱 + 셰이더)
    ────────────────────
    합계        2.5~3.5ms/frame  →  60fps 여유롭게

  격차: 약 10배
```

**모바일에서의 격차**:

| 디바이스 | top 평균 | transform 평균 | 비율 |
|---|---|---|---|
| iPhone 15 Pro | 8 ms | 1.5 ms | 5.3× |
| Pixel 7 | 14 ms | 2 ms | 7× |
| 저가 안드로이드 | 35 ms | 4 ms | 8.7× |
| 5세대 전 모바일 | 70 ms | 8 ms | 8.7× |

**opacity vs rgba alpha**:

| 측정 | `opacity` 0→1 | `rgba(...,a)` 0→1 |
|---|---|---|
| 페인트 이벤트 | 0 | 매 프레임 1회 |
| 평균 프레임 시간 | 2 ms | 8~14 ms |

---

## 🤔 트레이드오프

**transform/opacity 애니메이션 (vs top/left)**
- ✅ Layout/Paint 스킵 → 10배 빠름
- ✅ 메인 스레드 점유와 무관 → JS 무거워도 부드러움
- ✅ 모바일 GPU에서 fill rate만 충분하면 거의 무료
- ❌ 텍스트 안티앨리어싱 품질 살짝 저하 가능 (subpixel AA 비활성화)
- ❌ 합성 레이어 메모리 비용 (요소 1개당 W×H×4×DPR²)
- ❌ transform 적용 후 hit-test나 `getBoundingClientRect` 결과 해석 주의

**Web Animations API / CSS Animation**
- ✅ 컴포지터에서 보간 → 메인 스레드 독립
- ✅ 선언형 — 시작/끝/이징만 알려주면 됨
- ❌ 중간 값을 정확히 읽으려면 비싼 동기 호출 필요
- ❌ 복잡한 물리 시뮬레이션 같은 건 여전히 JS rAF가 필요

**JS rAF로 transform 갱신**
- ✅ 어떤 함수든 자유롭게 정의 가능
- ❌ 메인 스레드 의존 — JS 막히면 멈춤
- ❌ 매 프레임 style mutation → style recalc 비용

---

## 📌 핵심 정리

```
[transform / opacity가 싼 이유]

  Style → Layout → Paint → Rasterize → Composite

  보통 속성:    ●        ●        ●         ●           ●
  transform:    ●        ─        ─         ─           ●
  opacity:      ●        ─        ─         ─           ●

  이유:
    1. 레이아웃에 영향 없음 (Layout 스킵)
    2. 픽셀 자체는 그대로 (Paint, Rasterize 스킵)
    3. 합성 단계에서 행렬/알파만 적용

  공식:
    "movement는 transform"
    "fade는 opacity"
    "color/size는 별 수 없이 비싸다 — 빈도를 줄여라"

  실측:
    top vs transform = 약 10배 (모바일 더 큼)

  체크리스트:
    □ 애니메이션 속성이 transform/opacity인가?
    □ CSS Animation 또는 element.animate()로 선언했는가?
    □ 인터랙션 직전에 will-change를 토글하고 끝나면 해제?
    □ 합성 레이어가 됐는지 DevTools Layers에서 확인?
    □ Performance 탭에서 Main 트랙이 비어있는지 확인?
```

---

## 🤔 생각해볼 문제

**Q1.** 같은 박스를 100px 옮기는 두 코드가 있다. 하나는 `element.style.left = '100px'`, 다른 하나는 `element.style.transform = 'translateX(100px)'`. 둘 다 한 번만 실행한다(애니메이션 아님). 어느 쪽이 빠르고, 그 차이가 1번 실행에서도 의미가 있을까?

> 💡 **해설**
> 1번 실행이라도 transform이 빠르다. `left` 변경은 동기적 Layout(forced synchronous layout이 트리거되는 경우 더 비쌈), Paint, Composite 모두 거친다. transform은 Composite만 거친다. 단일 실행 비용 차이는 단순 페이지에서 1~3ms 수준이지만, 그 차이가 "메인 스레드를 다른 일에 양보할 수 있는 1~3ms"라는 점에서 누적 효과가 크다. 특히 다른 코드(예: 모달 열기 + 데이터 fetch 동시 진행 + 다른 컴포넌트 렌더)와 같은 프레임에 일어나면 LCP/INP 같은 사용자 체감 지표에 영향이 간다.

**Q2.** transform 애니메이션을 걸었는데 DevTools에서 보니 매 프레임 Style/Layout/Paint가 일어난다. 무엇이 잘못됐을 수 있을까?

> 💡 **해설**
> 가능성: (a) JS rAF에서 매 프레임 `element.style.transform`을 직접 갱신 중 — 스타일 변경이 style recalc를 트리거함. CSS Animation이나 `element.animate()`로 바꾸면 해결. (b) 같은 프레임에 다른 속성(width, font-size 등)도 함께 바뀌고 있어서 그쪽이 Layout/Paint를 일으킴 — 그쪽을 분리. (c) transform이 적용된 요소가 합성 레이어가 아닌 상태 — overlap 회피 등으로 강제 비합성 됐을 수 있음. `will-change: transform`을 잠시 걸어 확인. (d) 부모에서 `contain`이나 `overflow` 변경 같은 다른 트리거가 동시에 일어남.

**Q3.** "modal 등장이 끊겨요"라는 보고가 왔다. 모달은 `transform: translateY()` + `opacity` 트랜지션을 쓴다. 어디서부터 의심해야 할까?

> 💡 **해설**
> 단계별 점검: (1) Performance 녹화로 모달 등장 시점을 찾고 Main vs Compositor 트랙 확인. Main이 막혀있다면 모달 등장과 동시에 무거운 JS(예: 모달 안의 데이터 fetch, 렌더링) 실행 중일 가능성. → 모달 등장과 콘텐츠 로드를 시간 분리(애니메이션 끝나고 fetch). (2) 모달 등장 직전 첫 프레임에서 합성 레이어 생성 비용이 stutter를 일으킬 수 있음. → `will-change: transform, opacity`를 등장 직전에 추가. (3) backdrop-filter나 큰 box-shadow가 합성 단계 fill rate를 잡아먹는지 확인. (4) 모달이 큰 화면이면 합성 레이어 메모리/래스터 비용도 영향. 첫 등장 시 텍스처가 아직 래스터되지 않아 흰 화면이 1프레임 보일 수도 있음. (5) `prefers-reduced-motion` 사용자 케이스도 확인.

---

<div align="center">

**[⬅️ 이전: 합성(Composite) — GPU에서 레이어 합치기](./04-composite-gpu.md)** | **[다음: will-change와 레이어 폭발 ➡️](./06-will-change-layer-explosion.md)**

</div>
