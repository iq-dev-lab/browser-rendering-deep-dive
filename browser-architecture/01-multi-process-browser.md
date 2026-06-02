# 멀티프로세스 브라우저 — 왜 탭 하나가 죽어도 브라우저는 멀쩡한가

---

## 🎯 핵심 질문

- 왜 현대 브라우저는 단일 프로세스가 아니라 수십 개의 프로세스로 쪼개져 있는가?
- "Site Isolation"이 등장한 진짜 이유는 무엇이며, Spectre 사태와 어떻게 연결되는가?
- 프로세스 간 통신(IPC)에 Chromium이 Mojo라는 새 IPC를 만든 이유는?
- 한 탭이 무한 루프에 빠지거나 크래시 났을 때, 다른 탭이 살아남는 메커니즘은?
- 메모리·CPU·배터리 비용을 치르면서까지 멀티프로세스를 유지하는 이유는?

---

## 🔍 왜 이게 존재하는가

### 문제 1: 한 탭이 죽으면 브라우저 전체가 죽었다

2008년 이전의 브라우저(IE6, Firefox 2)는 **모든 탭, 모든 플러그인, UI까지 하나의 프로세스**에서 동작했다. 결과는 비참했다.

```
[ 단일 프로세스 브라우저 (Legacy) ]

┌────────────────────────────────────────────┐
│  Browser Process (PID 1234)                │
│ ┌────────┬────────┬────────┬────────────┐ │
│ │ Tab A  │ Tab B  │ Tab C  │ UI / 메뉴  │ │
│ │ (JS)   │ (Flash)│ (DOM)  │            │ │
│ └────────┴────────┴────────┴────────────┘ │
│                                            │
│  Tab B의 Flash가 크래시 → 전체 PID 1234 사망 │
│  → A, C, UI까지 같이 죽음                  │
└────────────────────────────────────────────┘
```

플래시 한 번 죽으면 작성 중이던 메일도 같이 날아갔다. 메모리 누수도 모든 탭에 누적됐다.

### 문제 2: 같은 프로세스 = 같은 주소 공간 = 메모리를 서로 읽을 수 있다

`bank.com`과 `evil.com`이 같은 프로세스 안에서 돌면, OS 입장에서는 둘을 구분할 수 없다. JS는 샌드박스 안에 갇혀 있어도, **렌더러 자체에 버그가 있으면 (Use-After-Free, OOB read 등)** `evil.com`의 JS가 `bank.com`의 DOM/쿠키/세션 토큰을 메모리에서 긁어갈 수 있었다.

2018년 Spectre/Meltdown이 터지면서 이 위협은 이론에서 현실이 됐다. 사이드 채널만 있으면 **JIT된 JS만으로** 같은 프로세스의 메모리를 추측해낼 수 있었다.

### 해법: OS의 프로세스 격리를 빌려 쓰자

OS는 이미 수십 년간 검증된 격리 메커니즘(가상 메모리, 권한 분리)을 가지고 있다. Chromium은 2008년 출시 때부터 **각 탭(정확히는 각 사이트)을 독립된 OS 프로세스**로 띄우는 길을 택했다.

```
[ 멀티프로세스 브라우저 (Modern Chromium) ]

┌─────────────────┐   ┌─────────────────┐   ┌─────────────────┐
│ Browser Process │   │ Renderer (A)    │   │ Renderer (B)    │
│ PID 1000        │   │ PID 1001        │   │ PID 1002        │
│ - UI, 탭 관리   │◄──┤ bank.com        │   │ evil.com        │
│ - 네트워크 권한 │   │ (Sandboxed)     │   │ (Sandboxed)     │
└────────┬────────┘   └─────────────────┘   └─────────────────┘
         │ Mojo IPC
         ├──────────────────┐
         ▼                  ▼
┌─────────────────┐   ┌─────────────────┐
│ GPU Process     │   │ Network Process │
│ PID 1003        │   │ PID 1004        │
└─────────────────┘   └─────────────────┘
```

---

## 😱 흔한 오해 또는 잘못된 사용

### 오해 1: "탭 하나당 프로세스 하나"

```js
// 잘못된 멘탈 모델
// 탭 10개 = 프로세스 10개?
const tabs = 10;
const processes = tabs; // ❌ 틀림

// 실제로는:
// - iframe도 cross-origin이면 별도 프로세스
// - 같은 사이트의 여러 탭은 프로세스 공유 가능
// - 시스템 메모리에 따라 process-per-site-instance 모드로 전환
```

