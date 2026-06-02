# Web Worker로 오프로딩 — 메인 스레드에서 빼낼 수 있는 모든 것

---

## 🎯 핵심 질문

- Web Worker는 정확히 무엇을 별개로 가지는가? V8 isolate? 힙? 이벤트 루프?
- `postMessage`로 데이터를 전송할 때 복사가 일어나는가, 참조가 전달되는가?
- `Transferable Objects`는 어떻게 복사 없이 소유권을 옮기는가?
- 어떤 작업이 Worker로 가야 하고, 어떤 작업은 메인에 남아야 하는가?
- SharedArrayBuffer + Atomics는 왜 잘 안 쓰일까?

---

## 🔍 왜 이게 존재하는가

03번 문서에서 시간 슬라이싱으로 메인 스레드를 양보하는 법을 봤다. 하지만 한계가 분명하다.

- 양보 빈도가 잦으면 오버헤드가 본 작업보다 커진다
- 한 단위 작업이 짧지 않으면 슬라이싱 효과가 없다
- 코드가 비동기 흐름으로 변형되어 가독성이 떨어진다

근본 해결책은 **메인 스레드에서 그 작업을 아예 빼버리는 것**이다. 그게 Web Worker다.

Web Worker는 2009년 HTML5 표준의 일부로 정착했다. 별도 스레드에서 JS를 실행하되, **DOM 접근은 금지**한다. 이 단순한 제약 덕분에 멀티스레드 동기화 지옥을 피하면서 CPU 작업만 격리할 수 있다.

오늘날 워커가 적합한 작업은:

- 데이터 파싱 (큰 JSON, CSV, 마크다운, XML)
- 이미지/오디오 처리 (Canvas → OffscreenCanvas)
- 암호화/해싱 (crypto.subtle은 메인에서도 비동기지만 큰 데이터는 워커 권장)
- 텍스트 인덱싱/검색 (FlexSearch 같은 라이브러리)
- 가상화 리스트의 정렬/필터
- WebAssembly 무거운 연산

---

## 😱 흔한 오해 또는 잘못된 사용

**오해 1: "Worker는 무조건 빠르다"**

```js
// ❌ 1KB 데이터를 워커로 보내고 받는 비용 > 메인에서 직접 처리
const worker = new Worker('tiny-job.js');
worker.postMessage({ items: [1, 2, 3] });  // 직렬화
worker.onmessage = (e) => render(e.data);   // 또 직렬화
```

작은 작업은 워커 통신 비용(직렬화 + IPC + 역직렬화)이 본 작업보다 크다.

**오해 2: "큰 배열을 그냥 postMessage로 보내도 된다"**

```js
// ❌ 100MB 배열 → structured clone으로 복사됨 → 메인 스레드 점유
const huge = new Float32Array(25_000_000);  // 100MB
worker.postMessage({ data: huge });
// 메인 스레드: clone에 ~300ms 걸려 그동안 멈춤
```

`postMessage`의 기본 동작은 structured clone — **메모리를 통째로 복사한다**. 큰 데이터는 Transferable로 보내야 한다.

**오해 3: "Worker 안에서 DOM 조작이 가능하다"**

```js
// worker.js
// ❌ document is not defined
document.getElementById('result').textContent = 'done';
```

Worker는 DOM, `window`, `document` 접근 불가다. `self`, `fetch`, `crypto`, `IndexedDB`, `WebSocket` 등은 사용 가능.

**오해 4: "Worker는 자유롭게 많이 만들어도 된다"**

```js
// ❌ 각 아이템마다 새 워커 — 생성 비용 폭증
items.forEach(item => {
  const w = new Worker('proc.js');
  w.postMessage(item);
});
// Worker 생성: 5~50ms (JS 컨텍스트 + 스크립트 파싱)
```

Worker는 생성 자체가 비싸다. 풀(pool)로 재사용하거나, 하나의 워커에 여러 작업을 큐잉해야 한다.

