# 합성 레이어 — Compositing Layers

---

## 🎯 핵심 질문

- "합성 레이어"는 정확히 무엇이고, 일반 DOM 요소와 어떻게 다른가?
- 어떤 조건에서 브라우저가 요소를 별도 레이어로 자동 승격(promote)시키는가?
- 한 페이지에 합성 레이어는 보통 몇 개나 만들어지는가? 너무 많으면 왜 문제인가?
- DevTools Layers 패널에서 레이어 트리를 어떻게 시각화하고 분석하는가?
- "레이어 = 성능 좋음"이라는 단순 등식이 왜 항상 맞지는 않는가?

---

## 🔍 왜 이게 존재하는가

이전 문서에서 봤듯, Paint는 Display List를 만든다. 이걸 그대로 GPU로 보내면 단일 거대한 비트맵이 된다. 문제는 — 화면이 1픽셀이라도 바뀌면 그 비트맵 전체를 다시 만들어야 한다.

스크롤만 떠올려보자. 1080p 화면이 한 프레임에 50픽셀씩 움직인다고 페이지 전체(2~5MB 비트맵)를 재생성하면 60fps는커녕 30fps도 어렵다. 그래서 브라우저는 페이지를 **여러 개의 비트맵(레이어)**으로 쪼개 GPU 메모리에 보관해 두고, 매 프레임마다 GPU 컴포지터가 그 비트맵들을 **위치만 옮겨서** 다시 합친다.

이 "독립적으로 비트맵화되어 GPU에 상주하는 그리기 단위"가 **합성 레이어(Compositing Layer)**다. Chrome 내부에선 `cc::Layer`(혹은 `PictureLayer`)로 표현된다.

합성 레이어의 가치는 두 가지다.

1. **재페인트 없는 변형.** 레이어의 위치/회전/투명도만 바뀌면 비트맵을 새로 만들 필요 없이 GPU가 행렬만 바꿔 합성한다. → 다음 문서들에서 다룰 "transform/opacity가 싼 이유".
2. **메인 스레드 없이 동작.** 스크롤이나 합성 애니메이션은 컴포지터 스레드만으로 처리되므로, 메인 스레드가 JS로 바빠도 부드럽다.

대신 대가도 명확하다. 레이어 하나마다 **GPU 메모리**가 들고(폭/높이 × 4 bytes), 합성 단계의 **draw call**과 **텍스처 업로드**가 늘어난다. 그래서 브라우저는 "꼭 필요한 것만 자동 승격"하는 휴리스틱을 갖고 있다.

---

## 😱 흔한 오해 또는 잘못된 사용

**오해 1: "모든 요소에 `transform: translateZ(0)` 걸면 빨라진다"**

```css
/* ❌ 2010년대 중반 모바일 최적화 글에서 유행한 안티패턴 */
* {
  transform: translateZ(0);
  -webkit-transform: translateZ(0);
  will-change: transform;
}
```

이 한 줄이면 모든 요소가 레이어로 승격된다. 결과: GPU 메모리가 수백 MB로 폭발하고, 모바일에선 OOM으로 탭이 죽거나, 컴포지터가 수천 개 레이어를 매 프레임 합성하느라 오히려 느려진다. "레이어 폭발(layer explosion)"의 전형. 다음다음 문서(06)에서 자세히 다룬다.

**오해 2: "내가 만들면 합성 레이어다"**

```html
<!-- ❌ position: fixed만 줘도 무조건 레이어가 만들어진다고 착각 -->
<div style="position: fixed; top: 0;">헤더</div>
```

Chrome은 예전에 `position: fixed`를 자동으로 레이어 승격시켰지만, 현재(Slimming Paint v2 이후)는 그렇지 않다. **합성 결정(compositing decision)**은 paint property tree와 페이지 전체의 합성 후보 분석에 따라 동적으로 이뤄진다. fixed라고 레이어가 생긴다는 보장은 없다.

**오해 3: "레이어 수가 많을수록 부드럽다"**

레이어가 많아질수록 GPU 컴포지터가 매 프레임 합성해야 할 텍스처가 많아진다. 모바일 GPU에서 100개 이상의 합성 레이어는 합성 자체로 5~10ms를 소모해 60fps 예산(16.67ms)을 압박한다.

