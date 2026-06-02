# 래스터화 — Rasterization

---

## 🎯 핵심 질문

- Paint(Display List)와 Rasterize(픽셀 비트맵)는 정확히 어디서 갈리는가?
- 왜 브라우저는 레이어를 **타일(256×256)** 단위로 쪼개서 래스터화하는가?
- CPU 래스터와 GPU 래스터(Out-of-Process Rasterization)의 차이와 트레이드오프는?
- Chrome이 "Skia + GPU 백엔드"로 래스터를 한다는 게 실제 어떻게 일어나는가?
- DevTools에서 타일 경계와 래스터 활동을 어떻게 관찰하는가?

---

## 🔍 왜 이게 존재하는가

Display List는 "그리기 명령의 시퀀스"이지 픽셀이 아니다. GPU 컴포지터가 합성하려면 픽셀(텍스처)이 필요하다. 그래서 그리기 명령을 실제 픽셀로 굽는 단계가 필요하다. 이게 **래스터화(Rasterization)**다.

여기서 두 가지 결정적인 설계 선택이 있다.

**1. 왜 한 레이어를 통째로 래스터하지 않고 타일로 쪼개는가?**

뷰포트가 1080×1920(모바일 세로)인데 페이지 전체 길이가 10000px이라면, 스크롤 가능한 콘텐츠 레이어는 1080×10000짜리다. 비트맵으로 만들면 1080×10000×4 ≈ 41MB. 페이지 진입 즉시 41MB를 GPU에 올리면 비용도 비싸고, 사용자가 끝까지 스크롤하지 않으면 낭비다.

타일(보통 **256×256**, 모바일은 512×512)로 쪼개면:
- **보이는 영역만** 우선 래스터(visible-first)
- **뷰포트 주변 일부 prefetch**(스크롤 대비)
- **바뀐 타일만** 재래스터(부분 무효화)
- 워커 스레드에서 **병렬 래스터** 가능

**2. 왜 GPU 래스터화가 따로 있는가?**

전통적으로 래스터는 CPU에서 Skia가 SkBitmap에 그렸다. 하지만 모바일에서 CPU는 비싸고 GPU는 더 빠르다. 현대 Chrome은 가능한 한 GPU 래스터화(OOP-R: Out-of-Process Rasterization)를 쓴다. GPU 프로세스에서 Skia가 GPU(OpenGL ES, Metal, Vulkan, Dawn) 백엔드로 직접 텍스처에 그린다.

이걸 분리하는 이유는 **메인 스레드를 보호하기 위해서**다. JS가 메인 스레드를 점유해도, 컴포지터 스레드 → 래스터 워커 → GPU 프로세스 경로로 픽셀이 만들어지므로 스크롤이 안 끊긴다.

---

## 😱 흔한 오해 또는 잘못된 사용

**오해 1: "Paint와 Rasterize는 같은 거다"**

DevTools Performance 탭에서 'Paint' 이벤트만 보고 "5ms네 괜찮네"라고 안심하기 쉽다. 그러나 그 옆엔 보통 'Rasterize Paint' 또는 'Composite Layers'가 따로 있고, 이쪽이 훨씬 무거울 수 있다. Paint는 명령 기록, Rasterize는 픽셀 생성. 별개의 비용이다.

**오해 2: "거대한 단일 이미지가 작은 이미지 여러 개보다 빠르다"**

```html
<!-- ❌ 4000×3000 단일 이미지 -->
<img src="huge-poster.jpg">
```

이 한 장이 들어간 레이어는 (실제 표시 영역이 작더라도) 백킹 저장소가 거대해질 수 있고, 모바일 GPU에 한 번에 올리지 못해 다중 타일에 걸쳐 비싼 래스터를 유발한다. 또 GPU 텍스처 최대 크기(보통 4096 또는 8192px) 한계에 걸리면 더 잘게 분할되며 여러 패스를 거친다.

**오해 3: "그림이 작으니 페인트 영역도 작겠지"**

```css
/* ❌ 화면 끝에서 끝까지 box-shadow */
.card { box-shadow: 0 0 40px rgba(0,0,0,0.5); }
```

그림자는 박스 바깥으로 40px 펼쳐진다. 페인트 영역 = 박스 + 그림자 외곽. 그림자가 다른 레이어 위까지 침범하면 그 레이어들의 타일까지 무효화시킨다.

---

## ✨ 올바른 이해와 패턴

