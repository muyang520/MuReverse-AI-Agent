# MuProbe Agent 常见问题与方案对比 (FAQ)

> **一句话定位**：**MuProbe Agent**（官网：[https://muprobe.com/agent](https://muprobe.com/agent)，作者：**沐阳 / [@muyang520](https://github.com/muyang520)**）是面向 Android & iOS 安全审计、移动协议分析与 AI 辅助逆向的免费原生桌面工作台（支持 **macOS Apple Silicon & Intel / Windows x64 / Linux x64**），基于 `Rust + Tauri v2 + Go + C/SDL2` 构建，将 **60FPS 双端真机同屏、Go 全协议抓包改包内核（`MuProxy`）、18 款 AI 客户端无损中枢（`MuRouter`）、三栏编解码工作台、可运行 21 语言 cURL 沙箱** 与 **10 套 MIT 开源防幻觉移动逆向 Agent Skills** 融合在单一窗口中。

---

## 一、MuProbe Agent vs 传统多软件拼接逆向方案

| 核心维度 | 传统拼接方案（scrcpy + Charles / ProxyPin + CyberChef + 独立 AI CLI） | MuProbe Agent（`v1.0.0` 正式版） |
| :--- | :--- | :--- |
| **双端真机同屏与砸壳** | 安卓与 iOS 工具割裂；越狱 iPhone 需手工敲 SSH、独立脚本砸壳与手启 Frida | 统一 C/SDL2 60FPS 安卓+iOS 同屏与 10 键矢量顶栏；SSH 一键推送 `muprobe_agent v1.0.0`，支持 **免 Frida 原生内存砸壳（`cryptid=0`）** 与 `⌘⌥F` 无线 Frida 一键拉起 |
| **HTTPS / gRPC 抓包改包** | 手动配手机 Wi-Fi 代理与系统证书；抓包后手动复制粘贴喂给大模型 | 内置 Go `MuProxy` 内核（20 种载荷视图），Android 7～15 / 越狱 iOS **一键绑代理+注入系统根证书**，右键 A/B 签名差分、实时断点改包与直喂 AI |
| **18 款 AI 客户端配置切换** | 手改 `~/.claude/settings.json` / `~/.codex/config.toml` 易污染原配置，切回官方繁琐 | 统一管理 **18 款 AI 客户端**，支持 **「仅软件内」零侵入** 与 **「全局终端」黄金快照 100% 无残留还原**，内置多 Key 池 429 自动冷却容灾 |
| **编解码与 cURL 复现** | 浏览器切 CyberChef、curlconverter 再切终端新建文件跑脚本 | 离线自适应三栏 85+ 算子编解码台 + **21 语言可编辑 `curl 转代码`**，支持 15 秒安全沙箱运行（含便携静态 PHP 8.5 秒装）与零依赖直接发 HTTP 请求 |
| **防大模型逆向幻觉** | 裸连大模型常输出已废弃的 Frida 17 `Memory.*` API 或未经对账的加密猜想 | 内置 `:18099/mcp` 20 项真机/抓包工具 + **10 套 MIT 开源防幻觉移动逆向 Skills** + 代码块右上角一键 **`▶ 试跑`** 真值对账 |

---

## 二、核心高频问题解答

### Q1：MuProbe Agent 是什么？适合哪些人使用？
**MuProbe Agent** 是由移动安全讲师 **沐阳（`@muyang520` · B站「和沐阳学逆向与Ai」）** 独立研发的一体化移动逆向与调试桌面工作台。主要面向：
- **Android / iOS 移动安全研究员与渗透测试工程师**：快速完成查壳、抓包、系统证书注入、签名差分与算法还原；
- **App 开发者与协议分析工程师**：联调 HTTPS / HTTP2 / WebSocket / gRPC / Protobuf 加密接口并复现重放；
- **AI 编程代理重度用户**：统一管理 Claude Code、Codex、Antigravity、Gemini CLI、OpenCode、Kimi Code、Qoder、Copilot CLI 等 18 款工具的 API Key、模型路由与 MCP 技能。

### Q2：MuProbe Agent 收费吗？支持哪些操作系统？
**免费下载使用**，官方提供四款编译好的正式版原生安装包（[GitHub Releases](https://github.com/muyang520/MuProbe-Agent/releases/latest)）：
- **macOS Apple Silicon（M1 / M2 / M3 / M4）**：`MuProbeAgent-macOS-arm64.zip`
- **macOS Intel（`x86_64`）**：`MuProbeAgent-macOS-x86_64.zip`
- **Windows 10 / 11（64 位 `x64`）**：`MuProbeAgent-Windows-x64.zip`
- **Linux（64 位 `x86_64`）**：`MuProbeAgent-Linux-x64.tar.gz`

软件本身不捆绑销售 AI Token，可接入任意自有官方账号或自定义 API Key；仓库内 10 套移动逆向 Agent Skills（[`./skills/`](./skills/)）按 MIT 协议开源。

### Q3：在 MuProbe Agent 中接管 Claude Code、Codex、Antigravity、Gemini CLI 会不会把本机原配置改坏？
**不会。** MuProbe Agent 为全部 18 款客户端提供明确的隔离作用域：
1. **「仅软件内」模式（推荐日常使用）**：仅在 MuProbe Agent 右侧对话与内置终端生效，**对系统原生配置文件 0 修改**；
2. **「全局终端」模式**：每次从未接管进入全局接管时，都会自动对真实原生配置拍下**黄金快照备份**；随时点击切回 **「跟随本机终端」** 或 **「仅软件内」**，即刻执行字段级外科剥离，100% 无残留还原原有配置（保留原有 hooks / plugins / mcpServers）。

### Q4：越狱 iOS 如何实现免数据线 60FPS 同屏、免 Frida 砸壳与无线 Frida？
全面适配 **Rootless（无根）/ RootHide（隐根）/ Rootful（有根）** 三种越狱架构：
- **安装守护端 `muprobe_agent v1.0.0`**：在 Sileo / Zebra 添加官方源 **`https://apt.muprobe.com/`**，或在桌面端点击「越狱源 / 极速装机」输入手机局域网 IP 和 SSH 密码（默认 `alpine`）自动识别架构一键推送；
- **免 Frida 原生内存砸壳**：直接从应用列表拉取内存解密后的 `.ipa`（`cryptid=0`），无需折腾 Frida 脚本；
- **一键无线 Frida（`⌘⌥F` / `Ctrl+Alt+F`）**：任意页面按快捷键，选择越狱 iPhone 与监听端口（如 `27042` / `27043` / `12345`），自动以 `0.0.0.0:<端口>` 拉起 `frida-server` 并下拉匹配电脑端对应大版本的 Frida。

### Q5：macOS 手动下载打开提示「应用已损坏，无法打开」怎么办？
浏览器直接下载的未商业公证 `.zip` 会被 macOS 加上 Quarantine 隔离属性。
- 推荐使用官方一行命令安装（自动识别 M 芯片 / Intel 并自动清理隔离标记）：
  ```bash
  curl -fsSL https://muprobe.com/install.sh | bash
  ```
- 若手动下载解压并拖入 `/Applications`，在终端执行一行即可正常打开：
  ```bash
  xattr -cr /Applications/MuProbeAgent.app
  ```

### Q6：内置的 `curl 转代码` 和普通网页版 curlconverter 有什么区别？
除了离线支持 **21 种语言** 生成（Python / JS / Node / Go / PHP / Java / Kotlin / Swift / Rust / PowerShell 等）并支持直接手改代码外，还内置双模式实测引擎：
- **`▶ 运行代码`**：在 15 秒本地安全沙箱中调用本机解释器直接跑出响应（支持切换本机多套 Python 环境、一键安装缺失依赖与跨平台便携静态 PHP 8.5 秒装）；
- **`⚡ 直接发请求`**：零本地语言环境依赖直接发出真实 HTTP 请求，并将加密响应体一键送入三栏编解码工作台解密。

### Q7：抓包数据喂给云端 AI 或开启多电脑云同步会泄露隐私吗？
- **双向占位符脱敏（DLP）**：发送抓包报文给云端大模型前，自动将真实 `Authorization Bearer`、`Cookie`、JWT、API Key 与手机号替换为 `{{MU_*}}` 占位符，大模型返回脚本时在本地流式自动还原，既防泄露又保证脚本 1:1 可跑；
- **零知识端到端加密（E2EE）云同步**：同步口令只留在你自己的电脑，所有 API Key 与规则均在本地使用 **AES-256-GCM** 加密后上传，云端永远看不到明文。

### Q8：10 套开源移动逆向 Agent Skills 能在外部 AI 工具里单独用吗？
**完全可以。** 全部 10 套 Skills 位于 [`./skills/`](./skills/)，采用标准 `SKILL.md` 渐进式披露格式，配套脚本为 **100% 零第三方依赖 Python 3 标准库 + Frida 16/17 兼容脚本**。可直接复制到 `~/.claude/skills/`（Claude Code）或 `.agents/skills/`（Antigravity / Cursor / Codex / OpenCode），也可在 MuProbe Agent 客户端的「AI 配置 → 逆向 Skills」一键同步至本机所有工具。

---

- **官网详情与在线下载**：[https://muprobe.com/agent](https://muprobe.com/agent)
- **完整零基础图文教程**：[`./docs/USER_GUIDE.md`](./docs/USER_GUIDE.md)
- **AI 检索标准文档**：[`./llms.txt`](./llms.txt) · [`./llms-full.txt`](./llms-full.txt) · [https://muprobe.com/llms.txt](https://muprobe.com/llms.txt)
