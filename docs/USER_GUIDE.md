# MuProbe Agent 零基础完整使用教程（v1.0.0 正式版）

> **面向零基础新手**：哪怕你之前没用过 Charles、scrcpy 或命令行 AI 工具，按这份教程一步步操作，也能在 **10 分钟内** 完成「手机 60FPS 同屏 + 全协议抓包改包 + 多引擎 AI 协同分析 + 编解码试跑」全套环境搭建。

---

## 一、MuProbe Agent 能帮你做什么？

简单来说，它把以前需要同时打开 **5～6 个软件**（投屏工具 + 抓包软件 + 编解码网页 + 终端 AI + 越狱管理）才能完成的逆向分析流，整合进了一个原生桌面窗口里：

```mermaid
flowchart LR
    A["1. 下载安装<br/>macOS / Win / Linux"] --> B["2. 连接手机<br/>60FPS 同屏 + 无线控制"]
    B --> C["3. 一键抓包改包<br/>自动绑代理 & 注入证书"]
    C --> D["4. AI 协同分析<br/>读包 / 写脚本 / 沙箱试跑"]
    D --> E["5. 效率进阶<br/>三栏编解码 · 无线 Frida · 云同步"]
```

- **双平台真机 60FPS 同屏群控**：同时控制多台 Android / iPhone 真机，统一提供 10 键矢量快捷栏（返回、主页、多任务、音量、无损 PNG 截图、实时 MP4 录屏、锁屏唤醒、置顶、流重置），支持越狱 iOS 免 Frida 原生内存砸壳。
- **内置全协议抓包内核（`MuProxy`）**：无需另装 Charles / Fiddler；同端口支持 HTTP/HTTPS/HTTP2/WebSocket/gRPC/SOCKS5，自动绑定手机代理与系统根证书，内置 20 种载荷视图、断点改包、Mock 与重放。
- **18 款 AI 客户端配置中枢 & 多标签工作台**：统一管理 Claude Code、Codex、Antigravity、ZCode、WorkBuddy、Gemini CLI、Kimi Code、OpenCode、Qoder、CodeBuddy、Cline、Copilot CLI 等 18 款工具，支持 `仅软件内 / 全局终端` 一键无损切换，在右侧直接贴图、读包、写脚本并一键沙箱试跑。
- **逆向效率百宝箱**：内置自适应三栏编解码工作台（85 种算子）、可运行 `curl 转 21 语言代码`（支持 15 秒安全沙箱运行 & 直接发请求）、`⌘⌥F` 越狱 iOS 无线 Frida 快捷启动、跨电脑端到端加密（E2EE）双向无感云同步。

---

## 二、第一步：下载与首次启动

