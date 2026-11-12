# Developer Guide · 开发者与发版手册

欢迎查阅 Clash Win 开发者指南。在修改任何代码前，请先阅读主仓库根目录下的最高工程宪章 [`移植基本准则.md`](https://github.com/qiu-yuxiao/clash-win/blob/main/移植基本准则.md) 与贡献指南 [`CONTRIBUTING.md`](https://github.com/qiu-yuxiao/clash-win/blob/main/CONTRIBUTING.md)。

---

## 1. 开发环境准备

* **操作系统**：Windows 10 / Windows 11 x64
* **编译器与工具链**：Visual Studio 2022（或 Build Tools），勾选「使用 C++ 的桌面开发」工作负载
* **构建工具**：CMake 3.20+（VS 2022 自带即可）、NSIS 3.x（本地打包安装包时使用）

克隆仓库后的初始化步骤：

```powershell
# 1. 安装受版本库跟踪的 Git 强制钩子（pre-push 发版门禁）
powershell -NoProfile -ExecutionPolicy Bypass -File scripts\install_hooks.ps1

# 2. 放置并校验 sidecar/ 目录下的 5 个上游二进制文件
#    （基线版本与精确 SHA256 见 docs/05-sidecar-内核资产.md）
powershell -NoProfile -ExecutionPolicy Bypass -File scripts\verify_sidecar.ps1

# 3. 生成 CMake 工程并执行标准增量编译（自动剥离冲突的 *_PROXY 环境变量）
cmake -B build -G "Visual Studio 17 2022" -A x64
powershell -NoProfile -ExecutionPolicy Bypass -File scripts\build.ps1 -Configuration Release

# 4. 运行全量离线隔离单测（自动注入 CLASHWIN_HOME_OVERRIDE，绝不触碰真实 %APPDATA%）
powershell -NoProfile -ExecutionPolicy Bypass -File scripts\run_tests.ps1
```

编译产物位于 `build\bin\Release\clashwin.exe`（注意：直接运行未加隔离环境变量的 `clashwin.exe` 会触发同机互斥逻辑并关闭正在运行的 Clash Mini，日常验证请优先运行隔离单测 `scripts\run_tests.ps1`）。

---

## 2. 仓库目录结构

| 路径 | 职责说明 |
| :--- | :--- |
| `include/clashwin/` | 公共配置常量（`constants.h` 为 `kAppVersion` 版本号唯一真源）与跨模块模型头 |
| `src/` | 全部核心实现：`app/`、`ui/`（含 `scenes/` 与 `theme/`）、`core/`、`mihomo/`、`enhance/`、`cmd/`、`config/`、`system/`、`update/`、`i18n/`、`util/` |
| `tests/` | 全量离线单元与离屏像素回归测试套件（`clashwin_test`） |
| `assets/locales/` | 13 国语言 JSON 词典资源 |
| `resources/` | GeoIP/GeoSite 数据库、内置规则集、图标与 `用户必读.txt` |
| `sidecar/` | 本地构建所需 5 个上游二进制（`.gitignore` 排除，由 `verify_sidecar.ps1` 校验） |
| `installer/` | NSIS 安装与卸载脚本（`clashwin.nsi`，含服务借用与归还逻辑） |
| `scripts/` | 标准构建（`build.ps1`）、单测（`run_tests.ps1`）、出处门禁（`ui_src_gate.ps1`）、7 道发版预检（`release_preflight.ps1`）与唯一发版入口（`release.ps1`） |
| `docs/` | 工程文档索引（`docs/README.md`）、发版手册、已知限制与历轮审计归档 |

---

## 3. 核心研发铁律

1. **1:1 对齐与源码出处门禁**：UI 与交互行为严格对齐 Clash Mini（当前基线 `v3.2.5`），禁止脱离上游真源凭主观臆断改写数值或交互；修改 `src/ui/` 后必须通过 `scripts\ui_src_gate.ps1`。
2. **端口与参数禁止错开**：所有代理端口（`10801`–`10803`）、单实例端口（`33335`）及管道名均与 Clash Mini 1:1 对齐，通过启动互斥与服务借还机制保障同机和平共处。
3. **PowerShell 脚本编码规范**：`scripts/*.ps1` 与 `installer/*.ps1` 必须保持 **UTF-8 with BOM + CRLF** 编码，以确保在中文 Windows PowerShell 5.1（CP936）下零解析乱码（`release_preflight.ps1` GATE 2 强制校验）。

---

## 4. 确定性发版流程（Mandatory Release Pipeline）

任何新版本发布严禁手敲 `git tag` 直接推送，必须通过唯一入口 `scripts/release.ps1` 执行（完整说明见 [`docs/RELEASE_PROCESS.md`](https://github.com/qiu-yuxiao/clash-win/blob/main/docs/RELEASE_PROCESS.md)）：

```powershell
# 第一步：本地完整预演（自动同步三处版本号 + 7 道门禁预检 + 全量回归 + 本地打包校验）
powershell -NoProfile -ExecutionPolicy Bypass -File scripts\release.ps1 -Version <X.Y.Z>

# 第二步：正式推送发版（同步 dev/main + 推送 tag 触发 CI + 回拉核验产物 + 更新签名清单）
powershell -NoProfile -ExecutionPolicy Bypass -File scripts\release.ps1 -Version <X.Y.Z> -SkipBuild -Push -Yes
```

---

## 5. 分支与开源协议

* `dev`：日常研发主干分支。
* `main`：默认展示与发布分支，与 `dev` 保持快进同步（Fast-Forward）。
* 许可证：**GPL-3.0-only**。
