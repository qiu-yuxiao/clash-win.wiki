# FAQ · 常见问题解答

### Q1：Clash Win 和 Clash Mini 可以安装在同一台电脑上吗？可以同时打开运行吗？
**答：可以同机安装共处，但不能同时运行。**
两者的配置文件与订阅数据分别存放在独立的 `%APPDATA%` 目录（互不删改任何磁盘文件或注册表项）；但由于两者 1:1 共用相同的代理端口（`10801`–`10803`）、单实例端口（`33335`）及系统服务（`clash_verge_service`），启动其中一方时会自动清理并接管另一方正在运行的客户端与内核进程。切换使用时直接双击想用的那一方即可，详见 [Relationship with Clash Mini](Relationship-with-Clash-Mini)。

---

### Q2：Clash Win 是 Clash Mini 的官方替代品吗？
**答：不是替代品，而是同作者打造的纯原生姊妹克隆项目。**
Clash Mini 保持其独立的 `3.x` 演进路线；Clash Win 采用纯 AI 生成的现代 C++20 + Win32 + Direct2D 架构，以 `0.x` 独立版本号演进（当前 `v0.2.10`，已 1:1 同步至 Clash Mini `v3.2.5`），专为追求极致原生性能、零 WebView2 依赖的 Windows 用户打造。

---

### Q3：为什么首次安装或运行时弹出 Windows SmartScreen「未知发布者」警告？
**答：因为未购买商业 Authenticode EV 代码签名证书（与 Clash Mini 一致）。**
请始终从官方 [GitHub Releases](https://github.com/qiu-yuxiao/clash-win/releases) 下载，并使用 `Get-FileHash -Algorithm SHA256` 对照同版本的 `SHA256SUMS.txt` 校验一致性；确认无误后在 SmartScreen 弹窗中点击「更多信息 → 仍要运行」即可。应用内自动更新额外内置了 **Minisign Ed25519** 公钥强验签，未通过签名校验的更新包绝不会被执行。

---

### Q4：Clash Win 的配置文件、订阅和日志保存在哪里？
**答：**
* **安装版（默认）**：`%APPDATA%\io.github.clash-win.clash-win\`（内含 `config.yaml`、`verge.yaml`、`profiles.yaml`、`profiles\`、`logs\`、`cores\` 等）。
* **便携版（Portable）**：程序所在目录下的 `.config\io.github.clash-win.clash-win\`（由 `.config\PORTABLE` 标记文件激活）。
* 您也可以在设置抽屉底部点击 **[系统调试运行日志]** 直接在界面内查看实时日志，或通过左上角帮助菜单快捷打开配置/日志目录。

---

### Q5：开启 TUN 模式时为什么会提示安装/重配置系统服务或弹出 UAC？
**答：** TUN 虚拟网卡需要管理员级特权，Clash Win 通过 Windows 系统服务 `clash_verge_service` 实现权限分离（日常运行无需以管理员身份启动主程序）。首次开启 TUN，或此前运行过 Clash Mini 导致该服务指向对方目录时，Clash Win 会弹出友好确认框，经一次 UAC 授权后即可自动完成服务接管与启动。

---

### Q6：如果安全软件误删了 `win-mihomo.exe` 内核文件怎么办？
**答：** Clash Win 内置了内核缺失自动恢复机制（`core_updater`）。当检测到代理内核 `win-mihomo.exe` 缺失时，会自动从可信源下载对应版本（`mihomo v1.19.33`）并完成完整性校验与热恢复；您也可从设置/帮助菜单中检查内核与客户端更新。

---

### Q7：如何重新打开初次安装时的「两步式新手引导」，或模拟全新清洁安装？
**答：**
* **随时重新打开**：将窗口拉宽并打开设置抽屉，点击左下角 **`?`（帮助与工具）→ 新手引导（Getting Started）** 即可随时再次体验两步式引导流程。
* **彻底清洁安装**：运行卸载程序（或安装器的重装维护页选择卸载）时勾选 **「删除应用程序数据（Delete the application data）」**（便携版直接删除程序目录下的 `.config` 文件夹），再次安装启动时即会完整触发初次清洁安装的自动剪贴板嗅探与就绪引导。

---

### Q8：需要提前安装 Edge WebView2、.NET 或 VC++ 运行库吗？
**答：完全不需要。** Clash Win 使用 MSVC 静态运行时（`/MT`）编译，仅调用 Windows 10/11 系统自带的 Win32、Direct2D 与 DirectWrite 系统组件，真正做到单包零外部运行时依赖。

---

### Q9：Clash Win 支持哪 13 种语言？是否支持视障用户的声音读屏软件（讲述人 / NVDA）？
**答：**
* **13 种界面语言（100% 支持）**：完整内置 `简体中文`、`繁體中文`、`English`、`日本語`、`한국어`、`Русский`、`Deutsch`、`Español`、`Bahasa Indonesia`、`Türkçe`、`فارسی`（波斯语）、`العربية`（阿拉伯语）、`Татарча`（鞑靼语）共 13 套语言包（840+ 词条），支持安装器/系统语言自动识别，也可在放大窗口（高度 `≥ 831 DIP`）后通过设置抽屉左下角 **`[Language]`** 菜单免重启即时热切换。
* **无障碍声音读屏（100% 原生支持）**：自 `v0.2.10` 起，Clash Win 在零 WebView2 的纯 Direct2D 自绘架构上完整实现了原生 **Windows UI Automation (`WM_GETOBJECT` / `IRawElementProvider*`)** 读屏桥接，全面支持 **Windows 讲述人（Narrator，快捷键 `Win + Ctrl + Enter`）**、**NVDA**、**JAWS** 等主流读屏软件对全界面按钮、开关、双因子滑块、输入框、代理节点列表（自动聚合节点名、协议、延迟、当前激活状态及序号/总数）、两步式新手向导与顶部实时通知条进行 13 国语言语音朗读、模态焦点隔离及 `Tab` / `Shift + Tab` / `Space` 全键盘无障碍操控。