`chrome://process-internals/`를 열어보면, 탭 5개에 프로세스 23개가 떠 있는 경우가 흔하다. 광고 iframe, OAuth 팝업, 임베드된 YouTube 모두 각자 프로세스를 쓴다.

### 오해 2: "postMessage는 그냥 함수 호출이다"

```js
// 같은 origin인 줄 알고 동기적으로 기대하는 코드
iframe.contentWindow.postMessage({type: 'GET_DATA'}, '*');
const data = iframe.dataReceived; // ❌ undefined!
```

Cross-origin iframe과의 `postMessage`는 사실 **Mojo IPC를 거쳐 다른 프로세스로 직렬화된 메시지를 보내는 것**이다. 동기 호출은 불가능하고, 항상 비동기다.

### 오해 3: SharedArrayBuffer로 어디든 메모리를 공유할 수 있다

```js
// Spectre 이후로 깨진 가정
const sab = new SharedArrayBuffer(1024);
// cross-origin iframe과 공유? ❌
// COOP/COEP 헤더 없으면 SharedArrayBuffer 자체가 생성 안 됨
```

Site Isolation은 SharedArrayBuffer마저 막아버렸다. 같은 프로세스 안에 들어가지 못하면 메모리를 공유할 방법이 없다.

---

## ✨ 올바른 이해와 패턴

Chromium의 프로세스 구조는 명확한 책임 분담을 가진다.

```
┌──────────────────────────────────────────────────────────────┐
│                    BROWSER PROCESS (1개)                     │
│  - 유일하게 "전체 권한" 보유                                  │
│  - UI (주소창, 탭, 메뉴), 디스크 I/O 게이트키퍼              │
│  - 자식 프로세스들의 부모, 라이프사이클 관리                  │
└──────┬─────────────┬────────────┬──────────────┬─────────────┘
       │             │            │              │
       ▼             ▼            ▼              ▼
┌─────────────┐ ┌──────────┐ ┌─────────┐ ┌──────────────┐
│ Renderer    │ │ GPU      │ │ Network │ │ Utility      │
│ (사이트당 N)│ │ Process  │ │ Service │ │ (Audio,      │
│             │ │ (1개)    │ │ (1개)   │ │  Storage,    │
│ - Blink     │ │          │ │         │ │  Print 등)   │
│ - V8        │ │ - WebGL  │ │ - HTTP  │ │              │
│ - Sandboxed │ │ - 합성   │ │ - 캐시  │ │              │
└─────────────┘ └──────────┘ └─────────┘ └──────────────┘
   No syscalls    Limited        No DOM     Task별 격리
```

### 핵심 원칙

1. **권한 분리(Principle of Least Privilege)**: 렌더러는 디스크에 직접 못 쓴다. 네트워크도 못 연다. 파일을 읽으려면 Browser Process에 IPC로 요청해야 한다.
2. **장애 격리(Fault Isolation)**: 렌더러가 SIGSEGV로 죽어도 Browser Process가 살아있어, "이런! 페이지가 응답하지 않습니다" 화면을 보여주고 탭만 재로드한다.
3. **사이트 격리(Site Isolation)**: eTLD+1(예: `google.com`)이 다르면 무조건 다른 프로세스. cross-origin iframe도 OOPIF(Out-of-Process iframe)로 분리된다.

---

## 🔬 내부 동작 원리

### Mojo IPC: Chromium이 새 IPC를 만든 이유

기존 Chrome IPC(`IPC::Message`)는 채널 기반이라 모든 메시지가 Browser Process를 거쳐야 했다. 렌더러-GPU 직접 통신도 Browser를 우회할 수 없었다. Mojo는 이를 해결했다.

```cpp
// Mojo interface 정의 (.mojom 파일)
// services/network/public/mojom/url_loader_factory.mojom
interface URLLoaderFactory {
  CreateLoaderAndStart(
      pending_receiver<URLLoader> loader,
      int32 request_id,
      URLRequest request,
      pending_remote<URLLoaderClient> client);
};
```

빌드 타임에 이 mojom이 C++/JS/Java 바인딩으로 컴파일된다. 렌더러는 인터페이스 핸들만 들고 있으면 어떤 프로세스의 구현이든 호출할 수 있다.

