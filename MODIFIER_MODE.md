# Modo Modificador (CapsLock + Tecla)

[Volver al índice](README.md)

Resumen
- Convierte `CapsLock` en un modificador para atajos universales de navegación, edición y gestión de ventanas.

Cómo acceder
- Mantén presionada `CapsLock` y pulsa la tecla de acción. Mantén `CapsLock` durante toda la combinación (similar a `Ctrl+C`).

Navegación y controles
- Funciona en cualquier aplicación Windows estándar.
- No tiene menú visual; las acciones son directas.

Tabla de acciones

🪟 Gestión de ventanas
| Atajo | Acción | Equivalente | Descripción |
|-------|--------|-------------|-------------|
| `CapsLock + q` | Cerrar ventana | `Alt+F4` | Cierra la ventana activa |
| `CapsLock + f` | Maximizar/Restaurar | - | Alterna entre maximizado y restaurado |
| `CapsLock + 1` | Minimizar | - | Minimiza la ventana activa |
| `CapsLock + Tab` | Navegador de ventanas | `Alt+Tab` | Navegación mejorada entre ventanas |
| `CapsLock + 6` | Ajustar izquierda | `Win+←` | Ventana ocupa mitad izquierda |
| `CapsLock + 7` | Ajustar derecha | `Win+→` | Ventana ocupa mitad derecha |
| `CapsLock + F12` | Forzar cierre | - | Termina proceso de la aplicación |

Funciones especiales de ventanas
| Atajo | Acción | Descripción |
|-------|--------|-------------|
| `CapsLock + `` ` `` | Minimizar todas | `Win+M` | Minimiza todas las ventanas |
| `CapsLock + 2` | Atajo personalizado | `Ctrl+Shift+Alt+2` | Para aplicaciones específicas |
| `CapsLock + 3` | Atajo personalizado | `Alt+A` | Para aplicaciones específicas |
| `CapsLock + 4` | Atajo personalizado | `Alt+S` | Para aplicaciones específicas |

🧭 Navegación (estilo Vim)
| Atajo | Acción | Equivalente |
|-------|--------|-------------|
| `CapsLock + h` | Izquierda | `←` |
| `CapsLock + j` | Abajo | `↓` |
| `CapsLock + k` | Arriba | `↑` |
| `CapsLock + l` | Derecha | `→` |

📜 Desplazamiento
| Atajo | Acción | Descripción |
|-------|--------|-------------|
| `CapsLock + e` | Scroll abajo | 3 pasos de rueda hacia abajo |
| `CapsLock + d` | Scroll arriba | 3 pasos de rueda hacia arriba |
| `CapsLock + /` | Scroll touchpad | Modo trackball; mantén `/` y mueve el touchpad |

✏️ Edición de texto
| Atajo | Acción | Equivalente |
|-------|--------|-------------|
| `CapsLock + s` | Guardar | `Ctrl+S` |
| `CapsLock + c` | Copiar | `Ctrl+C` |
| `CapsLock + v` | Pegar | `Ctrl+V` |
| `CapsLock + x` | Cortar | `Ctrl+X` |
| `CapsLock + z` | Deshacer | `Ctrl+Z` |
| `CapsLock + a` | Seleccionar todo | `Ctrl+A` |

Operaciones de archivo
| Atajo | Acción | Equivalente |
|-------|--------|-------------|
| `CapsLock + o` | Abrir | `Ctrl+O` |
| `CapsLock + t` | Nueva pestaña | `Ctrl+T` |
| `CapsLock + w` | Cerrar pestaña | `Ctrl+W` |

Funciones de mouse
| Atajo | Acción |
|-------|--------|
| `CapsLock + ;` | Click izquierdo sostenido |
| `CapsLock + '` | Click derecho |

Búsqueda y navegación
| Atajo | Acción | Equivalente |
|-------|--------|-------------|
| `CapsLock + g` | Buscar siguiente | `F3` |
| `CapsLock + r` | Actualizar | `F5` |

Formato de texto
| Atajo | Acción | Equivalente |
|-------|--------|-------------|
| `CapsLock + i` | Atajo personalizado | `Ctrl+Alt+K` |

📑 Navegación de pestañas
| Atajo | Acción | Equivalente |
|-------|--------|-------------|
| `CapsLock + m` | Siguiente pestaña | `Ctrl+PageDown` |
| `CapsLock + u` | Pestaña anterior | `Ctrl+PageUp` |
| `CapsLock + [` | Atajo personalizado | `Ctrl+Alt+Shift+[` |
| `CapsLock + ]` | Atajo personalizado | `Ctrl+Alt+Shift+]` |

🛠️ Utilidades
| Atajo | Acción |
|-------|--------|
| `leader` | Ver Modo Líder |
| `CapsLock + 5` | Copiar ruta/URL |
| `CapsLock + Backspace` | Atrás universal |
| `CapsLock + \\` | Email rápido |
| `CapsLock + 9` | Captura de pantalla |
| `CapsLock + Enter` | Enter con Ctrl |
| `CapsLock + p` | Atajo personalizado |

