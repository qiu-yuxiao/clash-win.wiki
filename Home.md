# Welcome to the Clash Win Wiki

**Clash Win** 是 **Clash Mini**（当前已 1:1 同步至 **v3.2.5**）的像素级完美纯原生 Windows 克隆版本 —— 全仓纯 AI 构建、无一行人工手写代码，采用现代 **C++20 + Win32 API + Direct2D / DirectWrite** 打造，除编程语言与名称外与 Clash Mini 完全一致。

> **核心定位**：极简、零门槛、开箱即用；零 Chromium / WebView2 依赖，可与 Clash Mini 同机安装共处，但不可同时运行。

当前稳定版本线：**v0.2.10**（独立于 Clash Mini 的 `3.x` 版本号演进）。

---

## 核心对比（Clash Mini vs. Clash Win）

| 维度 | Clash Mini | Clash Win |
| :--- | :--- | :--- |
| **UI 与宿主栈** | Tauri 2 + Rust + React / MUI (WebView2) | **纯 C++20 + Win32 + Direct2D / DirectWrite** |
| **浏览器引擎** | Edge WebView2 (Chromium) | **零浏览器引擎（0 MB WebView）** |
| **代码形态** | 上游参考真源（已同步至 **v3.2.5**） | **100% 纯 AI 生成，无一行人工代码** |
| **功能与视觉** | 基准版本 | **像素级与语义级 1:1 对齐** |
| **首次 / 全新安装体验** | 两步式零门槛引导向导 | **1:1 两步式零门槛向导（安装器语言继承 + 剪贴板自动嗅探 + 实测就绪仪表盘）** |
| **多语言国际化（i18n）** | 13 种语言（840+ 词条） | **1:1 完整内置全部 13 种语言，支持安装器/系统识别与免重启热切换** |
| **无障碍读屏（A11y）** | WebView2 暴露 `aria-*` 供讲述人/NVDA 朗读 | **1:1 原生 Win32 UI Automation（`WM_GETOBJECT` / `IRawElementProvider*`）—— 零 WebView 支持讲述人 / NVDA / JAWS 13 语种朗读与控制** |
| **轻量化待机** | 销毁 WebView 释放内存 | **真正零 D2D 渲染驻留 + `--guardian` 伴生看门狗** |
| **同机关系** | 独立配置目录 | **「借用与归还」：可同机共处，不可同时运行** |

---

## Wiki 导航目录

1. **[Installation · 下载、安装与首启零门槛向导](Installation)** — 安装包（NSIS 三语向导）与便携包选型、全新安装**两步式零门槛新手引导**（剪贴板自动嗅探 / 实测就绪仪表盘）与代理端口（`10801`）。
2. **[Configuration · 功能与配置指南](Configuration)** — 流量接管（系统代理 / TUN）、过滤子集自动测速择优、六套皮肤双因子调节、右键快捷路由与轻量化守护。
3. **[FAQ · 常见问题解答](FAQ)** — SmartScreen 提示说明、与 Clash Mini 切换、TUN 服务授权、应用内自动更新与故障排查。
4. **[Relationship with Clash Mini · 与 Clash Mini 的共存互斥关系](Relationship-with-Clash-Mini)** — 「借用与归还」共存互斥机制、1:1 端口映射表与共享服务（`clash_verge_service`）详解。
5. **[Architecture · 原生技术架构](Architecture)** — Direct2D 自绘控件树、命名管道 IPC、双频 `TCP:53` 自愈探针、1×1 防杀哨兵窗与 `--guardian` 无感重挂机制。
6. **[Developer Guide · 开发者与发版手册](Developer-Guide)** — 源码编译、`sidecar` 二进制校验、隔离单测与 `scripts/release.ps1` 强制发版流水线。