```cpp
// 렌더러에서 네트워크 요청 (의사코드)
mojo::Remote<network::mojom::URLLoaderFactory> factory;
browser_interface_broker_->GetInterface(factory.BindNewPipeAndPassReceiver());

factory->CreateLoaderAndStart(
    loader.BindNewPipeAndPassReceiver(),
    request_id,
    std::move(request),
    std::move(client));
// → 메시지가 Mojo pipe를 통해 Network Process로 직접 전달됨
//   Browser Process 우회 가능 (성능 이득)
```

### 사이트 격리: SiteInstance와 RenderProcessHost

```
URL 입력 (https://mail.google.com/...)
    │
    ▼
[ Browser Process ]
GetSiteForURL() → "https://google.com" (eTLD+1)
    │
    ▼
SiteInstance::CreateForURL(site)
    │
    ├─ 기존 RenderProcessHost가 같은 site를 호스팅? → 재사용
    └─ 없음 → 새 RenderProcessHost 생성 → fork/exec renderer
                                           (chrome --type=renderer)
```

`chrome://process-internals/`에서 SiteInstance, BrowsingInstance, 그리고 각 프로세스가 호스팅하는 site URL을 직접 볼 수 있다.

### 크래시는 어떻게 격리되나

```cpp
// Browser Process: 자식 프로세스 모니터링 (의사코드)
void RenderProcessHostImpl::OnChildDisconnected() {
  // Mojo 파이프가 끊김 = 렌더러 죽음
  for (auto& observer : observers_)
    observer.RenderProcessExited(this, info);

  // 해당 프로세스가 호스팅하던 모든 RenderFrameHost에
  // "Aw, Snap!" 페이지 표시 요청
  for (auto* frame : frames_)
    frame->ShowCrashedPage();
}
```

Browser Process는 죽지 않으므로 사용자 입력, 다른 탭, 네트워크 큐는 멀쩡히 살아있다.

---

## 💻 실험으로 확인하기

### 실험 1: chrome://process-internals/ 관찰

```
1. Chrome에서 chrome://process-internals/ 접속
2. 다른 탭에서 다음을 열기:
   - https://www.google.com
   - https://www.youtube.com
   - https://news.ycombinator.com
3. process-internals 새로고침 → SiteInstance마다 다른 PID 확인
```

### 실험 2: cross-origin iframe이 별도 프로세스인지 확인

```html
<!-- parent.html (https://example.com에서 서빙) -->
<!DOCTYPE html>
<html>
<body>
  <h1>Parent: example.com</h1>
  <iframe src="https://other-site.com/child.html"></iframe>
  <script>
    // Chrome 작업 관리자 (Shift+Esc)에서 두 개의 별도 프로세스로 표시됨
    console.log('Parent PID는 child PID와 다름');
  </script>
</body>
</html>
```

Chrome 작업 관리자(`Shift+Esc`)를 열면 "Subframe: https://other-site.com"이 별도 프로세스로 나타난다.

### 실험 3: 한 탭의 무한 루프가 다른 탭에 영향 없는지

```html
<!-- tab1.html: 의도적으로 메인 스레드 멈춤 -->
<script>
  while (true) {} // 메인 스레드 정지
</script>
```

이 탭만 멈추고, 다른 탭에서 스크롤·클릭은 멀쩡히 작동한다. (메인 스레드는 멈췄지만 컴포지터 스레드는 살아있어 스크롤도 부분적으로 동작 — 02 문서 참조)

---

## ⚡ 성능 임팩트

| 항목 | 단일 프로세스 | 멀티프로세스 (Site Isolation ON) |
|---|---|---|
| 빈 탭 1개 메모리 | ~50MB | ~80~150MB (프로세스 오버헤드) |
| 탭 10개 (다른 사이트) | ~200MB | ~800MB~1.5GB |
| 한 탭 크래시 영향 | 전체 사망 | 해당 탭만 |
| cross-origin postMessage 지연 | ~0.01ms (함수 호출) | 0.1~0.5ms (IPC 직렬화) |
| 시작 시간 | 빠름 | 프로세스 fork 비용 +50~100ms |

**구글 발표(2019)**: Site Isolation 도입으로 메모리 사용량이 평균 **9~13% 증가**했지만, Spectre 클래스 공격을 차단했다.

**실측 팁**: `chrome://memory-internals/`로 프로세스별 RSS, PSS를 정확히 측정할 수 있다.

---

## 🤔 트레이드오프

### ✅ 장점
- **보안**: OS 레벨 격리로 한 사이트의 메모리 침해가 다른 사이트로 전파되지 않음
- **안정성**: 렌더러 크래시가 브라우저 전체로 번지지 않음
- **병렬성**: 멀티코어 CPU 활용 (탭마다 다른 코어에 스케줄링)
- **GC 격리**: 한 사이트의 V8 GC pause가 다른 사이트에 영향 없음

