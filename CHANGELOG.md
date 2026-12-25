# Changelog

All notable changes to **MuProbe Agent** are documented in this file.
This project adheres to [Semantic Versioning](https://semver.org/).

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
