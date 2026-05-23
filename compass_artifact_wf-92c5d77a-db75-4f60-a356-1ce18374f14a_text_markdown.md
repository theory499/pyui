# TermIxe Framework Selection — A Deep, RFC-Spec-Level Architectural Analysis of Electron, Tauri, Flutter Desktop, Qt, and .NET MAUI for an AI-Native Terminal/IDE

## TL;DR
- **For TermIxe specifically, the realistic shortlist is two frameworks: Tauri (lean, security-first, Rust-native AI sidecars) and Electron (mature, deep IDE/terminal precedent — VS Code, Cursor, Claude Desktop).** Flutter Desktop is a credible third for a single-codebase mobile+desktop story (AppFlowy is the proof point). Qt is technically excellent but UX-misaligned for a modern web-native IDE. .NET MAUI is **not** production-ready for a serious cross-platform desktop developer tool in 2026.
- **Every "GPU-accelerated, sub-2 ms input-latency" next-gen terminal/IDE in the market (Zed, Warp, Ghostty, Alacritty, WezTerm) has rejected all five of these frameworks** and written a custom Rust/Zig + GPU UI stack — none of these five can deliver terminal-grid GPU text rendering at 120 Hz. TermIxe must therefore choose between (a) accepting "good enough" web-grid performance via xterm.js inside Tauri/Electron, or (b) embedding a custom GPU renderer as a child surface (Tauri + wgpu sidecar is the path of least resistance).
- **Recommended path**: Build TermIxe on **Tauri v2** with (i) a Rust core that owns PTY management, LSP/DAP multiplexing, agentic tool-loop orchestration and llama.cpp/ONNX/MLX FFI, (ii) a web frontend using Monaco + xterm.js (or CodeMirror 6) with GPU canvas renderers, and (iii) optional native wgpu child windows for premium terminal rendering. Maintain Electron as a fallback for the first 6 months if the team is JS/TS-heavy and Rust skill ramp is risky.

## Key Findings

1. **IPC architecture decides AI-native viability.** TermIxe will run dozens of concurrent agent tool-loops, LSPs, PTYs and streaming LLMs. Electron's Mojo-over-named-pipe IPC and `MessagePort`-based shared process (used by VS Code) and Tauri's `ipc://localhost` custom-scheme HTTP IPC with Serde JSON are both production-proven; Flutter's platform channels have measurable serialization overhead (StandardMessageCodec, with ~42% iOS improvement after removing superfluous copies per Aaron Clarke's "Improving Platform Channel Performance in Flutter" on the Flutter blog); Qt's queued signals/slots are extremely fast in-process but cross-process IPC is left to the developer; MAUI has no first-class cross-process IPC story.
2. **Rendering: only Flutter (Impeller) and Qt (RHI) give you a true low-level GPU command stream from the framework itself.** Electron renders via Chromium Blink/cc/Skia (great web rendering, expensive memory). Tauri delegates to system WebView (inconsistent across Edge WebView2 / WKWebView / WebKitGTK). MAUI has no rendering pipeline of its own — it composes native UIKit/AppKit/WinUI3/Android views.
3. **The real-world reference apps are unambiguous.** Subagent-verified: VS Code, Cursor, Claude Desktop, Linear, Superhuman, Obsidian, LM Studio = **Electron**. Spacedrive = **Tauri 2**. Jan = **Electron (migrating to Tauri)**. ChatGPT macOS = **native SwiftUI**, ChatGPT Windows = **Electron-style wrapper**. AppFlowy = **Flutter + Rust via FFI/Protobuf**. Warp = **custom Rust + Metal UI framework** (which became GPUI). No major IDE or AI-native desktop app ships on Qt or .NET MAUI in 2026.
4. **Bundle/memory math is real but oversold.** A Hello-World Tauri app is ~3 MB on Windows/macOS; Electron is ~96 MB compressed and 120+ MB installed; Flutter desktop hello-world is ~38 MB RSS vs Electron ~100 MB RSS (GetStream benchmark). However, the Tauri team itself acknowledges (issue #5889) that shared-memory accounting overstates Electron's RSS disadvantage — when PSS is measured, WebKit WebView actually uses **>90 MB more** than Chromium in some workloads.
5. **AI-native FFI**: Tauri wins by a wide margin for embedding llama.cpp/ONNX/MLX. Rust crates (`llama-cpp-rs`, `ort`, `candle`) plug straight into the Tauri core; sidecar binaries (`shell:allow-execute` capability + `binaries/my-sidecar-$TARGET_TRIPLE` convention) make `llama-server` integration trivial. Electron achieves the same via Node native modules (N-API) but adds an extra process hop. Flutter's `dart:ffi` is excellent for direct C interop but the dependency cliff for ML libraries is steeper.
6. **Security model**: Tauri v2's capability-based ACL (per-window permission JSON in `src-tauri/capabilities/`) is the strongest default of any of the five frameworks. Electron is permissive by default and needs hand-hardening (`contextIsolation: true`, `sandbox: true`, CSP, preload scripts). MAUI/Qt rely on OS-level sandboxing.

---

## 1. Electron — Architecture at RFC Depth

### 1.1 Runtime & Process / IPC Architecture Internals

Electron is Chromium + Node.js fused into one binary with a custom process model on top of Chromium's `content/` layer. There is **one main process** (Node.js event loop, V8 isolate, owns native menus/windows via the Browser process role from Chromium), and **N renderer processes** (one Blink+V8 instance per `BrowserWindow`/`BrowserView`/webContents). Beyond these, Chromium provides a **GPU process** (single, hosts the compositor's GL/Metal/D3D context), **utility processes** (since Electron 22+, exposed by VS Code's `UtilityProcess` API contribution), and per-site **out-of-process iframes (OOPIFs)** when site isolation is on.

**IPC wire protocol — the part most developers do not understand.** Chromium has fully migrated from its legacy `IPC::Channel`/`base::Pickle` system to **Mojo**. Mojo is built on platform-native primitives (Unix domain sockets on macOS/Linux, named pipes on Windows) with a message-pipe abstraction. Each pipe is a typed bidirectional FIFO described by a `.mojom` IDL file that generates C++/JS/Java bindings. Per the official Chromium Mojo README, **"making a Mojo call is about 1/3 faster and uses 1/3 fewer context switches"** than the legacy IPC system. Each Content child process keeps **a single `IPC::Channel`** to the Browser process plus arbitrary Mojo message pipes for typed services (URLLoaderFactory, Storage APIs, Clipboard, etc.).

The Electron-level API (`ipcMain`/`ipcRenderer`/`MessageChannelMain`) sits on top of this. `ipcRenderer.invoke()` round-trips a message through the renderer's main thread, the V8 structured-clone serializer, the Mojo pipe to the browser process, and back. `MessagePort`s (`postMessage` with transferable ports) **bypass the contextBridge** and can establish a direct renderer↔renderer or renderer↔main channel — VS Code uses this aggressively for the shared process and PTY host. Payloads are V8 structured-clone encoded; large binary blobs are best transferred via `Uint8Array` to avoid copies (or via `BigBuffer` shared-memory under the hood for large payloads).

**Context isolation** runs the preload script in a separate V8 context from the loaded web content using V8's `Context` API (Worlds 0 = main, 999 = isolated preload). `contextBridge.exposeInMainWorld('api', {…})` proxies a sanitized object across the world boundary — proxied functions are wrapped, return values are structured-cloned, and crucially `ipcRenderer` cannot be exposed wholesale (PR #40330 closed this footgun).

**Threading.** Each renderer has at minimum: main thread (Blink + V8 + Node if `nodeIntegration` enabled), compositor thread, raster thread, IO thread, and ServiceWorker thread. Node.js itself has libuv's thread pool (default 4 threads, tunable via `UV_THREADPOOL_SIZE`) plus V8 worker threads via `worker_threads`. Heavy CPU work in the main process freezes the UI — agent loops should always live in utility processes or worker threads.

**VS Code reference architecture (the textbook for IDEs on Electron).** VS Code as of 2022+ runs: one main process (lifecycle, windows), one renderer per window (workbench, sandboxed since Electron 22), one hidden shared-process `BrowserWindow` (telemetry, extension management, storage), one **utility process** per extension host (one per window — added because VS Code needed `node-pty` and child_process out of the renderer), one **PTY host** utility process for the integrated terminal (`platform/terminal/node/ptyHostMain.ts`), and many spawned LSP/DAP processes. The renderer↔extension-host RPC is custom JSON-RPC over MessagePort with FIFO ordering. This is the architecture TermIxe should clone if it picks Electron.

### 1.2 Rendering Pipeline & UI Engine Internals

Electron renders through Chromium's full pipeline: HTML parser → DOM tree → style resolution (Blink's style engine) → layout (LayoutNG) → paint (PaintLayer tree) → **Skia** raster (per-tile) → **cc (Chromium Compositor)** scheduler on the compositor thread → command buffer → **GPU process** which calls ANGLE (D3D11 on Windows, Metal on macOS, OpenGL ES → desktop GL on Linux) for the actual draw. Text rendering goes through HarfBuzz shaping → FreeType/CoreText/DWrite glyph rasterization → Skia glyph cache.

