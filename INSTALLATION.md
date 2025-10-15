# Instalación y Puesta en Marcha

Requisitos: Windows 10/11, AutoHotkey v2.

## Instalación rápida
1. Instala AutoHotkey v2 desde https://www.autohotkey.com/
2. Ejecuta `HybridCapsLock.ahk` (doble click).
3. (Opcional) Inicio con Windows: `Win + R` → `shell:startup` → crea acceso directo a `HybridCapsLock.ahk`.

## Configuración inicial
- Los archivos en `config/` se generan/leen automáticamente.
- Edita `config/configuration.ini` para ajustar:
  - [Behavior] `global_timeout_seconds`, `leader_timeout_seconds`, `show_confirmation_global`
  - [Layers] habilitar/deshabilitar `nvim/excel/modifier/leader`
  - [Tooltips] `enable_csharp_tooltips`, `options_menu_timeout`, `status_notification_timeout`

## Recarga en caliente
- `leader → c → h → R` recarga el script.
- `leader → c → h → r` recarga configuración (ligero).

## Permisos / apps elevadas
- Si alguna app requiere privilegios, ejecuta el script "Como administrador".

## Problemas comunes
- No aparecen tooltips C#: verifica `tooltip_csharp/README.md` y `enable_csharp_tooltips=true`.
- Menús no responden: revisa `leader_timeout_seconds` y timeouts por capa en `config/*.ini`.
- Conflictos de teclas: desactiva capas en `[Layers]` temporalmente para aislar.
