# LoopForge 桌面版（Windows x64）

[English](README.md) · **简体中文** · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Русский](README.ru.md)

将 [Tencent/LoopForge](https://github.com/Tencent/LoopForge)（MIT）打包成 **一个安装包、装完就能用** 的 Windows 桌面应用：**不使用 Docker，不安装 MySQL，也不用再单独装运行环境**。

**最新发行版:** [v0.4.2](https://github.com/gatesenman/loopforge-desktop/releases/tag/v0.4.2)

将 [Tencent/LoopForge](https://github.com/Tencent/LoopForge)（MIT）打包成 **一个安装包、装完就能用** 的 Windows 桌面应用：**不使用 Docker，不安装 MySQL，也不用再单独装运行环境**。

这是社区桌面封装，不是腾讯官方发布的安装包。

| | 桌面版 0.4.2 |
| --- | --- |
| 运行方式 | 本机进程 + `%APPDATA%\LoopForge` 下的 SQLite |
| 已内置 | Git for Windows **MinGit**（git 与 sh/bash）、Node.js 22（含 npm）、Python 3.11 |
| Docker | 不使用、不依赖。应用不会启动或探测 Docker，因此不会弹出黑色控制台窗口。 |
| 启动 | 内置必需项会静默检查；通过后直接进入工作台，不再强制走环境检查向导。 |
| 更新 | 在应用内对照 GitHub Releases 检查（下载后提示重启安装，不会在工作中途自动重启）。 |
| 编码 Agent CLI | 可选。在「文件 → 环境检查」里用内置 npm 安装，再到设置里登录。安装在应用内完成，不弹出命令行窗口。 |

环境检查只会在必需项失败时自动出现，或通过菜单（`Ctrl+Shift+E`）打开。登录后可能一次性询问是否安装可选 CLI，可以跳过。

上图是创建第一个管理员账号之后，应用内的 LoopForge 工作台（沿用上游界面）。

## 界面截图

![启动](docs/screenshots/startup.png)

*启动*

![环境检查](docs/screenshots/envcheck.png)

*环境检查*

![工作台](docs/screenshots/workbench.png)

*工作台*

## 功能特性

- 默认且唯一的运行模式是 **本机执行**。上游依赖 Docker 隔离沙箱的能力在此桌面版中不可用或会减弱：容器隔离、基于镜像的可复现环境、沙箱里预装的 Linux 工具链，以及任何必须与 Docker 守护进程通信的功能。请只在受信任的仓库和任务上使用本机执行。
- 常规官方 MinGit 内含真正的 GNU Bash（也以 sh 名称提供），不再用 BusyBox 冒充 Bash。未内置 Git GUI 和 Perl。Windows CI 在带空格的路径下验证 Bash 数组、sh、Git、Node/npm、Python/pip 和服务启动；这是命令行集成测试，不是 Windows GUI 端到端测试。

## 运行环境

| 项目 | 来源 | 缺失时 |
| --- | --- | --- |
| LoopForge 服务、数据目录 | 应用自身 | 查看服务日志，可重试启动 |
| Git、bash/sh、Node.js、npm、Python 3 | **安装包内置** | 请重新安装本应用，不会要求再用 winget 装一份 |
| CodeBuddy / Codex / Claude Code / OpenCode / Gemini CLI / dsh | 可选，用内置 npm 一键安装 | 不阻止启动 |
| Cursor CLI | 可选，官方安装脚本（需账号） | 不阻止启动 |

应用 **不会** 检测、推荐或安装 Docker / Docker Desktop / WSL。

## 安装

1. 从 [Releases](https://github.com/gatesenman/loopforge-desktop/releases) 下载 `LoopForge-Setup-0.4.2.exe` 并运行（当前用户安装，带开始菜单和桌面快捷方式）。
2. 安装包 **没有代码签名**。Windows SmartScreen 可能会提示，选择「仍要运行」即可。应用内更新之后也可能再次出现该提示。
3. 第一次打开会先启动本地服务（初始化数据库大约 10–30 秒）。内置运行时正常时，会直接进入登录 / 工作台。
4. 在登录页创建第一个管理员账号。
5. 可先在「LoopForge 体验项目」里运行无需模型密钥的示例 SOP（`welcome-workflow`）。
6. 若要使用 AI 对话或交付类 SOP：在环境检查里安装至少一个编码 Agent CLI（推荐 CodeBuddy 或 Codex），在个人设置中登录或填写密钥，再点「重新检查」。

数据保存在 `%APPDATA%\LoopForge`，卸载时默认保留。可通过「文件 → 导出诊断包」打包生命周期计数、版本和白名单环境检查结果。原始日志、extraEnv、数据库和工作区均不导出，而不是尝试猜测所有密钥格式。数据库和工作区可能包含凭据，因此暂不提供自动数据备份。会话密钥在可用时使用 Windows DPAPI 保护。

本地服务由守护逻辑监管：异常退出会按间隔自动重启几次，仍失败再进入错误页。退出应用时会尽量优雅停止服务，强制结束只作为兜底。

## 使用说明

1. 从 [Releases](https://github.com/gatesenman/loopforge-desktop/releases) 下载 `LoopForge-Setup-0.4.2.exe` 并运行（当前用户安装，带开始菜单和桌面快捷方式）。
2. 安装包 **没有代码签名**。Windows SmartScreen 可能会提示，选择「仍要运行」即可。应用内更新之后也可能再次出现该提示。
3. 第一次打开会先启动本地服务（初始化数据库大约 10–30 秒）。内置运行时正常时，会直接进入登录 / 工作台。
4. 在登录页创建第一个管理员账号。
5. 可先在「LoopForge 体验项目」里运行无需模型密钥的示例 SOP（`welcome-workflow`）。
6. 若要使用 AI 对话或交付类 SOP：在环境检查里安装至少一个编码 Agent CLI（推荐 CodeBuddy 或 Codex），在个人设置中登录或填写密钥，再点「重新检查」。

数据保存在 `%APPDATA%\LoopForge`，卸载时默认保留。可通过「文件 → 导出诊断包」打包生命周期计数、版本和白名单环境检查结果。原始日志、extraEnv、数据库和工作区均不导出，而不是尝试猜测所有密钥格式。数据库和工作区可能包含凭据，因此暂不提供自动数据备份。会话密钥在可用时使用 Windows DPAPI 保护。

本地服务由守护逻辑监管：异常退出会按间隔自动重启几次，仍失败再进入错误页。退出应用时会尽量优雅停止服务，强制结束只作为兜底。

## 配置

桌面设置通过同目录临时文件写入、刷新后替换，更新前保留上一份有效的
`desktop-config.json.bak`。主配置损坏或丢失时会读取有效备份并提示；主配置与
备份都损坏时停止启动，不会静默重置会话密钥。数据库与项目目录不会因配置
恢复被删除。备份同样可能含敏感信息，请勿分享；诊断包不会包含它。
磁盘空间不足、目录权限或安全软件锁定文件仍可能导致保存失败，需要先解决
存储问题。该机制不是数据库备份，也不能替代整个数据目录的定期备份。

## 相关文档

- [许可证文件](LICENSE)

## 贡献

欢迎通过 Issue 和 Pull Request 参与，详见 [CONTRIBUTING.md](CONTRIBUTING.md)。安全问题请按 [SECURITY.md](SECURITY.md) 私下报告。参与时请遵守 [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)。

## 安全

请通过 [GitHub Security Advisories](https://github.com/gatesenman/loopforge-desktop/security/advisories/new) 私下报告安全漏洞，不要在公开 Issue 中报告。详见 [SECURITY.md](SECURITY.md)。

## 许可证

本仓库包含 [LICENSE](LICENSE) 文件。项目采用 MIT 条款，并附有腾讯 2026 年版权声明及第三方归属说明（含 `superpowers`）。由于该文件不是单纯的 SPDX MIT 模板，GitHub 目前将其识别为 Other。本草稿不改写这些条款。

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

