# Installation · 下载、安装与首启零门槛向导

## 1. 获取安装包与清洁/升级安装向导

前往 [GitHub Releases](https://github.com/qiu-yuxiao/clash-win/releases) 下载最新版本，每个版本均提供两种 Windows x64 产物及校验文件：

| 产物文件 | 形态说明 | 适用场景 |
| :--- | :--- | :--- |
| `ClashWin_<version>_x64-setup.exe` | **NSIS 安装版** | 推荐日常主力使用；内置 **简体中文 / English / Русский** 语言选择与升级/重装维护向导，安装至 `Program Files`（需一次 UAC 授权），自动配置或共用 `clash_verge_service` 系统服务 |
| `ClashWin_<version>_x64_portable.zip` | **Portable 便携版** | 解压即用（内置 `.config/PORTABLE` 标记），配置与日志完全保存在程序目录 `.config\io.github.clash-win.clash-win\` 下，默认不写注册表 |
| `SHA256SUMS.txt` | **SHA256 校验清单** | 记录上述两个产物的精确 SHA256 哈希值 |

运行前可在 PowerShell 中核对 SHA256：

```powershell
Get-FileHash .\ClashWin_<version>_x64-setup.exe -Algorithm SHA256
Get-FileHash .\ClashWin_<version>_x64_portable.zip -Algorithm SHA256
```

* **安装器语言无缝继承**：在 NSIS 安装向导开头选择的语言（简体中文 / English / Русский）会被主程序在首次启动时自动继承为默认 UI 界面语言（便携版则自动识别当前 Windows 系统区域并匹配 13 套内置语言包）。
* **清洁安装与重装维护页**：若本机已安装旧版或同版，安装器会自动展示维护选项（支持覆盖升级或「安装前卸载」；卸载页可选勾选「删除应用程序数据」以执行彻底的清洁安装重置）。

> **关于 Windows SmartScreen「未知发布者」提示**：与 Clash Mini 相同，Clash Win 个人开源构建未附带付费商业 Authenticode EV 代码签名证书。首次运行安装包或 `clashwin.exe` 时若出现 SmartScreen 提示，核对 `SHA256SUMS.txt` 一致后点击「更多信息 → 仍要运行」即可。后续应用内自动更新由内置 **Minisign Ed25519 公钥**强验签保护。

---

## 2. 初次 / 清洁安装：两步式零门槛新手引导（First-Run Onboarding）

初次安装、便携版首次解压运行或执行清洁重置后启动 `clashwin.exe`（在尚未导入任何订阅配置时），应用会在 500ms 内自动弹出专为零基础用户打造的**两步式零门槛新手向导**：

| STEP 1 / 2 · 智能嗅探与一键导入 | STEP 2 / 2 · 并发测速与实测就绪仪表盘 |
| :---: | :---: |
| <img src="https://raw.githubusercontent.com/qiu-yuxiao/clash-win/main/docs/assets/screenshot_first_run_step1.png" alt="First-Run Guide Step 1" width="270" /> | <img src="https://raw.githubusercontent.com/qiu-yuxiao/clash-win/main/docs/assets/screenshot_first_run_step2.png" alt="First-Run Guide Step 2" width="270" /> |

### 第一步（STEP 1 / 2）：`🎉 欢迎使用 Clash Win` —— 剪贴板智能嗅探与一键导入
* **剪贴板自动嗅探横幅**：向导打开瞬间会自动检测系统剪贴板。若您已提前复制好机场订阅地址（`http://` / `https://` / `clash://`）或单节点链接（支持 VLESS、Hysteria2、Trojan、VMess、SS、WireGuard、Tuic 等 19 种主流协议），界面会直接亮起绿色虚线提示条 **`✨ 检测到剪贴板中有订阅链接，点击填入或按 Enter 直接导入`** —— 无需手动粘贴，直接敲击回车即可一步完成导入！
* **贴心防迷路引导**：若您暂时还未准备订阅链接而点击 **[稍后手动配置]**，向导关闭的同时会**自动为您滑开左侧设置抽屉**，直接展示顶部的「订阅与机场配置」卡片位置，新用户绝不会迷路。

### 第二步（STEP 2 / 2）：`🚀 订阅已就绪` —— 自动接管与真实连通性仪表盘
* **自动开启系统代理**：订阅导入成功后，若系统代理与 TUN 均处于关闭状态，向导会自动为您开启 **系统代理（System Proxy）** 接管，免去再去设置页找开关的步骤。
* **并发测速与诚实就绪反馈**：后台立即对全部节点发起并发延迟测速并择优激活最快节点；绿色就绪仪表盘实时展示 **`🌐 当前最优节点`** 名称与 **`⚡ xx ms`** 延迟胶囊。若遇极端网络导致节点超时，仪表盘会如实提示并提供 **[🔄 重新测速并优选节点]** 一键自愈按钮（绝不虚假宣称已连通）。
* **一键实测外网连通**：底部配备快捷验证入口，点击即可直接打开浏览器实测国际网络秒开效果，或点击 **[进入主界面]** 开启日常使用。
* **随时重温引导**：日常使用中，您随时可在宽窗设置底栏点击 **`?`（帮助与工具）→ 新手引导** 重新唤起该向导。

---

## 3. 其他软件手动代理端口配置

导入完成后浏览器与绝大多数桌面应用即可直接联网。对于少数不支持读取系统代理的终端或客户端软件，请手动配置本地代理（端口与 Clash Mini 1:1 完全一致）：

| 协议类型 | 代理地址 | 默认端口 | 说明 |
| :--- | :--- | :--- | :--- |
| **Mixed（HTTP + SOCKS5 混合）** | `127.0.0.1` | **`10801`** | 推荐首选（可在设置抽屉「Mixed Port」修改） |
| **SOCKS5 专用** | `127.0.0.1` | `10802` | 独立 SOCKS5 监听端口 |
| **HTTP 专用** | `127.0.0.1` | `10803` | 独立 HTTP 监听端口 |

若目标程序（如锁区游戏、部分命令行工具）既无代理设置又忽略系统代理，可在设置抽屉中切换至 **TUN 模式**。

---

## 4. 桌面迷你流量监控模式

将窗口拖拽缩小至最小尺寸（`271×126`），Clash Win 会自动折叠节点列表并切换为紧凑的桌面实时流量监控小组件（可配合右上角图钉按钮置顶显示）；随时拉大窗口即可恢复完整界面。