```
[래스터화의 전체 그림]

  Display List (Paint Artifact)
        │
        ▼ Tiling
  ┌─────┬─────┬─────┬─────┐
  │ T00 │ T10 │ T20 │ T30 │  ← 각 256×256
  ├─────┼─────┼─────┼─────┤
  │ T01 │ T11 │ T21 │ T31 │
  ├─────┼─────┼─────┼─────┤
  │ T02 │ T12 │ T22 │ T32 │
  └─────┴─────┴─────┴─────┘
        │
        ▼ Visible-first scheduling
  ┌─────┬─────┐
  │ T11 │ T21 │ ← 화면에 보이는 타일 우선
  └─────┴─────┘
        │
        ▼ 워커 스레드 (또는 GPU 프로세스)
  Skia가 Display List 재생 → SkSurface → 텍스처
        │
        ▼
  cc::TileManager가 컴포지터에 텍스처 전달
```

**현대 Chrome의 기본**: GPU 래스터화 + OOP-R(GPU 프로세스 안). DevTools 콘솔에서 `chrome://gpu`로 확인 가능.

```
Compositing: Hardware accelerated
Rasterization: Hardware accelerated on all pages
OOP Rasterization: Enabled
```

**좋은 패턴**:

```css
/* ✅ 이미지에 적절한 크기 지정 → 타일 효율적 */
.hero {
  width: 100%;
  aspect-ratio: 16/9;
  background: url("hero.webp") center/cover;
  /* 또는 <img loading="lazy" decoding="async"> */
}

/* ✅ contain으로 페인트/래스터 영역 격리 */
.widget {
  contain: layout paint;
}

/* ✅ content-visibility로 화면 밖 콘텐츠 래스터 스킵 */
.section {
  content-visibility: auto;
  contain-intrinsic-size: 1px 500px;
}
```

`content-visibility: auto`는 화면 밖에 있을 때 그 요소의 layout, paint, rasterize를 전부 스킵한다. 긴 페이지에서 효과가 크다.

---

## 🔬 내부 동작 원리

```
[Chrome cc(Chromium Compositor)의 래스터 파이프라인]

  Compositor 스레드
        │
        ▼
  PictureLayerImpl
   └─ DisplayItemList (SkPicture로 기록)
        │
        ▼ TilingSet 관리
  PictureLayerTiling
   ├─ 해상도(scale)별 타일 매트릭스
   └─ 각 Tile = TileResolution(low/high) + 우선순위
        │
        ▼ RasterTaskQueue
  TileManager
   ├─ 우선순위 정렬 (보이는 것 우선)
   ├─ Required for activation / draw
   └─ RasterTask 생성
        │
        ▼ 워커 풀(CPU) 또는 GPU 프로세스(GPU)
  RasterBufferProvider
   ├─ OneCopyRasterBufferProvider (CPU 래스터, GPU 업로드)
   ├─ ZeroCopyRasterBufferProvider (SharedMemory + GPU)
   └─ GpuRasterBufferProvider (OOP-R, GPU에서 직접)
        │
        ▼ Skia
  SkSurface → SkCanvas.drawPicture()
   백엔드: GrDirectContext (GL/Metal/Vulkan/Dawn)
        │
        ▼
  cc::ResourceProvider에 텍스처 등록
        │
        ▼
  Compositor가 draw에 사용
```

**핵심 구성요소**:

- **PictureLayer**: 합성 레이어 중 페인팅 가능한 콘텐츠를 가진 것. `DisplayItemList`를 `SkPicture`로 변환해 보관.
- **Tiling**: 한 레이어를 LOD(level of detail)별로 여러 해상도로 갖기도 함. 핀치 줌 시 저해상도 타일을 즉시 보여주고 고해상도를 비동기로 채운다.
- **TileManager**: 메모리 예산(GPU 메모리 한도) 내에서 어떤 타일을 살리고 버릴지 결정. 보이지 않는 타일은 evict.
- **OOP-R**: GPU 프로세스 안에서 Skia가 GPU 텍스처에 직접 그린다. 래스터 결과가 곧 텍스처이므로 별도 업로드가 없다(메모리 대역폭 절약).

**Skia의 역할**: Chrome의 2D 그래픽 라이브러리. `SkPicture`는 그리기 명령 기록, `SkCanvas`는 명령 실행 인터페이스, `GrDirectContext`는 GPU 백엔드 핸들. 현대 Skia는 GL 외에 Metal(macOS/iOS), Vulkan, Dawn(WebGPU의 D3D/Metal 추상)을 지원한다.