---

## ✨ 올바른 이해와 패턴

**패턴 1: Transferable Objects로 zero-copy 전송**

```js
// ✅ ArrayBuffer 소유권 이전 — 복사 없음
const buffer = new ArrayBuffer(100 * 1024 * 1024);  // 100MB

worker.postMessage({ buffer }, [buffer]);  // ← 두 번째 인자: transfer list
// 이 줄 이후 메인의 buffer는 detached (byteLength === 0)
```

Transferable 가능한 타입:
- `ArrayBuffer`, `MessagePort`, `ImageBitmap`, `OffscreenCanvas`
- `ReadableStream`, `WritableStream`, `TransformStream` (브라우저 일부)
- `RTCDataChannel`, `VideoFrame`, `AudioData`

**패턴 2: Worker Pool**

```js
// ✅ N개 워커를 미리 만들고 라운드로빈
class WorkerPool {
  constructor(url, size = navigator.hardwareConcurrency || 4) {
    this.workers = Array.from({ length: size }, () => new Worker(url));
    this.idx = 0;
    this.pending = new Map();
    this.workers.forEach(w => {
      w.onmessage = ({ data }) => {
        const { id, result } = data;
        this.pending.get(id)?.(result);
        this.pending.delete(id);
      };
    });
  }
  run(payload, transfer = []) {
    const id = crypto.randomUUID();
    const w = this.workers[this.idx++ % this.workers.length];
    return new Promise(resolve => {
      this.pending.set(id, resolve);
      w.postMessage({ id, payload }, transfer);
    });
  }
}

const pool = new WorkerPool('./parse.js');
const results = await Promise.all(jsons.map(j => pool.run(j)));
```

**패턴 3: Comlink로 RPC처럼 사용**

```js
// ✅ Google의 Comlink — postMessage를 함수 호출처럼
// main.js
import * as Comlink from 'comlink';
const api = Comlink.wrap(new Worker('./api.js', { type: 'module' }));
const result = await api.heavyParse(text);

// api.js
import * as Comlink from 'comlink';
Comlink.expose({
  heavyParse(text) { return parse(text); }
});
```

**아키텍처 다이어그램**

```
┌─ Main Thread ──────────────┐    ┌─ Worker Thread ─────────────┐
│                            │    │                              │
│  V8 Isolate #1             │    │  V8 Isolate #2 (별개)        │
│  ┌─────────────────────┐   │    │  ┌──────────────────────┐   │
│  │ Heap (DOM, UI)      │   │    │  │ Heap (worker 자체)   │   │
│  └─────────────────────┘   │    │  └──────────────────────┘   │
│                            │    │                              │
│  Event Loop #1             │    │  Event Loop #2 (별개)        │
│  ┌─────────────────────┐   │    │  ┌──────────────────────┐   │
│  │ click, rAF, paint   │   │    │  │ message, fetch, ...  │   │
│  └─────────────────────┘   │    │  └──────────────────────┘   │
│                            │    │                              │
│  postMessage(data) ────────┼───►│  onmessage = (e) => ...      │
│                            │    │                              │
│  onmessage = (e) => ... ◄──┼────┼──── postMessage(result)      │
│                            │    │                              │
│  DOM access: ✅            │    │  DOM access: ❌              │
│                            │    │  Network: ✅                 │
│                            │    │  IndexedDB: ✅               │
└────────────────────────────┘    └──────────────────────────────┘
              ▲                                     ▲
              └─────── IPC (Chromium Mojo) ─────────┘
                   structured clone 또는 transfer
```

---

## 🔬 내부 동작 원리

**Worker는 별도의 V8 Isolate**

V8에서 isolate는 GC, 힙, 컴파일러를 모두 가진 완전 독립된 실행 환경이다. Worker마다 새 isolate가 생성된다 — 이게 격리의 본질이다.