前往官方发布页 **[GitHub Releases](https://github.com/muyang520/MuProbe-Agent/releases/latest)** 下载对应你电脑的安装包，或使用一行命令极速安装：

```bash
# macOS（自动识别 Apple Silicon M 系列 / Intel 芯片并自动清理隔离标记）& Linux
curl -fsSL https://muprobe.com/install.sh | bash
```

```powershell
# Windows PowerShell 一行安装（自动解除 SmartScreen 锁定并创建桌面快捷方式）
irm https://muprobe.com/install.ps1 | iex
```

| 你的电脑系统 | 手动下载对应安装包 | 怎么看自己电脑类型 |
| --- | --- | --- |
| **macOS（Apple Silicon M1/M2/M3/M4）** | `MuProbeAgent-macOS-arm64.zip` | 左上角 `` →「关于本机」→ 芯片显示 Apple M 系列 |
| **macOS（Intel x86_64）** | `MuProbeAgent-macOS-x86_64.zip` | 左上角 `` →「关于本机」→ 处理器显示 Intel |
| **Windows 10 / 11（64 位 x64）** | `MuProbeAgent-Windows-x64.zip` | 绝大多数 64 位 Windows 电脑 |
| **Linux（64 位 x86_64）** | `MuProbeAgent-Linux-x64.tar.gz` | Ubuntu / Debian / Fedora / Arch 等桌面发行版 |

### 各系统首次启动避坑指南

> [!TIP]
> **macOS 手动下载提示「应用已损坏，无法打开」或「无法验证开发者」怎么办？**
> 浏览器直接下载的 `.zip` 会被 macOS 加上隔离属性（Quarantine）。
> 1. 解压后将 `MuProbeAgent.app` 拖入 **应用程序（`/Applications`）** 文件夹；
> 2. 打开「终端」执行下面一行命令即可正常启动：
> ```bash
> xattr -cr /Applications/MuProbeAgent.app
> ```
> 首次打开若弹出「本地网络权限」或「摄像头/采集权限」（用于 iPhone USB 画面采集），请点击 **允许**。

> [!NOTE]
> **Windows 首次启动注意**
> 1. 建议解压到无特殊符号的常规目录（例如 `D:\MuProbeAgent\`），保持 `MuProbeAgent.exe` 与同级资源文件在同一目录；
> 2. 若弹出 Windows SmartScreen 蓝色提示框，点击 **「更多信息」→「仍要运行」**；若安全软件误拦截抓包组件 `muproxy-core.exe` 或投屏组件 `android-scrcpy.exe`，将整个解压目录加入信任白名单即可。

> [!NOTE]
> **Linux 首次启动注意**
> 1. 解压 `tar -xzf MuProbeAgent-Linux-x64.tar.gz` 后运行 `./MuProbeAgent`；
> 2. Ubuntu / Debian 系若提示缺少 WebKitGTK 依赖，执行一次安装即可：
> ```bash
> sudo apt update && sudo apt install -y libwebkit2gtk-4.1-0 adb zenity xclip
> ```

---

## 三、第二步：30 秒认识工作台界面

![设备管理与右侧 AI 逆向助手](../assets/screenshots/01-devices-fleet.png)

打开软件后，整个界面分成 **左、中、右** 三个协同区域：

1. **左侧导航栏**（按 `⌘B` / `Ctrl+B` 可折叠）：
   - **设备管理**：管理所有在线 Android / iPhone 真机，发起 60FPS 投屏、一键装机、应用管理与砸壳、无线 Frida。
   - **抓包分析**：查看实时 HTTP/HTTPS/WebSocket/gRPC 请求，搜索过滤、断点改包、A/B 差分与重放。
   - **发现**：一键安装缺失的 AI 命令行客户端、逆向 Skills、外部 MCP 桥（如 IDA / JADX）与抓包噪音过滤包。
   - **辅助面板开关**：随时展开/收纳右侧 **AI 助手（`⌘J`）** 与 **编解码（`⌘E`）**，与中间抓包/设备界面并排双开。
   - **左下角入口**：**AI 枢纽**（管理 API Key 与 18 款客户端）、**账号与云同步**、**运行环境**、**关于**（有新版本时会亮起呼吸红点提示，支持一键自动升级）。
2. **中间主工作区**：显示当前选中的「设备管理 / 抓包分析 / 发现」。
3. **右侧辅助面板**：多标签 AI 逆向对话 / 原生终端 TUI / 编解码工作台，拖动分隔线可自由调宽，也可点击右上角按钮全屏专注使用。

---

## 四、第三步：连接手机并开启 60FPS 同屏

点击左侧 **「设备管理」**，按你的手机类型操作：

### 情况 A：连接 Android 手机（无需 Root 即可 60FPS 投屏）

1. 在手机打开 **设置 → 关于手机**，连续点击「版本号」7 次开启 **开发者选项**；
2. 进入 **开发者选项**，打开 **「USB 调试」**（小米 / 红米 / POCO 机型需同时开启 **「USB 调试（安全设置）」** 才能允许电脑鼠标点击屏幕）；
3. 插上 USB 数据线，在手机弹窗中勾选并点击 **始终允许 USB 调试**；
4. 回到 MuProbe Agent（按 `⌘R` / `Ctrl+R` 刷新），点击设备卡片上的 **「投屏」** 即可弹出 60FPS 低延迟控制窗口；同一 Wi-Fi 下点击无线转换按钮即可拔线无线投屏。

### 情况 B：连接 iPhone（支持越狱 Wi-Fi 全功能 & 未越狱 USB 查看）

- **未越狱 iPhone**：USB 插上 Mac 并在手机点击「信任此电脑」，支持免越狱 USB 画面查看。
- **已越狱 iPhone（推荐，解锁 Wi-Fi 60FPS 触控投屏 + 零感绑代理证书 + 免 Frida 原生内存砸壳）**：
  1. 在「设备管理」右上角点击 **「一键装机」** → 切到 **iOS** 页签；
  2. **方式一（越狱商店安装）**：在手机 **Sileo / Zebra** 添加官方软件源 `https://apt.muprobe.com/`，搜索安装 **`MuProbe Agent`（`muprobe_agent v1.0.0`）** 并注销桌面（Respring）；
  3. **方式二（电脑端 SSH 一键全自动推送）**：确保手机已装 `OpenSSH` 且与电脑在同一局域网（或插 USB 线），在弹窗内选择设备或输入手机 IP、SSH `root` 密码（默认 `alpine`）并选择越狱类型（**Rootless 无根 / RootHide 隐根 / Rootful 有根**），点击一键推送即可自动推送内置最新 `v1.0.0` 守护包；
  4. 安装完成后，填入手机局域网 IP 即可直接 **无线 60FPS 同屏 + 键鼠控制**，彻底摆脱数据线！

---

## 五、第四步：3 分钟学会抓包、搜包与改包

![抓包分析与请求响应双栏检视](../assets/screenshots/02-traffic-mitm.png)

点击左侧 **「抓包分析」**，右上角 `MuProxy` 启动后（默认端口 `8999`）即可捕获流量。

### 1. 给设备绑定代理并信任 HTTPS 证书

| 抓包目标 | 一步到位操作方式 |
| --- | --- |
| **本机电脑流量** | 在抓包工具栏开启「系统代理」，点击「安装/信任根证书」（自动写入 macOS 钥匙串或 Windows 当前用户受信任根证书库）。 |
| **Android 手机** | 在抓包栏顶部下拉选中目标安卓机 → 点击 **「安卓绑代理+证书」**。<br/>• **Root 机型**：自动将证书注入系统级证书区（Android 7～15 通用），直接解密绝大多数 App HTTPS 流量。<br/>• **未 Root 机型**：自动设置 Wi-Fi 代理并引导安装用户证书。 |
| **iPhone 真机** | • **越狱 iPhone**：点击 **「绑代理+证书」**，自动通过守护进程写入系统代理与受信任 Root CA。<br/>• **未越狱 iPhone**：Wi-Fi 代理手动填入电脑局域网 IP 与端口 `8999` → Safari 打开 `http://muyang.ca` 下载描述文件 → **设置 → 通用 → 关于本机 → 证书信任设置** 开启根证书完全信任。 |

### 2. 高效搜包与右键实战神操作

- **快速过滤（`⌘F` / `Ctrl+F`）**：支持 `status:403`、`body:sign`、`method:POST`、`!apple.com`（排除干扰域名）等组合语法。
- **全文深度搜索（`⌘⇧F` / `Ctrl+Shift+F`）**：跨所有报文的 URL、请求头、响应体做毫秒级全文/正则检索。
- **一键清屏**：在抓包列表按 **`Z`** 键瞬间清空旧包，干净抓取单次点击触发的完整接口链。
- **20 种载荷自动解码**：自动识别并格式化 JSON、Protobuf、gRPC、MsgPack、GraphQL、Form、WebSocket 单帧与 Hex Dump。
- **右键数据包**：
  - **发送到 AI 助手 / 编解码工作台**：把完整报文安全填入右侧输入框（不自动乱发，方便你补充问题）；
  - **A/B 对比（Diff）**：对比两次请求差异，一秒锁定动态变化的 `sign` / `nonce` / `timestamp`；
  - **快速重放 / 编辑重放 / 最小复现探测**：自动剥离无关 Header/Cookie，找出服务端真正校验的必填字段；
  - **断点 / Mock / 重写 / 屏蔽**：实时拦截修改请求或伪造 VIP 响应 JSON。

---

## 六、第五步：接入 AI 枢纽与 18 款客户端协同逆向

![AI 枢纽与 18 款客户端配置管理](../assets/screenshots/03-ai-hub-agents.png)

MuProbe Agent 不捆绑销售 Token，你可以自由接入任何官方 API Key、企业网关或第三方中转源（Anthropic、OpenAI、Gemini、DeepSeek、Kimi、智谱 GLM、通义千问等全协议支持）。

### 1. 添加模型供应源（支持多 Key 轮询与 429 自动容灾）

1. 点击左下角 **「AI 枢纽」** → 右上角 **「+ 新增接入源」**；
2. 选择厂商预设或自定义协议，填入 `Base URL` 与 `API Key`（支持多 Key 批量粘贴导入），点击「拉取模型」并保存；
3. 内置 **`MuRouter` 本地协议网关** 会自动完成跨协议转换、多轮会话缓存粘性锁（保护 90% Prompt Cache 折扣）、429/5xx 自动冷却切换，以及双向敏感凭证占位符脱敏（`{{MU_*}}`）。

### 2. 给 18 款客户端分配模型（零污染原生配置）

在 **「AI 枢纽 → 本机 Agent」** 页面，每个已安装的客户端（Claude Code、Codex、Antigravity、ZCode、WorkBuddy、Gemini CLI、OpenCode、Kimi Code 等，未自动探测到的桌面端也可切换到「全部客户端」或自定义配置文件路径）右侧均可独立设置：

- **供应源与模型下拉框**：选 **「跟随本机终端」** 则保持该工具原有官方登录零侵入；选任意已添加供应源即可一键接管驱动。
- **生效范围（`仅软件内` / `全局终端`）**：
  - **`仅软件内`（推荐日常使用）**：仅在 MuProbe Agent 右侧对话与内置终端生效，**完全不触碰**外部系统配置文件；
  - **`全局终端`**：自动将接管前的真实原生配置保存为黄金快照，并同步写入系统配置（外部终端也能直接享用）；**随时点一下切回 `仅软件内` 或 `跟随本机终端`，即刻 100% 外科级无残留还原原生状态**（桌面端 Antigravity 切换全局配置后重启一次客户端即可生效）。

### 3. 右侧 AI 逆向实战闭环

1. 按 **`⌘J` / `Ctrl+J`** 打开右侧 AI 助手，支持 **多标签并行会话**、**双模型赛马**、**Chat 气泡视图 ⇄ 原生 PTY 终端 TUI** 一键切换，以及 `⌘V` / `Ctrl+V` 直接粘贴真机截图（内置原生 Vision OCR 兜底识别）；
2. 在抓包页右键目标接口 → **「发送到 AI 输入框」** → 输入：`帮我分析这个接口的签名字段并生成 1:1 可验证的 Python 请求脚本`；
3. AI 输出脚本后，直接点击代码块右上角 **`▶ 试跑`** 在 15 秒本地沙箱内执行验证；若报错可一键点击 **「将报错回喂修复」** 直至跑通 `HTTP 200`！

---

## 七、第六步：三大进阶效率利器

### 1. 自适应三栏编解码工作台 & 可运行 `curl 转代码`（`⌘E` / `Ctrl+E`）

![编解码工作台](../assets/screenshots/04-codec-workbench.png)

![可运行 cURL 转代码](../assets/screenshots/05-curl-code-runner.png)

- **三栏编解码工作台**：全屏/宽屏下自动展开经典的 **「左侧 85 种算子分类库 · 中间拖拽配方区 · 右侧上下输入/输出面板」** 三栏布局（窄侧栏下自动折叠为紧凑单栏）；覆盖 Base64、Hex、URL、Gzip、Protobuf、AES/DES/SM4/RSA、MD5/SHA-256/SHA-512/HMAC 等算子，支持 `Auto Bake` 与 `Magic` 编码自动猜测。
- **可运行 `curl 转代码`**：粘贴任意 `curl` 命令即可实时生成 **Python、JavaScript/Node、Go、PHP、Java、Kotlin、Swift、Rust、PowerShell** 等 21 种语言代码（代码区支持直接手改调试），并提供双模式运行：
  - **`▶ 运行代码`**：调用本机解释器在 15 秒安全沙箱中真实运行脚本（支持下拉切换本机多套 Python / Node 环境，缺少 `requests` 或缺少 PHP 环境时支持一键自动安装，内置跨平台便携静态 PHP 8.5 秒装）；
  - **`⚡ 直接发请求`**：无需本机安装任何语言环境，直接由内核发出真实 HTTP 请求并查看响应头/响应体，还可一键 `→ 送编解码` 继续解密响应密文！

### 2. 越狱 iOS 无线 Frida 快捷启动（`⌘⌥F` / `Ctrl+Alt+F`）

![越狱 iOS 无线 Frida 快捷启动](../assets/screenshots/06-ios-wireless-frida.png)

厌倦了调试 Frida 时手机必须一直插着 USB 线？
1. 在任意界面按下 **`⌘⌥F`**（Windows / Linux 按 **`Ctrl+Alt+F`**），或点击 iOS 设备卡片上的 **「无线 Frida」**；
2. 选择在线越狱 iPhone，指定监听端口（默认 `27042`，也支持一键切换 `27043` / `12345` / `27777` 等自定义防检测端口），点击 **启动**；
3. 软件自动识别 Rootless / RootHide / Rootful 路径下的 `frida-server` 并以 `0.0.0.0:<端口>` 后台拉起（若手机未装 `frida-server` 或电脑缺少对应版本 `frida-tools`，弹窗内支持下拉匹配版本并一键安装），直接复制生成的 `frida -H <IP>:<端口> -F` 即可无线 Hook！

### 3. 多电脑端到端加密（E2EE）无感云同步

点击左下角 **「账号与云同步」** 登录并设置仅保存在本机的**同步口令**后，你的 AI 供应源 API Key、客户端绑定关系、抓包重写规则与编解码收藏配方都会在本地经 **`AES-256-GCM` 零知识加密**后双向同步（云端仅存储密文，永不触碰明文口令）。开启「无感自动同步」后，Mac 与 Windows 改完配置即刻无缝衔接。

---

## 八、常用快捷键速查表

| 功能操作 | macOS 快捷键 | Windows / Linux 快捷键 |
| --- | --- | --- |
| 收纳 / 展开左侧导航栏 | `⌘ + B` | `Ctrl + B` |
| 切换 设备管理 / 抓包分析 | `⌘ + 1` / `⌘ + 2` | `Ctrl + 1` / `Ctrl + 2` |
| 打开 / 收纳右侧 AI 逆向助手 | `⌘ + J` | `Ctrl + J` |
| 打开 / 收纳右侧编解码工作台 | `⌘ + E` | `Ctrl + E` |
| 刷新在线 USB / Wi-Fi 真机 | `⌘ + R` | `Ctrl + R` |
| 一键平铺所有在线投屏窗口 | `⌘ + T` | `Ctrl + T` |
| 越狱 iOS 无线 Frida 快捷启动 | `⌘ + ⌥ + F` | `Ctrl + Alt + F` |
| 抓包快速过滤 / 全文深度搜索 | `⌘ + F` / `⌘ + Shift + F` | `Ctrl + F` / `Ctrl + Shift + F` |
| 抓包列表一键清屏 | `Z` | `Z` |
| 查看全部快捷键面板 | `⌘ + /` | `Ctrl + /` |

---

## 九、常见问题排查（FAQ）

1. **抓得到 HTTP 但抓不到 HTTPS，或 App 提示网络异常？**
   - 请先确认已在手机上安装并开启根证书信任（iOS 需前往「设置 → 通用 → 关于本机 → 证书信任设置」打开开关；Android 7+ 正式版 App 只认系统级证书，建议使用 Root 机型点「安卓绑代理+证书」一键注入系统区）。若目标 App 启用了 SSL Pinning / BoringSSL 校验证书指纹，可结合本仓库内置的 [`flutter-https-capture`](../skills/flutter-https-capture/SKILL.md) 或 [`ios-macho-re`](../skills/ios-macho-re/SKILL.md) Frida 17 脚本绕过。
2. **手机设置代理后连不上网？**
   - 确认手机与电脑处于同一局域网网段、电脑系统防火墙已放行 `MuProxy` 端口（默认 `8999`），且抓包引擎处于开启状态；结束抓包后关闭手机 Wi-Fi 代理即可恢复直连。
3. **如何检查和升级新版本？**
   - 当 GitHub 发布新版本时，软件左下角 **「关于」** 按钮会自动亮起呼吸红点与版本号徽章；点击「关于 → 一键下载更新」，校验 SHA-256 通过后将自动完成替换并重启。

---

## 十、问题反馈与社区支持

遇到任何 Bug 或功能建议，欢迎前往 **[GitHub Issues](https://github.com/muyang520/MuProbe-Agent/issues)** 提交反馈（建议附上电脑系统版本、MuProbe Agent 版本号、涉及机型与复现截图），或通过仓库首页底部的微信二维码与公众号联系作者 **沐阳（`@muyang520`）**。