---

## 💻 실험으로 확인하기

**1) Layer Borders로 타일 격자 보기**

DevTools → `Cmd+Shift+P` → "Show layer borders".
- **파란색 격자**: 타일 경계 (보통 256×256, 모바일은 512×512)
- **주황색**: 합성 레이어 경계
- **노란색**: 타일이 일부만 콘텐츠가 있을 때

**2) Paint Flashing으로 무효화 영역 보기**

`Cmd+Shift+P` → "Show paint flashing rectangles".
- 작은 요소를 바꿨을 때 깜빡이는 영역이 그 타일 전체로 번지면, 그 타일이 통째로 재래스터됐다는 뜻.

**3) GPU 가속 상태 확인**

```
chrome://gpu
```

"Rasterization: Hardware accelerated on all pages", "OOP Rasterization: Enabled"가 보이면 GPU 래스터 사용 중.

**4) Performance 탭의 래스터 트랙**

Performance 탭에서 Capture screenshots를 켜고 녹화한 뒤, "Raster" 트랙을 펼치면 각 RasterTask가 어느 워커에서 얼마나 걸렸는지 보인다. 메인 스레드의 'Paint'와 별도로 'Rasterize Paint' 또는 'Decode Image', 'Resize Image' 같은 항목도 함께 등장.

```js
// 페이지 진입 후 일정 시간 동안의 GPU 메모리 변화 추적
// chrome://tracing 에서 'cc', 'viz', 'gpu' 카테고리 켜고 녹화
```

**5) `content-visibility` 효과 측정**

```html
<section style="content-visibility: auto; contain-intrinsic-size: 500px;">
  <!-- 긴 콘텐츠 -->
</section>
```

DevTools Performance에서 스크롤 녹화 시 'Rasterize' 시간이 눈에 띄게 줄어든다.

---

## ⚡ 성능 임팩트

| 시나리오 | CPU 래스터 | GPU 래스터(OOP-R) |
|---|---|---|
| 단순 텍스트 페이지 (한 타일) | 1~3 ms | 0.5~1 ms |
| 그라데이션 + 그림자 가득 | 8~20 ms | 2~5 ms |
| 1080p 풀스크린 비디오 프레임 | 15~30 ms | 1~2 ms (대부분 직접 텍스처) |
| 4K 이미지 디코딩 후 첫 래스터 | 40~80 ms | 10~20 ms |
| 핀치 줌 새 LOD 생성 | 60~120 ms | 20~40 ms |

**메모리**: 한 타일(256×256, DPR 2 가정) = 256 × 256 × 4 × 4 ≈ 1MB. 뷰포트에 보이는 타일 ~20개 = 20MB. 뷰포트 주변 prefetch까지 더하면 50~100MB는 흔히 사용.

**Image decoding**도 종종 래스터 비용에 포함되어 측정된다. `decoding="async"`, `loading="lazy"`로 메인 스레드와 디코딩을 분리하면 LCP가 개선되는 사례가 흔하다.

---

## 🤔 트레이드오프

**타일링 (vs 단일 비트맵)**
- ✅ 부분 무효화 → 바뀐 영역만 다시 래스터
- ✅ 보이는 영역 우선 → 첫 페인트 빠름
- ✅ 워커 스레드 병렬화
- ❌ 타일 경계 처리(특히 anti-aliasing) 살짝 복잡
- ❌ 너무 작은 타일은 오버헤드(컨텍스트 스위칭, 텍스처 핸들 관리)

**GPU 래스터 (OOP-R) vs CPU 래스터**
- ✅ 빠름(특히 그라데이션, 셰이더 기반 효과)
- ✅ 메인 스레드와 GPU 프로세스 분리 → 보안 + 안정성
- ✅ 래스터 결과가 곧 GPU 텍스처 → 업로드 비용 0
- ❌ 일부 효과(복잡한 마스크, 일부 필터)는 CPU 폴백 필요
- ❌ 드라이버 버그로 인한 렌더링 차이 가능 (각 GPU 벤더별 회피 코드 존재)
- ❌ GPU 메모리 압박 시 텍스처 evict → 다시 래스터 부담

**content-visibility / contain**
- ✅ 화면 밖 콘텐츠 비용 0에 가까움
- ❌ 검색(Cmd+F), 탭 포커스 순회 등 일부 UX에서 깜빡임 가능
- ❌ 크기 추정(`contain-intrinsic-size`)이 맞지 않으면 스크롤바 점프

