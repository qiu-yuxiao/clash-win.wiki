# Welcome to the Clash Win Wiki

**Clash Win** is the **Windows-native C++ rewrite of [Clash Mini](https://github.com/qiu-yuxiao/clash-mini)** — same minimalist, zero-config philosophy and 3D skeuomorphic look, rebuilt from the ground up on pure Win32 + Direct2D with modern C++20. No Chromium, no WebView2, no JavaScript runtime.

> **宗旨**：极简，零门槛，开箱即用 —— 与 Clash Mini 完全一致，只是更轻、更快、更原生。

Current version line: **v0.1.0** (independent from Clash Mini's 3.x numbering).

---

## Why Clash Win?

| | Clash Mini (Tauri/WebView2) | Clash Win (native C++) |
|---|---|---|
| UI engine | WebView2 (Chromium) | Direct2D / DirectWrite |
| Runtime memory | ~80 MB+ | **~15–25 MB** |
| Cold startup | JS/web warm-up | **Sub-150 ms** |
| Feature set | Baseline | 1:1 aligned |

Clash Win keeps every user-visible workflow of Clash Mini — subscription import, auto node switching, rule updates, mini traffic monitor, six skins, right-click routing — while replacing the entire web layer with hand-written native rendering.

---

## Wiki Navigation

1. **[Installation · 安装与首次使用](Installation)**
2. **[Configuration · 配置指南](Configuration)**
3. **[FAQ · 常见问题](FAQ)**
4. **[Architecture · 技术架构](Architecture)**
5. **[Relationship with Clash Mini · 与 Clash Mini 的关系](Relationship-with-Clash-Mini)**
6. **[Developer Guide · 开发者手册](Developer-Guide)**