Configuración
- General: `config/configuration.ini` → [Behavior], [Tooltips]
- Capa: `config/modifier_layer.ini` (si aplica) y opciones relacionadas en `src/layer/modifier_mode.ahk`

Personalización
- Agrega nuevas combinaciones en el handler del Modo Modificador:
```autohotkey
CapsLock & nueva_tecla::Send "combinacion_deseada"
```

Solución de problemas
- Conflictos con apps: desactiva temporalmente atajos en la app o ajusta combinaciones.
- Scroll touchpad invertido: revisa las inversiones de ejes y ajusta si es necesario.

Ver también
- [Modo Líder](LEADER_MODE.md)
- [Capa Windows](WINDOWS_LAYER.md)


[Volver al índice](README.md)


El Modo Modificador convierte `CapsLock` en una tecla modificadora similar a `Ctrl`, proporcionando acceso rápido a atajos de productividad cuando se mantiene presionada.

## 🎯 Activación

**Método:** Mantén presionada `CapsLock` y pulsa cualquier tecla compatible

> **Importante:** Debes mantener `CapsLock` presionado durante toda la combinación, similar a como usarías `Ctrl+C`.

## 🪟 Gestión de Ventanas

| Atajo | Acción | Equivalente | Descripción |
|-------|--------|-------------|-------------|
| `CapsLock + q` | **Cerrar ventana** | `Alt+F4` | Cierra la ventana activa |
| `CapsLock + f` | **Maximizar/Restaurar** | - | Alterna entre maximizado y restaurado |
| `CapsLock + 1` | **Minimizar** | - | Minimiza la ventana activa |
| `CapsLock + Tab` | **Navegador de ventanas** | `Alt+Tab` | Navegación mejorada entre ventanas |
| `CapsLock + 6` | **Ajustar izquierda** | `Win+←` | Ventana ocupa mitad izquierda |
| `CapsLock + 7` | **Ajustar derecha** | `Win+→` | Ventana ocupa mitad derecha |
| `CapsLock + F12` | **Forzar cierre** | - | Termina proceso de la aplicación |

### 🔧 Funciones Especiales de Ventanas

| Atajo | Acción | Descripción |
|-------|--------|-------------|
| `CapsLock + `` ` `` | **Minimizar todas** | `Win+M` | Minimiza todas las ventanas |
| `CapsLock + 2` | **Atajo personalizado** | `Ctrl+Shift+Alt+2` | Para aplicaciones específicas |
| `CapsLock + 3` | **Atajo personalizado** | `Alt+A` | Para aplicaciones específicas |
| `CapsLock + 4` | **Atajo personalizado** | `Alt+S` | Para aplicaciones específicas |

## 🧭 Navegación Rápida (Estilo Vim)

| Atajo | Acción | Equivalente | Descripción |
|-------|--------|-------------|-------------|
| `CapsLock + h` | **Izquierda** | `←` | Mover cursor a la izquierda |
| `CapsLock + j` | **Abajo** | `↓` | Mover cursor hacia abajo |
| `CapsLock + k` | **Arriba** | `↑` | Mover cursor hacia arriba |
| `CapsLock + l` | **Derecha** | `→` | Mover cursor a la derecha |

### 📜 Desplazamiento Suave

| Atajo | Acción | Descripción |
|-------|--------|-------------|
| `CapsLock + e` | **Scroll abajo** | 3 pasos de rueda hacia abajo |
| `CapsLock + d` | **Scroll arriba** | 3 pasos de rueda hacia arriba |
| `CapsLock + /` | **Scroll con touchpad** | Modo scroll trackball - mantén `/` y mueve el touchpad |

> **Nota:** El scroll con touchpad (`CapsLock + /`) replica la funcionalidad de ratones trackball: mantén presionado `/` y desliza el dedo por el touchpad para hacer scroll en cualquier dirección. Los ejes están invertidos para mayor naturalidad.

## ✏️ Edición de Texto

### Operaciones Básicas
| Atajo | Acción | Equivalente | Descripción |
|-------|--------|-------------|-------------|
| `CapsLock + s` | **Guardar** | `Ctrl+S` | Guardar documento/archivo |
| `CapsLock + c` | **Copiar** | `Ctrl+C` | Copiar selección (con notificación) |
| `CapsLock + v` | **Pegar** | `Ctrl+V` | Pegar desde portapapeles |
| `CapsLock + x` | **Cortar** | `Ctrl+X` | Cortar selección |
| `CapsLock + z` | **Deshacer** | `Ctrl+Z` | Deshacer última acción |
| `CapsLock + a` | **Seleccionar todo** | `Ctrl+A` | Seleccionar todo el contenido |

### Operaciones de Archivo
| Atajo | Acción | Equivalente | Descripción |
|-------|--------|-------------|-------------|
| `CapsLock + o` | **Abrir** | `Ctrl+O` | Abrir archivo |
| `CapsLock + t` | **Nueva pestaña** | `Ctrl+T` | Nueva pestaña/tab |
| `CapsLock + w` | **Cerrar pestaña** | `Ctrl+W` | Cerrar pestaña/archivo actual |