**오해 4: "레이어로 만들면 페인트 비용이 0이 된다"**

승격된 레이어도 처음엔 페인트해야 한다(rasterize). 내용이 바뀌면 다시 페인트한다. 레이어는 **변형(transform/opacity) 비용을 줄이지**, 페인트 비용을 없애지 않는다.

---

## ✨ 올바른 이해와 패턴

레이어 승격이 자동으로 일어나는 주요 조건(Chrome 기준):

```
[Auto Layer Promotion 트리거]

  1. 3D transform 또는 perspective
     transform: translate3d(0,0,0), translateZ(0), rotateY(0)

  2. <video>, <canvas> (특정 모드), <iframe> (cross-origin 등)

  3. CSS 애니메이션/트랜지션 진행 중인 opacity, transform, filter

  4. will-change: transform | opacity | filter | top | left ...
     (브라우저에 "곧 바뀔 거야" 힌트)

  5. position: fixed (스크롤 컨테이너에 따라 조건부)

  6. opacity < 1 + 합성된 자손이 있을 때 (overlap 회피)

  7. filter, backdrop-filter, mix-blend-mode 사용

  8. 오버레이/오버랩 휴리스틱 — 이미 레이어인 요소를 가리는 요소
```

**의도된 승격 패턴**:

```css
/* ✅ 애니메이션이 시작되기 직전에만 힌트 주기 */
.modal {
  /* 평소엔 will-change 없음 */
}
.modal.opening {
  will-change: transform, opacity;
  animation: slideIn 200ms ease-out;
}
.modal.opened {
  /* 애니메이션 끝나면 will-change 제거 */
  will-change: auto;
}
```

```
[레이어 트리 예시]

  RootLayer (페이지 전체)
   ├─ ScrollingContentsLayer
   │   ├─ Layer: header (position: fixed)
   │   ├─ Layer: video.hero (HTMLVideoElement)
   │   ├─ PaintLayer (in-flow content, 합성 안됨)
   │   │   ├─ 일반 div들 (단일 비트맵에 모임)
   │   │   └─ ...
   │   └─ Layer: modal (will-change: transform)
   └─ OverlayScrollbarLayer
```

비합성 요소들은 가장 가까운 합성 부모의 비트맵에 함께 페인트된다. 즉 **"합성 레이어 = GPU 텍스처 1개"**, 그 안엔 수많은 비합성 요소가 함께 들어있을 수 있다.

---

## 🔬 내부 동작 원리

Blink/cc의 합성 파이프라인:

```
[메인 스레드 — Blink]

  LayoutObject Tree
        │
        ▼
  PaintLayer Tree           ← "그리는 단위" (z 순서 결정용)
        │
        ▼ (CompositingInputs 계산)
  Compositing Reasons 결정  ← 각 PaintLayer가 합성될 이유 비트마스크
        │
        ▼
  PaintArtifactCompositor
        │  paint chunks를 cc::Layer로 묶음
        ▼
  cc::LayerTreeHost ─────────────► Commit
                                       │
[컴포지터 스레드 — cc]                ▼
                              cc::LayerTreeHostImpl
                                  ├─ PictureLayerImpl
                                  ├─ SurfaceLayerImpl (video/iframe)
                                  └─ ...
                                       │
                                       ▼
                                  GPU에 텍스처 commit
```

**CompositingReasons**는 비트마스크 enum이다. 예: `k3DTransform`, `kActiveTransformAnimation`, `kWillChangeTransform`, `kVideo`, `kBackdropFilter`, `kOverlap`, `kAssumedOverlap`, `kPerspective`. 이 비트가 하나라도 켜지면 그 PaintLayer는 합성 후보다.

**Overlap 휴리스틱**이 헷갈리는 부분이다. 합성된 레이어 A가 있고, A를 시각적으로 가리는 위치에 일반 요소 B가 있다면, B를 비합성으로 두면 B를 A 아래에 그릴 방법이 없다(A는 별도 텍스처라). 그래서 브라우저는 B도 강제로 합성한다. 이 연쇄가 의도치 않은 레이어 폭발의 원인 1순위다.

