# Contributing Guide / 贡献指南

感谢你对 **MuProbe Agent** 与开源 **Mobile Reverse Engineering Agent Skills** 的支持！欢迎通过 [GitHub Issues](https://github.com/muyang520/MuProbe-Agent/issues) 提交桌面端 Bug 反馈与功能建议，或通过 Pull Request 贡献原创移动逆向 `SKILL.md`、零依赖初筛脚本与实战文档。

---

## 1. 提交桌面端 Bug 反馈建议包含的信息

为了让问题得到最快复现与修复，提交 Issue 时建议附上：
1. **操作系统与架构**（例如：`macOS Sequoia arm64`、`macOS Intel x86_64`、`Windows 11 24H2 x64`、`Ubuntu 24.04 x64`）；
2. **MuProbe Agent 版本号**（可在左下角「关于」中查看，例如 `v1.0.0`）；
3. **涉及的测试机型与越狱/Root 环境**（例如：`iPhone 15 Pro iOS 16.5 Dopamine Rootless` 或 `Xiaomi 14 Android 15 Magisk`）；
4. **复现步骤与截图 / 报错文本**。

---

## 2. 贡献移动逆向 Agent Skills（`./skills/`）规范

提交新的 **Agent Skill** 或改进现有脚本前，请确认满足以下标准：

1. **目录与格式规范**：Skill 位于 `skills/<kebab-case-name>/SKILL.md`，顶部包含合法的 YAML Frontmatter（`name` 与 `description`），遵循渐进式披露（Progressive Disclosure）原则。
2. **零额外依赖与 Frida 17 兼容**：配套 Python 初筛脚本应仅依赖 Python 3 标准库（兼容 Windows / macOS / Linux UTF-8 输出）；Frida 脚本必须兼容 Frida 16/17（严禁使用已移除的 `Memory.readUtf8String` 等旧 API，可通过 `node --check` 语法检查）。
3. **严格遵守合法授权边界**：仅收录用于合法授权安全审计、防御加固、学术研究与 CTF 的通用工程方法论与工具脚本；**严禁提交针对特定商业产品的破解载荷、黑灰产绕过脚本或 LLM 越狱提示词**。