### ❌ 단점
- **메모리 오버헤드**: 프로세스마다 V8 힙, Blink 객체, IPC 버퍼 중복
- **시작 비용**: 새 사이트 방문 시 fork/exec 지연 (50~100ms)
- **IPC 비용**: cross-process postMessage는 직렬화 필요
- **공유 자원 어려움**: SharedArrayBuffer는 COOP/COEP 필요
- **저사양 기기**: Android Chrome은 메모리 부족 시 process-per-site-instance를 완화함

---

## 📌 핵심 정리

```
┌─────────────────────────────────────────────────────────────┐
│ MULTI-PROCESS BROWSER — 5초 요약                            │
├─────────────────────────────────────────────────────────────┤
│ 1. Browser / Renderer / GPU / Network / Utility 5종 분리   │
│    - Browser만 전권, 나머지는 샌드박스                      │
│                                                             │
│ 2. Site Isolation = "eTLD+1마다 별도 프로세스"              │
│    - Spectre 차단의 핵심                                    │
│    - cross-origin iframe도 OOPIF로 분리                     │
│                                                             │
│ 3. Mojo IPC                                                 │
│    - .mojom 인터페이스 기반 타입 안전 IPC                  │
│    - Browser를 우회한 직접 통신 가능 (성능)                │
│                                                             │
│ 4. 비용: 메모리 +10%, 시작 +100ms                          │
│    이득: 보안 + 안정성 + 멀티코어 활용                      │
│                                                             │
│ 5. 확인: chrome://process-internals/                        │
│         Shift+Esc (작업 관리자)                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 🤔 생각해볼 문제

**Q1.** 같은 도메인 `app.example.com`의 탭 5개를 열었다. 프로세스는 몇 개 뜰까? 그리고 그 이유는?

> 💡 **해설**
> 기본 모드(process-per-site-instance)에서는 같은 SiteInstance를 공유하는 탭들이 같은 프로세스를 쓸 수 있지만, 새 탭이 `window.open()`이 아니라 사용자가 직접 연 것이라면 별도 BrowsingInstance가 되어 각자 프로세스가 뜬다. 따라서 사용자가 주소창에 직접 5번 입력했다면 5개 프로세스가 생긴다. 반면 `target="_blank"`로 같은 origin 링크를 연 경우엔 같은 BrowsingInstance에 속해 프로세스를 공유할 수 있다. `chrome://process-internals/`에서 BrowsingInstance ID를 확인하면 명확하다.

**Q2.** Mojo IPC가 직렬화/역직렬화 비용이 있는데, 왜 모든 cross-process 호출에 이 비용을 감수하는가? 공유 메모리로 더 빠르게 할 수는 없었나?

> 💡 **해설**
> 공유 메모리는 빠르지만 격리를 깬다. 두 프로세스가 같은 메모리를 보면, 한쪽이 그 메모리에 악의적 데이터를 심어 다른 쪽의 파싱 로직을 공격할 수 있다(예: type confusion). Mojo의 직렬화는 사실상 **신뢰 경계에서의 검증 단계**다. 다만 대용량 데이터(이미지 비트맵, 비디오 프레임)는 공유 메모리(`mojo::ScopedSharedBufferHandle`)를 쓰되, 메타데이터만 직렬화하는 하이브리드 패턴을 쓴다. GPU 프로세스로 텍스처를 넘길 때가 대표적이다.

**Q3.** 모바일(Android Chrome)에서는 데스크톱과 달리 Site Isolation을 일부 사이트에만 적용한다. 왜?

> 💡 **해설**
> 모바일은 RAM이 2~4GB로 제한적이라, 모든 사이트를 별도 프로세스로 띄우면 OOM(Out of Memory)으로 백그라운드 탭이 줄줄이 죽고 사용자 경험이 망가진다. 그래서 Android Chrome은 **"민감한 사이트"** — 로그인 인증을 통과한 적이 있는 사이트, 결제 사이트 등 — 만 격리하는 적응형 정책을 쓴다. 데스크톱은 RAM이 충분하니 strict 모드를 기본으로 한다. 보안 수준과 리소스 사이의 정책적 타협이며, `chrome://flags`에서 `#site-isolation-trial-opt-out`으로 토글 가능하다.

---

<div align="center">

**[다음: 렌더러 프로세스 내부 ➡️](./02-renderer-process-internals.md)**

</div>