```cpp
// 의사코드 - Blink WorkerThread::InitializeOnWorkerThread
void WorkerThread::Initialize() {
  isolate_ = v8::Isolate::New(create_params);
  global_scope_ = new WorkerGlobalScope(isolate_);
  event_loop_ = new EventLoop(isolate_);
  // 이제 이 스레드는 메인과 완전히 분리됨
}
```

**postMessage의 두 모드**

1. **Structured Clone (기본)**: 메인 isolate의 객체를 직렬화 → IPC → Worker isolate에서 역직렬화. O(N) 메모리 + O(N) 시간.

2. **Transfer**: ArrayBuffer 등의 backing store 포인터만 이동. O(1).

```
[Structured Clone 흐름]
  Main:    obj ──serialize──► bytes ──IPC──► bytes ──deserialize──► obj'
                              ↑                                       ↑
                          시간 O(N)                                시간 O(N)

[Transfer 흐름]
  Main:    ArrayBuffer ──point ownership──► Worker's ArrayBuffer
           (detached)                       (alive)
                              ↑
                          시간 O(1) — 포인터만 이동
```

**SharedArrayBuffer + Atomics**

진짜 공유 메모리도 가능하다. `SharedArrayBuffer`는 두 isolate가 같은 메모리 영역을 본다.

```js
const sab = new SharedArrayBuffer(1024);
worker.postMessage(sab);  // 양쪽 모두 같은 메모리 참조
const view = new Int32Array(sab);
Atomics.add(view, 0, 1);  // 원자적 연산
Atomics.wait(view, 0, 0); // 조건 변수
```

하지만:

- **Spectre 취약점** 때문에 `Cross-Origin-Opener-Policy`와 `Cross-Origin-Embedder-Policy` 헤더 필수 (cross-origin isolated state)
- 동기화 코드 복잡도가 일반 멀티스레드 수준으로 폭증
- 실제로는 WebAssembly + threads 컨텍스트에서 주로 쓰임 (Emscripten pthreads 등)

**Worker 종류**

```
Dedicated Worker      한 페이지 전용, new Worker()
Shared Worker         여러 탭/페이지 공유, SharedWorker (Safari 미지원)
Service Worker        오프라인/푸시/네트워크 가로채기, 별도 lifecycle
Worklet               렌더링 파이프라인 hook (Paint Worklet, Audio Worklet)
```

---

## 💻 실험으로 확인하기

100MB 배열을 정렬하는 작업으로 메인 vs 워커 vs transfer 비교.

```html
<button id="main-sort">Main Thread Sort</button>
<button id="worker-copy">Worker Sort (clone)</button>
<button id="worker-xfer">Worker Sort (transfer)</button>
<div id="status"></div>

<script>
const N = 25_000_000;
function makeData() {
  const buf = new Float32Array(N);
  for (let i = 0; i < N; i++) buf[i] = Math.random();
  return buf;
}

const worker = new Worker('sort-worker.js');

document.getElementById('main-sort').onclick = () => {
  const data = makeData();
  const t0 = performance.now();
  data.sort();
  status.textContent = `Main: ${(performance.now() - t0).toFixed(0)}ms 동안 화면 멈춤`;
};

document.getElementById('worker-copy').onclick = () => {
  const data = makeData();
  const t0 = performance.now();
  worker.postMessage({ data });  // structured clone
  worker.onmessage = () => {
    status.textContent = `Worker(clone): 총 ${(performance.now() - t0).toFixed(0)}ms`;
  };
};

document.getElementById('worker-xfer').onclick = () => {
  const data = makeData();
  const t0 = performance.now();
  worker.postMessage({ data }, [data.buffer]);  // ← transfer
  worker.onmessage = () => {
    status.textContent = `Worker(xfer): 총 ${(performance.now() - t0).toFixed(0)}ms`;
  };
};
</script>

<!-- sort-worker.js -->
<!--
self.onmessage = ({ data: { data } }) => {
  data.sort();
  self.postMessage({ data }, [data.buffer]);
};
-->
```

