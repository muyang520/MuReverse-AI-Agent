<p align="center">
  <img src="./assets/logo.svg" width="84" alt="MuProbe Agent Logo" />
</p>

<h1 align="center">MuProbe Agent</h1>

<p align="center">
  <strong>AI-Native Mobile Reverse Engineering Desktop Workbench · 60FPS iOS/Android Screen Control × Full-Protocol Go MITM Proxy × 18-Agent AI Provider Hub × 3-Column Codec & Runnable cURL Sandbox × 10 Production Mobile RE Skills</strong>
</p>

<p align="center">
  <a href="./README_EN.md">English</a> ·
  <a href="./README.md">简体中文</a> ·
  <a href="https://github.com/muyang520/MuProbe-Agent/releases/latest"><strong>Download v1.0.0 Official</strong></a> ·
  <a href="./docs/USER_GUIDE.md">Complete User Guide (ZH)</a> ·
  <a href="./FAQ.md">FAQ &amp; Comparison</a> ·
  <a href="./skills/">10 Open-Source RE Skills</a> ·
  <a href="./CHANGELOG.md">Changelog</a> ·
  <a href="https://muprobe.com">Website (muprobe.com)</a>
</p>

<p align="center">
  <a href="https://github.com/muyang520/MuProbe-Agent/releases/latest"><img src="https://img.shields.io/badge/Release-v1.0.0%20Official-2563EB?style=flat-square" alt="v1.0.0 Official" /></a>
  <img src="https://img.shields.io/badge/Platform-macOS%20(Apple%20Silicon%20%26%20Intel)%20%7C%20Windows%20x64%20%7C%20Linux%20x64-0F172A?style=flat-square" alt="Platforms" />
  <img src="https://img.shields.io/badge/iOS%20Companion-muprobe__agent%20v1.0.0%20(Rootless%20%7C%20RootHide%20%7C%20Rootful)-10B981?style=flat-square" alt="iOS Agent v1.0.0" />
  <img src="https://img.shields.io/badge/AI%20Hub-18%20Agents%20%2B%2020%20MCP%20Tools%20%2B%2010%20RE%20Skills-7C3AED?style=flat-square" alt="AI Hub" />
  <a href="https://github.com/muyang520/MuProbe-Agent/stargazers"><img src="https://img.shields.io/github/stars/muyang520/MuProbe-Agent?style=flat-square&color=F59E0B" alt="GitHub Stars" /></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/Skills%20License-MIT-blue?style=flat-square" alt="MIT License" /></a>
</p>

<p align="center">
  <img src="./assets/screenshots/01-devices-fleet.png" width="960" alt="MuProbe Agent v1.0.0 Desktop Workbench" />
</p>

---

## Overview

**MuProbe Agent v1.0.0** unifies real-device 60FPS screen mirroring, full-protocol MITM packet interception, multi-agent AI configuration & reasoning, and deterministic codec/cURL testing into one native `Rust + Tauri v2 + Go + C/SDL2` desktop application (with instant Chinese / English UI switching and local SQLite persistence):

- **60FPS Native iOS & Android Fleet Control**: Sub-20ms hardware-decoded mirroring for jailbroken iOS (`Rootless` / `RootHide` / `Rootful` via `muprobe_agent v1.0.0` at `https://apt.muprobe.com/`), non-jailbroken iOS USB viewing, and multi-Android devices — complete with a unified 10-button vector toolbar, lossless PNG screenshots, zero-reencode MP4 recording, streaming APK extraction, zero-Frida in-memory iOS decryption (`cryptid=0`), and **`⌘⌥F` / `Ctrl+Alt+F` 1-click Wireless iOS Frida (`0.0.0.0:<port>`)**.
- **Full-Protocol Go MITM Engine (`MuProxy`)**: Same-port HTTP / HTTPS / HTTP2 / WebSocket frame dissection / gRPC / SOCKS5 / HTTP3 downgrade, 20 payload content views, 9-in-1 rule engine (domain filters, SSL passthrough, regex rewrite, Map Local/Remote, live interactive breakpoints, weak-network throttling), custom signing CA chain `.pem` hot-swap (`mitmproxy-ca.pem` / multi-level intermediate CA compatible), local TCP process attribution, 1-click Android/iOS proxy & system Root CA injection, and A/B packet diffing.
- **18-Client AI Hub, `MuRouter` & `:18099/mcp` Dynamic Bus**: Manages `Claude Code`, `Codex`, `Antigravity`, `Gemini CLI`, `OpenCode`, `Kimi Code`, `Qoder`, `CodeBuddy`, `Cline`, `GitHub Copilot CLI`, `ZCode`, `WorkBuddy`, and more with non-invasive **`In-App Only`** mode or golden-snapshot-backed **`Global Terminal`** sync (100% clean restore on switch-back), multi-key failover, bidirectional `{{MU_*}}` credential DLP masking, parallel Chat ⇄ PTY TUI tabs, native Vision OCR, and 1-click 15s script dry-run.
- **3-Column Codec Workbench, Runnable `curl → 21 Languages` & E2EE Sync**: 85 codec/crypto/hash operations with `Auto Bake`, editable 21-language cURL code generator with both 15s local sandbox execution (including 1-click portable static PHP 8.5 auto-install) and direct zero-dependency HTTP replay, plus zero-knowledge `AES-256-GCM` cross-device cloud sync.

