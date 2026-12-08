# LoopForge Desktop（Windows x64）

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · **日本語** · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Русский](README.ru.md)

[Tencent/LoopForge](https://github.com/Tencent/LoopForge)（MIT）の、インストーラー一つの Windows デスクトップ構築。

**最新リリース:** [v0.4.2](https://github.com/gatesenman/loopforge-desktop/releases/tag/v0.4.2)

[Tencent/LoopForge](https://github.com/Tencent/LoopForge)（MIT）の、インストーラー一つの Windows デスクトップ構築です。入れて開き、すぐに作業を始められます — **Docker も MySQL も、別途のランタイム設定も不要**です。

これはコミュニティのデスクトップパッケージであり、公式の Tencent リリースではありません。

| | デスクトップ構築 0.4.2 |
| --- | --- |
| ランタイム | `%APPDATA%\LoopForge` 配下のローカルプロセス + SQLite |
| 同梱ツール | Git for Windows の **MinGit**（git + 本物の GNU Bash/sh）、Node.js 22（npm 付き）、Python 3.11 |
| Docker | 使わず、必要でもありません。アプリは Docker を起動も探査もしないため、黒いコンソールウィンドウが点滅することはありません。 |
| 起動 | 必要な同梱ツールは静かに確認されます。通れば、アプリは作業台へ直行します（遮断するウィザードはありません）。 |
| 更新 | GitHub Releases に対するアプリ内確認（通知、ダウンロード、そのあと再起動の案内）。 |
| コーディングエージェント CLI | 任意。同梱の npm で **ファイル → 環境確認** から入れ、サインインします。導入はアプリ内で行われます（`cmd` ウィンドウはありません）。 |

## スクリーンショット

![起動](docs/screenshots/startup.png)

*起動*

![環境チェック](docs/screenshots/envcheck.png)

*環境チェック*

![ワークベンチ](docs/screenshots/workbench.png)

*ワークベンチ*

## 機能

- 既定かつ唯一の実行モードは **本機実行** です。上流が Docker 分離サンドボックスに依存する能力は、このデスクトップ版では使えないか弱まります。コンテナ分離、イメージに基づく再現可能な環境、サンドボックスに予め入っている Linux ツールチェーン、および Docker デーモンとの通信が必要な機能です。本機実行は信頼できるリポジトリと作業でのみ使ってください。
- 通常の公式 MinGit には本物の GNU Bash（sh という名前でも提供）が含まれ、BusyBox を Bash のふりをして使いません。Git GUI と Perl は同梱しません。Windows CI は空白を含むパスで、Bash 配列、sh、Git、Node/npm、Python/pip、サービスの起動を検証します。これはコマンドラインの結合テストであり、Windows GUI のエンドツーエンドテストではありません。

## 動作環境

| 項目 | 出所 | 欠けているとき |
| --- | --- | --- |
| LoopForge サービス、データディレクトリ | アプリ自身 | サービスログを確認し、起動を再試行できます |
| Git、bash/sh、Node.js、npm、Python 3 | **インストーラーに内蔵** | 本アプリを再インストールしてください。winget でもう一度入れるよう求められることはありません |
| CodeBuddy / Codex / Claude Code / OpenCode / Gemini CLI / dsh | 任意。内蔵 npm でワンクリックインストール | 起動は妨げません |
| Cursor CLI | 任意。公式インストールスクリプト（アカウントが必要） | 起動は妨げません |

アプリは Docker / Docker Desktop / WSL を検出・推奨・インストール **しません**。

## インストール

1. [Releases](https://github.com/gatesenman/loopforge-desktop/releases) から `LoopForge-Setup-0.4.2.exe` をダウンロードして実行します（ユーザーごとのインストール。スタートメニューとデスクトップのショートカット）。
2. インストーラーは**コード署名されていません**。Windows SmartScreen が警告することがあります。**それでも実行する**を選んでください。アプリ内更新のあとにも同じ案内が出ることがあります。
3. 初回起動ではアプリがローカルサーバを立ち上げます（データベース初期化のため約 10–30 秒）。同梱ツールが健全なら、ログイン / 作業台を直接開きます。
4. ログイン画面で最初の管理者アカウントを作成します。
5. LoopForge 体験プロジェクトの組み込みサンプル SOP `welcome-workflow` を試してください。モデルキーは不要です。
6. AI チャットや納品 SOP を使うには、環境確認からコーディングエージェント CLI を少なくとも一つ入れ（CodeBuddy または Codex 推奨）、設定でサインインするかキーを貼り付けてから **再確認** をクリックします。

データは `%APPDATA%\LoopForge` に残り、アンインストール時も既定では保持されます。ライフサイクル件数、版、許可された環境確認結果の zip には **ファイル → 診断を書き出す** を使います。生のログ、config/extraEnv、データベース、ワークスペースは、秘密の最善努力の墨消しに頼らず除外されます。データベース / ワークスペースに資格情報が含まれうるため、自動データバックアップ補助は意図的に提供しません。セッション秘密は、利用できるときは Windows DPAPI で保存されます。

サイドカープロセスは監視されます。落ちた場合、アプリは待機を挟んで数回再試行し、そのあとエラーページを表示します。終了するとサービスは穏やかに止まります（強制終了は最後の手段です）。

## 使い方

1. [Releases](https://github.com/gatesenman/loopforge-desktop/releases) から `LoopForge-Setup-0.4.2.exe` をダウンロードして実行します（現在のユーザーへのインストール。スタートメニューとデスクトップのショートカット付き）。
2. インストーラーは **コード署名されていません**。Windows SmartScreen が出ることがあり、「実行する」を選んでください。アプリ内更新のあとも、同じ案内が再び出ることがあります。
3. 初回起動ではまずローカルサービスを起動します（データベース初期化は約 10–30 秒）。内蔵ランタイムが正常なら、そのままログイン / 作業台へ入ります。
4. ログインページで最初の管理者アカウントを作ります。
5. まず「LoopForge 体験プロジェクト」で、モデルキー不要のサンプル SOP（`welcome-workflow`）を実行できます。
6. AI 対話や納品系 SOP を使う場合は、環境チェックでコーディング Agent CLI を少なくとも 1 つ入れ（CodeBuddy または Codex を推奨）、個人設定でログインするかキーを記入し、「再チェック」を押します。

データは `%APPDATA%\LoopForge` に保存され、アンインストール時は既定で残します。「ファイル → 診断パックを書き出す」で、ライフサイクル回数、版、許可リストの環境チェック結果をまとめられます。生ログ、extraEnv、データベース、ワークスペースは書き出しません。あらゆる秘密の形式を推測しようとするのではなく、そうしています。データベースとワークスペースには資格情報が含まれることがあるため、自動データバックアップはまだ提供しません。セッションキーは利用可能なとき Windows DPAPI で保護されます。

ローカルサービスは監視ロジックで監督されます。異常終了すると間隔を置いて数回自動再起動し、それでも失敗したらエラーページへ入ります。アプリを終了するときは、できるだけ優雅にサービスを止め、強制終了は最後の手段です。

## 設定

設定は同じディレクトリの一時ファイルに書き込まれ、フラッシュされたうえで改名されます。
直前の有効な構成は `desktop-config.json.bak` として残されます。主構成が欠けるか壊れている場合は、有効なバックアップから警告付きで復旧します。どちらのコピーも有効でなければ、セッション秘密を黙って回すのではなく、起動を止めます。復旧はデータベースや作業領域を削除しません。バックアップには機微なデータが含まれることがあり、共有してはいけません。診断出力からは除外されます。ストレージ不足、権限、またはウイルス対策によるファイルロックでも保存は妨げられます。これは構成の復旧であり、データベースのバックアップでも、データディレクトリ全体のバックアップの代わりでもありません。

## 関連ドキュメント

- [ライセンスファイル](LICENSE)

## 貢献

Issue とプルリクエストを歓迎します。詳細は [CONTRIBUTING.md](CONTRIBUTING.md) を参照してください。 [SECURITY.md](SECURITY.md) がある場合は、その手順に従ってセキュリティ問題を非公開で報告し、参加時は [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) を守ってください。

## ライセンス

このリポジトリには LICENSE ファイルがなく、ライセンスは未指定です。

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

