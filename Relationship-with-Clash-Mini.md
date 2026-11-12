# Relationship with Clash Mini · 与 Clash Mini 的共存互斥关系

**Clash Win 是 Clash Mini 的像素级 1:1 纯原生 C++20 克隆版本 —— 可同机共处，但不可同时使用。**

---

## 1. 核心定位与「像素级克隆」内涵

* **功能与像素 1:1 对齐（1:1 Parity）**：Clash Win 以 Clash Mini 源码（当前同步锚点 **v3.2.5**）为唯一行为与视觉真源，从窗口几何尺寸、六套主题皮肤、双因子滑块查表公式、13 套语言包，到订阅增强流水线、过滤子集测速择优、双频 `TCP:53` 断流自愈与连接路径控制，全部逐行对齐。
* **纯原生实现独立（Zero Shared Runtime）**：全仓代码 100% 由 AI 生成、无一行人工手写代码，完全使用现代 C++20 + Win32 + Direct2D / DirectWrite 构建，与 Tauri / Rust / React / WebView2 零代码共享、零浏览器引擎耦合。
* **独立版本线（Independent Versioning）**：Clash Win 从 `v0.1.0` 起步演进（当前 `v0.2.10`），不跟随 Clash Mini 的 `3.x` 版本号命名。

---

## 2. 同机「借用与归还」共存互斥方针（Borrow & Return）

自 `v0.2.1` 起，Clash Win 确立了完善的**和平磁盘共处 + 运行期自动互斥**机制：

### 磁盘与配置层：完全隔离、互不侵犯
* **独立数据目录**：
  * Clash Win：`%APPDATA%\io.github.clash-win.clash-win`（便携版位于 `<exe>\.config\io.github.clash-win.clash-win`）
  * Clash Mini：`%APPDATA%\io.github.clash-mini.clash-mini`
* **零破坏承诺**：Clash Win 的安装器、主程序与卸载器**绝不删除或修改** Clash Mini 的安装目录、配置文件、桌面快捷方式或开机自启注册表项。

### 运行时与系统服务层：1:1 对齐、礼貌接管、卸载归还
* **启动与安装自动互斥**：当启动或安装 Clash Win 时，若检测到后台存在运行中的 Clash Mini（`Clash Mini.exe`）或其内核（`mini-mihomo.exe`），会自动干净终止对方运行态进程并接管代理端口与系统服务，避免双端同时抢占系统代理或虚拟网卡造成网络死锁。
* **`clash_verge_service` 借用与归还**：
  * 双端共用同名 Windows 服务 `clash_verge_service`。开启 TUN 模式时若服务当前指向另一方路径，Clash Win 会在 UAC 授权后将服务二进制路径切换至自身目录下的 `clash-verge-service.exe`。
  * **卸载自动归还**：当卸载 Clash Win 时，卸载脚本会自动探测本机是否仍安装有 Clash Mini；若存在，则自动重新调用对方的服务安装器将 `clash_verge_service` 归还给 Clash Mini，确保对方后续开启 TUN 不受任何影响。

---

## 3. 运行时网络与 IPC 参数对照表（1:1 完全一致）

| 资源项 | Clash Win | Clash Mini |
| :--- | :--- | :--- |
| **Mixed 混合代理端口** | `10801` | `10801` |
| **SOCKS5 代理端口** | `10802` | `10802` |
| **HTTP 代理端口** | `10803` | `10803` |
| **HTTP 守护兜底端口** | `7899` | `7899` |
| **External Controller** | `9098`（占用时向上顺延） | `9098`（占用时向上顺延） |
| **单实例唤醒 / PAC 端口** | `33335`（Dev `33336`） | `33335`（Dev `33336`） |
| **命名管道 IPC** | `\\.\pipe\mini-mihomo-win` | `\\.\pipe\mini-mihomo-win` |
| **Controller 密钥** | `adapted-by-qiu-yuxiao` | `adapted-by-qiu-yuxiao` |
| **代理内核可执行文件名** | `win-mihomo.exe`（`mihomo v1.19.33`） | `mini-mihomo.exe`（`mihomo v1.19.33`） |
| **特权系统服务名** | `clash_verge_service` | `clash_verge_service` |

---

## 4. 开源谱系与许可证

Clash Mini 衍生自开源项目 [Clash Verge Rev](https://github.com/clash-verge-rev/clash-verge-rev)；Clash Win 作为 Clash Mini 的纯原生 C++ 克隆，同样严格遵循 **GPL-3.0-only** 开源协议发布，并向所有上游开源作者致敬。
