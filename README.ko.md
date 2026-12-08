# LoopForge Desktop(Windows x64)

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · **한국어** · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Русский](README.ru.md)

[Tencent/LoopForge](https://github.com/Tencent/LoopForge)(MIT)의 설치 프로그램 하나짜리 Windows 데스크톱 빌드.

**최신 릴리스:** [v0.4.2](https://github.com/gatesenman/loopforge-desktop/releases/tag/v0.4.2)

[Tencent/LoopForge](https://github.com/Tencent/LoopForge)(MIT)의 설치 프로그램 하나짜리 Windows 데스크톱 빌드입니다. 설치하고 열어 바로 작업을 시작하세요 — **Docker도 MySQL도, 별도의 런타임 설정도 없습니다**.

이것은 커뮤니티 데스크톱 패키지이며 공식 Tencent 릴리스가 아닙니다.

| | 데스크톱 빌드 0.4.2 |
| --- | --- |
| 런타임 | `%APPDATA%\LoopForge` 아래의 로컬 프로세스 + SQLite |
| 동봉 도구 | Git for Windows **MinGit**(git + 실제 GNU Bash/sh), Node.js 22(npm 포함), Python 3.11 |
| Docker | 사용하지 않으며 필요하지도 않습니다. 앱은 Docker를 시작하거나 탐색하지 않으므로 검은 콘솔 창이 깜빡이지 않습니다. |
| 시작 | 필요한 동봉 도구는 조용히 확인됩니다. 통과하면 앱은 작업대로 바로 갑니다(막는 마법사 없음).
| 업데이트 | GitHub Releases에 대한 앱 내 확인(알림, 다운로드, 그다음 다시 시작 안내). |
| 코딩 에이전트 CLI | 선택. 동봉 npm으로 **파일 → 환경 확인**에서 설치한 뒤 로그인하세요. 설치는 앱 안에서 실행됩니다(`cmd` 창 없음). |

## 스크린샷

![시작](docs/screenshots/startup.png)

*시작*

![환경 검사](docs/screenshots/envcheck.png)

*환경 검사*

![작업대](docs/screenshots/workbench.png)

*작업대*

## 기능

- 기본이자 유일한 실행 모드는 **로컬 실행**입니다. 업스트림이 Docker 격리 샌드박스에 의존하는 능력은 이 데스크톱 빌드에서 쓸 수 없거나 약해집니다. 컨테이너 격리, 이미지 기반의 재현 가능한 환경, 샌드박스에 미리 설치된 Linux 도구 체인, Docker 데몬과 통신해야 하는 기능입니다. 로컬 실행은 신뢰할 수 있는 저장소와 작업에서만 쓰세요.
- 일반 공식 MinGit에는 진짜 GNU Bash가 들어 있고(sh라는 이름으로도 제공되며), 더 이상 BusyBox를 Bash인 척하지 않습니다. Git GUI와 Perl은 포함되지 않습니다. Windows CI는 공백이 있는 경로에서 Bash 배열, sh, Git, Node/npm, Python/pip, 서비스 시작을 검증합니다. 이는 명령줄 통합 테스트이며 Windows GUI 종단 간 테스트가 아닙니다.

## 요구 사항

| 항목 | 출처 | 없을 때 |
| --- | --- | --- |
| LoopForge 서비스, 데이터 디렉터리 | 앱 자체 | 서비스 로그를 보고, 시작을 다시 시도할 수 있습니다 |
| Git, bash/sh, Node.js, npm, Python 3 | **설치 프로그램에 내장** | 이 앱을 다시 설치하세요. winget으로 한 벌을 더 설치하라고 하지 않습니다 |
| CodeBuddy / Codex / Claude Code / OpenCode / Gemini CLI / dsh | 선택. 내장 npm으로 한 번에 설치 | 시작을 막지 않습니다 |
| Cursor CLI | 선택. 공식 설치 스크립트(계정 필요) | 시작을 막지 않습니다 |

앱은 Docker / Docker Desktop / WSL을 감지하거나 추천하거나 설치하지 **않습니다**.

## 설치

1. [Releases](https://github.com/gatesenman/loopforge-desktop/releases)에서 `LoopForge-Setup-0.4.2.exe`를 받아 실행하세요(사용자별 설치, 시작 메뉴와 데스크톱 바로 가기).
2. 설치 프로그램은 **코드 서명되지 않았습니다**. Windows SmartScreen이 경고할 수 있습니다. **그래도 실행**을 선택하세요. 앱 내 업데이트 후에도 같은 안내가 다시 나올 수 있습니다.
3. 처음 시작할 때 앱이 로컬 서버를 켭니다(데이터베이스를 초기화하는 동안 약 10–30초). 동봉 도구가 정상이면 로그인 / 작업대를 바로 엽니다.
4. 로그인 페이지에서 첫 관리자 계정을 만듭니다.
5. LoopForge 체험 프로젝트의 내장 샘플 SOP `welcome-workflow`를 시험하세요. 모델 키는 필요 없습니다.
6. AI 채팅이나 납품 SOP를 쓰려면 환경 확인에서 코딩 에이전트 CLI를 하나 이상 설치하고(CodeBuddy 또는 Codex 권장), 설정에서 로그인하거나 키를 붙여 넣은 뒤 **다시 확인**을 클릭하세요.

데이터는 `%APPDATA%\LoopForge`에 남으며 제거 시에도 기본적으로 유지됩니다. 수명 주기 횟수, 버전, 허용된 환경 확인 결과의 zip은 **파일 → 진단 내보내기**를 쓰세요. 원본 로그, config/extraEnv, 데이터베이스, 작업 공간은 비밀을 최선을 다해 가리는 방식에 의존하지 않고 제외됩니다. 데이터베이스/작업 공간에 자격 증명이 포함될 수 있어 자동 데이터 백업 도우미는 의도적으로 제공하지 않습니다. 세션 비밀은 사용 가능할 때 Windows DPAPI로 저장됩니다.

사이드카 프로세스는 감독됩니다. 충돌하면 앱이 대기 후 몇 번 다시 시도한 뒤 오류 페이지를 보여 줍니다. 종료하면 서비스가 완만하게 중지됩니다(강제 종료는 마지막 수단).

## 사용 방법

1. [Releases](https://github.com/gatesenman/loopforge-desktop/releases)에서 `LoopForge-Setup-0.4.2.exe`를 받아 실행합니다(현재 사용자 설치, 시작 메뉴와 데스크톱 바로 가기 포함).
2. 설치 프로그램은 **코드 서명되지 않았습니다**. Windows SmartScreen이 나타날 수 있으며 '그래도 실행'을 고르세요. 앱 내 업데이트 뒤에도 같은 안내가 다시 나올 수 있습니다.
3. 첫 실행에서는 먼저 로컬 서비스를 시작합니다(데이터베이스 초기화는 약 10–30초). 내장 런타임이 정상이면 바로 로그인 / 작업대로 들어갑니다.
4. 로그인 페이지에서 첫 관리자 계정을 만듭니다.
5. 먼저 'LoopForge 체험 프로젝트'에서 모델 키가 필요 없는 예제 SOP(`welcome-workflow`)를 실행할 수 있습니다.
6. AI 대화나 납품형 SOP를 쓰려면 환경 검사에서 코딩 Agent CLI를 하나 이상 설치하고(CodeBuddy 또는 Codex 권장), 개인 설정에서 로그인하거나 키를 넣은 뒤 '다시 검사'를 누르세요.

데이터는 `%APPDATA%\LoopForge`에 저장되며 제거할 때 기본적으로 남깁니다. '파일 → 진단 묶음 내보내기'로 수명 주기 횟수, 버전, 허용 목록 환경 검사 결과를 묶을 수 있습니다. 원본 로그, extraEnv, 데이터베이스, 작업 공간은 내보내지 않습니다. 모든 비밀 형식을 추측하려 하지 않고 그렇게 합니다. 데이터베이스와 작업 공간에는 자격 정보가 들어 있을 수 있어, 자동 데이터 백업은 아직 제공하지 않습니다. 세션 키는 사용 가능할 때 Windows DPAPI로 보호됩니다.

로컬 서비스는 감시 논리로 감독됩니다. 비정상 종료 시 간격을 두고 몇 번 자동 다시 시작하고, 그래도 실패하면 오류 페이지로 들어갑니다. 앱을 종료할 때는 서비스를 최대한 우아하게 멈추고, 강제 종료는 최후의 수단입니다.

## 구성

설정은 같은 디렉터리의 임시 파일에 쓰인 뒤, 플러시되고 이름이 바뀝니다.
이전의 유효한 구성은 `desktop-config.json.bak`으로 유지됩니다. 주 구성이 없거나 잘못된 경우, 유효한 백업에서 경고와 함께 복구합니다. 두 복사본이 모두 유효하지 않으면, 세션 비밀을 조용히 교체하지 않고 시작을 중단합니다. 복구는 데이터베이스나 작업 공간을 삭제하지 않습니다. 백업에는 민감한 데이터가 있을 수 있어 공유해서는 안 되며, 진단에서는 제외됩니다. 저장 공간 부족, 권한, 또는 백신의 파일 잠금도 저장을 막을 수 있습니다. 이는 구성 복구이지, 데이터베이스 백업도, 전체 데이터 디렉터리 백업의 대체가 아닙니다.

## 관련 문서

- [라이선스 파일](LICENSE)

## 기여

이슈와 풀 리퀘스트를 환영합니다. 자세한 내용은 [CONTRIBUTING.md](CONTRIBUTING.md)를 참고하세요. [SECURITY.md](SECURITY.md)가 있으면 그 안내에 따라 보안 문제를 비공개로 보고하고, 참여 시 [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)를 지켜 주세요.

## 라이선스

이 저장소에는 LICENSE 파일이 없어 라이선스가 지정되지 않았습니다.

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

