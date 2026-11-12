# Architecture · 原生技术架构

Clash Win 使用纯现代 C++20 模块化静态库架构，在不依赖任何浏览器内核的前提下完整重现了 Clash Mini 的全部前端视觉组件与后端核心流水线。完整工程文档索引见主仓库 [`docs/README.md`](https://github.com/qiu-yuxiao/clash-win/blob/main/docs/README.md)。

---

## 1. 分层架构全景图

```text
┌──────────────────────────────────────────────────────────────────────┐
│  UI Scenes (clashwin_ui)                                             │
│  TitleBar · QuickBar · NodeList (1/3-col virtualized) · TrafficPane  │
│  SettingsDrawer (4 cards + skin bar) · ConnectionsPanel · Modals     │
├──────────────────────────────────────────────────────────────────────┤
│  Retained Widget, Theme & UIA Engine (clashwin_ui + clashwin_i18n)   │
│  Direct2D 1.1 / DirectWrite / WIC · 6 Skins × Dual-Factor Palettes   │
│  Native Win32 UI Automation (WM_GETOBJECT / IRawElementProvider*)    │
│  Per-Monitor v2 DPI · Independent Layered WS_EX_NOACTIVATE Tooltips  │
├──────────────────────────────────────────────────────────────────────┤
│  Win32 Host & Process Guardian (clashwin_app + clashwin_system)      │
│  Frameless DWM Host · Tray & Zero-Render Standby · clash:// Scheme   │
│  Coexist Mutual-Exclusion · 1×1 Sentinel Windows · --guardian (~1MB) │
├──────────────────────────────────────────────────────────────────────┤
│  Command & Event Bus Layer (clashwin_cmd)                            │
│  44-Action CommandService Facade · Debounced EventBus · Minisign OTA │
├──────────────────────────────────────────────────────────────────────┤
│  Core Lifecycle & Enhance Pipeline (clashwin_core + clashwin_enhance)│
│  win-mihomo.exe (v1.19.33) + clash_verge_service SCM/IPC             │
│  Dual-Freq TCP:53 Health Monitor · DelayManager · Filtered AutoSelect│
│  YAML Merge/Seq/Chain/TUN/DNS Pipeline + Offline QuickJS Script.js   │
├──────────────────────────────────────────────────────────────────────┤
│  Transport & Foundation (clashwin_mihomo + clashwin_config + util)   │
│  HTTP/1.1 & WebSocket over Named Pipe (\\.\pipe\mini-mihomo-win)     │
│  WinHTTP · Ed25519 / BLAKE2b · Atomic Config Drafts & State Serde    │
└──────────────────────────────────────────────────────────────────────┘
```

---

## 2. 关键原生工程特性

* **零浏览器引擎与离屏像素级可测性**：
  整套 UI 基于自研保留模式（Retained-Mode）Widget 树与 Direct2D 硬件加速绘制，同时支持 WIC 离屏软件位图渲染（`D2dRenderTarget::create_offscreen`），使布局几何、六套主题配色与文本排版均可直接在无头单元测试中进行像素级断言。
* **纯自绘控件树原生 UI Automation 无障碍桥接**：
  通过 `UiaWindowBridge`（`WM_GETOBJECT` + `IRawElementProviderSimple` / `Fragment` / `FragmentRoot` 及 `Invoke`、`Toggle`、`Value`、`RangeValue`、`SelectionItem`、`ExpandCollapse` 六大控制模式）将保留模式 Widget 树与复合控件虚拟子项直接映射为标准 Windows UIA 树，配合 `UiaRaiseNotificationEvent` 实时通知播报、模态作用域裁剪与生命周期断连守卫，在不引入任何 DOM/WebView 的前提下实现与 Chromium 等级的讲述人/NVDA 13 语种读屏体验。
* **命名管道全双工通信（Named Pipe HTTP + WebSocket）**：
  客户端与 `win-mihomo.exe`（`v1.19.33`）优先通过 Windows 命名管道 `\\.\pipe\mini-mihomo-win` 承载 REST 控制与 `/traffic`、`/connections`、`/logs`、`/memory` 四路实时 WebSocket 流（附 TCP Controller 自动兜底），连接面板采用 `epochId + sequenceId` 快照/增量状态机与 300 ms 节流渲染。
* **双频 `TCP:53` 按需降频自愈探针**：
  后台健康度监控器通过直连公网 IP `TCP:53` 与 DNS 解析双通道探测真实连通性，配合 60 秒新鲜度门控与 10 秒死节点复核门控，在彻底杜绝拨测风暴的同时实现 15～25 秒级断流自动切换。
* **零渲染待机 + 双重防清理自愈架构**：
  进入托盘轻量化模式后完全停止 Direct2D 帧绘制；通过屏幕外 1×1 哨兵窗口对规避第三方清理软件误杀，并由 `--guardian` 极轻伴生进程（工作集 `~1 MB`，纯内核对象阻塞等待、零轮询 CPU）实时看护——一旦主进程异常终止，立即以 `--guardian-respawn` 拉起新实例并无感接管存活的 `win-mihomo.exe` 内核，实现零断流恢复。
* **端到端强验签自动更新**：
  应用内客户端更新通过内置 Ed25519 公钥（纯原生 `ed25519` + `blake2b` 实现，兼容 Minisign 格式）校验 `updater/app-update.json` 清单签名，防止中间人篡改。
