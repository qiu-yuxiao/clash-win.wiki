# Architecture · 技术架构

Clash Win replaces Clash Mini's web frontend layer with a hand-written native stack. The design contract lives in [`docs/`](https://github.com/qiu-yuxiao/clash-win/tree/main/docs) (phase1 census & PRD, phase2 C++20 architecture & task breakdown T01–T26).

## Layer map

```
┌─────────────────────────────────────────────┐
│  Scenes: node list · traffic · connections  │
│  drawer (5 cards) · modals · mini-monitor   │
├─────────────────────────────────────────────┤
│  Widget tree (retained) + i18n (13 langs)   │
│  Direct2D / DirectWrite rendering, DPI v2   │
├─────────────────────────────────────────────┤
│  Frameless Win32 host: NCHITTEST resize,    │
│  WM_SIZING clamp, tray, single instance,    │
│  clash:// deep links                        │
├─────────────────────────────────────────────┤
│  EventBus + CommandService facade           │
├─────────────────────────────────────────────┤
│  Core layer: mihomo REST+WS (WinHTTP),      │
│  delay manager, auto-select, profile timer  │
│  enhance pipeline (subscription → config)   │
├─────────────────────────────────────────────┤
│  Lifecycle: sidecar + clash-verge-service,  │
│  monitor guard, port guard, graceful exit   │
└─────────────────────────────────────────────┘
```

## Key properties

* **Zero web engine** — no Chromium/WebView2, no JS runtime; UI is a retained widget tree painted by Direct2D with hardware acceleration.
* **Six-skin theme system** — palette sets + CSS-variable-equivalent token chains, hot-switchable, verified by offscreen pixel assertions in tests.
* **Deterministic pipeline handling** — snapshot/delta connection state machine with epoch comparison and gap resync; 300 ms throttling.
* **Robust lifecycle** — 7-step graceful exit, session/signal handling, restart recovery, kernel hot-update and client self-update via manifest (`updater/app-update.json`).
* **Test culture** — each task lands as one compilable + smoke-tested commit; the suite includes pixel-level UI assertions and flaky-proofed timing cases.

## Build

CMake 3.20+ / Visual Studio 2022 (`CMakePresets.json`), C++20 strict. See [Developer Guide](Developer-Guide).
