# Wireframes ASCII - Gestor de Tareas Inteligente (MVP)

**Fecha:** 5 de Marzo de 2026  
**Propósito:** Visualización clara de la estructura visual y layouts de cada pantalla

---

## PANTALLA 1: EMPTY STATE (Sin tareas)

```
┌────────────────────────────────────────────────────────────┐
│  🎯 Gestor de Tareas ICE              (?) [info]           │  ← Navbar (fijo)
├────────────────────────────────────────────────────────────┤
│                                                            │
│                                                            │
│                     📋                                     │
│                                                            │
│            No hay tareas aún. ¡Crea una!                  │
│                                                            │
│                  [→ Nueva Tarea]                          │  ← CTA Principal
│                  (botón azul, prominente)                 │
│                                                            │
│                                                            │
│                                                            │
│                                                            │
│                                                            │
│                                                            │
│                                                            │
│                           ┌─ [+] ─┐                        │  ← FloatingButton
│                           │Nueva T│  (esquina inferior)
│                           └───────┘
│
└────────────────────────────────────────────────────────────┘
```

**Elementos:**
- Navbar: `.bg-white` con border-bottom sutil, padding 16px, altura ~60px
- Logo: "🎯 Gestor de Tareas ICE" (fuente 18px, bold)
- Ícono info: (?) gris, pequeño, hover=tooltip
- Main area: flexbox centered, background blanco
- Ícono: emoticón 📋 o SVG grande (64px)
- Texto: "No hay tareas aún. ¡Crea una!" (gris oscuro, 18px)
- Botón: "→ Nueva Tarea" (azul #0066CC, padding 12-16px, border-radius 6px)
- FloatingButton: "+" en background azul, position fixed bottom-right, margin 24px

---

## PANTALLA 2: CON TAREAS (Listar)

```
┌────────────────────────────────────────────────────────────┐
│  🎯 Gestor de Tareas ICE              (?)                 │  ← Navbar
├────────────────────────────────────────────────────────────┤
│                                                            │
│  ┌──────────────────────────────────────────────────────┐ │
│  │ Completar proyecto React para curso                  │ │  ← TaskCard 1 (Score alto)
│  │ I:8 C:7 E:6  [Esperando ▼]        Score: 48 🔥      │ │
│  │ [✏️] [●] [🗑️]                                          │ │
│  └──────────────────────────────────────────────────────┘ │
│                                                            │
│  ┌──────────────────────────────────────────────────────┐ │
│  │ Revisar email de marca personal                      │ │  ← TaskCard 2 (Score medio)
│  │ I:3 C:9 E:9  [En curso ●]         Score: 24 🟠      │ │
│  │ [✏️] [●] [🗑️]                                          │ │
│  └──────────────────────────────────────────────────────┘ │
│                                                            │
│  ┌──────────────────────────────────────────────────────┐ │
│  │ Implementar autenticación con JWT (primeras 40...)   │ │  ← TaskCard 3 (truncada)
│  │ I:8 C:6 E:4  [Hecha ✓]            Score: 19 🟠      │ │
│  │ [✏️] [●] [🗑️]                                          │ │
│  └──────────────────────────────────────────────────────┘ │
│                                                            │
│                           ┌─ [+] ─┐                        │
│                           │Nueva T│
│                           └───────┘
│
└────────────────────────────────────────────────────────────┘
```

**Notas sobre TaskCard:**
- Ancho: 100% container (max 600px en pantallas grandes)
- Padding: 16px
- Border: 1px solid #E5E5E5
- Border-radius: 6px
- Margin-bottom: 12px
- Hover: background #F9F9F9 (ligeramente más claro)

**Estructura de TaskCard:**
```
┌─────────────────────────────────────────────────┐
│ Descripción (1-2 líneas, truncada si > 80 chars)│  Title
│ I:8 C:7 E:6  [Esperando ▼]  Score: 48 🔥       │  Footer
│ [✏️] [●] [🗑️]                                     │  Actions
└─────────────────────────────────────────────────┘
```

**Desglose:**
- **Título:** descripción (max 2 líneas, overflow ellipsis), font 16px, weight 500
- **Footer:** 
  - Desglose ICE: "I:8 C:7 E:6" (gris, 12px)
  - Badge estado: [Esperando ▼] (gris) / [En curso ●] (azul) / [Hecha ✓] (verde)
  - Score badge: "Score: 48 🔥" (font 14px, bold, color rojo/naranja/verde según valor)
- **Actions:** 3 botones pequeños (icono 20px, spaced 8px), hover darkens

**Estados de badge:**
```
[Esperando ▼]    → gris (#9CA3AF)
[En curso ●]     → azul (#3B82F6) con pequeño círculo lleno
[Hecha ✓]        → verde (#10B981) con checkmark
```

---

## PANTALLA 3: MODAL - NUEVA TAREA (TaskFormModal)

```
═════════════════════════════════════════════════════════════
║  Overlay semitransparente (rgba(0,0,0,0.4))               ║
║                                                           ║
║        ┌────────────────────────────────────────────┐    ║
║        │  Nueva Tarea                           [×]  │    ║
║        ├────────────────────────────────────────────┤    ║
║        │                                            │    ║
║        │  Descripción de tu tarea                   │    ║
║        │  ┌────────────────────────────────────┐    │    ║
║        │  │                                    │    │    ║
║        │  │ Ej: Completar proyecto React...    │    │    ║  ← TextArea
║        │  │                                    │    │    │
║        │  │                                    │    │    │
║        │  │                                    │    │    │
║        │  └────────────────────────────────────┘    │    │
║        │  0/200 caracteres                          │    │  ← Contador (gris)
║        │                                            │    │
║        │                                            │    │
║        │  [Cancelar]         [Analizar con IA] →   │    │  ← Botones
║        │  (gris)             (azul, primario)      │    │
║        │                                            │    │
║        └────────────────────────────────────────────┘    ║
║                                                           ║
║                                                           ║
═════════════════════════════════════════════════════════════
```

**Dimensiones del modal:**
- Ancho: 90% viewport o max 500px
- Padding: 20px
- Border-radius: 8px
- Box-shadow: 0 20px 25px rgba(0,0,0,0.1)
- Posición: centered en viewport

**Elementos internos:**
- **Header:**
  - Título: "Nueva Tarea" (20px, bold)
  - Botón cerrar: [×] (gris, hover rojo, padding 8px)
  - Flex: space-between

- **Label:** "Descripción de tu tarea" (14px, weight 500, color gris oscuro)

- **TextArea:**
  - Ancho: 100% (padding box)
  - Altura: 120px (expandible)
  - Font: 16px, monospace o sans-serif
  - Placeholder: "Ej: Completar proyecto React..." (gris claro)
  - Border: 1px solid #E5E5E5
  - Border-radius: 4px
  - Focus: border color azul, outline none
  - Resize: vertical

- **Contador:** "0/200" (gris, 12px, align right)
  - Si >200: color rojo, aviso

- **Botón footer:**
  - Gap: 12px entre botones
  - Cancelar: background gris claro, text gris oscuro, hover oscurece
  - Analizar con IA: background azul, text blanco, hover azul más oscuro
  - Deshabilitado si descripción vacía (opacity 0.5)

---

## PANTALLA 4: MODAL - LOADING (Análisis IA)

```
═════════════════════════════════════════════════════════════
║  (Historia: usuario clickeó "Analizar con IA")            ║
║                                                           ║
║        ┌────────────────────────────────────────────┐    ║
║        │  Nueva Tarea                           [×]  │    ║
║        ├────────────────────────────────────────────┤    ║
║        │                                            │    ║
║        │  Descripción de tu tarea                   │    ║
║        │  ┌────────────────────────────────────┐    │    ║
║        │  │ Completar proyecto React para...   │    │    │
║        │  │  (opaco 60%, no editable)          │    │    │
║        │  │                                    │    │    │
║        │  └────────────────────────────────────┘    │    ║
║        │  145/200 caracteres                        │    ║
║        │                                            │    ║
║        │  ⏳ Analizando tu tarea con IA...          │    │  ← Toast/msg info
║        │                                            │    ║
║        │  [Cancelar]  [⏳ Analizando...]            │    │  ← Botón loading
║        │             (deshabilitado)                │    ║
║        │                                            │    ║
║        └────────────────────────────────────────────┘    ║
║                                                           ║
═════════════════════════════════════════════════════════════
```

**Estado del modal:**
- TextArea: opacity 0.6, `cursor: not-allowed`
- Botón "Analizar": 
  - Texto desaparece
  - Spinner SVG aparece (circular, 16px, animación 0.8s)
  - Background oscurece (disabled look)
  - Disabled: true
- Mensaje: pequeño toast dentro del modal "⏳ Analizando tu tarea con IA..." (gris claro)

**Animación spinner:** (CSS keyframes)
```
@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}
```

---

## PANTALLA 5: MODAL - REVISIÓN ICE (PriorityModal)

```
═════════════════════════════════════════════════════════════
║  Nueva Tarea → PriorityModal (después análisis IA)        ║
║                                                           ║
║        ┌────────────────────────────────────────────┐    ║
║        │  Revisar Prioridad                     [×]  │    ║
║        ├────────────────────────────────────────────┤    ║
║        │                                            │    ║
║        │  Descripción:                              │    ║
║        │  "Completar proyecto React para curso"     │    ║  (readonly)
║        │                                            │    ║
║        │  ┌────────────────────────────────────┐    │    ║
║        │  │ Impacto alto porque es requisito   │    │    ║  ← Explanation
║        │  │ del curso. Factible con recursos   │    │    │     (italic, gris)
║        │  └────────────────────────────────────┘    │    ║
║        │                                            │    ║
║        ├────────────────────────────────────────────┤    ║
║        │                                            │    ║
║        │  IMPACT (Impacto)                          │    ║
║        │  [████████░░░░░░] 8 /10  [8] ← → [+]     │    │  Slider + input
║        │  "Cuánto impacto tiene completarla"        │    │  (microcopy)
║        │                                            │    ║
║        │  CONFIDENCE (Confianza)                    │    ║
║        │  [███████░░░░░░░] 7 /10  [7] ← → [+]      │    │
║        │  "Qué tan seguro de poder completarla"     │    ║
║        │                                            │    ║
║        │  EASE (Facilidad)                          │    ║
║        │  [████████░░░░░░] 6 /10  [6] ← → [+]      │    │
║        │  "Qué tan fácil es ejecutarla"             │    ║
║        │                                            │    ║
║        ├────────────────────────────────────────────┤    ║
║        │                                            │    ║
║        │  Score ICE: 48/100                         │    ║
║        │  ██████████████░░░░░░░░░░░░░░  48%         │    │  Progreso
║        │                                            │    ║
║        │  🔥 PRIORIDAD ALTA                         │    │  Label color-coded
║        │  (color verde si score 67-100)            │    ║
║        │                                            │    ║
║        ├────────────────────────────────────────────┤    ║
║        │                                            │    ║
║        │  [Cancelar]  [Analizar nuevo]  [Confirmar]│    ║
║        │             (opcional)     (azul, primario)   ║
║        │                                            │    ║
║        └────────────────────────────────────────────┘    ║
║                                                           ║
═════════════════════════════════════════════════════════════
```

**Estructura detallada de IceSlider:**

```
    IMPACT (Impacto)
    ─────────────────────────────────────
    Label + descripción:
      "IMPACT (Impacto)" (14px, bold, gris oscuro)
    
    Fila 1: Slider + número dinámico
      [████████░░░░░░] 8 /10
       ↑ RangeSlider (0-10 range, width 100%, height 6px)
       ↑ Thumb draggable (radio 8px, azul)
       ↑ Número a la derecha (14px, bold)
    
    Fila 2: Input numérico
      [8] ← → [+]
       ↑ Input number (width 40px, centered)
       ↑ Botones +/- (opcional, para acceso rápido)
    
    Fila 3: Microcopy
      "Cuánto impacto tiene completarla" (12px, gris, italic)
      (Escala opcional: "0-2: Ninguno | 3-5: Moderado | 6-8: Significativo | 9-10: Crítico")
```

**Score Display:**

```
Score ICE: 48/100
──────────────────────────────────────
Número + unidad:
  "Score ICE: 48/100" (28px, bold, color varía)
  
Barra de progreso:
  Total width: 100%
  Filled: 48% (color dinámico)
  ██████████████░░░░░░░░░░░░░░  48%
  
Badge label:
  🔥 PRIORIDAD ALTA (texto + emoji)
  Color según rango:
    0-33:  🔴 PRIORIDAD BAJA (rojo #EF4444)
    34-66: 🟠 PRIORIDAD MEDIA (naranja #F59E0B)
    67-100: 🟢 PRIORIDAD ALTA (verde #10B981)
```

**Botones:**
- Cancelar: gris, secundario, width 80px
- Analizar nuevo: outline/ghost style, opcional, width 120px
- Confirmar: azul/verde (primario), width 100px
- Flex: space-between o centered con gap

---

## PANTALLA 6: LISTA CON TOAST (Tarea añadida)

```
┌────────────────────────────────────────────────────────────┐
│  🎯 Gestor de Tareas ICE              (?)                 │  ← Navbar
├────────────────────────────────────────────────────────────┤
│                                                            │
│                  ┌─ ✓ Tarea añadida ─┐                  │  ← Toast (2s)
│                  │ (verde, verde texto)                  │     slide-in top
│                  └────────────────────┘                  │
│                                                            │
│  ┌──────────────────────────────────────────────────────┐ │
│  │ Completar proyecto React para curso   [SLIDE-IN]    │ │
│  │ I:8 C:7 E:6  [Esperando ▼]        Score: 48 🔥      │ │
│  │ [✏️] [●] [🗑️]                                          │ │
│  └──────────────────────────────────────────────────────┘ │
│                                                            │
│  ... (otras tareas)                                       │
│                                                            │
└────────────────────────────────────────────────────────────┘
```

**Toast:**
- Position: fixed, top 80px (debajo navbar), center horizontal
- Background: verde #10B981
- Text: blanco, 14px
- Padding: 12px 16px
- Border-radius: 4px
- Animation: slide-in from top (0.3s), auto-desaparece en 2s (fade-out 0.3s)

---

## PANTALLA 7: DROPDOWN - CAMBIAR ESTADO

```
┌────────────────────────────────────────────────────────────┐
│  🎯 Gestor de Tareas ICE                                  │
├────────────────────────────────────────────────────────────┤
│                                                            │
│  ┌──────────────────────────────────────────────────────┐ │
│  │ Completar proyecto React para curso                  │ │
│  │ I:8 C:7 E:6  ► ┌─────────────────┐  Score: 48       │ │
│  │ [✏️] [✓] [🗑️]  │ Esperando       │                   │ │
│  │             │ En curso     ← │  (dropdown abierto)
│  │             │ Hecha         │                        │ │
│  │             └─────────────────┘                      │ │
│  │                                                       │ │
│  └──────────────────────────────────────────────────────┘ │
│                                                            │
│  ... (otras tareas, dimmed by dropdown overlay)           │
│                                                            │
└────────────────────────────────────────────────────────────┘
```

**Dropdown details:**
- Posición: anchored a botón estado en TaskCard
- Ancho: 160px (min)
- Border: 1px solid #E5E5E5
- Background: blanco
- Box-shadow: 0 10px 15px rgba(0,0,0,0.1)
- z-index: 10 (arriba de tareas)

**Opción estructura:**
```
┌─────────────────────────┐
│ ●  Esperando     (gris) │  ← padding 12px, hover bg light
│ ●  En curso      (azul) │
│ ✓  Hecha         (verde)│
└─────────────────────────┘
```

- Icono pequeño (●/✓, 12px, colored acorde al estado)
- Texto: 14px, color acorde
- Hover: background #F3F4F6
- Click: cierra dropdown, actualiza badge en TaskCard

---

## PANTALLA 8: MODAL - CONFIRMACIÓN ELIMINAR

```
═════════════════════════════════════════════════════════════
║  User clickeó 🗑️ en TaskCard                              ║
║                                                           ║
║        ┌────────────────────────────────────────────┐    ║
║        │  Confirmar eliminación                 [×]  │    ║
║        ├────────────────────────────────────────────┤    ║
║        │                                            │    ║
║        │  ⚠️  ¿Eliminar esta tarea?                 │    │
║        │                                            │    ║
║        │  "Completar proyecto React para curso"     │    │
║        │                                            │    ║
║        │  Esta acción no se puede deshacer.         │    ║
║        │                                            │    ║
║        ├────────────────────────────────────────────┤    ║
║        │                                            │    ║
║        │         [Cancelar]  [Sí, eliminar]        │    ║
║        │                       (botón rojo)         │    ║
║        │                                            │    ║
║        └────────────────────────────────────────────┘    ║
║                                                           ║
║                                                           ║
═════════════════════════════════════════════════════════════
```

**Modal estructura:**
- Ancho: 90% o max 400px
- Padding: 20px
- Icon: ⚠️ (emoji, 32px) o icono SVG
- Título: "Confirmar eliminación" (18px, bold)
- Descripción: muestra tarea a eliminar (en gris, 14px)
- Aviso: "Esta acción no se puede deshacer" (rojo claro, 12px)
- Botones:
  - Cancelar: gris, secundario
  - Sí, eliminar: rojo #DC2626, primario, hover oscurece

---

## PANTALLA 9: EDITAR TAREA (Edit Modal)

```
═════════════════════════════════════════════════════════════
║  User hizo click ✏️ en TaskCard                            ║
║                                                           ║
║        ┌────────────────────────────────────────────┐    ║
║        │  Editar Tarea                          [×]  │    ║
║        ├────────────────────────────────────────────┤    ║
║        │                                            │    ║
║        │  Descripción (editable):                   │    ║
║        │  ┌────────────────────────────────────┐    │    ║
║        │  │ Completar proyecto React para curso│    │    ║
║        │  │                                    │    │    ║
║        │  └────────────────────────────────────┘    │    ║
║        │  120/200 caracteres                        │    ║
║        │                                            │    ║
║        │  ─── Valores ICE ───                       │    ║
║        │                                            │    ║
║        │  IMPACT: [████████] 8  [+] [-]             │    │
║        │  CONFIDENCE: [███████] 7  [+] [-]          │    │
║        │  EASE: [████████] 6  [+] [-]               │    ║
║        │                                            │    ║
║        │  Score ICE: 48/100  🔥                     │    ║
║        │                                            │    ║
║        ├────────────────────────────────────────────┤    ║
║        │  [Cancelar]  [Guardar cambios]             │    ║
║        │                                            │    ║
║        └────────────────────────────────────────────┘    ║
║                                                           ║
═════════════════════════════════════════════════════════════
```

**Variantes de edición:**
1. Si usuario edita descripción → mostrar botón "Re-analizar con IA"
2. Si usuario edita solo valores I/C/E → score recalcula en tiempo real
3. Al guardar: persistir en localStorage, reordenar lista, cerrar modal

---

## PANTALLA 10: ESTADO MOBILE (responsive)

```
Viewport: 320px - 640px

┌──────────────────────────────────────┐
│  🎯 Tareas          (?)              │  ← Navbar más compacto
├──────────────────────────────────────┤
│                                      │
│  ┌────────────────────────────────┐  │
│  │ Completar proyecto React...    │  │  ← TaskCard apilada
│  │ I:8 C:7 E:6  [Esp ▼] 48 🔥     │  │
│  │ [✏️] [●] [🗑️]                   │  │
│  └────────────────────────────────┘  │
│                                      │
│  ┌────────────────────────────────┐  │
│  │ Revisar email de marca...      │  │
│  │ I:3 C:9 E:9  [Cur ●] 24 🟠     │  │
│  │ [✏️] [●] [🗑️]                   │  │
│  └────────────────────────────────┘  │
│                                      │
│           ┌───────┐                  │
│           │  [+]  │  ← FloatingBtn
│           └───────┘
│
└──────────────────────────────────────┘
```

**Cambios para mobile:**
- Navbar: altura 50px, título más corto ("Tareas")
- TaskCard: padding 12px, desglose comprimido ("Esp" vs "Esperando")
- Modales: ancho 95%, height max 90vh (scrollable si necesario)
- FloatingButton: más grande (56x56px), más accesible

---

## NOTAS GENERALES DE ESTILOS

### Bordes y sombras
```css
/* Border subtle */
border: 1px solid #E5E5E5;

/* Sombra modal */
box-shadow: 0 20px 25px rgba(0, 0, 0, 0.1);

/* Sombra hover card */
box-shadow: 0 4px 6px rgba(0, 0, 0, 0.05);
```

### Colores de fondo
```css
Primary: #FFFFFF (blanco)
Secondary: #F9F9F9 (gris muy claro)
Disabled: #F3F4F6 (gris claro)
Text Primary: #1F1F1F (gris oscuro)
Text Secondary: #666666 (gris medio)
Border: #E5E5E5 (gris borde)
```

### Transiciones
```css
/* Smooth default */
transition: all 0.2s ease;

/* Modal appearing */
animation: fadeIn 0.3s ease-out;

/* Slide-in */
animation: slideInFromTop 0.3s ease-out;

/* Spinner */
animation: spin 0.8s linear infinite;
```

### responsive breakpoints
```
Mobile: <640px
Tablet: 640px - 1024px
Desktop: >1024px
```

---

## Flujo de transiciones entre pantallas

```
PANTALLA 1 (Empty)
    ↓ [click Nueva Tarea]
PANTALLA 3 (FormModal)
    ↓ [ingresa descripción + click Analizar]
PANTALLA 4 (Loading - 2-5s)
    ↓ [respuesta IA]
PANTALLA 5 (PriorityModal)
    ↓ [ajusta valores, click Confirmar]
PANTALLA 6 (Lista + Toast)
    ↓ ... lista persiste
PANTALLA 2 (Con tareas)
    ↓ [click ✏️ en tarea]
PANTALLA 9 (EditModal)
    ↓ [edita y guarda]
PANTALLA 2 (actualiza)
    ↓ [click dropdown estado O click 🗑️]
PANTALLA 7 (Dropdown) ← lateral
ó
PANTALLA 8 (ConfirmDelete)
    ↓ [select opción O click eliminar]
PANTALLA 2 (lista reajustada)
```

---

**Fin de wireframes ASCII**

*Estos wireframes son la guía visual para desarrollar los componentes React.*