For terminal/IDE use cases this means: GPU-accelerated canvas (xterm.js's WebGL renderer or the new WebGPU renderer) is the only way to get terminal-grid performance. Pure DOM rendering of a 10k-line code editor *with virtual scrolling* is fine (this is what Monaco does); pure DOM rendering of a fast-scrolling 1 Mbps terminal stream is not (this is why iTerm2 doesn't use DOM, and why Warp wrote its own Metal renderer).

### 1.3 Native Bindings, FFI & OS Integration Model

Three layers: (1) **Node.js built-ins** (`fs`, `net`, `child_process`, `worker_threads`) — full POSIX/Win32 access from the main process. (2) **Native modules** via N-API/Node-API, compiled with `node-gyp` and rebuilt for Electron's V8 ABI using `electron-rebuild` or `@electron/rebuild`. The canonical example is Microsoft's `node-pty`, which wraps the Windows ConPTY API (Win 1809+) and POSIX `openpty()`; VS Code's terminal and any Electron TermIxe build will depend on this. (3) **Electron's own modules** (`dialog`, `Menu`, `Tray`, `globalShortcut`, `powerMonitor`, `safeStorage`) wrapping native APIs from C++.

Pain point: **native module ABI churn**. Every Electron upgrade requires `electron-rebuild`. `node-pty` ships a compiled `pty.node` plus a `spawn-helper` binary — the latter must be unpacked from the ASAR archive (`asarUnpack: '**/*.node'` plus glob for `spawn-helper`), which is a well-documented packaging headache.

### 1.4 Bundle Size, Memory, Startup & Runtime

- **Bundle**: ~96 MB compressed, 120–200 MB installed (Chromium ~85 MB + Node ~25 MB + your JS).
- **Memory**: ~100 MB RSS for a hello-world (GetStream benchmark: 44.9 main + 26.1 helper + 18 GPU + 10.6 renderer). Real apps (Slack, Discord, VS Code with extensions) trend 300–800 MB+. The Tauri-vs-Electron memory gap is real but the Tauri team itself flagged in issue #5889 that shared memory is mismeasured; with PSS accounting, WebKit-based Tauri may actually use **more** memory than Chromium-based Electron in heavy web workloads.
- **Cold start**: 800 ms–2 s on a 2024 laptop. V8 snapshot loading is the main cost; Electron supports custom V8 snapshots via `electron-link`.
- **Battery**: significant. Chromium has well-known battery costs from compositor wakeups and JS GC.

### 1.5 Security & Updates

`contextIsolation: true` (default since Electron 12), `sandbox: true`, strict CSP, disable `nodeIntegration` in renderers, narrow `contextBridge` API. Auto-update via Squirrel.Mac/Squirrel.Windows or the newer `@electron/forge` + `@electron/updater`. Code signing is mandatory on macOS (notarization) and strongly recommended on Windows (SmartScreen). Supply-chain: npm dependency footprint is enormous and is the #1 security risk.

### 1.6 Developer-Tooling / IDE / Terminal Lens — Electron

