# Installation · 下载、安装与快速上手

## 1. 获取安装包与安全校验

前往 [GitHub Releases](https://github.com/qiu-yuxiao/clash-win/releases) 下载最新版本，每个版本均提供两种 Windows x64 产物及校验文件：

| 产物文件 | 形态说明 | 适用场景 |
| :--- | :--- | :--- |
| `ClashWin_<version>_x64-setup.exe` | **NSIS 安装版** | 推荐日常主力使用；安装至 `Program Files`（需一次 UAC 管理员授权），自动配置或接管 `clash_verge_service` 系统服务 |
| `ClashWin_<version>_x64_portable.zip` | **Portable 便携版** | 解压即用（内置 `.config/PORTABLE` 标记），配置与日志完全保存在程序目录 `.config\io.github.clash-win.clash-win\` 下，默认不写注册表 |
| `SHA256SUMS.txt` | **SHA256 校验清单** | 记录上述两个产物的精确 SHA256 哈希值 |

运行前可在 PowerShell 中核对 SHA256：

```powershell
Get-FileHash .\ClashWin_<version>_x64-setup.exe -Algorithm SHA256
Get-FileHash .\ClashWin_<version>_x64_portable.zip -Algorithm SHA256
```

> **关于 Windows SmartScreen「未知发布者」提示**：与 Clash Mini 相同，Clash Win 个人开源构建未附带付费商业 Authenticode EV 代码签名证书。首次运行安装包或 `clashwin.exe` 时若出现 SmartScreen 提示，核对 `SHA256SUMS.txt` 一致后点击「更多信息 → 仍要运行」即可。后续应用内自动更新由内置 **Minisign Ed25519 公钥**强验签保护。

---

## 2. 首次启动与导入订阅

1. 启动 `clashwin.exe`（若首次启动且尚无订阅，可跟随首次运行引导或点击右上角 **[齿轮]** 按钮打开设置抽屉）。
2. 在「订阅与机场配置」卡片中，将订阅链接或节点链接（支持 VLESS / Hysteria2 / Trojan / VMess / Shadowsocks / WireGuard / Tuic 等 19 种主流协议）粘贴至输入框。
3. 点击 **[导入节点信息]**，客户端将自动下载配置、执行增强流水线、并发测速并自动激活延迟最低的可用节点。
4. 导入完成后浏览器即可直接访问网络（默认自动开启系统代理）。

---

## 3. 其他软件手动代理端口配置

大多数应用会自动遵循 Windows 系统代理。对于少数不支持自动读取系统代理的终端或客户端软件，请手动配置本地代理（端口与 Clash Mini 1:1 完全一致）：

| 协议类型 | 代理地址 | 默认端口 | 说明 |
| :--- | :--- | :--- | :--- |
| **Mixed（HTTP + SOCKS5 混合）** | `127.0.0.1` | **`10801`** | 推荐首选（可在设置抽屉「Mixed Port」修改） |
| **SOCKS5 专用** | `127.0.0.1` | `10802` | 独立 SOCKS5 监听端口 |
| **HTTP 专用** | `127.0.0.1` | `10803` | 独立 HTTP 监听端口 |

若目标程序（如锁区游戏、部分命令行工具）既无代理设置又忽略系统代理，可在设置抽屉中切换至 **TUN 模式**。

---

## 4. 桌面迷你流量监控模式

将窗口拖拽缩小至最小尺寸（`271×126`），Clash Win 会自动折叠节点列表并切换为紧凑的桌面实时流量监控小组件（可配合右上角图钉按钮置顶显示）；随时拉大窗口即可恢复完整界面。
