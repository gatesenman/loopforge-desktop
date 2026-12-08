# LoopForge Desktop (Windows x64)

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · **Français** · [Deutsch](README.de.md) · [Português](README.pt.md) · [Русский](README.ru.md)

Une construction de bureau Windows à un seul installeur de [Tencent/LoopForge](https://github.com/Tencent/LoopForge) (MIT).

**Dernière version:** [v0.4.2](https://github.com/gatesenman/loopforge-desktop/releases/tag/v0.4.2)

Une construction de bureau Windows à un seul installeur de [Tencent/LoopForge](https://github.com/Tencent/LoopForge) (MIT). Installez-la, ouvrez-la et commencez à travailler — **pas de Docker, pas de MySQL, pas de configuration d'environnement d'exécution séparée**.

Ceci est un paquet de bureau communautaire, pas une version officielle de Tencent.

| | Construction de bureau 0.4.2 |
| --- | --- |
| Exécution | Processus local + SQLite sous `%APPDATA%\LoopForge` |
| Outils inclus | **MinGit** de Git for Windows (git + un vrai GNU Bash/sh), Node.js 22 (avec npm), Python 3.11 |
| Docker | Non utilisé et non requis. L'application ne démarre ni n'interroge jamais Docker, donc elle ne fera pas clignoter de fenêtres de console noires. |
| Démarrage | Les outils inclus requis sont vérifiés en silence. S'ils passent, l'application va directement au plan de travail (pas d'assistant bloquant). |
| Mises à jour | Contrôle dans l'application contre les Releases GitHub (notifier, télécharger, puis une invite de redémarrage). |
| CLI d'agents de codage | Facultatives. Installez-les depuis **Fichier → Contrôle d'environnement** avec le npm inclus, puis connectez-vous. L'installation s'exécute dans l'application (pas de fenêtre `cmd`). |

## Captures d'écran

![Démarrage](docs/screenshots/startup.png)

*Démarrage*

![Vérification de l'environnement](docs/screenshots/envcheck.png)

*Vérification de l'environnement*

![Atelier](docs/screenshots/workbench.png)

*Atelier*

## Fonctionnalités

- Le mode d'exécution par défaut et unique est l'**exécution locale**. Les capacités du projet d'origine qui dépendent d'un bac à sable d'isolation Docker sont indisponibles ou affaiblies dans cette version bureau : isolation des conteneurs, environnements reproductibles basés sur des images, la chaîne d'outils Linux préinstallée dans le bac à sable, et toute fonction qui doit parler au démon Docker. N'utilisez l'exécution locale que sur des dépôts et des tâches de confiance.
- La distribution officielle habituelle de MinGit inclut un vrai GNU Bash (aussi fourni sous le nom sh) et ne fait plus passer BusyBox pour Bash. Git GUI et Perl ne sont pas inclus. La CI Windows vérifie les tableaux Bash, sh, Git, Node/npm, Python/pip et le démarrage des services sur des chemins contenant des espaces. Il s'agit d'un test d'intégration en ligne de commande, pas d'un test de bout en bout de l'interface Windows.

## Prérequis

| Élément | Source | En cas d'absence |
| --- | --- | --- |
| Service LoopForge et répertoire de données | L'application elle-même | Consultez le journal du service ; vous pouvez relancer le démarrage |
| Git, bash/sh, Node.js, npm, Python 3 | **Inclus dans l'installeur** | Réinstallez cette application ; on ne vous demandera pas d'en installer une autre avec winget |
| CodeBuddy / Codex / Claude Code / OpenCode / Gemini CLI / dsh | Facultatif ; installation en un clic avec le npm inclus | N'empêche pas le démarrage |
| Cursor CLI | Facultatif ; script d'installation officiel (un compte est requis) | N'empêche pas le démarrage |

L'application ne détecte, ne recommande ni n'installe **pas** Docker / Docker Desktop / WSL.

## Installation

1. Téléchargez `LoopForge-Setup-0.4.2.exe` depuis [Releases](https://github.com/gatesenman/loopforge-desktop/releases) et exécutez-le (installation par utilisateur, raccourcis du menu Démarrer et du bureau).
2. L'installeur **n'est pas signé par code**. Windows SmartScreen peut vous avertir — choisissez **Exécuter quand même**. Le même message peut réapparaître après une mise à jour dans l'application.
3. Au premier démarrage, l'application lance le serveur local (environ 10–30 secondes le temps d'initialiser la base) et, lorsque les outils inclus sont en bon état, ouvre directement la connexion / le plan de travail.
4. Créez le premier compte administrateur sur la page de connexion.
5. Essayez le SOP d'exemple intégré `welcome-workflow` dans le projet d'expérience LoopForge — il n'a pas besoin de clé de modèle.
6. Pour utiliser la discussion IA ou les SOP de livraison, installez au moins une CLI d'agent de codage depuis le contrôle d'environnement (CodeBuddy ou Codex recommandés), connectez-vous ou collez une clé dans les réglages, puis cliquez sur **Revérifier**.

Les données restent dans `%APPDATA%\LoopForge` et sont conservées à la désinstallation par défaut. Utilisez **Fichier → Exporter les diagnostics** pour un zip des comptes de cycle de vie, des versions et des résultats autorisés du contrôle d'environnement. Les journaux bruts, config/extraEnv, la base de données et les espaces de travail sont exclus, plutôt que de s'appuyer sur un occultation approximative des secrets. Un assistant automatique de sauvegarde des données n'est volontairement pas proposé parce que les bases / espaces de travail peuvent contenir des identifiants. Le secret de session est stocké avec Windows DPAPI lorsqu'il est disponible.

Le processus sidecar est supervisé : s'il s'arrête brutalement, l'application réessaie plusieurs fois avec un délai, puis affiche la page d'erreur. Quitter arrête le service proprement (l'arrêt forcé est le dernier recours).

## Utilisation

1. Depuis [Releases](https://github.com/gatesenman/loopforge-desktop/releases), téléchargez `LoopForge-Setup-0.4.2.exe` et exécutez-le (installation pour l'utilisateur courant, avec raccourcis du menu Démarrer et du Bureau).
2. L'installeur **n'est pas signé**. Windows SmartScreen peut s'afficher ; choisissez « Exécuter quand même ». Le même message peut réapparaître après une mise à jour dans l'application.
3. Le premier lancement démarre d'abord le service local (l'initialisation de la base prend environ 10–30 secondes). Lorsque l'environnement d'exécution intégré est en bon état, vous entrez directement dans la connexion / le banc de travail.
4. Sur la page de connexion, créez le premier compte administrateur.
5. Vous pouvez d'abord exécuter un SOP d'exemple sans clé de modèle (`welcome-workflow`) dans le « projet d'expérience LoopForge ».
6. Pour utiliser le chat IA ou des SOP de livraison : dans la vérification d'environnement, installez au moins une CLI d'agent de programmation (CodeBuddy ou Codex est recommandé), connectez-vous ou saisissez une clé dans les paramètres personnels, puis cliquez « Revérifier ».

Les données sont stockées dans `%APPDATA%\LoopForge` et sont conservées par défaut à la désinstallation. Vous pouvez utiliser « Fichier → Exporter le paquet de diagnostic » pour regrouper les compteurs de cycle de vie, la version et les résultats de la vérification d'environnement sur liste blanche. Les journaux bruts, extraEnv, la base et les espaces de travail ne sont pas exportés, plutôt que d'essayer de deviner tous les formats de secret. La base et les espaces de travail peuvent contenir des identifiants, donc une sauvegarde automatique des données n'est pas encore proposée. Les clés de session sont protégées par Windows DPAPI lorsqu'il est disponible.

Le service local est supervisé par une logique de veille : après une sortie anormale, il redémarre tout seul plusieurs fois à intervalle, et n'entre sur une page d'erreur que s'il échoue encore. En quittant l'application, le service est arrêté aussi proprement que possible ; un arrêt forcé n'est qu'un dernier recours.

## Configuration

Les réglages sont écrits dans un fichier temporaire du même répertoire, vidés sur le disque, puis renommés.
La configuration valide précédente est conservée sous le nom `desktop-config.json.bak`. Une configuration principale manquante ou mal formée est rétablie à partir d'une sauvegarde valide avec un avertissement ; si aucune des deux copies n'est valide, le démarrage s'arrête au lieu de faire tourner le secret de session en silence. La récupération ne supprime pas les bases de données ni les espaces de travail. Les sauvegardes peuvent contenir des données sensibles et ne doivent pas être partagées ; les diagnostics les excluent. L'épuisement du stockage, les droits ou les verrous de fichiers d'un antivirus peuvent encore empêcher un enregistrement. Il s'agit d'une récupération de configuration, pas d'une sauvegarde de base de données ni d'un substitut à la sauvegarde de tout le répertoire de données.

## Documentation

- [Fichier de licence](LICENSE)

## Contribution

Les issues et les pull requests sont les bienvenues. Voir [CONTRIBUTING.md](CONTRIBUTING.md). Si [SECURITY.md](SECURITY.md) existe, signalez les problèmes de sécurité en privé selon ce document, et respectez [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) lorsque vous participez.

## Licence

Ce dépôt n'inclut pas de fichier LICENSE ; la licence n'est donc pas spécifiée.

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

