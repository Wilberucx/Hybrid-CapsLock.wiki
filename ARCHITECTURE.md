# Arquitectura del Proyecto

[Volver al índice](README.md)

Resumen
- Estructura de carpetas, responsabilidades de cada módulo y flujo de ejecución alto nivel.

Estructura de directorios
- `src/core/`: núcleo de configuración, mapeos, persistencia y variables globales
  - `globals.ahk`: rutas, flags y opciones globales
  - `config.ahk`: carga/validación de `config/*.ini`
  - `mappings.ahk`: definición de atajos y rutas comunes
  - `persistence.ahk`: lectura/escritura de estado en `data/`
  - `confirmations.ahk`: sistema de confirmaciones (feedback y retry)
- `src/layer/`: capas y modos
  - `modifier_mode.ahk`: Modo Modificador (CapsLock + tecla)
  - `leader_router.ahk`: orquestación del Modo Líder y subcapas
  - `windows_layer.ahk`, `programs_layer.ahk`, `timestamps_layer.ahk`, `information_layer.ahk`, `excel_layer.ahk`, `nvim_layer.ahk`, `commands_layer.ahk`
- `src/ui/`: integración de tooltips
  - `tooltip_csharp_integration.ahk`, `tooltips_native_wrapper.ahk`, `scroll_tooltip_integration.ahk`
- `tooltip_csharp/`: aplicación WPF para tooltips enriquecidos (C#)
- `config/`: configuración modular en `.ini`
- `data/`: estado persistente (por ejemplo, formato actual de timestamp)
- `doc/`: documentación de usuario y desarrolladores

Flujo de ejecución (alto nivel)
1. `HybridCapsLock.ahk` inicializa núcleo (`src/core`) y carga configuración (`config/*.ini`)
2. Registra hotkeys globales (CapsLock, leader) y handlers de capas (`src/layer`)
3. UI de tooltips se integra si `enable_csharp_tooltips=true` (WPF)
4. Persistencia guarda/restaura estado entre sesiones (`data/layer_state.ini`)

Configuración (overview)
- `config/configuration.ini`: comportamiento general (timeouts, tooltips, toggles de capas)
- `config/modifier_layer.ini`, `config/nvim_layer.ini`, `config/excel_layer.ini`: ajustes por capa
- `config/programs.ini`, `config/commands.ini`, `config/information.ini`: catálogo de apps, comandos y snippets

Persistencia
- `data/layer_state.ini` almacena formato/estado seleccionado para capas persistentes (p.ej. timestamp)

Tooltips y UX
- Nativo AHK o WPF (C#) según `enable_csharp_tooltips`
- Breadcrumb y back inteligente en Leader cuando WPF está activo

Guías relacionadas
- Instalación: INSTALLATION.md
- Configuración general: CONFIGURATION.md
- Modo Líder: LEADER_MODE.md
- Capas específicas: WINDOWS_LAYER.md, PROGRAM_LAYER.md, etc.
