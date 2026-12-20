---
name: antigravity-pulse
description: Install, check, update/self-heal, or uninstall Antigravity Pulse (AGY-Pulse) — client-native tok/s, context-capacity runway capsule, prompt cache hit ratio, session & Swarm official API USD cost, and 5h quota countdown right beside Turbo in Google Antigravity 2.0 (Windows, macOS Apple Silicon/Intel desktop clients, and zero-patch Chrome/Edge/Tampermonkey web client). Use when the user asks to install, update, verify, or remove Antigravity Pulse / 能量胶囊.
---

# Antigravity Pulse (`AGY-Pulse`) — AI Deployment & Maintenance Skill

> **Repository**: `https://github.com/akelabs/antigravity-pulse`
> **Release Artifacts**: `https://github.com/akelabs/antigravity-pulse/releases/latest`
> **Architecture**: 100% client-native renderer telemetry — **0 external background daemons, 0 local debug/proxy ports, 0 SQLite polling**.

## 1. Pre-Flight Rules for AI Agents

1. **Choose the right mode first**:
   - **Zero-patch Web Client** (Chrome / Edge MV3 extension or Tampermonkey, works on Windows / macOS / Linux without touching `app.asar`): use the `--web` / `-Action web` commands below.
   - **Desktop Client** (Windows / macOS ARM64 / macOS Intel): patches only `dist/preload.js` inside `app.asar` (~20ms atomic write) after saving a clean `.orig.bak` backup. All other 760+ official files and existing localization remain untouched.
2. **Never kill or restart `Antigravity` without explicit user consent**:
   - Desktop installation/update/uninstall restarts the Antigravity desktop client.
   - Before running a desktop install/update/uninstall command, **tell the user that Antigravity will restart** (especially important during remote desktop sessions) and wait for confirmation, or pass `-Confirm` / `--confirm` when running in an interactive terminal.
   - Read-only status checks (`--check` / `-Action check`) and web-only exports (`--web` / `-Action web`) never touch `app.asar` and never restart the client.
3. **Verify environment**:
   - Requires **Node.js 18+** (zero npm dependencies). The official setup scripts can check Node.js and offer installation via `winget` (Windows) or Homebrew (macOS).
   - On macOS, detect architecture accurately (`uname -m` + `sysctl -n sysctl.proc_translated`): use `--arch arm64` for Apple Silicon and `--arch intel` for Intel Macs.

---

## 2. Commands by Platform

### A. Zero-Patch Browser Web Client (No `app.asar` changes)