Strongest precedent of any framework. **Monaco** (the editor library from VS Code), **xterm.js** (the terminal library from VS Code), **Tree-sitter WASM**, **Language Server Protocol** (Microsoft's own), **Debug Adapter Protocol** all assume an Electron-or-browser host. `node-pty` is the de facto cross-platform PTY library. Multi-window, split-pane, tab management is solved (VS Code, Atom, Theia). The downsides are RAM and battery, not capability.

### 1.7 AI-Native / Agentic Lens — Electron

`fetch` with SSE streaming works out of the box; WebSocket via standard browser API; gRPC via `@grpc/grpc-js` (Node-only, main/utility process). Local LLM integration: `node-llama-cpp` (N-API binding), `onnxruntime-node`, `@huggingface/transformers` (WASM/WebGPU). LM Studio, Claude Desktop, Cursor, Jan (current), and Linear are all Electron — this is the most battle-tested AI-native stack today. Boris Cherny of the Claude Code team explained the choice on Hacker News (news.ycombinator.com/item?id=47106368): **"Some of the engineers working on the app worked on Electron back in the day, so preferred building non-natively. It's also a nice way to share code so we're guaranteed that features across web and desktop have the same look and feel. Finally, Claude is great at it."** The downside is memory: a Claude/Cursor-class app idles at 400–800 MB.

---

## 2. Tauri — Architecture at RFC Depth

### 2.1 Runtime & Process / IPC Architecture Internals

Tauri ships with **two foundational Rust crates** that are not optional:
- **TAO** — a fork of `winit` extended with menu bar and system tray (the original `winit` maintainers rejected those features, so Tauri forked).
- **WRY** — "Webview Rendering librarY", a cross-platform WebView abstraction that wraps WebView2 (Edge/Chromium) on Windows, WKWebView on macOS/iOS, WebKitGTK on Linux, and Android System WebView.

Process model: **one Rust process** that hosts the application, plus **one OS-managed WebView process** per window (WebView2 runs in `msedgewebview2.exe` child processes; WKWebView in `com.apple.WebKit.WebContent`; WebKitGTK in a similar broker). There is no Node.js runtime. The Rust core uses an async runtime (Tokio by default for plugins) on its main thread plus user-spawned threads.

**IPC wire protocol — implementation-level detail.** Tauri implements two transports, registered during WebView initialization (per `crates/tauri/src/manager/webview.rs:274-279`):
1. **Primary**: a custom URI scheme `ipc://localhost` (on Windows, `http://ipc.localhost/`) handled by `crates/tauri/src/ipc/protocol.rs`. From JS, `invoke('cmd', args)` issues `fetch('ipc://localhost/cmd', { method: 'POST', body: serialized, headers: {'Tauri-Invoke-Key': key} })`. The Rust side parses headers and body in `parse_invoke_request()`, dispatches via the `InvokeHandler` (a boxed closure returned by `tauri::generate_handler![…]`), and writes the response back through the protocol handler.
2. **Fallback** (used when CSP blocks custom schemes): `window.ipc.postMessage(JSON.stringify(payload))` injected by WRY's `with_ipc_handler`. The Rust handler deserializes JSON via `serde_json`.

A randomly generated **invoke key** (`__TAURI__.invoke_key`) is injected into the page and must accompany every IPC request — this is Tauri's defense against arbitrary remote pages calling Rust commands.

Payloads default to JSON via Serde, but Tauri supports raw `ArrayBuffer`/`Uint8Array` bodies and `tauri::ipc::Response` for zero-copy binary responses (critical for streaming model tokens or audio). The **Channel** primitive (`tauri::ipc::Channel<T>`) provides an ordered, async one-way stream from Rust to JS — the recommended primitive for token-by-token LLM streaming.

**Tauri 2.0 mobile architecture** (officially shipped Oct 2024). For iOS, Tauri uses `swift-rs` to compile and link a Swift package into the Rust binary, exposing Swift APIs via FFI. For Android, it uses `jni-rs` to call Kotlin/Java. Plugins on iOS are Swift classes extending `Plugin` with `@objc` methods callable from Rust/JS; on Android they're Kotlin classes with the equivalent. This matters for TermIxe if a mobile companion is ever on the roadmap.

### 2.2 Rendering Pipeline & UI Engine Internals

Tauri does **not** render. Each WebView is the OS's own browser engine:
- **Windows**: WebView2, which is Edge/Chromium — same rendering pipeline as Electron (Blink/Skia/cc/ANGLE).
- **macOS**: WKWebView — WebKit, Core Animation compositing, Metal GPU. Has known divergences from Chromium in CSS support, font rendering and devtools.
- **Linux**: WebKitGTK — WebKit + Cairo + OpenGL/Vulkan. Lags behind Safari/Chrome on web platform features.
- **iOS/Android**: WKWebView / Android WebView.

This is Tauri's **single biggest architectural risk for TermIxe**: per-OS rendering inconsistency. A custom font in a code editor may rasterize subtly differently on Mac vs Linux. xterm.js's WebGL renderer works on all three but the GL extensions exposed differ. The vast majority of Tauri apps target Windows + macOS and treat Linux as best-effort for this reason.

### 2.3 Native Bindings, FFI & OS Integration

Native bindings are **first-class via Rust**, the most powerful FFI story of any of the five frameworks. The pattern is:
- **`#[tauri::command]`** functions take Serde-serializable args, return `Result<T, E>` where `T: Serialize, E: Serialize`. Registered via `tauri::generate_handler![cmd_a, cmd_b, …]`.
- **Plugins** package commands plus capability files (`tauri-plugin-fs`, `tauri-plugin-shell`, `tauri-plugin-store`, `tauri-plugin-sql`, `tauri-plugin-http`, etc.).
- **Sidecar binaries** (external binaries) declared via `bundle.externalBin` in `tauri.conf.json`; required to follow a `binaries/my-sidecar-$TARGET_TRIPLE` naming convention (e.g., `my-sidecar-x86_64-unknown-linux-gnu`); invoked from JS via `Command.sidecar('binaries/my-sidecar')` with explicit `shell:allow-execute` permission.

For TermIxe this means PTY management can use `portable-pty` (a pure-Rust pty crate, battle-tested in WezTerm), LSP/DAP can be spawned as child processes with `tokio::process::Command`, llama.cpp can be linked as a Rust crate (`llama-cpp-rs`) **or** shipped as a `llama-server` sidecar, and ONNX/MLX integrations can use `ort` or `candle` crates directly.

### 2.4 Bundle Size, Memory, Startup & Runtime

- **Bundle**: ~3 MB hello-world on Windows/macOS per Tauri's official benchmark methodology (`tauri-apps/benchmark_results`, run via hyperfine with 3 warm-ups + 10 measurement runs). **Linux is larger** (~18 MB AppImage/Deb per maintainer-acknowledged issue #5031) because the WebKitGTK + system libraries are not bundled but the AppImage packaging adds overhead.
- **Memory**: 30–80 MB RSS for hello-world depending on platform. **Important caveat per Tauri's own issue tracker (#5889)**: WebKit-based platforms (Linux/macOS) may actually consume **>90 MB more** memory than Chromium-based Electron in heavy web workloads when PSS is measured correctly. Do not trust the "Tauri uses 1/10th the memory" headlines blindly for TermIxe's terminal/editor workload.
- **Cold start**: <500 ms typical, often <200 ms on a 2024 laptop. No V8 startup tax; the Rust binary is small.
- **Runtime CPU**: Rust core is zero-cost; the WebView is identical to a browser tab for the frontend.

### 2.5 Security & Updates

**Capability-based ACL** in `src-tauri/capabilities/*.json` — each capability declares (a) which windows/webviews it applies to (glob patterns on labels), (b) which permissions are granted (e.g., `fs:allow-write-text-file`, `shell:allow-execute`), and (c) for HTTP/remote, which URLs. This is the strongest default-deny security posture of any framework on the list. CSP is enforced via Tauri's manager (nonce injection in `crates/tauri/src/manager/mod.rs:50-157`).

Updater: `tauri-plugin-updater` with signed updates (minisign keypair). Code signing is required for macOS notarization and recommended on Windows.

### 2.6 Developer-Tooling / IDE / Terminal Lens — Tauri

The good news: every web-stack IDE primitive (Monaco, xterm.js, CodeMirror 6, Tree-sitter WASM, LSP-WS) works inside Tauri's WebView. The bad news: there is no `node-pty` equivalent in JS — you must own PTY in Rust (`portable-pty` is the canonical crate, used by Wezterm) and stream over the Channel API. There is **no IDE of VS Code's scale shipped on Tauri yet**, so you are pioneering rather than following a paved road.

Real-world: **Spacedrive** (file explorer/CDN). Per the official Spacedrive repo README: **"Tauri allows us to create a pure Rust native OS webview, without the overhead of your average Electron app. This brings the bundle size and average memory usage down dramatically."** Also **Pot** (translator), **Cap** (screen recorder), and a wave of indie AI chat clients.

### 2.7 AI-Native / Agentic Lens — Tauri

Strongest of the five for native LLM inference. Reference architecture (per Dillon de Silva's Tauri+llama.cpp blueprint and the Electric SQL+Postgres+pgvector+llama2 Tauri demo): ship `llama-server` as a sidecar, expose Tauri commands for prompt/tool-call orchestration, stream tokens to the frontend via `Channel`. RAG with on-device vector DBs is straightforward (LanceDB, sqlite-vss, or compiled-in Postgres+pgvector). Hardware acceleration: Metal Performance Shaders via llama.cpp's Metal backend, CUDA via `GGML_CUDA=on`, DirectML via ONNX Runtime — all accessible since the Rust core can link any C/C++ ML library.

The Codenote Japanese case study (Qwen2.5-7B-Instruct with `--json-schema` constrained generation, JSON validation in Rust with `thiserror`, retry logic for malformed outputs) is a textbook AI-native Tauri pattern that maps directly to TermIxe's agentic tool-call needs.

---

## 3. Flutter Desktop — Architecture at RFC Depth

### 3.1 Runtime & Process Model

Single process. Inside, the **Flutter Engine** (C++, ~3 MB) hosts: a **UI thread** running the Dart VM/AOT isolate executing your widget code; a **raster thread** (formerly "GPU thread") consuming a display list and submitting GPU commands; a **platform thread** which is the OS event loop and the only thread allowed to touch platform APIs; and **IO threads** for asset loading. **Dart isolates** are the concurrency primitive — they share no memory with the main isolate and communicate via `SendPort`/`ReceivePort` messages (structured copy). The `Isolate.run()` helper added in Dart 2.19 makes background work ergonomic.

### 3.2 IPC: Platform Channels — Wire-Protocol Level

Three channel types, all asynchronous and **all must be invoked on the platform main thread**:
- **`BasicMessageChannel<T>`** — raw message passing with a pluggable codec.
- **`MethodChannel`** — named method invocation with envelope (method name + args + error). Default codec is `StandardMethodCodec` (wraps `StandardMessageCodec`).
- **`EventChannel`** — stream-based; native side maintains a `StreamHandler` and sends events.

Codecs: `StandardMessageCodec` (binary, supports null/bool/int/double/String/Uint8List/Int32List/Float64List/List/Map), `JSONMessageCodec` (UTF-8 JSON), `StringCodec`, `BinaryCodec` (raw `ByteData`). The standard codec serializes Dart values to a binary format. Per Aaron Clarke's "Improving Platform Channel Performance in Flutter" (blog.flutter.dev): **"After removing the superfluous copies when sending 1 MB of binary data from Flutter to the host platform with a 1 MB response, we saw an approximately 42% increase in performance on iOS."** `BinaryCodec.INSTANCE_DIRECT` gives another ~15–52% for large blobs on Android.

**Pigeon** is the codegen tool that turns a `.dart` interface definition into type-safe `MethodChannel` glue across Dart/Swift/Kotlin/C++/ObjC. This is the production pattern; raw `MethodChannel` strings are an anti-pattern.

**`dart:ffi`** is the fast path: direct C ABI calls without serialization, no platform-thread hop. For TermIxe's ML inference this is the only realistic option — platform channels would add millisecond-scale overhead per token.

### 3.3 Rendering Pipeline & UI Engine — Impeller vs Skia

Flutter has three retained-state trees: **Widget tree** (immutable, cheap configuration), **Element tree** (mutable, holds widget lifecycle), **Render tree** (`RenderObject`s, where layout and paint happen). The Render tree produces a **Layer tree** which the engine turns into a **Display List** and the raster thread consumes.

Renderer evolution:
- **Skia** (legacy): general-purpose 2D library, just-in-time shader compilation → notorious "shader jank" on first animation.
- **Impeller** (default on iOS since 3.16; default on Android API 29+ since 3.27): purpose-built for Flutter, **ahead-of-time shader compilation at build time** (Metal IR for iOS, SPIR-V/Vulkan for Android), GPU-first tessellation, retained-mode "Entity" render tree. Per the Flutter team's Google I/O 2023 talk: "Impeller compiles all shaders and reflection offline at build time. It builds all pipeline state objects upfront."

Desktop status: macOS Impeller is behind a flag; Windows/Linux desktop still use Skia (CanvasKit or native). For TermIxe's desktop-first use case, this means Flutter desktop rendering is **less mature than Flutter mobile rendering**.

### 3.4 Native Bindings & FFI

`dart:ffi` is excellent: direct C ABI, `Pointer<T>`, `NativeFinalizer`, struct binding via `Struct` subclasses. **FFIgen** generates Dart bindings from C headers. For C++ libraries you need a C wrapper. Flutter plugins per platform live in `windows/`, `linux/`, `macos/` folders with native code.

AppFlowy is the reference (subagent-confirmed): Flutter UI + Rust core, with Protobuf messages serialized over FFI. From the AppFlowy engineering blog: "AppFlowy is an open-source alternative to Notion, built with Flutter and Rust… To make the infrastructure layer more portable, we decided to use Rust to implement this layer… Thanks to the Dart FFI, it is easy to bind the interface with its implementation."

### 3.5 Bundle, Memory, Startup

- **Bundle**: ~20–25 MB on desktop for a non-trivial app (the Flutter engine ships as a shared library; AOT-compiled Dart code is a few MB).
- **Memory**: ~38 MB RSS for hello-world per GetStream benchmark, vs Electron's ~100 MB — Flutter's lightest of the three webviews/runtime-based options.
- **Cold start**: 300–600 ms typical desktop cold start.
- **Runtime**: AOT-compiled Dart, 60–120 fps target; Impeller largely eliminates first-frame jank.

### 3.6 Developer-Tooling Lens — Flutter

The single biggest weakness for TermIxe: **no Monaco, no xterm.js, no Tree-sitter Dart binding ecosystem maturity**. You would either write a code editor from scratch in Flutter (no one has done this at production scale; the closest is FlutterFlow's in-browser editor) or embed a WebView (which Flutter desktop's webview plugins do poorly today). **AppFlowy proves Flutter desktop can do "Notion-like" rich text** at production scale, but a Notion-like is not a code editor with LSP/DAP/Tree-sitter. PTY integration would require a Rust sidecar or a native plugin in C++. **For TermIxe specifically, Flutter is the weakest of the three serious contenders.**

### 3.7 AI-Native Lens — Flutter

`dart:ffi` to llama.cpp / ONNX / MLX works (community plugin `genkit_llamadart` uses llamadart for GGUF inference). Streaming via Dart Streams and isolates is clean. Hardware acceleration paths exist but are less mature than Rust crates. AppFlowy ships AI features through a Rust sidecar, which is the proven pattern.

---

## 4. Qt — Architecture at RFC Depth

### 4.1 Runtime & Process

Single-process C++ application. Qt is **not** a multi-process framework — process isolation is left to you (e.g., a separate QtRemoteObjects server or a custom process). The event loop is `QCoreApplication::exec()` / `QApplication::exec()` driven by `QAbstractEventDispatcher` (per-thread). Each `QThread` has its own event loop and dispatcher.

### 4.2 Signal/Slot Mechanism — At the moc Level

The famous Qt feature is implemented by the **Meta-Object Compiler (moc)**, which runs as a build step:
1. Parses headers for `Q_OBJECT` macros and `signals:`/`public slots:` sections.
2. Emits a `moc_*.cpp` file containing a `QMetaObject` with `qt_meta_stringdata_*` (string table of names) and `qt_meta_data_*` (signal/slot/property indices), plus `qt_static_metacall` to dispatch invocations by index.

A `connect()` call resolves both ends to method indices, creates a `QObjectPrivate::Connection` node in a per-signal linked list, and stores the **argument type IDs**. Emitting a signal becomes a call to `QMetaObject::activate(this, &staticMetaObject, signal_idx, argv)` which iterates the connection list and, **per-receiver**, decides: same thread → direct call; different thread → wrap argv in a `QMetaCallEvent` and `QCoreApplication::postEvent` into the receiver's event loop. `Qt::DirectConnection` forces synchronous; `Qt::QueuedConnection` forces asynchronous; `Qt::AutoConnection` is the runtime decision. Woboq's deep-dive series on the Qt signal/slot internals is the canonical reference.

This is **the fastest in-process IPC of any framework on this list** — ~10 ordinary function calls of overhead per emit per Qt's own docs, but no serialization, no process hop.

### 4.3 Rendering Pipeline — RHI

Qt has two UI paths:
- **QWidget** (classic): software/raster backend via QPainter, OS-native widget composition. Mature, not GPU-accelerated by default.
- **Qt Quick / QML** (modern): scene graph of QSGNode objects rendered through the **Qt Rendering Hardware Interface (RHI)** — Qt's own GPU abstraction layer added in 5.14 and made default in 6.0. RHI records commands and translates to **Vulkan / Metal / Direct3D 11/12 / OpenGL** at runtime. Shaders are written once in a GLSL-like dialect, compiled to SPIR-V by Qt's `qsb` tool, and cross-compiled to MSL/HLSL/GLSL as needed. The scene graph renderer batches draw calls and retains geometry on the GPU — a 2D-centric Vulkan/Metal renderer purpose-built for UI.

This is architecturally the closest Qt comes to what Zed/GPUI does — but Qt Quick is still a retained-mode declarative UI, not a custom GPU UI framework, so you cannot achieve Zed's sub-2 ms latency without dropping to raw RHI.

### 4.4 Native Bindings — QPA & Bindings

**Qt Platform Abstraction (QPA)** is the per-OS plugin layer (XCB, Wayland, Cocoa, Windows, EGLFS for embedded). Direct C++ access to anything the OS exposes is trivial. **Qt for Python** (`PySide6` from The Qt Company using `shiboken6`, or `PyQt6` from Riverbank using SIP) generates Python bindings from Qt headers. Shiboken in particular generates type stubs and is the path most modern Python+Qt AI apps use.

### 4.5 Bundle, Memory, Startup

- **Bundle**: ~15–40 MB depending on which Qt modules you link (QtCore, QtGui, QtWidgets, QtQuick, QtNetwork, QtConcurrent…). Per the official Qt 6.8 LTS release blog (qt.io/blog/qt-6.8-released), applying Qt Configure Options to a sample Coffee Machine embedded example yields **"reduce ROM usage by up to 77%, lower RAM consumption by 32%, and launch significantly faster"** in embedded scenarios.
- **Memory**: ~6 MB for a release-mode Qt Widgets hello-world (per Qt Centre forum); ~50 MB for a QML hello-world (due to the JS engine; reported on the official Qt forum).
- **Cold start**: 50–200 ms — by far the fastest of the five.
- **Runtime**: native C++ throughout, excellent CPU efficiency.

### 4.6 Developer-Tooling Lens — Qt

Qt has decades of precedent in IDE-class apps: **KDevelop**, **Qt Creator** (Qt's own IDE), parts of Autodesk Maya, OBS Studio, Telegram Desktop, VLC, Krita. PTY integration via `QProcess` + manual pty handling on POSIX, ConPTY on Windows. LSP is straightforward via `QProcess` + JSON-RPC. **The fundamental mismatch for TermIxe is the UI ecosystem**: there is no Monaco-equivalent in QtWidgets/QML (QScintilla exists but is niche), no Tree-sitter+QML integration, no xterm.js (you'd render the terminal grid yourself in QML or via RHI). Building TermIxe in Qt = building a developer-tool UI ecosystem from scratch with a small community.

### 4.7 AI-Native Lens — Qt

Direct C++ linking to llama.cpp, ONNX Runtime, MLX, CUDA, etc. is trivial — this is arguably Qt's **strongest** dimension. PySide6 + `transformers`/`llama-cpp-python`/`onnxruntime` is a productive AI-stack pairing. The weakness is again the **frontend ecosystem**: rendering markdown-with-code-blocks-with-syntax-highlighting-with-tool-call-cards is not solved with off-the-shelf QML components the way it is with React/Markdown libraries on Electron/Tauri.

---

## 5. .NET MAUI — Architecture at RFC Depth (and an Honest Recommendation Against)

### 5.1 Runtime & Process

Single process. MauiProgram + Generic Host pattern (same DI/logging/config primitives as ASP.NET Core). Application bootstrap calls `MauiApp.CreateBuilder().UseMauiApp<App>().Build()`. Targets net9.0-windows10.0.19041 (WinUI 3 via Windows App SDK), net9.0-maccatalyst, net9.0-ios, net9.0-android. **Native macOS via AppKit is not a target — only Mac Catalyst (iOS-on-macOS shim).**

### 5.2 Handlers Architecture (the replacement for Xamarin's Renderers)

Each cross-platform control (e.g., `Button`) implements a cross-platform interface (`IButton`). The **Handler** (`ButtonHandler`) creates and owns the native view (`UIButton`/`Android.Widget.Button`/`Microsoft.UI.Xaml.Controls.Button`/`AppKit.NSButton`). A **Mapper** dictionary defines per-property update functions (`Mapper[nameof(IButton.Text)] = MapText`). This replaced Xamarin.Forms' reflection-heavy renderer registration with explicit registration in `MauiProgram` and is measurably faster (the Microsoft blog claims double-digit % startup improvements on Android).

There is **no MAUI rendering engine** — UI is native controls on each platform. `Microsoft.Maui.Graphics` provides a minimal abstraction (`ICanvas`, similar to SkiaSharp) for custom drawing inside a control.

### 5.3 IPC, FFI, Native Bindings

**P/Invoke** for native C, COM interop on Windows, platform-specific code via `partial class` per-TFM. There is no cross-process IPC story in MAUI — if you need a separate worker process for AI inference you must DIY (named pipes, gRPC over loopback, etc.).

### 5.4 Bundle, Memory, Startup

- **Bundle**: ~15–20 MB on iOS, similar on Windows.
- **Cold start**: ~1.08 s on Windows for a default `dotnet new maui` app per Microsoft's official profiling wiki.
- **Memory**: Microsoft does not publish a clean hello-world Windows RSS figure; community reports show Windows hello-world ~80–120 MB.
- **macOS performance**: severely degraded — a community-filed issue (`dotnet/maui#13097`) documented a button-click loop running ~30× slower on Mac Catalyst than on Windows on the same machine. Multiple developers in late-2025/2026 community discussions describe MAUI on macOS as effectively unusable for desktop tools, citing 100% single-core CPU usage on mouse move, custom-cursor headaches, and Mac Catalyst quirks Apple does not actively support.

### 5.5 Lens Summary — MAUI

The blunt assessment: **MAUI is a mobile-first framework with desktop as a second-class target**. Avalonia UI and Uno Platform are actively poaching MAUI's desktop developer base in 2026 (the Avalonia team is publicly building MAUI-compatible handlers as an alternative target). For a developer-tool/IDE/terminal product on macOS + Windows + Linux, MAUI is the wrong choice in 2026 — no Linux target at all (Avalonia and Uno both target Linux), Mac Catalyst performance is poor, and no IDE or AI-native flagship app ships on MAUI. **Skip it for TermIxe.**

---

## 6. Comparative Cross-Framework Tables

### 6.1 Process & IPC Architecture

| Framework | Processes | IPC Transport | Serialization | Sync/Async | Best For |
|---|---|---|---|---|---|
| Electron | Main (Node), Renderer × N (Blink+V8), GPU, Utility × N | Mojo (Unix sockets / named pipes), MessageChannel | V8 structured clone | Both | Multi-window IDEs, sandboxed extensions |
| Tauri | Rust core + OS-managed WebView child process | `ipc://localhost` custom scheme (HTTP-shaped) + `postMessage` fallback | Serde JSON (default) or raw bytes | Mostly async; `Channel<T>` for ordered streaming | AI-native apps, lean desktop |
| Flutter | Single process, multiple threads | Platform channels (binary codec), or `dart:ffi` direct C | StandardMessageCodec / JSON / binary | Async only | Multi-platform mobile+desktop |
| Qt | Single process | In-process signal/slot (moc-generated dispatch tables); QtRemoteObjects for cross-process | Argument type IDs, copy semantics | Both (`DirectConnection`/`QueuedConnection`) | Industrial/medical/embedded UIs |
| .NET MAUI | Single process | None first-class; P/Invoke + COM | n/a | async/await over UI thread | Microsoft-ecosystem LOB apps |

### 6.2 Rendering Pipeline

| Framework | Engine | GPU Backend | Text Rendering | First-Frame Jank Risk |
|---|---|---|---|---|
| Electron | Blink + Skia + cc | ANGLE → D3D11 / Metal / GL via GPU process | HarfBuzz + FreeType/CoreText/DWrite | Low (mature Chromium pipeline) |
| Tauri | OS WebView (WebView2/WKWebView/WebKitGTK) | Inherited from OS | Inherited from OS — **inconsistent across OSes** | Low per-OS, but per-OS divergence is the risk |
| Flutter | Impeller (default iOS/Android) / Skia (desktop) | Metal / Vulkan / OpenGL ES / D3D | Skia + SkParagraph (text layout) | **Eliminated by Impeller** AOT shader compilation |
| Qt | QPainter (Widgets) / Qt Quick scene graph via RHI | Vulkan / Metal / D3D11/12 / OpenGL | Native + Harfbuzz | Low |
| .NET MAUI | None of its own; native UIKit/AppKit/WinUI3/Android Views | Inherited from native | Native | Low |

### 6.3 Bundle, Memory, Startup (hello-world reference points)

| Framework | Bundle Size | Hello-World RSS | Cold Start | Source |
|---|---|---|---|---|
| Electron | 96–200 MB | ~100 MB | 800 ms–2 s | GetStream benchmark; pkgpulse 2026 |
| Tauri | ~3 MB Win/Mac, ~18 MB Linux AppImage | 30–80 MB (caveat #5889) | <500 ms | tauri-apps/benchmark_results |
| Flutter Desktop | 20–25 MB | ~38 MB | 300–600 ms | GetStream benchmark |
| Qt 6 Widgets | 15–40 MB | ~6 MB (Widgets) / ~50 MB (QML) | 50–200 ms | Qt Centre / Qt Forum |
| .NET MAUI | 15–20 MB | 80–120 MB (Windows; macOS much worse) | ~1.08 s Win | Microsoft profiling wiki |

### 6.4 AI-Native Stack Compatibility

| Framework | llama.cpp | ONNX RT | MLX | Streaming SSE/WS | Vector DB | Hardware Accel |
|---|---|---|---|---|---|---|
| Electron | `node-llama-cpp` (N-API) or sidecar | `onnxruntime-node` | via sidecar | `fetch` SSE, `ws` lib | sqlite-vss via better-sqlite3, LanceDB Node | CUDA, Metal, DirectML via Node bindings |
| Tauri | `llama-cpp-rs` crate or `llama-server` sidecar (sidecar pattern documented) | `ort` crate | swift-rs / native | reqwest SSE, tokio-tungstenite WS | LanceDB Rust, sqlite-vss via plugin | Best — direct Rust to all GPU libs |
| Flutter | `dart:ffi` to llama.cpp (`genkit_llamadart`) | `dart:ffi` to ONNX | via FFI | http SSE, web_socket_channel | sqlite-vss via FFI | dart:ffi + native plugin |
| Qt | direct C++ link to any library | direct link | direct link (macOS) | QNetworkAccessManager (no native SSE), QWebSocket | direct link | direct C++ — extremely powerful |
| .NET MAUI | C# wrappers (LLamaSharp) | `Microsoft.ML.OnnxRuntime` | n/a | HttpClient SSE, ClientWebSocket | sqlite-vss via SQLitePCL | DirectML, CUDA via P/Invoke |

### 6.5 Real-World Reference Apps (subagent-verified)

| Framework | Confirmed Apps |
|---|---|
| Electron | VS Code, Cursor, **Claude Desktop** (Boris Cherny, Claude Code team, on Hacker News at news.ycombinator.com/item?id=47106368: "Some of the engineers working on the app worked on Electron back in the day, so preferred building non-natively"), **LM Studio** (per LM Studio AI Wiki: "LM Studio is an Electron application built with web technologies. The frontend uses React and TypeScript"), Jan (currently — `janhq/jan#4485` adds Tauri as alternative bundler), Linear, **Superhuman** (bundle ID `com.superhuman.electron`), **Obsidian** (per DeepWiki: "Electron v34.3.0 for desktop applications"), **ChatGPT Windows** (Electron-style wrapper per TechSpot: "the Windows version tends to function more like a wrapped version of the web app") |
| Tauri | **Spacedrive** (per repo README: "Tauri allows us to create a pure Rust native OS webview, without the overhead of your average Electron app. This brings the bundle size and average memory usage down dramatically."), Pot, Cap, many indie AI chat apps |
| Flutter | **AppFlowy** (per official AppFlowy blog: "AppFlowy is an open-source alternative to Notion, built with Flutter and Rust"), Superlist, Reflectly |
| Qt | Telegram Desktop, VLC, OBS Studio (partial), Krita, KDE apps, automotive/medical/industrial |
| .NET MAUI | Mostly internal/LOB enterprise apps; no flagship developer tool |
| **None of the above** | **Zed** (custom GPUI Rust framework — GPUI is Apache-2 licensed and reusable), **Warp** (per Warp's "Why is building a UI in Rust so hard?" blog at warp.dev/blog/why-is-building-a-ui-in-rust-so-hard: custom Rust UI on Metal — co-developed with Nathan Sobo, became GPUI), **Ghostty** (custom Zig + native UI), **Alacritty/WezTerm** (custom Rust + OpenGL), **ChatGPT macOS** (native SwiftUI per Windows Central: "The ChatGPT app on Mac uses SwiftUI, which is the Mac's native UI platform") |

---

## 7. Developer-Tooling / IDE / Terminal Lens — Synthesis for TermIxe

The question is **how much "next-gen GPU terminal" do you actually need?** The market is bifurcated:

**Tier A — "Modern web-stack IDE"** (VS Code, Cursor, Claude Desktop, Theia): xterm.js with WebGL renderer (sufficient for 99% of users, scrolls a `git log` smoothly), Monaco editor (the gold standard for code editing UX), LSP/DAP/Tree-sitter via WASM or Node. **Frameworks: Electron is the paved road; Tauri is the lean alternative.** Both can deliver Tier A.

**Tier B — "Next-gen GPU terminal with sub-2 ms latency, 120 fps redraw, Ligature-perfect glyph rendering"** (Zed, Warp, Ghostty, Alacritty, WezTerm): **none of the five frameworks deliver this.** They all built custom UI stacks. Per Warp's "Why is building a UI in Rust so hard?" blog post: **"This level of performance would have been virtually impossible had we used a UI library like Electron or Flutter."**

For TermIxe my read is **Tier A++**: ship the IDE UX of Cursor/Claude Desktop with a Tier B terminal renderer when the user is in a terminal-heavy workflow. The realistic architecture:

- **Frame**: Tauri v2 (Rust core), WebView frontend with Monaco + xterm.js (WebGL renderer). Tauri's `ipc://` + `Channel<T>` for streaming PTY/LSP/LLM data.
- **PTY layer**: `portable-pty` Rust crate (battle-tested in WezTerm) running in the Tauri main process or a dedicated thread pool.
- **LSP/DAP layer**: Rust orchestrator (`lsp-types`, `tower-lsp` for any custom LSPs) spawning child language-server processes; route JSON-RPC over MessagePort/Channel to Monaco's `vscode-languageclient` shim.
- **Tree-sitter**: WASM in the renderer (Monaco supports this) or native via `tree-sitter` Rust crate for the agent's code-understanding loops.
- **Premium terminal mode (optional, post-MVP)**: a native wgpu surface child window for users who want Zed/Warp-class performance — Tauri supports adding native windows alongside WebView windows.

**Why not Electron for TermIxe?** Electron is fully capable. The trade-off is purely (a) ~100 MB extra installer, (b) ~300 MB extra idle RAM, (c) team skills — if your team is 100% JS/TS and Rust is a hard prerequisite to ship, the cost calculus tips back toward Electron, exactly as Boris Cherny said for Claude Desktop.

**Why not Flutter Desktop for TermIxe?** No Monaco, no xterm.js, no Tree-sitter ecosystem. AppFlowy proves the rich-text+Rust pattern but not the LSP/DAP/PTY pattern. You would build a developer-tool ecosystem from scratch.

**Why not Qt for TermIxe?** Excellent for embedded/industrial UIs, mismatched for modern web-style markdown+code+chat+tool-call rendering. No Monaco/xterm.js equivalent. Small developer-tool community.

**Why not .NET MAUI?** Mac Catalyst performance issues, no Linux, no IDE/terminal precedent.

---

## 8. AI-Native / Agentic Desktop Application Lens

The AI-native workload has four hard requirements: (1) **streaming UI updates without jank** as tokens arrive at 30–100 tok/s, (2) **multiple long-running background processes** (agent loops, tool servers, MCP servers, local LLMs), (3) **direct hardware access** for on-device inference, (4) **rich multimodal rendering** (markdown + code blocks + images + tool-call cards + diffs).

| Requirement | Best Framework | Reasoning |
|---|---|---|
| Streaming responses to UI | **Tauri** (Channel<T>) / **Electron** (MessagePort) tied | Both have ordered async streams; Flutter's platform channels have higher per-message overhead; Qt's queued signals are fast but you build the streaming protocol; MAUI needs DIY |
| Background long-running processes | **Tauri** | Rust async + Tokio + sidecar binaries with `shell:allow-execute` capabilities. Electron via utility processes (VS Code-style) is also strong. |
| Local LLM inference (llama.cpp/ONNX/MLX) | **Tauri** | `llama-cpp-rs`, `ort`, `candle` are first-class Rust. Sidecar pattern (Dillon de Silva tutorial, Codenote case study) is production-proven. |
| Hardware acceleration (Metal/CUDA/DirectML) | **Tauri** / **Qt** | Both link directly to native ML libraries. Electron via Node addons works but adds a Node hop. |
| Multimodal markdown+code+tool-call UI | **Electron** / **Tauri** | React+`react-markdown`+`shiki`+`react-syntax-highlighter`+custom tool-call cards is the de facto pattern. Flutter has `flutter_markdown` but the AI-tool-cards ecosystem is sparse. |
| Vector DB (LanceDB, sqlite-vss) | **Tauri** | LanceDB Rust is the native client; sqlite-vss via Tauri's SQL plugin. Electric SQL's Tauri+Postgres+pgvector+llama2 reference architecture is a working pattern. |

**The convergent answer for AI-native: Tauri for new builds, Electron if Rust ramp is impossible.** Jan's migration story (`janhq/jan#4485` adds Tauri as an alternative bundler precisely "to enhance Jan's performance and cross-platform compatibility") is the industry-standard trajectory in 2026.

---

## 9. Final Recommendation Matrix for TermIxe

| Use Case | Recommended Framework | Why | Threshold to revisit |
|---|---|---|---|
| **TermIxe MVP (terminal + IDE + AI chat) — primary recommendation** | **Tauri 2 + Rust core + Monaco/xterm.js frontend + llama.cpp sidecar** | Smallest install, best AI-native FFI, capability-based security, Spacedrive/Jan validation, Rust ecosystem for PTY/LSP | If team cannot hire 1–2 Rust engineers within 60 days, fall back to Electron |
| **TermIxe MVP — fallback if Rust ramp is risky** | **Electron + VS Code reference architecture (main + shared process + per-window extension host + PTY host)** | Largest IDE/AI-native precedent (VS Code, Cursor, Claude Desktop, LM Studio). Cherny's "we already know Electron" rationale applies. | If app idle RAM exceeds 500 MB on average user hardware, consider rewriting hot paths as native modules or migrating to Tauri |
| **TermIxe v2 — premium GPU terminal mode** | **Tauri WebView + wgpu native child window for terminal, OR full GPUI fork (Apache-2 licensed, reusable from Zed)** | Only path to Tier-B latency. GPUI is shipped, Apache-2, and explicitly designed for this. | If user benchmarks show xterm.js WebGL renderer is "good enough" (which it is for ≥80% of users), skip this entirely |
| **Mobile companion (later)** | **Tauri 2 mobile** (swift-rs + jni-rs) **or Flutter** (if team already invested) | Tauri 2 ships official mobile; Flutter is more mature on mobile but adds a second framework | Re-evaluate if Tauri mobile maturity issues block ship-blocking features |
| **Embedded device variant (less likely)** | **Qt 6** with RHI and reduced-size build options | Qt is the only one of the five with serious embedded/industrial track record | If embedded is not on the roadmap within 24 months, irrelevant |
| **DO NOT USE** | **.NET MAUI** | No Linux target, Mac Catalyst performance issues, no IDE precedent. Avalonia/Uno are the .NET alternatives if a C# stack is mandated. | Microsoft would need to deliver native macOS (AppKit) target, Linux target, and a serious developer-tool reference app before reconsidering |

### Trade-off Discussion

The dominant trade-off is **install size & RAM vs ecosystem depth**. Electron gives you Monaco, xterm.js, every npm package, decade of IDE tooling, and a 100 MB installer + 300 MB idle RAM. Tauri gives you a 3 MB installer + 50 MB idle RAM but you build the IDE ecosystem on Rust foundations.

The secondary trade-off is **rendering consistency vs system integration**. Electron is identical across OSes (always Chromium). Tauri uses three different WebView engines — your CSS, fonts, and DevTools will behave differently per OS. For a developer tool whose users notice such things, this is a real cost; for an AI chat app, it is largely invisible.

The third trade-off is **team velocity vs runtime cost**. JS/TS-only teams ship 30–50% faster on Electron in the first 90 days. Rust+JS teams catch up by month 6 and pull ahead by month 12 because Tauri's smaller surface area produces fewer cross-platform packaging bugs.

For TermIxe, given the AI-native ambition (sidecar LLMs, agentic tool loops, MCP servers, vector DBs) and the SoloZ AI brand positioning around lean efficiency, **Tauri is the architecturally correct choice if you can hire one mid/senior Rust engineer in the first 30 days**. If you cannot, **build the MVP on Electron and copy the VS Code utility-process + PTY host architecture verbatim**; you can migrate later if RAM becomes a customer complaint, exactly as Jan is doing in 2026.

---

## 10. Caveats

- **Benchmarks are directional, not absolute.** The Tauri-vs-Electron memory comparison is the most-cited and the most-misleading number in this space. Tauri's own issue #5889 acknowledges that Linux/macOS WebKit may actually consume more memory than Chromium when PSS is properly accounted for. Trust per-platform measurements of your actual app, not blog-post tables.
- **"Tauri 2 mobile" is new (October 2024 stable).** It works but is less battle-tested than Tauri desktop or Flutter mobile. Treat mobile as a "coming soon" rather than "ship-ready today" for TermIxe.
- **GPUI (Zed's framework) is open source and Apache-2 licensed, but its API is pre-1.0 and Zed itself reserves the right to break it.** Using GPUI puts you on a moving target. The benefit is a 120 fps native code editor; the cost is that you are downstream of Zed's velocity.
- **The "next-gen GPU terminal" market is small.** Most developers use VS Code's integrated terminal (Electron + xterm.js, no GPU acceleration beyond WebGL) and are perfectly happy. Do not over-invest in Tier-B terminal performance until you have user evidence that Tier A is the limiter.
- **AI provider APIs are still evolving.** The recommendations above assume continued growth of SSE-streaming + tool-calling + MCP-server patterns. If the industry shifts to a fundamentally different protocol (e.g., persistent gRPC streams everywhere), revisit; the Rust gRPC story (`tonic`) is excellent and would further favor Tauri.
- **Subagent-verified claims** about specific apps' frameworks are based on public statements, repo READMEs, and reverse-engineering reports (Claude Desktop bundle analysis). Production codebases evolve; confirm with current releases before betting strategy on any single app's stack.
- **The Chromium IPC measurement** quoted above ("~33% faster, ~1/3 fewer context switches") is the official figure from Chromium's Mojo README; earlier popular blog summaries that say "3× faster" overstate it.