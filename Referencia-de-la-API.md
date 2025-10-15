# Referencia de la API

Este proyecto no expone una API pública tradicional, pero sí ofrece:

1) Configuración declarativa vía archivos `.ini`
- [[CONFIGURATION]] — opciones globales ([Behavior], [Layers], [Tooltips])
- `config/programs.ini` — catálogo de programas (Program Layer)
- `config/commands.ini` — paleta de comandos (Command Layer)
- `config/information.ini` — snippets e info personal (Information Layer)
- `config/nvim_layer.ini` — tiempos tap/hold y exclusiones (Nvim Layer)
- `config/excel_layer.ini` — distribución y teclas (Excel Layer)

2) Hotkeys y flujos por capa
- Referencias completas en cada página: [[LEADER_MODE]], [[MODIFIER_MODE]], [[NVIM_LAYER]], [[WINDOWS_LAYER]], [[PROGRAM_LAYER]], [[TIMESTAMP_LAYER]], [[INFORMATION_LAYER]], [[EXCEL_LAYER]]

3) Integración de Tooltips (WPF)
- Ejecutable: TooltipApp.exe (requiere .NET Desktop Runtime 6.0)
- Activación: `enable_csharp_tooltips=true` en [[CONFIGURATION]]
- Código fuente y guía en el repositorio principal (tooltip_csharp)