**DevTools Performance에서 관찰**

- Main: 8000ms 단일 Long Task, 그동안 클릭/스크롤 모두 무시됨
- Worker(clone): 메인에 ~300ms clone task, 그 후 메인 자유 (사이에 paint 가능)
- Worker(xfer): 메인에 거의 작업 없음, 사용자 즉시 인터랙션 가능

Performance 패널의 "Main"과 "Worker" 트랙이 분리되어 표시되며, Worker 트랙에서 정렬 작업이 진행되는 동안 메인 트랙에는 paint와 input handler가 정상 동작하는 게 보인다.

---

## ⚡ 성능 임팩트

| 시나리오 | Main JS time | 메인 차단 시간 | INP |
|---------|-------------|----------------|-----|
| 동기 정렬 (100MB) | 8000ms | 8000ms | 8000ms+ |
| Worker + clone | 300ms (clone) | 300ms | ~300ms |
| Worker + transfer | <5ms | <5ms | <50ms |

**postMessage 비용 측정 (M1 MacBook 기준)**

| 데이터 크기 | structured clone | transfer (zero-copy) |
|------------|-----------------|---------------------|
| 1 KB | <0.1ms | <0.05ms |
| 1 MB | ~3ms | <0.05ms |
| 100 MB | ~300ms | <0.05ms |
| 1 GB | ~3000ms (OOM 위험) | <0.1ms |

**언제 워커가 손해인가?**

- 작업 < 5ms: 통신 비용이 본 작업보다 큼
- 작업 결과로 DOM을 즉시 만들어야 함: 결과 직렬화 비용 추가
- 매우 잦은 호출 (60Hz+): 메시지 큐 부담

**OffscreenCanvas + Worker**

Canvas 렌더링을 워커로 빼는 강력한 패턴:

```js
const canvas = document.querySelector('canvas');
const offscreen = canvas.transferControlToOffscreen();
worker.postMessage({ canvas: offscreen }, [offscreen]);
// 워커에서 그리면 메인 스레드 완전히 자유
```

차트 라이브러리, WebGL 게임에서 큰 효과 (예: Figma는 무거운 캔버스 작업의 상당 부분을 워커로 처리).

---

## 🤔 트레이드오프

**Worker 사용**

- ✅ 메인 스레드 완전 해방 → INP 즉시 개선
- ✅ 멀티코어 활용 (코어 수만큼 병렬)
- ✅ 메모리 격리로 안정성 향상
- ❌ 통신 오버헤드 (특히 작은 작업)
- ❌ DOM 접근 불가 — 결과는 메인으로 다시 보내야 함
- ❌ 디버깅 복잡도 (별도 dev tools, 콜 스택 분리)
- ❌ 빌드 설정 추가 (Vite/webpack에서 worker 처리)

**Transferable Objects**

- ✅ 데이터 크기 무관 O(1) 비용
- ✅ GC 압박 감소
- ❌ 원본이 detach됨 — 메인에서 그 데이터 더 못 씀
- ❌ Plain object는 transfer 불가 (ArrayBuffer 기반만)

**SharedArrayBuffer**

- ✅ 진정한 zero-copy 공유
- ✅ WebAssembly threads 가능
- ❌ COOP/COEP 헤더 필수 (배포 복잡)
- ❌ Race condition을 직접 다뤄야 함
- ❌ DOM 격리 원칙과 잘 안 맞음

---

## 📌 핵심 정리

