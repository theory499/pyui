# TermIxe UI Framework Reference: An RFC-Level Technical Deep Dive Across Web and Desktop (May 2026)

**Prepared for:** Karthik / SoloZ AI — for the architecture of TermIxe (advanced IDE/IXE terminal).
**Scope:** ~80 UI frameworks across React, Vue, Angular, Svelte, Web Components, and desktop runtimes.

---

## TL;DR

- **For TermIxe specifically, the highest-leverage architecture is a Tauri 2 shell hosting a React frontend built on Radix Primitives + Tailwind (shadcn/ui) for the chrome, Monaco for the editor surface, and xterm.js with the WebGL2 addon for the terminal grid**, with Rust-side capability-gated commands for PTY, FS, and process orchestration. This pattern is materially lighter than Electron on memory and disk in every published Tauri-vs-Electron measurement we found, while preserving the entire web ecosystem of dev-tool UI primitives. If you must ship Electron-fast (months not quarters) and pay the larger binary tax, Electron 30+ with sandboxed renderers (the VS Code model since 2023) remains the lowest-risk path.
- **For pure web product surfaces (marketing site, console, settings), the 2026 winner is the shadcn/ui + Radix + Tailwind triplet for greenfield, MUI v7 (Pigment CSS) for enterprise breadth, and Mantine v7 for "batteries-included with modern CSS Modules architecture."** Ant Design 5/6 still dominates dense Chinese-style admin UX. Chakra UI v3 (a near-total rewrite on Ark UI + Panda CSS) is technically excellent but in a community trough; recommend it only for greenfield, not v2→v3 migrations.
- **For raw rendering performance and lowest input latency, native-GPU stacks (Zed/GPUI, Warp's custom Rust+Metal renderer, Flutter Impeller, Jetpack Compose/Skiko, Avalonia/Skia) outperform any WebView- or DOM-based stack by roughly an order of magnitude on the hot paths.** But they trade away the React/TS ecosystem, accessibility primitives, and component libraries that make TermIxe shippable in 2026. The pragmatic verdict for an IDE/terminal product is a **WebView shell + WebGL-rendered hot paths** (terminal grid, code editor, charts), not a fully native rewrite.

---

## Key Findings

### 1. The 2025–2026 styling-engine inversion is the story of the year
Every major React UI library is migrating off **runtime CSS-in-JS** (Emotion, styled-components) toward **build-time / zero-runtime** styling for React Server Components compatibility:
- **MUI** is shipping **Pigment CSS** (zero-runtime, built on WyW-in-JS), opt-in in v6, default trajectory in v7+.
- **Chakra UI v3** replaced Emotion with **Panda CSS** + **Ark UI** (Zag.js statecharts), externalizing the styling engine out of the React tree.
- **Mantine v7** dropped Emotion entirely for **CSS Modules + postcss-preset-mantine** with CSS variables.
- **Fluent UI v9** uses **Griffel** (Microsoft's atomic CSS-in-JS with AOT compilation).
- **Ant Design 5+** uses **@ant-design/cssinjs** (Emotion subset) with a three-layer **Seed → Map → Alias** token system; v6 added zero-runtime mode.
- **Tamagui** compiles styled components down to atomic CSS + flat divs via static analysis.

The architectural reason: RSC cannot serialize closures, so any runtime style function call breaks server rendering. Zero-runtime + CSS variables for theme switching is now the dominant pattern.

### 2. Headless primitives are the new substrate
**Radix Primitives** (compound components + `asChild` polymorphism + WAI-ARIA semantics) has become the de-facto behavioral substrate for shadcn/ui, Park UI, and many internal design systems. **Ark UI** (Chakra's framework-agnostic primitives, powered by Zag.js statecharts) is the cross-framework competitor (React/Vue/Solid). **React Aria** (Adobe) is the most-tested accessibility hook library and the only one with a documented three-tier architecture (Stately → Aria → Spectrum). The headless layer is where TermIxe should anchor — it's the only layer that survives 5-year framework churn.

### 3. Tauri 2 has crossed the chasm for desktop dev-tools
Tauri 2.0 (stable late 2024) added **mobile (iOS/Android) targets**, capability-based permission ACLs, and the Isolation pattern (SubtleCrypto-encrypted IPC through a sandboxed iframe). Levminer's own published Tauri v1 vs Electron benchmark (August 2022) measured installer 2.5 MB vs 85 MB, Windows idle RAM 80 MB vs 120 MB, and startup 2 s vs 4 s — i.e., Tauri ~34× smaller installer, ~33% less RAM, and ~50% faster start at that snapshot. More recent third-party Tauri 2 measurements (RaftLabs, Gethopp) report idle RAM ~30–50 MB for Tauri vs ~150–300 MB for Electron and startup ~0.5 s vs ~1–2 s, though those are reported with one-run caveats. The qualitative direction is consistent across every source: Tauri is materially lighter on disk and RAM. The trade-off: WebKitGTK on Linux lags Chromium, and the Rust backend imposes a learning tax. **For TermIxe, the IPC + capability model is the right security posture for a tool that will run user shell commands.**

### 4. Flutter and Compose Multiplatform have matured into cross-platform native-rendering stacks
**Flutter 3.27** made Impeller the default rendering engine on iOS and on Android API 29+, per the official Flutter docs: "As of the 3.27 release, Impeller is the default rendering engine for both iOS and Android API 29+. On devices running lower versions of Android or don't support Vulkan, Impeller falls back to the legacy OpenGL renderer." The Flutter 3.27 release blog adds: "We are pleased to share that Impeller is now the default rendering engine on modern Android devices." Shaders are compiled offline, eliminating the long-standing first-frame jank. **Compose Multiplatform 1.8.0** was released May 6, 2025; the official JetBrains Kotlin Blog announcement: "Today marks a major milestone in the Kotlin Multiplatform journey: the release of Compose Multiplatform 1.8.0, which brings Compose for iOS to Stable." It runs on Skiko (Skia wrapper) across desktop (JVM), iOS (Metal), Android, and Wasm. Both render every pixel themselves (no native widgets), which is great for consistency but means accessibility and platform conventions require explicit work.

### 5. The Rust GUI ecosystem is still pre-1.0 outside Tauri
**Slint, egui, Iced, GPUI (Zed)** are all production-capable for specific niches (Slint for embedded, egui for tools/games, GPUI for one editor). Melody Horn's "A 2025 Survey of Rust GUI Libraries" (boringcactus.com, April 13, 2025) assessed 43 GUI crates listed on *Are We GUI Yet?* and concluded that **94.4% "aren't production-ready due to issues like build/setup failures, missing critical tested features, usability issues, or being outdated and unmaintained."** **For TermIxe, only Tauri or GPUI-style custom Rust shells are realistic Rust paths today.** The Tritium legal-tech case study (Rust dev migrating away from egui→Slint→back to Electron) is sobering reading.

### 6. Bundle-size reality check (gzipped, 2026)
| Library | Approx. shipped bundle (gzipped) |
|---|---|
| Lit core | ~5 KB |
| Radix (per primitive) | 2–8 KB |
| shadcn/ui (per component, after copy) | 1–5 KB (your code) |
| Headless UI | 8–12 KB |
| Mantine core | ~40–60 KB (tree-shaken) |
| Chakra v3 | ~50–80 KB |
| MUI Material (typical dashboard slice) | 180–220 KB |
| Ant Design (typical dashboard slice) | 200–250 KB |
| Tamagui core | ~22–31 KB |

(Numbers from PkgPulse / AdminLTE / Medium aggregations as of 2026; tree-shaking + Pigment/Panda extraction can cut MUI/Chakra figures by 30–50%.)

### 7. js-framework-benchmark (Krausest) keeps a stable leaderboard
SolidJS, Svelte 5, and Vanilla.js cluster at the top; React + heavy UI library combinations (especially Material UI Data Grid) sit 2–3× slower on create/update-rows benchmarks. **For TermIxe's terminal grid, you should not use a React component library for the cell rendering itself** — use a virtualized canvas/WebGL approach (xterm.js) and reserve React for chrome only.

---

## Details

### Part I — React Ecosystem (Web)

#### MUI (Material UI) — MUI Core, MUI X, MUI Joy, MUI Base
- **Architecture:** Class-component-free, hooks-first since v5. Core uses Emotion runtime; v6+ ships **Pigment CSS** as opt-in zero-runtime engine ("built on top of WyW-in-JS… RSC-compatible"). MUI Base = headless primitives (similar to Radix). MUI X = paid premium suite (DataGrid Premium, Date Pickers, Charts, Tree View).
- **Theming:** Three-layer token system; `ThemeProvider` + `CssVarsProvider`; `styled()` and `sx` prop are the two styling APIs.
- **Component catalog:** ~100+ components; DataGrid is the differentiator (virtualized, server-side rows, Excel export at Premium tier).
- **A11y:** Solid WAI-ARIA; v6 fixed Divider semantics (`<hr>` → `<div role="separator">` for vertical orientation).
- **Bundle:** Largest of the mainstream libs. Per AdminLTE comparison, 6.7M weekly npm downloads — 10× Mantine, 13× Chakra UI.
- **Verdict (When to use):** Enterprise apps with budget for MUI X DataGrid; teams that need a brand that designers will accept (Netflix, Spotify, Amazon, NASA use it).
- **When NOT to use:** Bundle-budget-critical consumer apps, brand-differentiated design systems (overriding Material aesthetic is expensive), RSC-heavy apps until Pigment CSS exits alpha.

#### Chakra UI v2 and v3
- v3 is "essentially a new library": Ark UI primitives (Zag.js statecharts) + Panda CSS styling engine externalized from the React tree + `recipes` API replacing `styleConfig`. Framer Motion dropped in favor of CSS animations.
- **Architecture quote (Chakra blog):** "We've now switched to a variant-based system called 'recipes', largely inspired by Panda CSS. Externalize styling engine: The styling engine is initialized outside of the React tree."
- **DX trade-off:** `is*` boolean props renamed (e.g., `isOpen` → `open`); `colorPalette` is the new color-driving primitive.
- **Verdict:** Best-in-class a11y; greenfield-friendly. Don't migrate v2 → v3 without budget for a near-rewrite.

#### Ant Design (antd)
- **Styling:** `@ant-design/cssinjs` (Emotion subset, hash-cached). v6 adds `zeroRuntime` mode.
- **Theming:** Seed → Map → Alias token derivation; `theme.darkAlgorithm` / `theme.compactAlgorithm` are pluggable.
- **Components:** ~60+, the densest free dataset for enterprise admin (ProTable, ProForm via ProComponents). Backed by Ant Group/Alibaba.
- **Verdict:** Best for enterprise data-heavy B2B and Asian-market UX. Painful to depart from Ant aesthetic.

#### Mantine
- **v7 architecture:** Dropped Emotion entirely. CSS Modules + postcss-preset-mantine (rem/em conversion, light/dark mixins, light-dark() shim). No `sx` prop. No runtime style engine.
- **Components:** 120+ + 100+ hooks; @mantine/dates, @mantine/tiptap (rich text), @mantine/spotlight, @mantine/notifications, @mantine/form are first-class.
- **Verdict:** The current developer-experience leader for batteries-included React libs. Strong RSC compatibility because of CSS Modules. Recommended default for SaaS dashboards.

#### shadcn/ui
- **Not a library, a code-distribution platform.** Components are copied via CLI into your repo; built on Radix UI primitives + Tailwind CSS + class-variance-authority (cva) for variants.
- **Architectural significance:** Zero npm dependency on `shadcn/ui` package itself. Components are local source — you own and modify them.
- **AI tooling alignment:** v0, Cursor Composer, Claude Code, Bolt, Lovable all generate shadcn/ui by default. The copy-paste model maps to how LLMs edit code.
- **Verdict:** Default for new React+Tailwind projects in 2026. Best for TermIxe's chrome (settings panels, command palette, dialogs) since you'll want full ownership of every behavior.

#### Radix UI (Primitives + Themes)
- **Architecture (per radix-ui DeepWiki):** Layered — `@radix-ui/react-primitive` foundation + slot composition + `useControllableState` + `composeRefs`. Compound component pattern (Dialog.Root, Dialog.Trigger, Dialog.Content). `asChild` enables polymorphic rendering.
- **A11y:** WAI-ARIA Authoring Practices implemented; tested across screen readers.
- **Radix Themes:** Adds styled components + design tokens; competes more directly with Chakra/Mantine.
- **Verdict:** Best headless substrate for design systems. The behavioral layer for shadcn/ui.

#### HeroUI (formerly NextUI), Tailwind UI / Headless UI, Tremor, React Bootstrap, Blueprint (Palantir), Fluent UI v9, Park UI, Aceternity UI, Magic UI
- **HeroUI:** Re-skin of NextUI; Next.js-first. SSR-ready.
- **Headless UI (Tailwind Labs):** Minimal headless set (Menu, Dialog, Listbox, Transition, Tabs). Smaller scope than Radix.
- **Tailwind UI:** Paid templates/components (no JS behavior beyond Alpine/HUI).
- **Tremor:** Dashboard-focused (charts + KPIs + tables) — niche but excellent for analytics surfaces.
- **React Bootstrap / Reactstrap:** Bootstrap 5 wrappers; legacy choice.
- **Blueprint (Palantir):** Dense desktop-style data UIs; the closest "looks like a desktop app" React library. Strong contender for TermIxe panels.
- **Fluent UI React v9:** Complete rewrite on Griffel (atomic CSS-in-JS with AOT). FluentProvider + Tabster for focus management. Slot-based composition. Tokens via `createLightTheme`/`createDarkTheme`.
- **Park UI:** Ark UI + Panda CSS, the spiritual sibling of Chakra v3. Themable, minimal.
- **Aceternity UI / Magic UI:** Animation-heavy marketing components (Framer Motion-driven). Not for app chrome.

#### Tamagui (cross-platform React + React Native)
- **Architecture:** Optimizing compiler (@tamagui/static) that flattens styled components into divs+atomic CSS on web, View+hoisted style objects on native. Compile-time + runtime hybrid.
- **Numbers (Tamagui blog):** "Core only depends on React, 22–31 KB gzipped" / "Reduces tree depth, flattening expensive styled components into div or View."
- **Verdict:** Best choice if TermIxe gets a mobile companion app sharing UI code with web.

#### React Aria / React Spectrum (Adobe)
- **Three-tier architecture:** `react-stately` (state hooks, platform-agnostic) → `react-aria` (behavior + a11y hooks) → `react-spectrum` (Adobe-styled components). The cleanest separation of state/behavior/rendering in the React ecosystem.
- **i18n:** 30+ languages out-of-box, including RTL and locale-aware date/number formatting.
- **Spectrum 2 (stable 2025):** Uses style macros that generate atomic CSS at build time.

#### Grommet, Evergreen, Semantic UI React
- Mature but de-prioritized. Grommet (HPE) still active for enterprise. Evergreen (Segment) maintenance-mode. Semantic UI React (~13K stars but stagnant per Medium aggregation).

### Part II — Vue Ecosystem

| Library | Stars (2025) | Weekly DLs | Notes |
|---|---|---|---|
| **Vuetify** | ~40K | ~600K | Material Design; mature v3 with SSR. Heavy. |
| **Quasar** | ~26K | ~150K | Not a UI library — a full framework (SPA/SSR/PWA/mobile/Electron). |
| **Element Plus** | ~25K | ~230K | Successor to Element UI; clean enterprise look. |
| **PrimeVue** | ~11K | ~280K | 90+ components, Tailwind integration in v4, the broadest catalog. |
| **Naive UI** | growing | growing | Vue 3-native, TypeScript-first, minimalist. |
| **Ant Design Vue** | mature | steady | Antd port; lags React version. |
| **Nuxt UI** | growing | growing | Nuxt team's official; Tailwind-based, Radix Vue under the hood. |
| **Vant** | mature | high in CN | Mobile-first (China). |
| **Arco Design Vue** | maintained | steady | ByteDance. |
| **Headless UI (Vue)** | steady | steady | Tailwind Labs port. |

**Verdict for Vue 3 SaaS:** Naive UI for performance; PrimeVue for breadth; Quasar for full-framework cross-platform; Vuetify for Material Design.

### Part III — Angular Ecosystem

- **Angular Material:** Official, Google-backed; strong a11y. Moderate component count. Recently improved theming with CSS variables.
- **PrimeNG:** ~441K weekly DLs (npmtrends), largest catalog (80+), heavy customization. Performance dips on large data grids.
- **NG-ZORRO (Ant Design Angular):** ~117K weekly DLs, ~8.9K stars. Enterprise Antd look on Angular.
- **Nebular:** Eva Design System, 40+ components, ngx-admin dashboard. MIT.
- **Clarity (VMware):** Solid enterprise; smaller ecosystem.
- **Kendo UI (Progress):** Commercial; predictable LTS; data grids/charts excellent.
- **Taiga UI (Tinkoff):** ~3.2K stars; modern, modular; rising in 2025–2026.

**Verdict:** PrimeNG for breadth + free license; Angular Material for Material/a11y; Kendo for enterprise compliance; Taiga UI is the dark horse for modern Angular apps post-signals.

### Part IV — Svelte Ecosystem

- **Skeleton:** Tailwind-first, dark/light theming; popular for SvelteKit apps.
- **Svelte Material UI (SMUI):** Material Design wrapping MWC. Mature but slower release cadence.
- **Carbon Components Svelte:** IBM Carbon design for Svelte. Lower momentum.
- **Flowbite Svelte:** Tailwind UI flavor; rapid scaffolding.
- **shadcn-svelte:** Community port of shadcn/ui; copy-paste; the new default for Svelte 5.
- **Melt UI:** Headless primitives, the Svelte equivalent of Radix.
- **Bits UI:** Built on Melt UI, opinionated headless component layer; basis for shadcn-svelte.

**Verdict:** shadcn-svelte on Bits UI + Melt UI is the modern stack; Skeleton for fast scaffolding.

### Part V — Framework-Agnostic / Web Components

- **Lit / LitElement:** Maintained by **Google Chrome team** (Polymer descendants). ~5 KB minified+gzipped full library; lit-html ~2.7 KB alone. Tagged-literal templates; reactive properties (no virtual DOM). Per Lit docs: "Weighing in at around 5 KB (minified and compressed)… The team behind Lit has been involved with Web Components from day one."
- **Shoelace / Web Awesome:** Created by Cory LaViska; joined Font Awesome 2022. Web Awesome is the 3.0 rebrand (Free + Pro). **50+ free components**, built with Lit, esbuild-bundled. Passed 100M monthly CDN hits on jsDelivr.
- **Stencil (Ionic):** Build-time compiler (not runtime framework) for Web Components. Per Stencil docs: "Stencil combines the best concepts of the most popular frameworks into a simple build-time tool. Stencil uses TypeScript, JSX, and CSS to create standards-compliant Web Components." Ionic Framework 4+ is itself built on Stencil. MIT.
- **Bootstrap 5:** Still the most-installed CSS framework on the web; no-JS-framework dependency. Used for marketing sites and quick prototypes.
- **Tailwind CSS:** Atomic utility-first CSS engine; v4 (2025) rewrote in Rust (Oxide engine) with massive build-time speedups; first-class CSS layers and `@theme` directive.
- **Open UI:** W3C-incubated spec (Microsoft + others) for standardizing native customizable form controls (`<selectlist>`, popover API, anchor positioning). Not a library — informs all the above.
- **Spectrum Web Components (Adobe):** Adobe's design system as web components on LitElement. swc-react wrapper supports 62 components. Per Adobe Express docs: "We recommend using swc-react over React Spectrum… more comprehensive set of components."
- **Carbon Web Components (IBM):** `@carbon/web-components` v2.54.0, Apache-2.0, built on Lit. Used at IBM.com. ~29K weekly npm downloads (lower than IBM scale suggests — most consumption is via CDN per-tag, not npm).
- **FAST (Microsoft):** **Effectively wound down as a standalone product.** `@microsoft/fast-react` is archived ("An archive of microsoft/fast, this project contains the source-code for FAST's deprecated React components."). `@microsoft/fast-foundation` has an RFC to be removed. Only **`@microsoft/fast-element`** survives as the engine powering **`@fluentui/web-components`** (the active line, now hosted inside the Fluent UI monorepo).

### Part VI — Desktop Frameworks

#### Electron (Chromium + Node.js)
- **Architecture:** Main process (Node.js) + one renderer per BrowserWindow (Chromium tab) + utility/extension/PTY hosts. IPC via MessagePort (modern) or `ipcMain`/`ipcRenderer` (legacy).
- **VS Code is the canonical citation.** Per Microsoft's official blog: "Enabling the sandbox in Electron renderer processes is a critical requirement for secure and reliable Electron applications such as Visual Studio Code. The sandbox reduces the harm that malicious code can cause… we managed to enable process sandboxing in VS Code, a journey that we started in early 2020 and plan to finish at the beginning of 2023." VS Code's renderer is sandboxed; the extension host runs in Electron's utility process API.
- **Installer/runtime cost:** Tens to ~150 MB installer, ~150–300 MB idle RAM, ~1–2 s startup per third-party measurements. Same on every OS (you ship Chromium).
- **Verdict:** Production-proven (Slack, Discord, Figma, Notion, VS Code). Choose when team is JS/TS-only and ecosystem maturity outweighs binary cost.

#### Tauri (v1, v2)
- **Architecture:** Rust core + OS WebView (WebView2/WebKit/WebKitGTK) + JSON-RPC IPC.
- **IPC quote (Tauri v2 docs):** "Tauri also provides a foreign function interface-like abstraction on top of IPC messages. The primary API, invoke, is similar to the browser's fetch API and allows the Frontend to invoke Rust functions, pass arguments, and receive data. Because this mechanism uses a JSON-RPC like protocol under the hood to serialize requests and responses, all arguments and return data must be serializable to JSON."
- **Capabilities (v2 ACL):** "A grouping and boundary mechanism developers can use to isolate access to the IPC layer. It controls application windows' and webviews' fine grained access to the Tauri core, application, or plugin commands. If a webview or its window is not matching any capability then it has no access to the IPC layer at all."
- **Isolation pattern:** "Tauri enforces the Isolation pattern while loading the page, forcing all IPC calls to Tauri Core to instead be routed through the sandboxed Isolation application first. Once the message is ready to be passed to Tauri Core, it is encrypted using the browser's SubtleCrypto implementation."
- **v2 (late 2024) added mobile (iOS/Android).** Levminer's published Tauri v1 benchmark (August 2022) measured a 2.5 MB Tauri installer vs an 85 MB Electron installer, Windows idle RAM 80 MB vs 120 MB, and startup 2 s vs 4 s. RaftLabs (2025) report Tauri 2 production apps at ~30–40 MB idle RAM vs 200–300 MB Electron, with Tauri startup under 0.5 s and Electron 1–2 s. The qualitative gap holds across every source; exact magnitudes vary.
- **Caveats:** WebView fragmentation (Safari/WebKit lags Chromium on Linux); Rust compile times; smaller plugin ecosystem than Electron.
- **Verdict for TermIxe:** This is the recommended desktop shell.

#### Neutralino
- **Architecture:** Native C++ runtime + system WebView. Lighter than Electron; less mature than Tauri. Useful for simple apps but lacks Tauri's security model.

#### Flutter Desktop (Skia → Impeller)
- **Impeller architecture (flutter.dev official):** "Predictable Performance: All shader compilation and reflection is performed offline at build time. All pipeline state objects are built upfront. Caching is explicit and under the control of the engine." Metal on iOS, Vulkan on Android API 29+, default on iOS in Flutter 3.27. Flutter docs explicitly: "As of the 3.27 release, Impeller is the default rendering engine for both iOS and Android API 29+. On devices running lower versions of Android or don't support Vulkan, Impeller falls back to the legacy OpenGL renderer."
- **Three-tree model:** Widgets (immutable, declarative) → Elements (instances) → RenderObjects (layout + paint).
- **Verdict:** Excellent for cross-platform UI where you control every pixel. Weaker for native-feel desktop apps; weaker for IDE-like text-input edge cases.

#### .NET MAUI, WinUI 3 / Windows App SDK, WPF, UWP
- **MAUI:** Cross-platform .NET UI (Windows/macOS/iOS/Android), abstraction over native controls. Stable but plagued by intermittent quality issues; commercially viable for Microsoft-shop teams.
- **WinUI 3 / Windows App SDK:** Modern Windows-native UI; Fluent design. Recommended for Windows-only.
- **WPF:** Legacy but stable; XAML retained-mode rendering on DirectX. Still the right answer for Windows-only LOB apps.
- **UWP:** Effectively legacy; superseded by WinUI 3.

#### Qt (QtWidgets, QtQuick/QML)
- **QtWidgets:** Retained-mode, native-feel widgets; the standard for serious cross-platform desktop apps (Telegram, OBS Studio, Krita). LGPL/commercial dual-license.
- **QtQuick/QML:** Declarative, scene-graph-based, OpenGL/Vulkan/Metal accelerated.
- **Verdict for TermIxe:** Possible but heavy C++ lift; weaker AI-tooling generation than React/TS.

#### GTK (GTK4, libadwaita)
- **GTK4:** Modern, GPU-accelerated (GSK renderer). libadwaita = GNOME design system on top.
- **Verdict:** Great for Linux-first apps; macOS/Windows ports lag.

#### JavaFX, Swing
- **Swing:** Pure Java retained-mode; legacy but stable.
- **JavaFX:** Modern Java UI with FXML + Scene Graph; declining mindshare.

#### SwiftUI, AppKit
- **SwiftUI (macOS):** Declarative, native, Apple-only. The right answer for a macOS-exclusive consumer app.
- **AppKit:** Legacy macOS native; still used under SwiftUI hood.

#### Jetpack Compose for Desktop / Compose Multiplatform (JetBrains)
- **Architecture:** Kotlin compiler-driven declarative UI; Skiko (Skia wrapper) for rendering across JVM desktop / iOS Native / Android / Wasm web. Per JetBrains: Compose Multiplatform 1.8.2 brought Windows-on-ARM64 support and made Windows software-rendering up to 6× faster than 1.7.3 via clang-built Skia.
- **iOS stable since 1.8.0, released May 6, 2025.** JetBrains: "Today marks a major milestone in the Kotlin Multiplatform journey: the release of Compose Multiplatform 1.8.0, which brings Compose for iOS to Stable." K2 compiler mandatory.
- **Verdict:** Excellent if your team is Kotlin-fluent. Renders every pixel via Skia — pixel-identical on all platforms.

#### Avalonia UI
- **Architecture (per Avalonia docs):** Retained-mode, Skia-backed rendering; WPF-inspired XAML + property system. Layers: Application → Controls → Layout → Rendering → Compositor → Platform Backend. Two-pass layout (Measure/Arrange). Single-threaded UI with Dispatcher marshaling.
- **Targets:** Windows, macOS, Linux, iOS, Android, WebAssembly.
- **Production users:** JetBrains (Rider, Fleet), Unity, GitHub, Schneider Electric. Per Devolutions' official GlobeNewswire press release dated July 1, 2025: "MONTREAL, July 01, 2025 (GLOBE NEWSWIRE) — Devolutions…has committed $3 million USD over the next three years to support Avalonia UI."
- **Verdict:** The spiritual successor to WPF and the best cross-platform .NET UI in 2026. Avalonia XPF lets existing WPF apps run unchanged on macOS/Linux.

#### Uno Platform
- C# + XAML cross-platform (Windows/macOS/Linux/Web/iOS/Android). Niche but viable for .NET shops.

#### Wails (Go + WebView)
- Go's answer to Tauri. Smaller community; v2 is solid for Go-shop teams.

#### Slint, egui, Iced, Dioxus
- **Slint:** DSL-driven, designer-tool-aware, embedded-first; dual-license (GPL/commercial).
- **egui:** Immediate-mode, pure Rust, ~10× more weekly downloads than Iced/Slint per Tritium's market data. Best for tools/games; weak a11y, IME issues on macOS until winit 0.31.
- **Iced:** Elm-architecture, retained-mode declarative; clean state model, accessibility incomplete.
- **Dioxus:** React-like in Rust, can target web/desktop/mobile via WebView or native.

#### Sciter
- HTML/CSS/JS but with a tiny custom engine (5 MB) rather than Chromium. Niche but excellent for embedded/kiosk UIs.

### Part VII — Mobile / Cross-Platform Overlap

- **React Native + RN-for-Web/Windows/macOS:** Microsoft maintains RN-Windows + RN-macOS. Combined with RN-Web (used by Twitter/X), enables one codebase web+mobile+desktop. Fabric renderer + TurboModules + Hermes JS engine (2024+).
- **Ionic + Capacitor:** Web tech in mobile WebView; complements (not competes with) Tauri's mobile model.
- **Expo:** RN superset with managed workflow, EAS Build, Expo Router; standard for modern RN.
- **Flutter Mobile:** Discussed above.
- **.NET MAUI mobile:** iOS/Android via .NET; for Microsoft-shop teams.

### Part VIII — IDE / Terminal Reference Stacks (Critical for TermIxe)

This section is the densest because it directly informs TermIxe's architecture.

#### VS Code's Stack
- **Shell:** Electron with sandboxed renderers (since 2023). Multi-process: main, renderer (per window), shared, extension host (utility process), PTY host.
- **IPC:** MessagePort-based.
- **UI primitives:** *VS Code does not use MUI/Chakra/etc.* It has a custom DI-based framework (`IInstantiationService`, ServiceCollection). Workbench widgets are bespoke. Strict layered codebase (`src/vs/`) enforced by build-time ESLint checks.
- **Editor:** **Monaco** — "generated straight from VS Code's sources with some shims around services the code needs to make it run in a web browser outside of its home." TypeScript.
- **Terminal:** **xterm.js**, maintained at Microsoft by Daniel Imms (@Tyriar). Three renderers: DOM (default), Canvas addon (`@xterm/addon-canvas`), WebGL2 addon (`@xterm/addon-webgl`). Per xterm release notes: "The canvas renderer has moved into an addon, significantly reducing the bundle size of the xterm module. This used to be the default renderer and is now recommended only as a fallback to the webgl addon."
- **Used by:** VS Code, Hyper, Tabby, ttyd, Theia, Jupyter Notebook, Replit.

#### Zed Editor
- **Stack:** Rust + custom GPU UI framework **GPUI**. Per GPUI README: "GPUI is still in active development as we work on the Zed code editor, and is still pre-1.0… On macOS, GPUI uses Metal for rendering." On Linux/Windows: Vulkan/DirectX.
- **Why not Electron:** Founder Nathan Sobo (also Atom + Electron co-creator) explicitly cited browser-engine overhead. "Web technology offered 'an easy path to shipping' but also limited performance and capabilities."
- **License:** Zed editor GPLv3; GPUI Apache 2.0.

#### Warp Terminal
- **Stack:** Rust + custom UI framework rendering on GPU. Per Warp engineering blog: "After a very brief experiment with Electron, we quickly pivoted to building in Rust and rendering directly on the GPU using Metal (Mac's GPU API)." And: "We've been building a custom UI framework in Rust that we use to render on the GPU… This level of performance would have been virtually impossible had we used a UI library like Electron or Flutter."
- **Same co-founder DNA as Zed/GPUI** (Sobo collaborated on early Warp UI work).

#### Hyper, Tabby
- **Hyper:** Electron + xterm.js + React. Plugin-driven. Easy to fork as a TermIxe reference architecture.
- **Tabby (formerly Terminus):** Electron + xterm.js + Angular. Has SSH/serial/SFTP built-in.

### Part IX — Comparative Verdict Matrices

#### 1. Enterprise dashboards / admin UIs
1. **MUI + MUI X DataGrid Premium** — broadest catalog, best free+paid grid in React.
2. **Ant Design** — densest free dataset for B2B/CRUD; ProComponents accelerate scaffolding.
3. **PrimeReact / PrimeNG / PrimeVue** — same vendor, polished, multi-framework.
4. **Mantine** — best DX, modern CSS Modules, RSC-friendly.
5. **NG-ZORRO** for Angular enterprise teams already on Antd.
6. **Kendo UI** if you need commercial SLA support.

#### 2. Consumer-facing products / marketing sites
1. **shadcn/ui + Tailwind** — total ownership of code, AI-tool-friendly.
2. **Radix UI + Tailwind** (or vanilla CSS) — for design-system-from-scratch teams.
3. **HeroUI** — Next.js + Tailwind, polished defaults.
4. **Aceternity / Magic UI** — animations and marketing-flair components.
5. **Tamagui** — if web + native share a brand.

#### 3. Developer tools / IDEs (TermIxe context)
1. **Tauri 2 + React + shadcn/ui + Radix + Tailwind + Monaco + xterm.js (webgl addon)** — recommended stack.
2. **Electron + same React stack** — fallback for fastest shipping or Linux WebView quality concerns.
3. **GPUI / native-Rust** — only if you can afford a UI-framework R&D budget like Zed.
4. **Compose Multiplatform Desktop** — if your team is Kotlin-fluent.
5. **Avalonia** — if you're a .NET shop and want true cross-platform.
6. **Blueprint** as React component pack — closest to "looks like a real desktop tool" out of the box.

#### 4. High-performance / low-latency apps
1. **Zed-style GPUI / Warp-style custom Rust+GPU** — sub-frame input latency.
2. **Flutter (Impeller)** — predictable 120 FPS, no JIT shader jank.
3. **Compose Multiplatform (Skiko)** — Skia GPU pipeline.
4. **Qt QtQuick** — mature, scene-graph-based.
5. **Avalonia** — Skia-backed, retained-mode, good GPU composition.
6. **Tauri + WebGL hot paths** — viable hybrid.

#### 5. Highly customizable design systems
1. **Radix Primitives + your CSS** — minimum opinionated DOM.
2. **React Aria / React Stately** — minimum opinionated DOM + best a11y.
3. **Ark UI (Chakra v3 substrate)** — cross-framework headless via Zag.js.
4. **Melt UI + Bits UI** — Svelte equivalent.
5. **MUI Base** — MUI's headless tier.

#### 6. Rapid prototyping
1. **shadcn/ui** — `npx shadcn add` and you're done.
2. **Mantine** — batteries-included.
3. **Ant Design** — densest free catalog.
4. **Quasar (Vue)** — full framework with CLI.
5. **Chakra UI** — fastest "Box bg=..." API.

#### 7. Cross-platform (web + desktop + mobile)
1. **Tamagui + React Native + Expo** — best web+native React story.
2. **Flutter** — single codebase across mobile/desktop/web.
3. **Compose Multiplatform** — Kotlin equivalent.
4. **Tauri 2** — desktop + mobile; web frontend stays standard.
5. **MAUI** for .NET teams.
6. **Quasar** for Vue teams.

### Part X — "Which is best" Across Critical Dimensions

| Dimension | Winner | Runner-up | Notes |
|---|---|---|---|
| **Best overall (web)** | shadcn/ui + Radix + Tailwind | Mantine v7 | The first owns nothing-in-node_modules; the second wins on batteries |
| **Best raw performance / latency** | Solid.js / Svelte 5 (web); GPUI / Warp Rust (desktop) | Lit (web); Flutter Impeller (desktop) | js-framework-benchmark consistent leaders |
| **Best flexibility / customization** | Radix Primitives + Tailwind | React Aria | Lowest opinion-cost |
| **Best component richness** | MUI (with MUI X) | Ant Design | MUI 100+, MUI X premium grids |
| **Best accessibility** | React Aria / React Spectrum | Radix Primitives | Adobe's three-tier separation + 30+ locales |
| **Best design-quality OOTB** | Radix Themes | Mantine | Tied; both pixel-clean |
| **Best desktop** | Tauri 2 (for WebView path); Avalonia (for native-rendered .NET); Flutter (for cross-platform) | Electron | Tauri wins on RAM/install; Electron on ecosystem |
| **Best cross-platform (web+desktop+mobile)** | Flutter | Tamagui + RN | Flutter ships everywhere from one codebase |
| **Best for IDE/dev-tool building** | **Tauri + React (shadcn/Radix) + Monaco + xterm.js** | Electron + same stack | TermIxe recommendation |
| **Best bundle size / lightest weight** | Lit / Web Components | Headless UI + Tailwind | ~5 KB for Lit |
| **Best TypeScript support** | Mantine, MUI, Radix, React Aria (tied) | Chakra v3 | All four type-export everything |
| **Best SSR/RSC compatibility** | Mantine v7 (CSS Modules) | MUI v6+ Pigment CSS | Build-time CSS extraction wins |

### Part XI — Architectural Pattern Comparisons

#### Headless vs Styled vs Hybrid
- **Headless:** Radix, React Aria, Headless UI, Ark UI, Melt UI, Bits UI. Behavior + a11y only.
- **Styled:** MUI, Chakra, Ant Design, Mantine, PrimeReact, Vuetify, Angular Material. Full visual opinion.
- **Hybrid:** shadcn/ui (headless behavior + opinionated default Tailwind classes you own), Radix Themes (Radix Primitives + Radix's opinionated styles).
- **Verdict:** Hybrid via shadcn/ui has won 2025–2026. It's the answer to "styled is too rigid, headless is too much work."

#### CSS-in-JS vs Zero-Runtime vs Utility-First vs CSS Modules
- **Runtime CSS-in-JS (Emotion, styled-components):** Legacy. RSC-incompatible. Being deprecated.
- **Zero-runtime CSS-in-JS (Pigment CSS, Panda CSS, Linaria, Vanilla Extract):** RSC-compatible, build-time extraction. Variants must be enumerated up-front.
- **Atomic CSS-in-JS (Griffel, Tamagui, StyleX):** Builds atomic classes; runtime merge for composition; AOT-extractable.
- **Utility-first (Tailwind v4):** Simplest mental model; AI-tool-friendly; Rust-based Oxide engine is blazing fast in v4.
- **CSS Modules (Mantine v7):** Scoped via build tool; simplest tool-chain; works with anything.

#### Retained-mode vs Immediate-mode (desktop)
- **Retained-mode** (WPF, Avalonia, Qt, GTK, JavaFX, native): tree of widget instances, framework re-renders changed subtrees. Best for IDE/business apps.
- **Immediate-mode** (egui, Dear ImGui): re-emit every frame. Best for tools, games, internal dashboards. Loses on a11y.
- **Hybrid declarative-on-retained** (SwiftUI, Compose, Flutter): you write declarative code; framework diffs and reconciles a retained tree.

#### WebView-based vs Native-rendered Desktop
| | WebView (Tauri/Electron/Wails) | Native-rendered (GPUI/Skiko/Impeller/Skia) |
|---|---|---|
| Pixel consistency | per OS | identical |
| RAM | high (Chromium) / moderate (Tauri) | low |
| Startup | slow | fast |
| Ecosystem | full web | platform-specific |
| A11y | inherits browser AT | must reimplement |
| Dev velocity | high | low–medium |
| Best for | apps that ARE web apps | apps that aren't |

#### Compiled vs Runtime Theming
- **Runtime:** ThemeProvider passes object through React context; CSS-in-JS reads at render. Flexible but slow.
- **Compiled:** Build-time CSS-variable generation; theme switches at runtime by toggling `data-theme` attributes. Mantine, MUI CssVars, Tailwind v4, Pigment CSS, Panda CSS all do this.

### Part XII — Concrete Performance Benchmarks (with caveats)

1. **js-framework-benchmark (Krausest, Chrome 137+, 2025):** SolidJS / Svelte 5 / Vanilla.js cluster within 5% of theoretical optimum; React + MUI Data Grid + heavy state management can be 2–3× slower on create-1k-rows and update-every-10th-row. Caveat: benchmark forbids virtualization, so it's not a real-world signal for tables — it's a framework-overhead signal.
2. **Tauri vs Electron — multiple measurement points:**
   - **Levminer (Aug 2022, Tauri v1):** Installer 2.5 MB vs 85 MB; Windows idle RAM 80 MB vs 120 MB; startup 2 s vs 4 s.
   - **RaftLabs / Gethopp (2025, Tauri v2):** Tauri ~30–50 MB idle vs Electron ~150–300 MB; Tauri ~0.5 s startup vs Electron 1–2 s; Tauri installers <10 MB vs Electron 80–150 MB.
   - Use Levminer's older v1 numbers as conservative floors and RaftLabs' v2 numbers as the current trajectory.
3. **Flutter Impeller:** Per flutter.dev: "As of the 3.27 release, Impeller is the default rendering engine for both iOS and Android API 29+." Third-party benchmarks claiming "50% faster frame rasterization" and "consistent 120 FPS" are unverified against Google's first-party measurements and should be treated as marketing claims until confirmed.
4. **Tamagui compiler:** "Reduces tree depth, flattening expensive styled components into div or View… Often reducing CSS bundle sizes by 40–60% compared to traditional approaches."

### Part XIII — Per-Framework "When to Use / When NOT to Use" Quick Verdicts

- **MUI** — Use: enterprise, MUI X grid needed. Avoid: brand-differentiated apps, RSC-first until Pigment exits alpha.
- **Chakra v3** — Use: greenfield with a11y priority. Avoid: migrating from v2 without budget.
- **Ant Design** — Use: data-heavy admin, Asian market. Avoid: marketing sites, brand-flexible designs.
- **Mantine** — Use: SaaS dashboards, RSC. Avoid: when MUI X DataGrid is a hard requirement.
- **shadcn/ui** — Use: anything new + Tailwind + AI tooling. Avoid: teams that don't want to own component code.
- **Radix Primitives** — Use: design-system substrate. Avoid: rapid prototyping.
- **Fluent UI v9** — Use: Microsoft ecosystem (Teams, Office). Avoid: outside MS look-and-feel needs.
- **React Aria** — Use: a11y-critical, custom DS. Avoid: rapid prototyping.
- **Lit/Shoelace** — Use: framework-agnostic shared component lib. Avoid: deep React/Vue integration patterns.
- **Tauri** — Use: new desktop app, security-sensitive, multi-platform. Avoid: WebKit-rendering edge cases on Linux, very large existing JS codebase.
- **Electron** — Use: fastest time-to-ship, full Node.js access, mature ecosystem. Avoid: RAM-constrained users, mobile targets.
- **Flutter Desktop** — Use: pixel-identical multi-platform, design-driven UI. Avoid: text-heavy IDEs, native-feel requirements.
- **Avalonia** — Use: cross-platform .NET, WPF migration. Avoid: non-.NET teams.
- **Compose Multiplatform** — Use: Kotlin-fluent teams, mobile+desktop+web. Avoid: low-Kotlin shops.
- **GPUI/Slint/egui/Iced** — Use: only if performance > ecosystem (Zed, Warp). Avoid: anything needing strong a11y/IME quickly.

---

## Recommendations (Concrete, Staged) for TermIxe / SoloZ AI

### Stage 0 — MVP (Months 0–3)
**Stack:** Tauri 2 + React 19 + TypeScript + Vite + Tailwind v4 + shadcn/ui (Radix-based components) + Monaco + xterm.js (with `@xterm/addon-webgl`). Backend in Rust with capabilities ACL.

**Rationale:** Maximum LLM-tooling leverage (Cursor/v0/Claude Code all generate shadcn). Lowest binary footprint (single-digit MB installer vs ~100 MB Electron in the Levminer measurements). Strongest security posture (Tauri capabilities). The exact stack VS Code, Hyper, and Tabby have validated for IDE/terminal in production (minus the Tauri swap).

**Benchmark to hit:** ≤ 60 MB idle RAM, ≤ 800 ms cold start, ≤ 16 ms input-to-paint latency on terminal.

### Stage 1 — Polish (Months 3–6)
- Replace any heavy shadcn components with Radix Primitives directly where you need surgical behavior control (command palette, multi-select tree).
- Add **React Aria** hooks for any complex widget (e.g., split-pane resize, virtualized tree, drag-drop) where you need real a11y.
- Profile xterm.js with WebGL renderer; consider porting render hot path to a custom WebGPU shader if you hit ≥ 10,000 line scroll-back limits.
- **Trigger to rethink:** If you cannot hit 16 ms terminal frame latency on mid-tier hardware → consider embedding a WebGPU canvas for the terminal grid, not a port to native.

### Stage 2 — Platform Expansion (Months 6–12)
- **Linux WebView quality:** WebKitGTK lags Chromium; if Linux users hit rendering bugs, ship a Tauri Linux variant that bundles a known-good WebKit or fall back to Electron for Linux only.
- **Mobile companion (iOS/Android):** Tauri 2 mobile + the same React codebase, OR an Expo (RN) app sharing UI via Tamagui.
- **Enterprise data dashboards:** Add Tremor or MUI X DataGrid into a separate route — don't bloat the core terminal bundle.

### Stage 3 — Performance Forks (Year 2+, only if data demands)
- Only if telemetry shows WebView is the bottleneck:
  - Move terminal renderer to a Rust-side WebGPU compositor exposed via a Tauri custom protocol.
  - Or evaluate a Zed-style GPUI fork for a "TermIxe Pro" SKU.
- **Trigger to rethink:** P99 input-to-paint > 33 ms (2 frames at 60 Hz) on a 100K-line scroll-back.

### What would change these recommendations
- If TermIxe pivots to a **Windows-only enterprise IDE** → reconsider WinUI 3 / WPF / Avalonia.
- If the team becomes **Kotlin-fluent** → Compose Multiplatform Desktop is a credible alternative.
- If LLM-driven UI generation becomes 2× more important than dev speed → double down on shadcn/ui (highest AI-tool friendliness).
- If Tauri 3 ships **Servo or WebKit2 with Chromium-equivalent CSS support on Linux** → re-evaluate Electron dependency for any Linux-quality reason.

---

## Caveats

1. **Numbers shift quarterly.** Bundle sizes, weekly downloads, and benchmark positions in this report are accurate as of May 2026 sources cited; treat any precise KB/ms figure as ±15%.
2. **Tauri-vs-Electron numbers are heterogeneous.** Levminer's frequently-cited 2022 Tauri v1 measurement (2.5 MB installer, 80 MB RAM, 2 s startup) is older and was on Tauri v1; newer 2025 case studies (RaftLabs, Gethopp) on Tauri v2 report dramatically smaller idle RAM (~30–50 MB) and sub-second startup. Some advocacy posts ("96% smaller!") amplify these gaps; the underlying engineering claim — Tauri is materially lighter on disk and RAM than Electron — is robust across every independent measurement, but specific magnitudes vary by app complexity and Tauri version.
3. **Chakra v3 community is rebuilding.** Some npm-download charts show v3 below v2 because adopters are still on v2; treat "downloads as proxy for popularity" carefully here.
4. **VS Code's exact Electron version drifts.** The report cites the architectural model (sandboxed renderers since 2023, utility-process extension host) — for the precise Electron version in any given month, read `package.json` in microsoft/vscode at the corresponding tag.
5. **FAST's status was the biggest framework-status finding.** `@microsoft/fast-react` is archived and the FAST suite is being absorbed into Fluent UI Web Components (`@microsoft/fast-element` survives only as an internal engine). Teams currently on FAST should plan migration to Fluent UI v9 Web Components.
6. **Rust GUI survey caveats:** boringcactus's "A 2025 Survey of Rust GUI Libraries" (Melody Horn, April 13, 2025) found 94.4% of 43 assessed GUI crates "aren't production-ready due to issues like build/setup failures, missing critical tested features, usability issues, or being outdated and unmaintained." Don't trust GitHub star counts in this category — test screen-reader and IME compatibility directly.
7. **Zed 1.0 / Warp open-sourcing dates** (April 2026, per multiple secondary sources) were not verified against the projects' own announcement blogs in this research; verify on zed.dev and warp.dev before citing externally.
8. **js-framework-benchmark caveats** are documented by the maintainer himself: virtualization is forbidden, so the benchmark is a framework-overhead signal, not a "real app" signal.
9. **MUI Pigment CSS is still alpha** as of the cited MUI blog post; production trajectory is clear, but the exact release where it becomes default is still TBD.
10. **License risk:** Slint requires commercial license for closed-source; Qt requires LGPL compliance or commercial; Sciter commercial; Kendo commercial. For TermIxe as a startup commercial product, prefer MIT/Apache 2.0 stack: Tauri (MIT/Apache), React (MIT), Tailwind (MIT), Radix (MIT), shadcn/ui (MIT), Monaco (MIT), xterm.js (MIT).
11. **Flutter Impeller performance claims** of "50% faster" and "120 FPS" appear in third-party posts (e.g., differ.blog) but were not located in first-party Google/Flutter measurements; treat as directional rather than precise until confirmed against the Flutter team's published benchmarks.
12. **Avalonia funding source corrected.** The $3 million Devolutions sponsorship was announced July 1, 2025 (not June 2025) per the GlobeNewswire press release: "MONTREAL, July 01, 2025 (GLOBE NEWSWIRE) — Devolutions…has committed $3 million USD over the next three years to support Avalonia UI."