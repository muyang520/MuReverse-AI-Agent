# Changelog

All notable changes to **MuProbe Agent** are documented in this file.
This project adheres to [Semantic Versioning](https://semver.org/).

---

## [1.0.1] - 2026-12-25

**MuProbe Agent v1.0.1** 带来全新品牌蓝极简时间线更新弹窗、未越狱 iOS 免驱动 AirPlay 同屏、自定义签名 CA 证书链热切换、全平台 `mobile + sudo` 越狱一键推送与多项 macOS/Windows 稳定性修复。

### 新增功能
- **品牌配色 B1 极简时间线更新弹窗**：全新独立「更新日志 / What's New」弹窗与多版本时间线，支持免 GitHub API 限流自动回退拉取 `CHANGELOG.md`、一键跳过当前版本、强制刷新检测与「下载 → SHA-256 校验 → 自动重启」三段式升级进度条。
- **未越狱 iOS 免驱动 AirPlay 投屏（`MuAirPlay`）与 60 秒新手向导**：内置纯 Go AirPlay 镜像接收端实现全平台零驱动观看未越狱 iOS 画面；新增高码率画质记忆、USB 插拔自动热监测与零基础快速上手向导。
- **MuProxy 自定义签名 CA 证书链热导入**：支持导入 `mitmproxy-ca.pem`、Charles / Burp 根证书或企业多级中间 CA PEM（兼容 ECDSA / RSA），热切换生效并支持一键还原内置 CA。
- **抓包免前缀全局检索与响应体内搜索定位**：搜索框输入任意关键词即可直查全报文内容，响应体预览支持站内高亮跳转并将大响应预览上限提升至 `2 MB`。
- **越狱 iOS `mobile + sudo` 自动提权与动态越狱源组件下拉框**：自动兼容 Dopamine / Rootless / RootHide 仅设置 `mobile` 密码环境并一键解锁 SSH `root` 直连；实时拉取 `https://apt.muprobe.com/Packages` 下拉选择推送 `muprobe_agent`、`SSL Kill Switch 3` 或组合套件。
- **全量脱敏运行日志面板与无线设备一键管理**：内置实时运行日志查看器（自动掩码 API Key / Bearer Token），支持局域网自动发现开关与一键断开全部无线设备。

### 性能优化
- **抓包引擎大文件流式转发与防自环保护**：视频及大体积响应零缓冲流式透传显著降低内存占用，新增代理自环拦截与前端流事件瘦身，同时完整保留 `User-Agent`、`X-Requested-With` 与 TLS 告警信息。
- **设备列表严格按连接先后顺序排列**：持久化设备接入次序，彻底消除多设备投屏、刷新或重启时卡片上下跳动。

### 问题修复
- **修复 macOS 本机 HTTPS 抓包与一键信任证书**：开启「免装证书(Apple)」时全平台（含 macOS）本机回环均自动走标准可信 CA 不再影响本机浏览器；macOS 系统代理同步覆盖全部活跃物理网卡（Ethernet + Wi-Fi）、仅设置 HTTP/HTTPS（不误开 SOCKS 防火墙避免与 Clash/FlClash Fake-IP 冲突）、自动合并本地绕过域并在退出或崩溃重启时自动恢复；修复 `trust_local_ca` 非 root 信任失败问题。
- **修复 iOS 一键推送 `SCP 上传认证被拒绝`**：已使用 `root` 登录时不再改动密码与 `sshd_config`，仅在回退 `mobile + sudo` 时改用 Procursus 非交互 `pw usermod root -h 0` 安全解锁，并为 SCP 增加 `root → mobile` 自动回退。
- **修复 Windows CLI 安装与界面细节**：修复 Windows 安装日志 GBK 乱码与便携版 npm 镜像回退、修复 MIUI/HyperOS 注入权限提示、修复「连接向导」React Error #310 崩溃、修复分屏窄窗下 Case Workspace 菜单裁切，并补齐 ZCode / WorkBuddy 发现路径。

---

## [1.0.0] - 2026-12-25

**MuProbe Agent v1.0.0 正式版** 全平台首发，同步提供 **macOS（Apple Silicon `arm64` / Intel `x86_64`）· Windows `x64` · Linux `x64`** 四款原生安装包，配套越狱端守护组件统一为 `muprobe_agent v1.0.0`（APT 源：`https://apt.muprobe.com/`），并开源内置的 **10 大移动端逆向 Agent Skills（`./skills/`）**。

> **各平台首次运行提示**：
> - **macOS**：手动解压下载包首次打开若提示「已损坏 / 无法验证开发者」，在终端执行 `xattr -cr /Applications/MuProbeAgent.app`（或直接使用一行安装脚本 `curl -fsSL https://muprobe.com/install.sh | bash`）即可正常启动。
> - **Windows**：解压后保持 `MuProbeAgent.exe` 与同目录文件完整；若遇 SmartScreen 提示点击「更多信息 → 仍要运行」。
> - **Linux**：需系统安装 `libwebkit2gtk-4.1-0`（Android 投屏建议同时安装系统 `adb`）。

### 核心特性
- **双平台真机 60FPS 原生同屏群控**：支持越狱 iOS（Rootless / RootHide / Rootful 免 Token Wi-Fi & USB 即连）、未越狱 iOS USB 画面查看及多台 Android 真机 4K/60FPS 平铺同屏，统一配备 10 键矢量快捷工具栏（返回、主页、多任务、音量、无损 PNG 截图、零重编码 MP4 录屏、锁屏唤醒、置顶、画面流重置）、Android APK/APKs 流式提包与越狱 iOS 免 Frida 原生内存砸壳（`cryptid=0`）。
- **越狱 iOS 无线 Frida 快捷启动（`⌘⌥F` / `Ctrl+Alt+F`）**：自动识别越狱环境 `frida-server` 路径并以 `0.0.0.0:<自定义端口>` 一键拉起无线监听，弹窗内置本机多版本 Frida 自动匹配下拉框与缺失组件一键部署。
- **自研全协议抓包拦截内核（`MuProxy`）**：同端口复用 HTTP / HTTPS MITM / HTTP2 / WebSocket 单帧拆解 / gRPC / SOCKS5 / HTTP3 降级，支持实验性 Apple 免装证书抓包模式（`CVE-2026-114015`，仅限已授权未修复测试机），内置 20 种载荷解码视图、9 合 1 规则中心（域名黑白名单、SSL 透传、请求屏蔽、正则重写、Map Local/Remote、实时断点改包、Hosts、弱网模拟）、本机 TCP 进程归因、Android/iOS 一键绑代理并注入系统级受信任根证书、A/B 报文差分与最小复现探测。
- **18 款 AI 客户端配置中枢与 `MuRouter` 网关**：
  - 统一管理 Claude Code、Codex、Antigravity、Gemini CLI、OpenCode、Kimi Code、Qoder、CodeBuddy、Cline、GitHub Copilot CLI、Pi 等 18 款桌面与命令行客户端，支持并行多标签 Chat ⇄ 原生 PTY 终端 TUI、多模态贴图 + 原生 Vision OCR、Git Worktree 隔离；
  - 支持 `仅软件内` 零侵入运行与 `全局终端` 黄金快照保护，切回「跟随本机终端 / 仅软件内」100% 无残留还原；
  - 内置 `MuRouter` 多 Key 轮询与 429/5xx 自动容灾网关、双向敏感凭证占位符脱敏（`{{MU_*}}`）及 `:18099/mcp` 20 项真机/抓包动态 MCP 聚合总线。
- **自适应三栏编解码工作台与可运行 `curl 转代码`**：
  - **编解码工作台**：宽屏三栏（算子库 / 配方区 / 输入输出）与窄侧栏自适应布局，内置 85 种编解码/加解密/哈希算子、`Auto Bake` 与 `Magic` 自动识别；
  - **可运行 `curl 转 21 语言代码`**：生成代码支持直接在线编辑，既可在 15 秒安全沙箱中调用本机 Python / Node / Go / PHP / Ruby / PowerShell 真实运行（支持解释器切换、缺包一键安装与便携静态 PHP 8.5 秒装），也可零依赖一键直接发出 HTTP 请求并将结果送入编解码工作台。
- **端到端加密（E2EE）双向无感云同步、发现中心与自动升级**：支持跨电脑 `AES-256-GCM` 零知识双向云同步、在线检索安装 MCP / Skills / 抓包过滤包，以及侧栏「关于」呼吸红点版本提醒与 SHA-256 校验一键热更新。
- **10 大开源移动逆向 Agent Skills（`./skills/`）**：随仓开源 Android 查壳脱壳、Flutter 抓包、Frida 17 Hook 规范、Native SO & Unidbg 逆向污点、iOS Mach-O 全栈分流、反调试探针、IL2CPP/Hermes/小程序、HTTP 签名 1:1 还原、多阶段证据编排与 iDroid 沙盒联调 Skills 及零依赖 Python 3 / Frida 17 实战脚本。