Exports Chrome/Edge MV3 unpacked extension + `antigravity-pulse.user.js` to `~/.gemini/tools/antigravity-pulse-web/` (Windows: `%USERPROFILE%\.gemini\tools\antigravity-pulse-web\`).

- **Windows (PowerShell)**:
  ```powershell
  $s = "$env:TEMP\agy-pulse-setup.ps1"; Invoke-WebRequest "https://github.com/akelabs/antigravity-pulse/releases/latest/download/setup.ps1" -OutFile $s -UseBasicParsing; powershell -NoProfile -ExecutionPolicy Bypass -File "$s" -Action web; Remove-Item $s -ErrorAction SilentlyContinue
  ```
- **macOS / Linux (Bash)**:
  ```bash
  s="$(mktemp -t agy-pulse.XXXXXX)" && curl -fsSL https://github.com/akelabs/antigravity-pulse/releases/latest/download/setup.sh -o "$s" && bash "$s" --web; rm -f "$s"
  ```

After export, tell the user to open `chrome://extensions/` (or `edge://extensions/`), enable **Developer mode**, click **Load unpacked**, and select the `antigravity-pulse-web` folder (or import `antigravity-pulse.user.js` in Tampermonkey).

---

### B. Windows Desktop Client (PowerShell)

- **Install or Upgrade** (after user confirms restart):
  ```powershell
  $s = "$env:TEMP\agy-pulse-setup.ps1"; Invoke-WebRequest "https://github.com/akelabs/antigravity-pulse/releases/latest/download/setup.ps1" -OutFile $s -UseBasicParsing; powershell -NoProfile -ExecutionPolicy Bypass -File "$s"; Remove-Item $s -ErrorAction SilentlyContinue
  ```
- **Fast Status Check (`< 5ms`, read-only, no restart)**:
  ```powershell
  $s = "$env:TEMP\agy-pulse-setup.ps1"; Invoke-WebRequest "https://github.com/akelabs/antigravity-pulse/releases/latest/download/setup.ps1" -OutFile $s -UseBasicParsing; powershell -NoProfile -ExecutionPolicy Bypass -File "$s" -Action check; Remove-Item $s -ErrorAction SilentlyContinue
  ```
- **Self-Heal After Official Client Update / Payload Upgrade** (local files already in `%USERPROFILE%\.gemini\tools\`):
  ```powershell
  node "$HOME\.gemini\tools\install-context-capsule.js" --ensure
  ```
  > Note: `--ensure` checks both the hook marker and the embedded payload SHA-256 fingerprint. It skips rewriting (no restart) if already up to date, and atomically updates `app.asar` only when overwritten or outdated.
- **Clean Uninstall & Restore `.orig.bak`**:
  ```powershell
  $s = "$env:TEMP\agy-pulse-setup.ps1"; Invoke-WebRequest "https://github.com/akelabs/antigravity-pulse/releases/latest/download/setup.ps1" -OutFile $s -UseBasicParsing; powershell -NoProfile -ExecutionPolicy Bypass -File "$s" -Action uninstall; Remove-Item $s -ErrorAction SilentlyContinue
  ```

---

### C. macOS Desktop Client — Apple Silicon (`arm64`) & Intel (`intel`)

Replace `<arch>` with `arm64` (M1/M2/M3/M4) or `intel` (`x86_64`).

- **Install or Upgrade** (after user confirms restart; may prompt `sudo` if `/Applications/Antigravity.app` requires admin write access):
  ```bash
  s="$(mktemp -t agy-pulse.XXXXXX)" && curl -fsSL https://github.com/akelabs/antigravity-pulse/releases/latest/download/setup.sh -o "$s" && bash "$s" --arch <arch>; rm -f "$s"
  ```
- **Fast Status Check (`< 5ms`, read-only)**:
  ```bash
  s="$(mktemp -t agy-pulse.XXXXXX)" && curl -fsSL https://github.com/akelabs/antigravity-pulse/releases/latest/download/setup.sh -o "$s" && bash "$s" --arch <arch> --check; rm -f "$s"
  ```
- **Self-Heal Locally**:
  ```bash
  node ~/.gemini/tools/install-context-capsule.js --arch <arch> --ensure
  ```
- **Clean Uninstall & Restore `.orig.bak`**:
  ```bash
  s="$(mktemp -t agy-pulse.XXXXXX)" && curl -fsSL https://github.com/akelabs/antigravity-pulse/releases/latest/download/setup.sh -o "$s" && bash "$s" --arch <arch> --uninstall; rm -f "$s"
  ```

> **macOS Signature Note**: Patching applies a local ad-hoc `codesign` after syncing `ElectronAsarIntegrity` in `Info.plist`. `--uninstall` restores original `app.asar` and `Info.plist`; to restore Apple's vendor Developer ID signature at any time, drag a fresh `Antigravity.app` from the official `.dmg` into `/Applications` (chats and settings remain untouched).

---

## 3. Verification Checklist After Installation

1. Run `--check` (`-Action check`) and confirm `installed` + payload version & SHA-256 match.
2. In the Antigravity composer footer (`.agy-composer-footer`), verify the native layout left-to-right beside `Turbo`:
   `⚡ XX tok/s` ➔ `Runway Capsule (used/limit, pct%)` ➔ `Turbo`.
3. Hover the capsule to confirm the official-style popover shows model name, context breakdown, cache hit ratio, session/Swarm official API USD cost estimate (with net cache savings), and 5h quota countdown; click the capsule to toggle `EN` ⇄ `中文`.
4. After running `/compact`, confirm the capsule baseline drops immediately to the compacted summary size instead of staying stuck at the pre-compaction watermark.

## 4. License & Boundaries

- Antigravity Pulse is distributed free of charge for personal and individual developer use (`All rights reserved`; no redistribution or commercial bundling without written permission).
- Always download release scripts exclusively from `https://github.com/akelabs/antigravity-pulse/releases/latest`.