**PaintLayer vs cc::Layer**는 자주 혼동된다.
- **PaintLayer**: Blink의 "stacking을 가진 페인트 단위". 거의 모든 positioned element / opacity / transform / SVG root 등에 만들어진다. 합성과 무관.
- **cc::Layer**: 실제 GPU 텍스처. PaintLayer 중 합성 조건을 만족한 것만 cc::Layer가 된다. 대응 관계는 1:N이 아니라 N:M에 가깝다(같은 cc::Layer에 여러 PaintLayer의 페인트가 묶이기도 한다).

---

## 💻 실험으로 확인하기

**1) Layers 패널 열기**

DevTools → `Cmd+Shift+P` → "Show Layers". 페이지의 모든 합성 레이어가 3D로 분리되어 보인다. 각 레이어를 클릭하면:
- **메모리 사용량** (예: `1366 × 768 × 4 = 4.1 MB`)
- **합성 이유**(Compositing Reasons)가 표시됨. "Has an active opacity animation", "Overlaps other composited content" 등

**2) Layer Borders로 어떤 요소가 레이어인지 확인**

`Cmd+Shift+P` → "Show layer borders".
- **주황색 보더**: 합성 레이어 경계
- **파란 격자**: 타일 경계 (다음 문서)
- **노란색**: 콘텐츠가 부족해 타일이 비어있음

**3) 의도적으로 승격시키고 비교**

```html
<div id="box">박스</div>
<button onclick="document.getElementById('box').style.willChange='transform'">
  승격
</button>
```

Layers 패널을 열어둔 상태에서 버튼을 누르면 새 레이어가 추가되는 걸 볼 수 있다.

**4) FPS Meter + GPU 메모리**

`Cmd+Shift+P` → "Show frames per second (FPS) meter". GPU 메모리 사용량이 함께 표시된다. `* { will-change: transform; }`를 임시로 걸어보면 메모리가 어떻게 폭증하는지 즉시 확인 가능.

---

## ⚡ 성능 임팩트

| 시나리오 | 레이어 수 | GPU 메모리 | 컴포지트 시간 |
|---|---|---|---|
| 단순 블로그 글 | 3~8 | ~10 MB | 0.5 ms |
| 일반 SaaS 대시보드 | 15~40 | 30~80 MB | 1~2 ms |
| 무거운 SPA (잘 만든 경우) | 50~100 | 100~200 MB | 2~4 ms |
| `* { will-change }` 남발 | 500+ | 500MB~1GB | 8~15 ms |
| 모바일 OOM 임계 | — | ~300MB (디바이스마다) | 탭 강제 종료 |

**메모리 공식 근사치**: `레이어 메모리(byte) ≈ width × height × 4 × DPR²`.
예: 1080p, DPR 2인 모바일에서 전체 화면 크기 레이어 1개 = 1080 × 1920 × 4 × 4 ≈ **31.6 MB**.

100개의 작은 레이어(평균 200×200) = 100 × 200 × 200 × 4 × 4 ≈ **64 MB**. 작아 보여도 합치면 무겁다.

---

## 🤔 트레이드오프

**자동 승격 휴리스틱 (현 Chrome 방식)**
- ✅ 개발자가 신경 안 써도 비디오/애니메이션은 자동 최적화
- ✅ 새 합성 휴리스틱이 추가되면 코드 변경 없이 혜택
- ❌ 어떤 요소가 왜 레이어가 됐는지 추적이 어려움
- ❌ 휴리스틱 변경 시 같은 코드가 버전 간 성능이 달라짐

**명시적 승격 (`will-change`)**
- ✅ 인터랙션 시작 직전에 GPU 준비 → 첫 프레임 stutter 제거
- ✅ 의도가 코드에 드러남
- ❌ 평소에도 메모리 점유 → 항상 켜두면 손해
- ❌ 토글 타이밍을 잘못 잡으면 매번 레이어 생성/파괴 비용