```
┌─ Chapter 6-4 정리 ────────────────────────────────────────┐
│                                                            │
│ 1. Worker = 별도 V8 isolate + 별도 이벤트 루프            │
│    - DOM 접근 X, fetch/Crypto/IDB ✅                      │
│                                                            │
│ 2. postMessage 두 모드:                                    │
│    - Structured clone (기본): O(N) 복사                   │
│    - Transfer (zero-copy): O(1), 원본 detach              │
│                                                            │
│ 3. Transferable 가능:                                      │
│    ArrayBuffer, OffscreenCanvas, ImageBitmap,             │
│    MessagePort, ReadableStream                            │
│                                                            │
│ 4. Worker 적합 작업:                                       │
│    파싱, 정렬, 압축, 해싱, 이미지/오디오 처리,           │
│    텍스트 인덱싱, WASM 무거운 연산, OffscreenCanvas      │
│                                                            │
│ 5. Worker 부적합:                                          │
│    DOM이 자주 필요한 작업, 5ms 미만 작업,                │
│    60Hz+ 잦은 통신                                        │
│                                                            │
│ 6. 패턴: Worker Pool + Comlink + Transfer                 │
│                                                            │
│ 7. SharedArrayBuffer는 강력하지만 거의 WASM 전용          │
│                                                            │
└────────────────────────────────────────────────────────────┘
```

---

## 🤔 생각해볼 문제

**Q1.** 메인 스레드에서 100MB ArrayBuffer를 워커로 transfer한 직후, 메인에서 그 buffer를 다시 읽으려 하면 어떻게 되는가?

> 💡 **해설**
> 빈 ArrayBuffer가 된다. `buffer.byteLength === 0`이고, 그 위에 만든 TypedArray view도 모두 detached 상태가 된다. View에 접근하면 `TypeError: Cannot perform %TypedArray%.prototype.set on a detached ArrayBuffer` 등의 에러가 난다. 만약 메인에서도 그 데이터가 필요하다면 (a) 미리 복사본을 만들어두거나 (b) SharedArrayBuffer를 쓰거나 (c) 결과를 다시 transfer로 받아와야 한다.

**Q2.** Worker를 한 번 만드는 비용이 5~50ms라면, 정말 짧은 작업을 처리할 때 워커를 매번 새로 만드는 것과 풀에서 재사용하는 것 중 무엇이 유리한가? 손익분기점은?

> 💡 **해설**
> 거의 항상 풀 재사용이 유리하다. 손익분기점은 (워커 생성 비용 / 평균 작업 시간) ≈ (작업 횟수)이다. 예를 들어 생성 비용 10ms, 작업당 1ms라면 10번 이상 호출하는 순간부터 풀이 유리. 또한 워커 생성은 JS 컴파일/파싱 비용이 들고, 메모리 사용량도 늘어난다. 보통 `navigator.hardwareConcurrency`(보통 4~16)만큼 미리 만들어두고 round-robin이 표준이다.

**Q3.** "Worker에서 DOM 접근이 안 되니까 React 컴포넌트 렌더링을 워커로 옮길 수는 없다"는 통념이 있다. 실제로 Worker에서 React를 돌리는 게 가능한가?

> 💡 **해설**
> 부분적으로 가능하다. React의 reconciliation(가상 DOM diff)은 순수 JS 연산이므로 워커에서 돌 수 있다. 실제로 `react-dom`의 일부를 우회해 워커에서 fiber tree를 만들고, 결과 변경 사항만 메인으로 보내 적용하는 실험적 라이브러리(예: react-worker-dom)가 있었다. 하지만 (1) 이벤트 핸들러 시스템과 (2) ref가 가리키는 DOM 노드 때문에 통합이 까다롭다. 대신 React 18의 Concurrent Mode가 메인에서 시간 슬라이싱으로 비슷한 효과를 낸다. 워커는 "React가 만들 데이터"를 준비하는 데 쓰는 게 현실적이다 — 파싱, 정렬, 변환은 워커, 렌더링은 메인.

---

<div align="center">

**[⬅️ 이전: 작업 분할 — Long Task 쪼개기](./03-long-task-splitting.md)** | **[다음: DOM 변경 비용 ➡️](./05-dom-mutation-cost.md)**

</div>
