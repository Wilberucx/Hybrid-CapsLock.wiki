# HybridCapsLock — Introducción

HybridCapsLock convierte `CapsLock` en una super-tecla para productividad en Windows.

- Modo Modificador (mantener CapsLock): atajos universales de navegación/edición/ventanas
- Capa Nvim (toque a CapsLock): navegación estilo Vim
- Modo Líder: menús rápidos para ventanas, programas, timestamps, comandos, snippets e integración con Excel

## Empezar rápido
1) Requisitos: Windows 10/11 y AutoHotkey v2
2) Ejecuta `HybridCapsLock.ahk`
3) Configura en `config/`

Opcional (recomendado): Tooltips WPF
- Coloca `TooltipApp.exe` junto a `HybridCapsLock.ahk` o en `tooltip_csharp/`
- En `config/configuration.ini` → `[Tooltips] enable_csharp_tooltips=true`

## Documentación
- Guía de Instalación: [[INSTALLATION]]
- Configuración general: [[CONFIGURATION]]
- Arquitectura: [[ARCHITECTURE]]
- Roadmap: [[ROADMAP]]

## Capas y modos
- [[MODIFIER_MODE]]
- [[NVIM_LAYER]]
- [[LEADER_MODE]]
- [[WINDOWS_LAYER]]
- [[PROGRAM_LAYER]]
- [[TIMESTAMP_LAYER]]
- [[INFORMATION_LAYER]]
- [[EXCEL_LAYER]]

## Desarrollo
- [[NVIM_COLON_MODE]]
- [[MANUAL_TESTS]]

Proyecto: sustituye OWNER/REPO por tu repositorio
- Código: https://github.com/OWNER/REPO