### Funciones de Mouse
| Atajo | Acción | Equivalente | Descripción |
|-------|--------|-------------|-------------|
| `CapsLock + ;` | **Click izquierdo sostenido** | - | Mantiene click izquierdo hasta soltar `CapsLock` o `;` |
| `CapsLock + '` | **Click derecho** | - | Click derecho simple |

### Búsqueda y Navegación
| Atajo | Acción | Equivalente | Descripción |
|-------|--------|-------------|-------------|
| `CapsLock + g` | **Buscar siguiente** | `F3` | Ir al siguiente resultado |
| `CapsLock + r` | **Actualizar** | `F5` | Refrescar/recargar |

### Formato de Texto
| Atajo | Acción | Equivalente | Descripción |
|-------|--------|-------------|-------------|
| `CapsLock + i` | **Atajo personalizado** | `Ctrl+Alt+K` | Para aplicaciones específicas |

## 📑 Navegación de Pestañas

| Atajo | Acción | Equivalente | Descripción |
|-------|--------|-------------|-------------|
| `CapsLock + m` | **Siguiente pestaña** | `Ctrl+PageDown` | Ir a la siguiente pestaña |
| `CapsLock + u` | **Pestaña anterior** | `Ctrl+PageUp` | Ir a la pestaña anterior |
| `CapsLock + [` | **Atajo personalizado** | `Ctrl+Alt+Shift+[` | Para aplicaciones específicas |
| `CapsLock + ]` | **Atajo personalizado** | `Ctrl+Alt+Shift+]` | Para aplicaciones específicas |

## 🛠️ Utilidades Especiales

| Atajo | Acción | Descripción |
|-------|--------|-------------|
| `leader` | **[Modo Líder](LEADER_MODE.md)** | Acceso a menús contextuales |
| `CapsLock + 5` | **Copiar ruta/URL** | Copia la ruta del explorador o URL del navegador |
| `CapsLock + Backspace` | **Atrás universal** | `Alt+←` - Navegar hacia atrás |
| `CapsLock + \` | **Email rápido** | Escribe tu email configurado |
| `CapsLock + 9` | **Captura de pantalla** | `Win+Shift+S` - Herramienta de recortes |
| `CapsLock + Enter` | **Enter con Ctrl** | `Ctrl+Enter` - Para formularios/chats |
| `CapsLock + p` | **Atajo personalizado** | `Shift+Alt+P` - Para aplicaciones específicas |

## ⚙️ Configuración del Sistema

| Atajo | Acción | Descripción |
|-------|--------|-------------|
| `CapsLock + F10` | **Toggle CapsLock original** | Activa/desactiva función original de CapsLock |

## 🔓 Teclas Disponibles

| Tecla | Estado | Descripción |
|-------|--------|-------------|
| `CapsLock + y` | **Disponible** | Libre para asignación futura |
| `CapsLock + b` | **Disponible** | Libre para asignación futura (antes era click izquierdo) |
| `CapsLock + n` | **Disponible** | Libre para asignación futura (antes era click derecho) |

## 💡 Consejos de Uso

### 🎯 Eficiencia
- **Memoria muscular:** Los atajos siguen patrones familiares (hjkl de Vim, Ctrl+C/V estándar)
- **Una mano:** Muchos atajos se pueden ejecutar con la mano izquierda
- **Contexto:** Los atajos funcionan en cualquier aplicación

### 🔄 Flujo de Trabajo
1. **Navegación:** Usa `hjkl` para movimiento rápido
2. **Edición:** Combina con `c/v/x` para operaciones de texto
3. **Ventanas:** Gestiona múltiples aplicaciones con `q/f/Tab`
4. **Líder:** Accede a funciones avanzadas con `Space`

### ⚡ Combinaciones Potentes
- `CapsLock + Tab` → navegar ventanas → `CapsLock + f` → maximizar
- `CapsLock + a` → `CapsLock + c` → seleccionar y copiar todo
- `CapsLock + /` → buscar → `CapsLock + g` → navegar resultados

## ⚠️ Consideraciones

- **Aplicaciones específicas:** Algunos atajos pueden comportarse diferente según la aplicación
- **Conflictos:** Si una aplicación usa las mismas combinaciones, puede haber interferencias
- **Rendimiento:** Los atajos son instantáneos y no afectan el rendimiento del sistema
- **Compatibilidad:** Funciona con la mayoría de aplicaciones Windows estándar

## 🔧 Personalización

Para modificar o añadir atajos:

1. **Editar `HybridCapsLock.ahk`**
2. **Buscar la sección "MODIFIER MODE"**
3. **Añadir nuevas combinaciones:**
   ```autohotkey
   CapsLock & nueva_tecla::Send, combinacion_deseada
   ```

> **Nota:** Mantén la consistencia con los patrones existentes para mejor usabilidad.