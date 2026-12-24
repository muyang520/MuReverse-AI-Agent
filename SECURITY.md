# Security Policy & Authorized Use Scope

## Supported Versions

| Component | Version | Supported Platforms | Compatibility |
| :--- | :---: | :--- | :--- |
| **MuProbe Agent Desktop** | `1.0.x` | macOS (`arm64` / `x86_64`), Windows `x64`, Linux `x64` | Active Official Release |
| **iOS On-Device Companion (`muprobe_agent`)** | `1.0.x` | iOS Jailbreak (`rootless` / `roothide` / `rootful`) | Active Official Release (`https://apt.muprobe.com/`) |
| **Open-Source Mobile RE Skills (`./skills/`)** | `1.0.x` | Windows / macOS / Linux | Python `3.8+` (stdlib only) · Frida `16.x` & `17.x` |

## Reporting a Security Vulnerability

All open-source Python triage scripts under `./skills/*/scripts/` (`apk_packer_detector.py`, `elf_so_triage.py`, `macho_ipa_triage.py`, `engine_artifact_triage.py`, `http_packet_differ.py`, `evidence_bus.py`) are designed to inspect untrusted binary headers **statically without executing target code** and without extracting archives to disk (protecting against Zip-Slip path traversal).

If you discover a security vulnerability in **MuProbe Agent**, **MuProxy**, **Cloud Sync E2EE**, or any bundled script in `./skills/`:

1. Please open a private GitHub Security Advisory at `https://github.com/muyang520/MuProbe-Agent/security/advisories/new` (or contact the maintainer `@muyang520` directly) rather than posting exploit details in a public issue.
2. Include the MuProbe Agent version, OS/architecture, and minimal reproduction steps.

## Authorized Security Research Policy

MuProbe Agent and all Agent Skills in this repository are provided **strictly for authorized security auditing, defensive hardening of applications you own or have explicit written permission to test, academic research, and CTF competitions**.

We strictly prohibit:
- Malicious exploits targeting specific commercial applications, pirated software cracks, or unauthorized credential/data harvesting scripts;
- Prompts or payloads intended to bypass AI model safety controls.