---

## Quick Install & Official Downloads (`v1.0.0`)

```bash
# macOS (Apple Silicon arm64 & Intel x86_64, auto-clears Gatekeeper quarantine) & Linux x64
curl -fsSL https://muprobe.com/install.sh | bash
```

```powershell
# Windows 10 / 11 (x64) PowerShell one-liner
irm https://muprobe.com/install.ps1 | iex
```

Or download platform archives directly from **[GitHub Releases](https://github.com/muyang520/MuProbe-Agent/releases/latest)**:

| Platform | Archive | First-Launch Notes |
| :--- | :--- | :--- |
| **macOS Apple Silicon (`arm64`)** | `MuProbeAgent-macOS-arm64.zip` | Move to `/Applications`, then run `xattr -cr /Applications/MuProbeAgent.app` if Gatekeeper prompts |
| **macOS Intel (`x86_64`)** | `MuProbeAgent-macOS-x86_64.zip` | Move to `/Applications`, then run `xattr -cr /Applications/MuProbeAgent.app` |
| **Windows 10 / 11 (`x64`)** | `MuProbeAgent-Windows-x64.zip` | Extract full folder and launch `MuProbeAgent.exe` (`More info -> Run anyway` if SmartScreen prompts) |
| **Linux (`x86_64`)** | `MuProbeAgent-Linux-x64.tar.gz` | Install WebKitGTK runtime on Ubuntu/Debian: `sudo apt install -y libwebkit2gtk-4.1-0 adb zenity xclip` |

---

## Visual Tour

### 1. Full-Protocol MITM Packet Inspection & AI Co-Analysis
<p align="center">
  <img src="./assets/screenshots/02-traffic-mitm.png" width="920" alt="MuProxy MITM Packet Analysis" />
</p>

### 2. 18-Agent AI Configuration Hub (`In-App Only` vs `Global Terminal` Clean Restore)
<p align="center">
  <img src="./assets/screenshots/03-ai-hub-agents.png" width="920" alt="AI Hub 18 Agents" />
</p>

### 3. Adaptive 3-Column Codec Workbench & Runnable `curl → Code` Sandbox
<p align="center">
  <img src="./assets/screenshots/04-codec-workbench.png" width="920" alt="3-Column Codec Workbench" />
</p>
<p align="center">
  <img src="./assets/screenshots/05-curl-code-runner.png" width="920" alt="Runnable cURL to Code Sandbox" />
</p>

### 4. 1-Click Wireless iOS Frida Launcher (`⌘⌥F` / `Ctrl+Alt+F`)
<p align="center">
  <img src="./assets/screenshots/06-ios-wireless-frida.png" width="920" alt="Wireless iOS Frida Launcher" />
</p>

---

## 10 Open-Source Mobile RE Agent Skills (`./skills/`)

All Python triage helpers use **100% Python 3 standard library** (zero `pip` installs across Windows, macOS, and Linux), and all Frida scripts are verified for **Frida 16 & 17**:

| # | Skill | Bundled Scripts (`scripts/`) | Core Capability |
| :---: | :--- | :--- | :--- |
| **01** | **[`android-dex-unpacking`](./skills/android-dex-unpacking/SKILL.md)** | [`apk_packer_detector.py`](./skills/android-dex-unpacking/scripts/apk_packer_detector.py) | `APK Sig Block 42` (V1/V2/V3/V3.1) parser + 18 commercial packers & 6 framework signatures in 0.2s. |
| **02** | **[`flutter-https-capture`](./skills/flutter-https-capture/SKILL.md)** | [`frida17_flutter_boringssl_bypass.js`](./skills/flutter-https-capture/scripts/frida17_flutter_boringssl_bypass.js) | Layer-3 VPN/TUN routing, QUIC blocking, `reFlutter`, and Frida 17 delayed BoringSSL hooking. |
| **03** | **[`android-frida-hook`](./skills/android-frida-hook/SKILL.md)** | [`frida17_android_swiss_army.js`](./skills/android-frida-hook/scripts/frida17_android_swiss_army.js) | Safe Frida 17 `NativePointer` idioms, `.overloads` tracing, hex byte serialization, and multi-ClassLoader fallback. |
| **04** | **[`so-jni-triage`](./skills/so-jni-triage/SKILL.md)** | [`elf_so_triage.py`](./skills/so-jni-triage/scripts/elf_so_triage.py)<br>[`frida17_jni_and_init_tracer.js`](./skills/so-jni-triage/scripts/frida17_jni_and_init_tracer.js) | Strip-resilient `PT_DYNAMIC` ELF parser, `.init_array` & crypto constant scanner, `RegisterNatives` IDA offsets, and `Unidbg + trace-ui` OLLVM taint tracking. |
| **05** | **[`ios-macho-re`](./skills/ios-macho-re/SKILL.md)** | [`macho_ipa_triage.py`](./skills/ios-macho-re/scripts/macho_ipa_triage.py) + 4 Frida 17 iOS scripts | Cross-platform `.ipa` tech-stack auto-router & embedded `.framework` FairPlay `cryptid` scanner + CommonCrypto, `NSURLSession`, anti-debug, and ASLR helpers. |
| **06** | **[`anti-analysis-bypass`](./skills/anti-analysis-bypass/SKILL.md)** | [`frida17_anti_detect_probe.js`](./skills/anti-analysis-bypass/scripts/frida17_anti_detect_probe.js) | Non-destructive `pthread_create`, `/proc/self/*`, and inline `svc #0` / `svc #0x80` syscall telemetry. |
| **07** | **[`il2cpp-hermes-miniapp`](./skills/il2cpp-hermes-miniapp/SKILL.md)** | [`engine_artifact_triage.py`](./skills/il2cpp-hermes-miniapp/scripts/engine_artifact_triage.py) | Unity IL2CPP (`global-metadata.dat`), React Native Hermes (`.hbc`), and Mini-Program (`.wxapkg`) triage. |
| **08** | **[`protocol-sign-reconstruct`](./skills/protocol-sign-reconstruct/SKILL.md)** | [`http_packet_differ.py`](./skills/protocol-sign-reconstruct/scripts/http_packet_differ.py) | Multi-packet HTTP diffing and mandatory 1:1 ground-truth Python `assert actual == expected` verification. |
| **09** | **[`mobile-auto-re-orchestrator`](./skills/mobile-auto-re-orchestrator/SKILL.md)** | [`evidence_bus.py`](./skills/mobile-auto-re-orchestrator/scripts/evidence_bus.py) | SHA-256 `correlation_id` evidence timeline uniting UI actions, MITM traffic, static pivots, dynamic vectors, and Python verification. |
| **10** | **[`idroid-sandbox-re`](./skills/idroid-sandbox-re/SKILL.md)** | Built-in `muscrcpy_idroid_sandbox` MCP | Clean-room iOS userspace container workflow with `muprobe_agent v1.0.0` and `svc #0x80` `ikernel.log` tracing. |

---

## Community, Contact & Sponsorship

Maintained by **Muyang ([@muyang520](https://github.com/muyang520))**:

- **Website**: [https://muprobe.com](https://muprobe.com)
- **Bilibili**: [space.bilibili.com/439348342](https://space.bilibili.com/439348342)
- **X (Twitter)**: [@muyang9459486](https://x.com/muyang9459486)
- **Issues & Feedback**: [GitHub Issues](https://github.com/muyang520/MuProbe-Agent/issues)

<table align="center">
  <tr>
    <td align="center" width="260">
      <img src="./assets/wechat_qr.jpg" width="210" alt="WeChat QR" /><br />
      <strong>WeChat Contact</strong><br />
      <sub>Add Muyang / Join RE Community</sub>
    </td>
    <td align="center" width="260">
      <img src="./assets/wechat_official_qr.jpg" width="210" alt="WeChat Official Account" /><br />
      <strong>Official Account: 沐阳逆向学习</strong><br />
      <sub>Mobile RE & AI Tutorials</sub>
    </td>
    <td align="center" width="260">
      <img src="./assets/sponsor_qr.jpg" width="210" alt="Sponsor Appreciation QR" /><br />
      <strong>Sponsor / Appreciation</strong><br />
      <sub>Support ongoing development ❤️</sub>
    </td>
  </tr>
</table>

---

## Legal & Authorized Security Research Notice

MuProbe Agent and all Agent Skills in this repository ([`MIT License`](./LICENSE), see [`SECURITY.md`](./SECURITY.md)) are provided **strictly for authorized security auditing, defensive hardening of applications you own or have explicit written permission to test, academic research, and CTF competitions**. Users are solely responsible for complying with all applicable laws and regulations.