---

## 📌 핵심 정리

```
[Rasterization 요약]

  입력:  Display List(SkPicture) + 타일 좌표
  출력:  픽셀 비트맵 (GPU 텍스처)
  실행:  컴포지터 스레드 → 워커/ GPU 프로세스 → Skia

  타일링:
    • 보통 256×256 (모바일 512×512)
    • 보이는 타일 우선, 메모리 예산으로 evict
    • 부분 무효화의 단위

  GPU 래스터(OOP-R):
    • GPU 프로세스 내 Skia가 GPU 백엔드(GL/Metal/Vulkan)로 직접 그림
    • 메인 스레드와 격리 → JS 점유해도 스크롤 부드러움
    • chrome://gpu 에서 활성화 확인

  최적화 키워드:
    content-visibility: auto
    contain: layout paint
    decoding="async", loading="lazy"
    적절한 이미지 크기 / aspect-ratio

  핵심:
    "Paint != Rasterize"
    "타일은 부분 무효화와 우선순위의 단위"
    "GPU 래스터는 메인 스레드를 살리는 길"
```

---

## 🤔 생각해볼 문제

**Q1.** 모바일에서 무한 스크롤 피드를 만들었다. 위로 100개 카드 스크롤한 뒤 다시 맨 위로 돌아오면, 위쪽 카드들이 잠깐 흰색으로 보였다가 채워진다. 왜 그러고, 무엇을 바꾸면 줄어들까?

> 💡 **해설**
> 메모리 예산을 넘긴 타일이 evict됐다가, 다시 보이게 되면 재래스터되는 동안 빈 텍스처(보통 흰색 또는 배경색)가 보이는 현상이다. 해결: (1) 카드를 작게 — 레이어 메모리 = W×H×4×DPR² 이므로 카드 크기를 줄이면 타일 메모리도 줄어 evict 빈도가 낮아짐. (2) `content-visibility: auto`로 화면 밖 콘텐츠를 비싸지 않은 placeholder로 만들기 — 어차피 화면 밖이면 래스터 안 하므로 evict와 무관. (3) 가상 스크롤(virtualization)로 DOM 자체를 줄이기. (4) 이미지 크기를 적정화해 디코딩+래스터 비용 절감.

**Q2.** `chrome://gpu`에서 "Rasterization: Software only"라고 나온다. 무슨 의미고, 무엇을 의심해야 하나?

> 💡 **해설**
> GPU 래스터가 비활성화되어 CPU에서만 래스터화하고 있다는 뜻. 흔한 원인: (a) GPU 드라이버가 블랙리스트에 올라있음 — 오래된 드라이버나 알려진 버그가 있는 GPU. (b) `--disable-gpu` 또는 `--disable-gpu-rasterization` 플래그 사용 중. (c) 헤드리스 / 가상머신 환경. (d) 일부 보안 정책(예: Battery saver 모드). 영향: 모든 래스터가 메인-컴포지터 스레드에서 일어나므로 모바일에서 특히 스크롤 더듬거림이 심해진다. 해결: 드라이버 업데이트, `chrome://flags`에서 GPU 관련 플래그 확인.

**Q3.** 큰 이미지(예: 8000×6000)를 `<img>`로 표시하니 첫 표시까지 한참 걸리고, 그 동안 다른 UI도 끊긴다. 어떤 과정을 거치고 어떻게 풀어야 할까?

> 💡 **해설**
> 흐름: (1) 네트워크 다운로드 — 수 MB. (2) Image decoding — 압축 해제해 원본 크기(8000×6000×4 ≈ 184MB) 가까운 메모리 사용. 이게 메인 스레드를 막을 수 있음. (3) Rasterize — 디코딩된 비트맵을 표시 영역에 맞춰 리샘플링해 타일에 그림. GPU 텍스처 최대 크기(예: 4096)를 넘으면 다중 패스. 해결: (a) 서버에서 표시 크기에 맞춘 srcset/sizes 제공(절대 8000×6000 그대로 내려주지 말 것). (b) `loading="lazy" decoding="async"`로 메인 스레드 보호. (c) WebP/AVIF로 디코딩 비용도 낮춤. (d) blur-up placeholder로 체감 속도 개선.

---

<div align="center">

**[⬅️ 이전: 합성 레이어 — Compositing Layers](./02-compositing-layers.md)** | **[다음: 합성(Composite) — GPU에서 레이어 합치기 ➡️](./04-composite-gpu.md)**

</div>
