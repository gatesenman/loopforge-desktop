# LoopForge Desktop (Windows x64)

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · **Português** · [Русский](README.ru.md)

Uma compilação de ambiente de trabalho Windows de um só instalador de [Tencent/LoopForge](https://github.com/Tencent/LoopForge) (MIT).

**Última versão:** [v0.4.2](https://github.com/gatesenman/loopforge-desktop/releases/tag/v0.4.2)

Uma compilação de ambiente de trabalho Windows de um só instalador de [Tencent/LoopForge](https://github.com/Tencent/LoopForge) (MIT). Instale-a, abra-a e comece a trabalhar — **sem Docker, sem MySQL, sem uma configuração de tempo de execução à parte**.

Este é um pacote de ambiente de trabalho da comunidade, não uma versão oficial da Tencent.

| | Compilação de ambiente de trabalho 0.4.2 |
| --- | --- |
| Tempo de execução | Processo local + SQLite sob `%APPDATA%\LoopForge` |
| Ferramentas incluídas | **MinGit** do Git for Windows (git + um GNU Bash/sh real), Node.js 22 (com npm), Python 3.11 |
| Docker | Não é usado e não é necessário. A aplicação nunca inicia nem sonda o Docker, por isso não fará piscar janelas de consola pretas. |
| Arranque | As ferramentas incluídas necessárias são verificadas em silêncio. Se passarem, a aplicação vai direto à bancada (sem um assistente que bloqueie). |
| Atualizações | Verificação na aplicação face às Releases do GitHub (notificar, transferir e depois um pedido de reinício). |
| CLI de agentes de codificação | Opcionais. Instale-as em **Ficheiro → Verificação de ambiente** com o npm incluído e depois inicie sessão. A instalação corre dentro da aplicação (sem janela `cmd`). |

## Capturas de ecrã

![Arranque](docs/screenshots/startup.png)

*Arranque*

![Verificação do ambiente](docs/screenshots/envcheck.png)

*Verificação do ambiente*

![Bancada](docs/screenshots/workbench.png)

*Bancada*

## Funcionalidades

- O modo de execução predefinido e único é a **execução local**. As capacidades do projeto de origem que dependem de um ambiente isolado Docker estão indisponíveis ou mais fracas nesta versão de ambiente de trabalho: isolamento de contentores, ambientes reproduzíveis baseados em imagens, a cadeia de ferramentas Linux pré-instalada no ambiente isolado, e qualquer função que tenha de comunicar com o daemon Docker. Use a execução local apenas em repositórios e tarefas de confiança.
- A compilação oficial habitual do MinGit inclui um GNU Bash verdadeiro (também fornecido com o nome sh) e já não faz o BusyBox passar por Bash. Git GUI e Perl não estão incluídos. A CI do Windows verifica matrizes Bash, sh, Git, Node/npm, Python/pip e o arranque de serviços em caminhos com espaços. Isto é um teste de integração de linha de comandos, não um teste de ponta a ponta da interface Windows.

## Requisitos

| Item | Origem | Se faltar |
| --- | --- | --- |
| Serviço LoopForge e diretório de dados | A própria aplicação | Consulte o registo do serviço; pode voltar a tentar o arranque |
| Git, bash/sh, Node.js, npm, Python 3 | **Incluídos no instalador** | Reinstale esta aplicação; não lhe será pedido que instale outra cópia com o winget |
| CodeBuddy / Codex / Claude Code / OpenCode / Gemini CLI / dsh | Opcional; instalação com um clique com o npm incluído | Não impede o arranque |
| Cursor CLI | Opcional; script oficial de instalação (é necessária uma conta) | Não impede o arranque |

A aplicação **não** deteta, recomenda nem instala Docker / Docker Desktop / WSL.

## Instalação

1. Transfira `LoopForge-Setup-0.4.2.exe` de [Releases](https://github.com/gatesenman/loopforge-desktop/releases) e execute-o (instalação por utilizador, atalhos do menu Iniciar e do ambiente de trabalho).
2. O instalador **não está assinado por código**. O Windows SmartScreen pode avisá-lo — escolha **Executar mesmo assim**. O mesmo aviso pode aparecer de novo após uma atualização na aplicação.
3. Na primeira arranque a aplicação inicia o servidor local (cerca de 10–30 segundos enquanto inicializa a base de dados) e, quando as ferramentas incluídas estão saudáveis, abre o início de sessão / a bancada diretamente.
4. Crie a primeira conta de administrador na página de início de sessão.
5. Experimente o SOP de exemplo integrado `welcome-workflow` no projeto de experiência LoopForge — não precisa de uma chave de modelo.
6. Para usar a conversa de IA ou os SOP de entrega, instale pelo menos uma CLI de agente de codificação a partir da verificação de ambiente (recomendam-se CodeBuddy ou Codex), inicie sessão ou cole uma chave nas definições e depois clique em **Verificar de novo**.

Os dados permanecem em `%APPDATA%\LoopForge` e são conservados na desinstalação por predefinição. Use **Ficheiro → Exportar diagnósticos** para um zip de contagens do ciclo de vida, versões e resultados permitidos da verificação de ambiente. Os registos em bruto, config/extraEnv, a base de dados e os espaços de trabalho são excluídos, em vez de se confiar numa redação aproximada de segredos. Um auxiliar automático de cópia de segurança de dados não é oferecido de propósito porque as bases / espaços de trabalho podem conter credenciais. O segredo de sessão é guardado com o Windows DPAPI quando está disponível.

O processo sidecar é supervisionado: se falhar, a aplicação tenta de novo algumas vezes com espera e depois mostra a página de erro. Sair interrompe o serviço com cuidado (a terminação forçada é o último recurso).

## Utilização

1. Em [Releases](https://github.com/gatesenman/loopforge-desktop/releases), transfira `LoopForge-Setup-0.4.2.exe` e execute-o (instalação para o utilizador atual, com atalhos do menu Iniciar e do ambiente de trabalho).
2. O instalador **não está assinado**. O Windows SmartScreen pode avisar; escolha «Executar mesmo assim». O mesmo aviso pode voltar a aparecer após uma atualização na aplicação.
3. O primeiro arranque inicia primeiro o serviço local (inicializar a base demora cerca de 10–30 segundos). Quando o runtime incluído está saudável, passa diretamente para o início de sessão / a bancada.
4. Na página de início, crie a primeira conta de administrador.
5. Pode primeiro executar um SOP de exemplo que não precisa de chave de modelo (`welcome-workflow`) no «projeto de experiência LoopForge».
6. Para usar a conversação de IA ou SOP de entrega: na verificação do ambiente, instale pelo menos uma CLI de agente de programação (recomendam-se CodeBuddy ou Codex), inicie sessão ou indique uma chave nas definições pessoais e clique em «Verificar de novo».

Os dados são guardados em `%APPDATA%\LoopForge` e são conservados por predefinição ao desinstalar. Pode usar «Ficheiro → Exportar pacote de diagnóstico» para agrupar contagens do ciclo de vida, a versão e os resultados da verificação de ambiente na lista permitida. Registos em bruto, extraEnv, a base e os espaços de trabalho não são exportados, em vez de tentar adivinhar todos os formatos de segredo. A base e os espaços podem conter credenciais, pelo que ainda não se oferece uma cópia de segurança automática de dados. As chaves de sessão são protegidas com Windows DPAPI quando está disponível.

O serviço local é supervisionado por uma lógica de vigilância: após uma saída anómala reinicia automaticamente algumas vezes a intervalos, e só então entra numa página de erro se ainda falhar. Ao sair da aplicação, o serviço é parado com a maior suavidade possível; um fim forçado é apenas o último recurso.

## Configuração

As definições são escritas para um ficheiro temporário no mesmo diretório, descarregadas para o disco e mudadas de nome.
A configuração válida anterior é retida como `desktop-config.json.bak`. Uma configuração principal em falta ou malformada recupera de uma cópia de segurança válida com um aviso; se nenhuma das duas cópias for válida, o arranque pára em vez de rodar o segredo de sessão em silêncio. A recuperação não apaga bases de dados nem espaços de trabalho. As cópias de segurança podem conter dados sensíveis e não devem ser partilhadas; os diagnósticos excluem-nas. O esgotamento do armazenamento, as permissões ou os bloqueios de ficheiros do antivírus ainda podem impedir uma gravação. Isto é recuperação de configuração, não uma cópia de segurança da base de dados nem um substituto de copiar todo o diretório de dados.

## Documentação

- [Ficheiro de licença](LICENSE)

## Contribuir

Issues e pull requests são bem-vindos. Consulte [CONTRIBUTING.md](CONTRIBUTING.md). Se existir [SECURITY.md](SECURITY.md), reporte problemas de segurança em privado conforme esse ficheiro, e siga [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) ao participar.

## Licença

Este repositório não inclui um ficheiro LICENSE, pelo que a licença não está especificada.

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

