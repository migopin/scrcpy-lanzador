# 0007 - Icono en la barra de tareas dentro de pwsh

Estado: descartado en `pwsh` sin acceso directo `.lnk` ni `.exe` propio. / Status: rejected under plain `pwsh`.

## Contexto
Antes de disenar un `.ico` o tocar `src/`, se comprobo si `scrcpy-lanzador` (ejecutado sobre `pwsh.exe`) puede
cambiar el icono del boton en la barra de tareas de Windows 11.

## Spikes (`tools/spikes/icono-barra.ps1` y `tools/spikes/icono-lnk.ps1`, borrados al cerrar)
Se genero un `.ico` de prueba (`test.ico`, circulo naranja con `S`) y se probo el ciclo completo (abrir, observar, cerrar) en cuatro casos:
1. `SoloIcon`: solo `$form.Icon = [System.Drawing.Icon]::new($icoPath)`.
2. `AppId`: `shell32.dll!SetCurrentProcessExplicitAppUserModelID('ScrcpyLanzador.Spike.Icono')` antes de crear la ventana + `$form.Icon`.
3. `LNK local + AppId`: acceso directo en `tools/spikes/spike-icono.lnk` con `IconLocation = test.ico` y `System.AppUserModel.ID` sellado (`StampAppId HRESULT=0`).
4. `LNK Menu Inicio + AppId`: igual, pero ubicado en `%APPDATA%\Microsoft\Windows\Start Menu\Programs\ScrcpyLanzador-Spike.lnk` con `-WindowStyle Hidden` y `WindowStyle = 7`.

Resultado observado en Windows 11:
- **Barra de titulo de la ventana**: mostro el icono naranja con `S`.
- **Alt+Tab**: mostro el icono naranja con `S`.
- **Barra de tareas de Windows 11**: **todos fallaron**; no mostro el icono naranja con `S` (siguio mostrando `pwsh`).

Evidencia: spikes `icono-barra` e `icono-lnk`, **falla** en barra de tareas (pasa solo en titulo y Alt+Tab).

## Decision
- No repetir intentos de cambiar el boton de la barra de tareas dentro de `pwsh` usando `$form.Icon`, `SetCurrentProcessExplicitAppUserModelID` ni un `.lnk` con `AppUserModelID` (local o en Menu Inicio).
- Mantener aceptado el icono de `pwsh` en la barra de tareas mientras la app corra como script bajo `pwsh.exe`.
- Si mas adelante se quiere icono propio en barra de tareas, la unica via no descartada es un enfoque distinto (p. ej. wrapper/host `.exe` propio con `.ico` embebido), con su propio spike y evaluacion de trade-offs (simplicidad vs antivirus/distribucion).
- Un futuro `.ico` en `src/` si serviria para la barra de titulo y `Alt+Tab`, sabiendo este limite.

## English summary
Disposable spikes (`icono-barra.ps1` and `icono-lnk.ps1`, deleted after closing) tested four ways to change the
Windows 11 taskbar icon under `pwsh.exe`: `$form.Icon` alone, `SetCurrentProcessExplicitAppUserModelID` +
`$form.Icon`, a local `.lnk` stamped with matching `AppUserModelID` (`HRESULT=0`), and the same `.lnk` placed
in Start Menu Programs (`WindowStyle=7`, `-WindowStyle Hidden`). The custom `.ico` worked in the title bar and
Alt+Tab, but **all four failed** to change the Windows taskbar button. Do not retry these approaches under plain
`pwsh`; a custom taskbar icon would require a different mechanism (e.g. a dedicated `.exe` wrapper with an
embedded `.ico`), evaluated separately.
