# LoopForge Desktop (Windows x64)

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · **Español** · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Русский](README.ru.md)

Una compilación de escritorio Windows de un solo instalador de [Tencent/LoopForge](https://github.com/Tencent/LoopForge) (MIT).

**Última versión:** [v0.4.2](https://github.com/gatesenman/loopforge-desktop/releases/tag/v0.4.2)

Una compilación de escritorio Windows de un solo instalador de [Tencent/LoopForge](https://github.com/Tencent/LoopForge) (MIT). Instálela, ábrala y empiece a trabajar: **sin Docker, sin MySQL, sin una configuración de entorno de ejecución aparte**.

Este es un paquete de escritorio de la comunidad, no una versión oficial de Tencent.

| | Compilación de escritorio 0.4.2 |
| --- | --- |
| Tiempo de ejecución | Proceso local + SQLite bajo `%APPDATA%\LoopForge` |
| Herramientas incluidas | **MinGit** de Git for Windows (git + un GNU Bash/sh real), Node.js 22 (con npm), Python 3.11 |
| Docker | No se usa y no es necesario. La aplicación nunca inicia ni sondea Docker, así que no parpadearán ventanas de consola negras. |
| Arranque | Las herramientas incluidas necesarias se comprueban en silencio. Si pasan, la aplicación va directo al área de trabajo (sin un asistente que bloquee). |
| Actualizaciones | Comprobación en la aplicación frente a GitHub Releases (notificar, descargar y luego un aviso de reinicio). |
| CLI de agentes de codificación | Opcionales. Instálelas desde **Archivo → Comprobación de entorno** con el npm incluido y luego inicie sesión. La instalación corre dentro de la aplicación (sin ventana `cmd`). |

## Capturas de pantalla

![Inicio](docs/screenshots/startup.png)

*Inicio*

![Comprobación del entorno](docs/screenshots/envcheck.png)

*Comprobación del entorno*

![Mesa de trabajo](docs/screenshots/workbench.png)

*Mesa de trabajo*

## Funciones

- El modo de ejecución predeterminado y único es la **ejecución local**. Las capacidades del proyecto original que dependen de un entorno aislado de Docker no están disponibles o se debilitan en esta versión de escritorio: aislamiento de contenedores, entornos reproducibles basados en imágenes, la cadena de herramientas Linux preinstalada en el entorno aislado, y cualquier función que deba comunicarse con el demonio de Docker. Use la ejecución local solo en repositorios y tareas de confianza.
- La compilación oficial habitual de MinGit incluye un GNU Bash auténtico (también disponible con el nombre sh) y ya no hace pasar BusyBox por Bash. Git GUI y Perl no van incluidos. La CI de Windows comprueba matrices de Bash, sh, Git, Node/npm, Python/pip y el arranque de servicios en rutas con espacios. Esto es una prueba de integración de línea de comandos, no una prueba de extremo a extremo de la GUI de Windows.

## Requisitos

| Elemento | Origen | Si falta |
| --- | --- | --- |
| Servicio LoopForge y directorio de datos | La propia aplicación | Consulte el registro del servicio; puede reintentar el arranque |
| Git, bash/sh, Node.js, npm, Python 3 | **Incluidos en el instalador** | Reinstale esta aplicación; no se le pedirá que instale otra copia con winget |
| CodeBuddy / Codex / Claude Code / OpenCode / Gemini CLI / dsh | Opcional; instalación de un clic con el npm incluido | No impide el arranque |
| Cursor CLI | Opcional; script oficial de instalación (hace falta una cuenta) | No impide el arranque |

La aplicación **no** detecta, recomienda ni instala Docker / Docker Desktop / WSL.

## Instalación

1. Descargue `LoopForge-Setup-0.4.2.exe` desde [Releases](https://github.com/gatesenman/loopforge-desktop/releases) y ejecútelo (instalación por usuario, accesos del menú Inicio y del escritorio).
2. El instalador **no está firmado con código**. Windows SmartScreen puede avisarle: elija **Ejecutar de todos modos**. El mismo aviso puede aparecer de nuevo tras una actualización en la aplicación.
3. En el primer arranque la aplicación inicia el servidor local (unos 10–30 segundos mientras inicializa la base de datos) y, cuando las herramientas incluidas están sanas, abre el inicio de sesión / el área de trabajo directamente.
4. Cree la primera cuenta de administrador en la página de inicio de sesión.
5. Pruebe el SOP de ejemplo integrado `welcome-workflow` en el proyecto de experiencia LoopForge: no necesita una clave de modelo.
6. Para usar el chat de IA o los SOP de entrega, instale al menos una CLI de agente de codificación desde la comprobación de entorno (se recomiendan CodeBuddy o Codex), inicie sesión o pegue una clave en ajustes y luego pulse **Volver a comprobar**.

Los datos permanecen en `%APPDATA%\LoopForge` y se conservan al desinstalar por defecto. Use **Archivo → Exportar diagnósticos** para un zip de recuentos del ciclo de vida, versiones y resultados permitidos de la comprobación de entorno. Los registros en bruto, config/extraEnv, la base de datos y los espacios de trabajo se excluyen, en lugar de confiar en un tachado de secretos de mejor esfuerzo. Un ayudante automático de copia de seguridad de datos no se ofrece a propósito porque las bases / espacios de trabajo pueden contener credenciales. El secreto de sesión se guarda con Windows DPAPI cuando está disponible.

El proceso sidecar está supervisado: si se cae, la aplicación reintenta varias veces con espera y luego muestra la página de error. Al salir, el servicio se detiene con cuidado (la terminación forzada es el último recurso).

## Uso

1. Desde [Releases](https://github.com/gatesenman/loopforge-desktop/releases), descargue `LoopForge-Setup-0.4.2.exe` y ejecútelo (instalación para el usuario actual, con accesos del menú Inicio y del escritorio).
2. El instalador **no está firmado**. Windows SmartScreen puede avisar; elija «Ejecutar de todos modos». El mismo aviso puede volver a aparecer tras una actualización dentro de la aplicación.
3. El primer arranque inicia primero el servicio local (inicializar la base tarda unos 10–30 segundos). Si el tiempo de ejecución incluido está en buen estado, pasa directamente al inicio de sesión / banco de trabajo.
4. En la página de inicio, cree la primera cuenta de administrador.
5. Puede ejecutar primero un SOP de ejemplo que no necesita clave de modelo (`welcome-workflow`) en el «proyecto de experiencia LoopForge».
6. Para usar el chat de IA o SOP de entrega: en la comprobación del entorno, instale al menos una CLI de agente de programación (se recomienda CodeBuddy o Codex), inicie sesión o indique una clave en ajustes personales y pulse «Volver a comprobar».

Los datos se guardan en `%APPDATA%\LoopForge` y se conservan por defecto al desinstalar. Puede usar «Archivo → Exportar paquete de diagnóstico» para empaquetar recuentos del ciclo de vida, la versión y los resultados de la comprobación del entorno en la lista permitida. No se exportan registros en bruto, extraEnv, la base ni los espacios de trabajo, en lugar de intentar adivinar todos los formatos de secreto. La base y los espacios pueden contener credenciales, así que aún no se ofrece una copia de seguridad automática de datos. Las claves de sesión se protegen con Windows DPAPI cuando está disponible.

El servicio local lo supervisa una lógica de vigilancia: tras una salida anómala se reinicia solo unas veces a intervalos, y solo entonces entra en una página de error si sigue fallando. Al salir de la aplicación, el servicio se detiene con la mayor suavidad posible; un final forzado es solo el último recurso.

## Configuración

Los ajustes se escriben en un archivo temporal del mismo directorio, se vacían al disco y se renombran.
La configuración válida anterior se conserva como `desktop-config.json.bak`. Una configuración principal ausente o mal formada se recupera de una copia de seguridad válida con una advertencia; si ninguna de las dos copias es válida, el arranque se detiene en lugar de rotar el secreto de sesión en silencio. La recuperación no elimina bases de datos ni espacios de trabajo. Las copias de seguridad pueden contener datos sensibles y no deben compartirse; los diagnósticos las excluyen. El agotamiento del almacenamiento, los permisos o los bloqueos de archivos del antivirus aún pueden impedir un guardado. Esto es recuperación de configuración, no una copia de seguridad de la base de datos ni un sustituto de respaldar todo el directorio de datos.

## Documentación

- [Archivo de licencia](LICENSE)

## Contribuir

Se aceptan incidencias y solicitudes de incorporación. Consulte [CONTRIBUTING.md](CONTRIBUTING.md). Si existe [SECURITY.md](SECURITY.md), informe los problemas de seguridad en privado según ese documento, y siga [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) al participar.

## Licencia

Este repositorio no incluye un archivo LICENSE, por lo que la licencia no está especificada.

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

