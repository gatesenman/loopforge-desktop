# LoopForge Desktop (Windows x64)

**English** · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Русский](README.ru.md)

A one-installer Windows desktop build of [Tencent/LoopForge](https://github.com/Tencent/LoopForge) (MIT).

**Latest release:** [v0.4.2](https://github.com/gatesenman/loopforge-desktop/releases/tag/v0.4.2)

A one-installer Windows desktop build of [Tencent/LoopForge](https://github.com/Tencent/LoopForge) (MIT). Install it, open it, and start working — **no Docker, no MySQL, no separate runtime setup**.

This is a community desktop package, not an official Tencent release.

| | Desktop build 0.4.2 |
| --- | --- |
| Runtime | Local process + SQLite under `%APPDATA%\LoopForge` |
| Bundled tools | Git for Windows **MinGit** (git + real GNU Bash/sh), Node.js 22 (with npm), Python 3.11 |
| Docker | Not used and not required. The app never starts or probes Docker, so it will not flash black console windows. |
| Startup | Required bundled tools are checked silently. If they pass, the app goes straight to the workbench (no blocking wizard). |
| Updates | In-app check against GitHub Releases (notify, download, then a restart prompt). |
| Coding-agent CLIs | Optional. Install from **File → Environment check** with the bundled npm, then sign in. Install runs inside the app (no `cmd` window). |

## Screenshots

![Startup](docs/screenshots/startup.png)

*Startup*

![Environment check](docs/screenshots/envcheck.png)

*Environment check*

![Workbench](docs/screenshots/workbench.png)

*Workbench*

## Features

- The default and only runtime mode is **local execution**. Upstream capabilities that depend on a Docker isolation sandbox are unavailable or weaker in this desktop build: container isolation, image-based reproducible environments, the Linux toolchain preinstalled in the sandbox, and anything that must talk to the Docker daemon. Use local execution only on trusted repositories and tasks.
- The regular official MinGit build includes a real GNU Bash (also provided under the name sh) and no longer pretends BusyBox is Bash. Git GUI and Perl are not bundled. Windows CI verifies Bash arrays, sh, Git, Node/npm, Python/pip, and service startup on paths that contain spaces. This is command-line integration testing, not a Windows GUI end-to-end test.

## Requirements

| Item | Source | If missing |
| --- | --- | --- |
| LoopForge service and data directory | The app itself | Check the service log; you can retry startup |
| Git, bash/sh, Node.js, npm, Python 3 | **Bundled in the installer** | Reinstall this app; you will not be asked to install another copy with winget |
| CodeBuddy / Codex / Claude Code / OpenCode / Gemini CLI / dsh | Optional; one-click install with the bundled npm | Does not block startup |
| Cursor CLI | Optional; official install script (an account is required) | Does not block startup |

The app will **not** detect, recommend, or install Docker / Docker Desktop / WSL.

## Installation

1. Download `LoopForge-Setup-0.4.2.exe` from [Releases](https://github.com/gatesenman/loopforge-desktop/releases) and run it (per-user install, Start Menu and desktop shortcuts).
2. The installer is **not code-signed**. Windows SmartScreen may warn you — choose **Run anyway**. The same prompt can appear again after an in-app update.
3. On first start the app boots the local server (about 10–30 seconds while it initializes the database) and, when the bundled tools are healthy, opens the login / workbench directly.
4. Create the first administrator account on the login page.
5. Try the built-in sample SOP `welcome-workflow` in the LoopForge experience project — it does not need a model key.
6. To use AI chat or delivery SOPs, install at least one coding-agent CLI from the environment check (CodeBuddy or Codex recommended), sign in or paste a key in settings, then click **Recheck**.

Data stays in `%APPDATA%\LoopForge` and is kept on uninstall by default. Use **File → Export diagnostics** for a zip of lifecycle counts, versions and allowlisted env-check results. Raw logs, config/extraEnv, database and workspaces are excluded rather than relying on best-effort secret redaction. An automatic data backup helper is intentionally not offered because databases/workspaces can contain credentials. The session secret is stored with Windows DPAPI when available.

The sidecar process is supervised: if it crashes, the app retries a few times with backoff, then shows the error page. Quitting stops the service gracefully (force-kill is the last resort).

## Usage

1. From [Releases](https://github.com/gatesenman/loopforge-desktop/releases), download `LoopForge-Setup-0.4.2.exe` and run it (per-user install, with Start menu and desktop shortcuts).
2. The installer is **not code-signed**. Windows SmartScreen may prompt you; choose “Run anyway.” The same prompt may appear again after an in-app update.
3. The first launch starts the local service first (initializing the database takes about 10–30 seconds). When the bundled runtime is healthy, you go straight to sign-in / the workbench.
4. On the sign-in page, create the first administrator account.
5. You can first run a sample SOP that needs no model key (`welcome-workflow`) in the “LoopForge experience project.”
6. To use AI chat or delivery SOPs: in the environment check, install at least one coding-agent CLI (CodeBuddy or Codex is recommended), sign in or enter a key in personal settings, then click “Recheck.”

Data is stored in `%APPDATA%\LoopForge` and is kept by default on uninstall. You can use “File → Export diagnostic pack” to bundle lifecycle counts, the version, and allowlisted environment-check results. Raw logs, extraEnv, the database, and workspaces are not exported, rather than trying to guess every secret format. The database and workspaces may contain credentials, so automatic data backup is not offered yet. Session keys are protected with Windows DPAPI when it is available.

The local service is supervised by a watchdog: after an abnormal exit it restarts automatically a few times at intervals, and only then opens an error page if it still fails. When you quit the app, the service is stopped as gracefully as possible; a forced end is only a last resort.

## Configuration

Settings are written to a same-directory temporary file, flushed, and renamed.
The previous valid configuration is retained as `desktop-config.json.bak`. A
missing or malformed primary configuration recovers from a valid backup with a
warning; if neither copy is valid, startup stops instead of silently rotating
the session secret. Recovery does not delete databases or workspaces. Backups
may contain sensitive data and must not be shared; diagnostics exclude them.
Storage exhaustion, permissions, or antivirus file locks can still prevent a
save. This is configuration recovery, not a database backup or a substitute
for backing up the entire data directory.

## Documentation

- [License file](LICENSE)

## Contributing

Issues and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md). Please report security issues privately as described in [SECURITY.md](SECURITY.md), and follow [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) when participating.

## Security

Please report vulnerabilities privately via [GitHub Security Advisories](https://github.com/gatesenman/loopforge-desktop/security/advisories/new). Do not open public issues for security reports. See [SECURITY.md](SECURITY.md).

## License

This repository includes a [LICENSE](LICENSE) file. The project uses MIT terms, together with a 2026 copyright notice for Tencent and third-party attribution (including `superpowers`). GitHub currently classifies the license as Other because the file is not a bare SPDX MIT template. This draft does not change those terms.

## 版本检查与更新

- **当前版本**：见本仓库 `package.json` / `VERSION` / 应用关于对话框中的版本号。
- **检查最新版**：打开 [GitHub Releases](https://github.com/gatesenman/loopforge-desktop/releases/latest)，或在桌面应用中使用 **帮助 → 检查更新…**（若提供）。
- **在线更新**：桌面安装版可从关于/帮助入口下载最新 Release 安装包并打开安装；库与 CLI 请使用对应包管理器或 `git pull` 后按文档重新安装。
- **命令行检查（可选）**：

```bash
curl -s https://api.github.com/repos/gatesenman/loopforge-desktop/releases/latest | python3 -c "import sys,json; d=json.load(sys.stdin); print(d.get('tag_name'), d.get('html_url'))"
```

## 版权说明

Copyright © 2026 gaosichun540（ken · https://x.com/gaosichun540）