**합성 레이어 자체**
- ✅ transform/opacity 애니메이션 거의 공짜
- ✅ 스크롤이 메인 스레드 없이 부드러움
- ❌ GPU 메모리 비용
- ❌ 텍스트 안티앨리어싱 품질이 살짝 떨어질 수 있음(subpixel AA가 LCD 픽셀 격자에 맞지 않음 → Chrome은 일정 조건에서 비활성화)

---

## 📌 핵심 정리

```
[합성 레이어 (Compositing Layer)]

  정의: GPU 메모리에 상주하는 독립 비트맵 = cc::Layer

  자동 승격 조건:
    • 3D transform / perspective
    • <video>, <canvas>, cross-origin <iframe>
    • 진행 중인 transform/opacity/filter 애니메이션
    • will-change: transform | opacity | filter ...
    • filter, backdrop-filter, mix-blend-mode
    • overlap 휴리스틱(이미 레이어인 것을 가리는 요소)

  비용:
    • GPU 메모리 = W × H × 4 × DPR²
    • 컴포지트 단계 draw call 증가
    • 너무 많으면 컴포지터 자체가 병목

  관찰:
    DevTools Layers 패널, Layer Borders,
    Compositing Reasons, GPU 메모리 미터

  핵심:
    "레이어 = transform/opacity 공짜 만드는 카드"
    "단, 카드를 너무 많이 들면 GPU가 무너짐"
```

---

## 🤔 생각해볼 문제

**Q1.** 한 페이지에 비디오 요소 하나만 있는데, Layers 패널을 보니 비디오 외에도 그 비디오 옆에 있는 평범한 `<div>` 4~5개가 합성 레이어로 잡혀 있다. 왜?

> 💡 **해설**
> Overlap(또는 assumed overlap) 휴리스틱 때문이다. `<video>`가 별도 레이어(GPU 텍스처)이고, 그 위에 시각적으로 겹치는 일반 div들이 있다면, 그 div들을 비합성으로 두면 비디오 위에 그릴 방법이 없다. 그래서 브라우저가 그 div들도 강제 승격시킨다. 해결책: 비디오를 다른 일반 콘텐츠와 z축으로 겹치지 않게 배치하거나, 의도적으로 div들을 비디오 아래에 두거나, `contain: paint`로 격리하는 방법이 있다.

**Q2.** `will-change: transform`을 미리 걸어두면 첫 프레임 stutter가 사라진다는 글을 보고 모든 카드에 걸었는데, 오히려 스크롤이 느려졌다. 이유와 해결법은?

> 💡 **해설**
> `will-change`는 합성 레이어를 생성시킨다. 카드 100개 × 평균 화면 1/4 크기라면, 모바일 DPR 3 기준으로 GPU 메모리가 수백 MB 폭증한다. 더 나쁜 건, 100개 레이어를 매 프레임 합성하느라 컴포지터 스레드 자체가 병목이 된다는 점이다. 해결: `will-change`는 인터랙션이 시작되기 직전(예: hover, focus, 클릭 시점)에 동적으로 추가하고 끝나면 제거하는 패턴을 써야 한다. 06번 문서에서 다루는 "레이어 폭발"의 전형 사례.

**Q3.** Layers 패널에서 어떤 div가 합성 이유로 "Has an active opacity animation"이라고 나왔다. 그런데 그 div는 지금 아무 애니메이션도 안 보인다. 왜?

> 💡 **해설**
> CSS `@keyframes`나 `transition`이 정의되어 있어 컴포지터가 "곧 합성될 가능성"으로 판단하고 미리 승격해둔 경우, 또는 `animation-play-state: paused`로 멈춰있어도 합성 결정엔 영향을 줄 수 있다. 또 `opacity: 0`인 상태도 합성될 수 있고, JS로 트리거되는 Web Animations API의 짧은 애니메이션이 끝났지만 cleanup이 늦어 잠시 남아있는 경우도 있다. Performance 탭에서 그 시점의 frame을 찍어 합성 이유의 정확한 발생 시점을 추적하면 명확해진다.

---

<div align="center">

**[⬅️ 이전: 페인트 — Draw Call 목록 생성](./01-paint-and-draw-calls.md)** | **[다음: 래스터화 — Rasterization ➡️](./03-rasterization.md)**

</div>
