# LoopForge Desktop (Windows x64)

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · **Deutsch** · [Português](README.pt.md) · [Русский](README.ru.md)

Eine Windows-Desktop-Erstellung mit einem Installer von [Tencent/LoopForge](https://github.com/Tencent/LoopForge) (MIT).

**Aktuelle Version:** [v0.4.2](https://github.com/gatesenman/loopforge-desktop/releases/tag/v0.4.2)

Eine Windows-Desktop-Erstellung mit einem Installer von [Tencent/LoopForge](https://github.com/Tencent/LoopForge) (MIT). Installieren Sie sie, öffnen Sie sie und legen Sie los — **kein Docker, kein MySQL, keine getrennte Laufzeit-Einrichtung**.

Dies ist ein Community-Desktop-Paket, keine offizielle Tencent-Version.

| | Desktop-Erstellung 0.4.2 |
| --- | --- |
| Laufzeit | Lokaler Prozess + SQLite unter `%APPDATA%\LoopForge` |
| Mitgelieferte Werkzeuge | **MinGit** von Git for Windows (git + echtes GNU Bash/sh), Node.js 22 (mit npm), Python 3.11 |
| Docker | Wird nicht verwendet und nicht benötigt. Die App startet oder prüft Docker niemals, daher blitzen keine schwarzen Konsolenfenster auf. |
| Start | Erforderliche mitgelieferte Werkzeuge werden still geprüft. Bestehen sie, geht die App direkt zur Werkbank (kein blockierender Assistent). |
| Aktualisierungen | Prüfung in der App gegenüber GitHub Releases (benachrichtigen, herunterladen, dann eine Neustartaufforderung). |
| CLIs von Codierungsagenten | Optional. Installieren Sie sie über **Datei → Umgebungsprüfung** mit dem mitgelieferten npm und melden Sie sich an. Die Installation läuft in der App (kein `cmd`-Fenster). |

## Screenshots

![Start](docs/screenshots/startup.png)

*Start*

![Umgebungsprüfung](docs/screenshots/envcheck.png)

*Umgebungsprüfung*

![Werkbank](docs/screenshots/workbench.png)

*Werkbank*

## Funktionen

- Der standardmäßige und einzige Ausführungsmodus ist die **lokale Ausführung**. Funktionen der Ursprungssoftware, die von einer Docker-Isolations-Sandbox abhängen, sind in dieser Desktop-Version nicht verfügbar oder abgeschwächt: Containerisolation, abbildbasierte reproduzierbare Umgebungen, die in der Sandbox vorinstallierte Linux-Werkzeugkette und alles, was mit dem Docker-Dämon sprechen muss. Nutzen Sie die lokale Ausführung nur bei vertrauenswürdigen Repositories und Aufgaben.
- Das übliche offizielle MinGit enthält ein echtes GNU Bash (auch unter dem Namen sh) und gibt BusyBox nicht mehr als Bash aus. Git GUI und Perl sind nicht enthalten. Die Windows-CI prüft Bash-Arrays, sh, Git, Node/npm, Python/pip und den Dienststart auf Pfaden mit Leerzeichen. Das ist ein Kommandozeilen-Integrationstest, kein Ende-zu-Ende-Test der Windows-Oberfläche.

## Voraussetzungen

| Element | Quelle | Falls fehlend |
| --- | --- | --- |
| LoopForge-Dienst und Datenverzeichnis | Die App selbst | Prüfen Sie das Dienstprotokoll; der Start lässt sich erneut versuchen |
| Git, bash/sh, Node.js, npm, Python 3 | **Im Installer enthalten** | Installieren Sie diese App erneut; Sie werden nicht aufgefordert, mit winget ein weiteres Exemplar zu installieren |
| CodeBuddy / Codex / Claude Code / OpenCode / Gemini CLI / dsh | Optional; Ein-Klick-Installation mit dem mitgelieferten npm | Verhindert den Start nicht |
| Cursor CLI | Optional; offizielles Installationsskript (ein Konto ist erforderlich) | Verhindert den Start nicht |

Die App erkennt, empfiehlt oder installiert Docker / Docker Desktop / WSL **nicht**.

## Installation

1. Laden Sie `LoopForge-Setup-0.4.2.exe` von [Releases](https://github.com/gatesenman/loopforge-desktop/releases) herunter und führen Sie es aus (Installation je Benutzer, Startmenü- und Desktopverknüpfungen).
2. Der Installer ist **nicht codesigniert**. Windows SmartScreen kann warnen — wählen Sie **Trotzdem ausführen**. Dieselbe Meldung kann nach einer Aktualisierung in der App erneut erscheinen.
3. Beim ersten Start startet die App den lokalen Server (etwa 10–30 Sekunden, während sie die Datenbank vorbereitet) und öffnet, wenn die mitgelieferten Werkzeuge gesund sind, die Anmeldung / Werkbank direkt.
4. Legen Sie auf der Anmeldeseite das erste Administratorkonto an.
5. Probieren Sie das eingebaute Beispiel-SOP `welcome-workflow` im LoopForge-Erlebnisprojekt — es braucht keinen Modellschlüssel.
6. Um KI-Chat oder Liefer-SOPs zu nutzen, installieren Sie mindestens eine CLI eines Codierungsagenten aus der Umgebungsprüfung (CodeBuddy oder Codex empfohlen), melden Sie sich an oder fügen Sie einen Schlüssel in den Einstellungen ein und klicken Sie dann auf **Erneut prüfen**.

Daten bleiben in `%APPDATA%\LoopForge` und werden beim Deinstallieren standardmäßig behalten. Verwenden Sie **Datei → Diagnosen exportieren** für ein Zip aus Lebenszyklus-Zählungen, Versionen und erlaubten Ergebnissen der Umgebungsprüfung. Rohprotokolle, config/extraEnv, Datenbank und Arbeitsbereiche werden ausgeschlossen, statt sich auf eine nach Kräften vorgenommene Schwärzung von Geheimnissen zu stützen. Ein automatischer Daten-Sicherungshelfer wird absichtlich nicht angeboten, weil Datenbanken/Arbeitsbereiche Anmeldedaten enthalten können. Das Sitzungsgeheimnis wird mit Windows DPAPI gespeichert, wenn verfügbar.

Der Beiprogrammprozess wird überwacht: stürzt er ab, versucht die App mehrmals mit Wartezeit erneut und zeigt dann die Fehlerseite. Beim Beenden wird der Dienst behutsam gestoppt (erzwungenes Beenden ist der letzte Ausweg).

## Verwendung

1. Laden Sie unter [Releases](https://github.com/gatesenman/loopforge-desktop/releases) `LoopForge-Setup-0.4.2.exe` herunter und führen Sie sie aus (Installation für den aktuellen Benutzer, mit Startmenü- und Desktop-Verknüpfungen).
2. Der Installer ist **nicht codesigniert**. Windows SmartScreen kann nachfragen; wählen Sie „Trotzdem ausführen.“ Derselbe Hinweis kann nach einer Aktualisierung in der App erneut erscheinen.
3. Beim ersten Start wird zuerst der lokale Dienst gestartet (die Initialisierung der Datenbank dauert etwa 10–30 Sekunden). Ist die mitgelieferte Laufzeitumgebung in Ordnung, gelangen Sie direkt zur Anmeldung / Werkbank.
4. Auf der Anmeldeseite legen Sie das erste Administratorkonto an.
5. Sie können zuerst ein Beispiel-SOP ohne Modellschlüssel (`welcome-workflow`) im „LoopForge-Erlebnisprojekt“ ausführen.
6. Für KI-Chat oder Liefer-SOPs: Installieren Sie in der Umgebungsprüfung mindestens eine Coding-Agent-CLI (CodeBuddy oder Codex wird empfohlen), melden Sie sich in den persönlichen Einstellungen an oder tragen Sie einen Schlüssel ein, und klicken Sie auf „Erneut prüfen.“

Daten liegen in `%APPDATA%\LoopForge` und bleiben bei der Deinstallation standardmäßig erhalten. Über „Datei → Diagnose paket exportieren“ können Sie Lebenszyklus-Zähler, die Version und die Ergebnisse der allowlisteten Umgebungsprüfung bündeln. Rohprotokolle, extraEnv, die Datenbank und Arbeitsbereiche werden nicht exportiert, statt alle Geheimnisformate zu erraten. Datenbank und Arbeitsbereiche können Zugangsdaten enthalten, daher wird noch keine automatische Datensicherung angeboten. Sitzungsschlüssel werden mit Windows DPAPI geschützt, wenn es verfügbar ist.

Der lokale Dienst wird von einer Überwachung betreut: Nach einem abnormalen Ende startet er in Abständen einige Male automatisch neu und öffnet erst dann eine Fehlerseite, wenn er weiter scheitert. Beim Beenden der App wird der Dienst so schonend wie möglich gestoppt; ein erzwungenes Ende ist nur die letzte Reserve.

## Konfiguration

Einstellungen werden in eine temporäre Datei im selben Verzeichnis geschrieben, geleert und umbenannt.
Die zuvor gültige Konfiguration wird als `desktop-config.json.bak` behalten. Eine fehlende oder fehlerhafte primäre Konfiguration wird mit einer Warnung aus einer gültigen Sicherung wiederhergestellt; wenn keine der beiden Kopien gültig ist, hält der Start an, statt das Sitzungsgeheimnis stillschweigend zu drehen. Die Wiederherstellung löscht keine Datenbanken und keine Arbeitsbereiche. Sicherungen können sensible Daten enthalten und dürfen nicht geteilt werden; Diagnosen schließen sie aus. Speichermangel, Berechtigungen oder Dateisperren durch Antivirensoftware können ein Speichern weiterhin verhindern. Dies ist eine Konfigurationswiederherstellung, kein Datenbank-Backup und kein Ersatz für die Sicherung des gesamten Datenverzeichnisses.

## Dokumentation

- [Lizenzdatei](LICENSE)

## Mitwirken

Issues und Pull Requests sind willkommen. Siehe [CONTRIBUTING.md](CONTRIBUTING.md). Falls [SECURITY.md](SECURITY.md) vorhanden ist, melden Sie Sicherheitsprobleme vertraulich gemäß dieser Datei, und halten Sie sich beim Mitwirken an [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

## Lizenz

Dieses Repository enthält keine LICENSE-Datei; die Lizenz ist daher nicht angegeben.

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

