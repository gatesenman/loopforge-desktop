# LoopForge 桌面版（Windows x64）

[English](README.md) · [简体中文](README.zh-CN.md) · **繁體中文** · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Русский](README.ru.md)

將 [Tencent/LoopForge](https://github.com/Tencent/LoopForge)（MIT）打包成 **一個安裝包、裝完就能用** 的 Windows 桌面應用：**不使用 Docker，不安裝 MySQL，也不用再單獨裝運行環境**。

**最新發行版:** [v0.4.2](https://github.com/gatesenman/loopforge-desktop/releases/tag/v0.4.2)

將 [Tencent/LoopForge](https://github.com/Tencent/LoopForge)（MIT）打包成 **一個安裝包、裝完就能用** 的 Windows 桌面應用：**不使用 Docker，不安裝 MySQL，也不用再單獨裝運行環境**。

這是社區桌面封裝，不是騰訊官方發布的安裝包。

| | 桌面版 0.4.2 |
| --- | --- |
| 運行方式 | 本機處理程序 + `%APPDATA%\LoopForge` 下的 SQLite |
| 已內建 | Git for Windows **MinGit**（git 與 sh/bash）、Node.js 22（含 npm）、Python 3.11 |
| Docker | 不使用、不依賴。應用不會啓動或探測 Docker，因此不會彈出黑色控制臺窗口。 |
| 啓動 | 內建必需項會靜默檢查；通過後直接進入工作檯，不再強制走環境檢查嚮導。 |
| 更新 | 在應用內對照 GitHub Releases 檢查（下載後提示重啓安裝，不會在工作中途自動重啓）。 |
| 編碼 Agent CLI | 可選。在「文件 → 環境檢查」裏用內建 npm 安裝，再到設定裏登入。安裝在應用內完成，不彈出命令行窗口。 |

環境檢查只會在必需項失敗時自動出現，或通過菜單（`Ctrl+Shift+E`）打開。登入後可能一次性詢問是否安裝可選 CLI，可以跳過。

上圖是創建第一個管理員賬號之後，應用內的 LoopForge 工作檯（沿用上遊介面）。

## 介面截圖

![啓動](docs/screenshots/startup.png)

*啓動*

![環境檢查](docs/screenshots/envcheck.png)

*環境檢查*

![工作檯](docs/screenshots/workbench.png)

*工作檯*

## 功能特色

- 預設且唯一的運行模式是 **本機執行**。上遊依賴 Docker 隔離沙箱的能力在此桌面版中不可用或會減弱：容器隔離、基於鏡像的可復現環境、沙箱裡預裝的 Linux 工具鏈，以及任何必須與 Docker 守護處理程序通信的功能。請只在受信任的倉庫和任務上使用本機執行。
- 常規官方 MinGit 內含真正的 GNU Bash（也以 sh 名稱提供），不再用 BusyBox 冒充 Bash。未內建 Git GUI 和 Perl。Windows CI 在帶空格的路徑下驗證 Bash 陣列、sh、Git、Node/npm、Python/pip 和服務啓動；這是命令行集成測試，不是 Windows GUI 端到端測試。

## 執行環境

| 項目 | 來源 | 缺失時 |
| --- | --- | --- |
| LoopForge 服務、資料目錄 | 應用自身 | 查看服務日誌，可重試啓動 |
| Git、bash/sh、Node.js、npm、Python 3 | **安裝包內建** | 請重新安裝本應用，不會要求再用 winget 裝一份 |
| CodeBuddy / Codex / Claude Code / OpenCode / Gemini CLI / dsh | 可選，用內建 npm 一鍵安裝 | 不阻止啓動 |
| Cursor CLI | 可選，官方安裝腳本（需賬號） | 不阻止啓動 |

應用 **不會** 檢測、推薦或安裝 Docker / Docker Desktop / WSL。

## 安裝

1. 從 [Releases](https://github.com/gatesenman/loopforge-desktop/releases) 下載 `LoopForge-Setup-0.4.2.exe` 並運行（當前使用者安裝，帶開始菜單和桌面快捷方式）。
2. 安裝包 **沒有程式碼籤名**。Windows SmartScreen 可能會提示，選擇「仍要運行」即可。應用內更新之後也可能再次出現該提示。
3. 第一次打開會先啓動本地服務（初始化資料庫大約 10–30 秒）。內建運行時正常時，會直接進入登入 / 工作檯。
4. 在登入頁創建第一個管理員賬號。
5. 可先在「LoopForge 體驗項目」裏運行無需模型密鑰的示例 SOP（`welcome-workflow`）。
6. 若要使用 AI 對話或交付類 SOP：在環境檢查裏安裝至少一個編碼 Agent CLI（推薦 CodeBuddy 或 Codex），在個人設定中登入或填寫密鑰，再點「重新檢查」。

資料保存在 `%APPDATA%\LoopForge`，解除安裝時預設保留。可通過「文件 → 匯出診斷包」打包生命周期計數、版本和白名單環境檢查結果。原始日誌、extraEnv、資料庫和工作區均不匯出，而不是嘗試猜測所有密鑰格式。資料庫和工作區可能包含憑據，因此暫不提供自動資料備份。會話密鑰在可用時使用 Windows DPAPI 保護。

本地服務由守護邏輯監管：異常退出會按間隔自動重啓幾次，仍失敗再進入錯誤頁。退出應用時會儘量優雅停止服務，強制結束只作爲兜底。

## 使用說明

1. 從 [Releases](https://github.com/gatesenman/loopforge-desktop/releases) 下載 `LoopForge-Setup-0.4.2.exe` 並運行（當前使用者安裝，帶開始菜單和桌面快捷方式）。
2. 安裝包 **沒有程式碼籤名**。Windows SmartScreen 可能會提示，選擇「仍要運行」即可。應用內更新之後也可能再次出現該提示。
3. 第一次打開會先啓動本地服務（初始化資料庫大約 10–30 秒）。內建運行時正常時，會直接進入登入 / 工作檯。
4. 在登入頁創建第一個管理員賬號。
5. 可先在「LoopForge 體驗項目」裏運行無需模型密鑰的示例 SOP（`welcome-workflow`）。
6. 若要使用 AI 對話或交付類 SOP：在環境檢查裏安裝至少一個編碼 Agent CLI（推薦 CodeBuddy 或 Codex），在個人設定中登入或填寫密鑰，再點「重新檢查」。

資料保存在 `%APPDATA%\LoopForge`，解除安裝時預設保留。可通過「文件 → 匯出診斷包」打包生命周期計數、版本和白名單環境檢查結果。原始日誌、extraEnv、資料庫和工作區均不匯出，而不是嘗試猜測所有密鑰格式。資料庫和工作區可能包含憑據，因此暫不提供自動資料備份。會話密鑰在可用時使用 Windows DPAPI 保護。

本地服務由守護邏輯監管：異常退出會按間隔自動重啓幾次，仍失敗再進入錯誤頁。退出應用時會儘量優雅停止服務，強制結束只作爲兜底。

## 設定

桌面設定通過同目錄臨時文件寫入、重新整理後替換，更新前保留上一份有效的
`desktop-config.json.bak`。主配置損壞或丟失時會讀取有效備份並提示；主配置與
備份都損壞時停止啓動，不會靜默重置會話密鑰。資料庫與項目目錄不會因配置
還原被刪除。備份同樣可能含敏感資訊，請勿分享；診斷包不會包含它。
磁碟空間不足、目錄權限或安全軟體鎖定文件仍可能導致保存失敗，需要先解決
存儲問題。該機制不是資料庫備份，也不能替代整個資料目錄的定期備份。

## 相關文件

- [許可證文件](LICENSE)

## 貢獻

歡迎透過 Issue 和 Pull Request 參與，詳見 [CONTRIBUTING.md](CONTRIBUTING.md)。安全問題請按 [SECURITY.md](SECURITY.md) 私下回報。參與時請遵守 [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)。

## 安全性

請透過 [GitHub Security Advisories](https://github.com/gatesenman/loopforge-desktop/security/advisories/new) 私下回報安全漏洞，不要在公開 Issue 中回報。詳見 [SECURITY.md](SECURITY.md)。

## 授權條款

本儲存庫包含 [LICENSE](LICENSE) 檔案。專案採用 MIT 條款，並附有騰訊 2026 年版權聲明及第三方歸屬說明（含 `superpowers`）。由於該檔案不是單純的 SPDX MIT 範本，GitHub 目前將其識別為 Other。本草稿不改寫這些條款。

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

