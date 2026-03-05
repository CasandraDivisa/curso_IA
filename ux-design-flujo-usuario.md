# Diseño UX/UI: Gestor de Tareas Inteligente (MVP)
## Flujo de usuario y jerarquía de componentes

**Versión:** 1.0  
**Fecha:** 5 de Marzo de 2026  
**Rol perspectiva:** UX Designer especializado en React

---

## Contexto del usuario objetivo

- **Público:** principiantes en React, sin experiencia previa en priorización
- **Objetivo principal:** crear tareas, obtener priorización automática ICE y ver lista ordenada
- **Contexto de uso:** navegador local, sesión corta (5-15 min), sin presión de rendimiento extremo
- **Restricción mental:** no quieren ui compleja, quieren entender el flujo rápido

---

## Flujo principal: Desde entrada a confirmación de tarea con ICE

### **Paso 1: Bienvenida (Carga inicial - <2s)**

**Pantalla:** `AppShell` (estructura general con navbar fijo)

**Visual esperado:**
- Navbar minimalista en la parte superior
  - Logo/título "Gestor de Tareas ICE" (izquierda)
  - Instrucción breve: "Añade una tarea para comenzar" (centro, gris claro)
  - (opcional) Icono info (derecha)
- Área principal: lista vacía con estado amigable
  - Icono grande SVG (reloj, checkbox, estrella)
  - Texto: "No hay tareas aún. ¡Crea una!" (color gris oscuro, fuente clara)
  - **CTA principal:** botón "→ Nueva Tarea" (azul, prominente)

**Componentes involucrados:**
- `Navbar` (fijo en `position: fixed`, z-index alto)
- `EmptyState` (condicional si `tareas.length === 0`)
- `FloatingButton` (botón "+" o "Nueva Tarea" en esquina inferior derecha)

**Interacción esperada:** usuario lee instrucción, hace click en "Nueva Tarea"

---

### **Paso 2: Formulario de creación (Modal inicial)**

**Trigger:** usuario hace click en "Nueva Tarea"

**Comportamiento:** modal overlay aparece con animación suave (fade-in 0.3s)
- Fondo oscurece 40% (semitransparente, permite ver lista detrás)
- Modal desliza desde arriba o centrado

**Contenido del modal:**
```
┌─────────────────────────────────────┐
│  Nueva Tarea                    [×]  │  ← Título + botón cerrar
├─────────────────────────────────────┤
│                                     │
│  Descripción de tu tarea            │  ← Label
│  [________________ 0/200] [info]    │  ← TextArea + contador
│   Ej: Completar proyecto React...  │  ← Placeholder
│                                     │
│  [Cancelar]   [Analizar con IA] →  │  ← Botones (secundario | primario)
│                                     │
└─────────────────────────────────────┘
```

**Campos:**
- **Input:** `<textarea>` con max 200 caracteres
  - Placeholder educativo con ejemplos
  - Contador dinámico: `145/200` (color gris)
  - Si >200: contador rojo, botón "Analizar" deshabilitado
  - Validación en tiempo real, sin delay
  
- **Acciones posibles:**
  - Escribir descripción → contador actualiza
  - Click "Cancelar" → modal cierra (fade-out), vuelve a lista
  - Click "Analizar con IA" (si descripción válida) → transición a loading state

**Componentes:**
- `TaskFormModal` (wrapper del modal)
- `TextAreaWithCounter` (custom input)
- `AIAnalyzeButton` (estado: normal, loading, error)

---

### **Paso 3: Análisis IA (Loading state - 2-5s)**

**Transición visual:**
- Botón "Analizar" cambia a estado `loading`
  - Texto desaparece, spinner SVG aparece
  - Botón se oscurece (disabled look)
  - Cursor cambia a wait/hourglass
- Textarea se deshabilita (opacity 0.6, no se puede escribir)
- Mensaje informativo (opcional): toast pequeño abajo "⏳ Analizando tu tarea con IA..."

**Behavior del cliente:**
1. Descripttion se prepara (trimmed, max 200 chars)
2. Llamada fetch a Gemini API
3. Timeout: si >10s sin respuesta, muestra error y permite reintentar
4. Error handling: si API falla, muestra toast rojo y fallback automático

**Casos posibles:**
- ✅ **Éxito:** respuesta con I/C/E válidos → avanza a Paso 4
- ❌ **Timeout:** no responde → toast: "Tomó demasiado tiempo. Reintenta" + botón "Reintentar"
- ❌ **Error de API:** falla llamada → toast rojo: "Error en la API" + "Usar valores por defecto (I:5 C:5 E:5)"

**Componentes:**
- `LoadingSpinner` (animación suave, no agresiva, duración 0.8s por ciclo)
- `ToastMessage` (temporal, auto-desaparece en 3s si es info)

---

### **Paso 4: Revisión y ajuste de ICE (Decision point)**

**Transición:** modal expande o reemplaza contenido (fade-out loading, fade-in results)

**Estructura visual del modal:**

```
┌──────────────────────────────────────────┐
│  Revisar Prioridad                  [×]  │
├──────────────────────────────────────────┤
│                                          │
│  Descripción:                            │  ← Resumen (readonly)
│  "Completar proyecto React para curso"   │
│                                          │
├──────────────────────────────────────────┤
│                                          │
│  IMPACT (Impacto)                        │  ← Label
│  [████████ 8 /10]  ← → [input: 8]       │  ← Slider + numérico
│  Cuánto impacto tiene completarla       │  ← Microcopy (gris, 12px)
│                                          │
│  CONFIDENCE (Confianza)                  │
│  [███████ 7 /10]  ← → [input: 7]        │
│  Qué tan seguro de completarla          │
│                                          │
│  EASE (Facilidad)                        │
│  [████████ 6 /10]  ← → [input: 6]       │
│  Qué tan fácil es ejecutarla            │
│                                          │
├──────────────────────────────────────────┤
│                                          │
│  Score ICE: 48/100  🔥 PRIORIDAD ALTA   │  ← Prominente, color coded
│  ████████████░░░░░░░ 48%                │  ← Barra visual
│                                          │
├──────────────────────────────────────────┤
│  [Cancelar] [Analizar nuevo] [Confirmar]│  ← Botones
│                                          │
└──────────────────────────────────────────┘
```

**Componentes detallados:**

1. **ResumenTarea**
   - Descripción en readonly (puede truncarse si muy larga)
   - Color gris oscuro, fuente pequeña

2. **IceSliderGroup** (3 sliders idénticos en estructura)
   - Label + valor: "IMPACT (Impacto)"
   - Slider visual: barra con progreso, thumb draggable
   - Input numérico: permite escribir 0-10, valida en tiempo real
   - Microcopy: pequeña explicación bajo el slider (educativo)
   - Cambio en tiempo real: score recalcula al mover slider

3. **ScoreDisplay**
   - Número grande: "48/100" (fuente 28px, bold)
   - Barra de progreso visual (ancho completo)
   - Badge color coded:
     - Rojo `#EF4444`: score 0-33 (prioridad baja)
     - Naranja `#F59E0B`: score 34-66 (prioridad media)
     - Verde `#10B981`: score 67-100 (prioridad alta)
   - Emoji o icono acorde al nivel

4. **AccionesBotones**
   - "Cancelar" (secundario, gris): vuelve a lista sin guardar
   - "Analizar de nuevo" (terciario, outline): re-llama API con mismo texto
   - "Confirmar" (primario, azul/verde): guarda la tarea

**Interactividad:**
- Mover slider → score recalcula instant (visible en badge)
- Cambiar número en input → score actualiza
- Hover en microcopy → tooltip con escala (0-2: muy bajo, etc.)
- Color badge actualiza dinámicamente con score

---

### **Paso 5: Confirmación y adición a lista**

**Transición:**
1. Usuario hace click "Confirmar"
2. Botón se deshabilita (spinner breve)
3. Modal se cierra (fade-out 0.3s)
4. Nueva tarea aparece en lista con animación (slide-in desde arriba, 0.5s)
5. Toast temporal: "✓ Tarea añadida" (verde, desaparece en 2s)

**Visual de TaskCard en lista:**

```
┌──────────────────────────────────────────────────┐
│ Completar proyecto React para curso              │  ← Descripción (1-2 líneas)
│ I:8 C:7 E:6    [Esperando ▼]    Score: 48 🔥   │  ← Desglose ICE + estado + score
│ [✏️] [●→→] [🗑️]                                  │  ← Acciones (editar, estado, eliminar)
└──────────────────────────────────────────────────┘
```

**Componentes:**

1. **TaskCard**
   - Contenedor con border subtle, padding 12-16px
   - Grid o flex layout para organizar elementos
   - Hover: fondo ligeramente más claro (feedback visual)

2. **TaskHeader**
   - Descripción (truncada a ~2 líneas, ellipsis si larga)
   - Font: 16px, weight 500

3. **TaskBody**
   - Row con: desglose ICE, badge estado, score badge
   - Desglose ICE: "I:8 C:7 E:6" (gris claro, pequeño)
   - Badge estado: "Esperando" con color (gris) | "En curso" (azul) | "Hecha" (verde)
   - Score badge: número grande + color acorde

4. **TaskActions**
   - 3 botones pequeños (icono + hover tooltip):
     - ✏️ Editar (abre modal similar a Paso 4)
     - ●→→ Cambiar estado (dropdown: esperando / en curso / hecha)
     - 🗑️ Eliminar (confirmación)

**Ordenamiento en lista:**
- Las tareas aparecen ordendas por score ICE descendente
- Si hay 5+ tareas, primera la alta prioridad

---

## Jerarquía de componentes (árbol estructural)

```
App
├── Navbar
│   ├── Logo/Título
│   ├── Instrucción breve
│   └── (opcional) Info icono
│
├── MainContainer
│   ├── EmptyState (condicional: si tareas.length === 0)
│   │   ├── Icono SVG
│   │   ├── Texto: "No hay tareas aún"
│   │   └── CTA "Nueva Tarea"
│   │
│   └── TaskList (condicional: si tareas.length > 0)
│       ├── TaskCard (map: para cada tarea, ordenadas por score desc)
│       │   ├── TaskHeader
│       │   │   └── descripcción truncada
│       │   ├── TaskFooter
│       │   │   ├── IceBreakdown (I:8 C:7 E:6)
│       │   │   ├── EstadoBadge
│       │   │   └── ScoreBadge (prominente)
│       │   └── TaskActions
│       │       ├── BtnEditar (icono)
│       │       ├── BtnEstado (dropdown)
│       │       └── BtnEliminar (icono, con confirmación)
│       │
│       └── FloatingButton ("Nueva Tarea" o "+")
│
├── TaskFormModal (condicional: si showForm === true)
│   ├── ModalOverlay (semitransparente)
│   └── ModalContent
│       ├── Título: "Nueva Tarea"
│       ├── TextAreaWithCounter
│       │   ├── Label: "Descripción de tu tarea"
│       │   ├── TextArea (≤200 chars)
│       │   └── CharCounter ("145/200")
│       ├── ButtonGroup
│       │   ├── BtnCancel (gris)
│       │   └── BtnAnalyze (azul, primario)
│       └── LoadingState (condicional)
│           ├── Spinner
│           └── Mensaje: "Analizando..."
│
├── PriorityModal (condicional: si showPriority === true)
│   ├── ModalOverlay
│   └── ModalContent
│       ├── Título: "Revisar Prioridad"
│       ├── ResumenTarea (descripción readonly)
│       ├── IceReviewerSection
│       │   ├── IceSlider (Impact)
│       │   │   ├── Label + ícono
│       │   │   ├── RangeSlider (0-10) + input numérico
│       │   │   └── Microcopy educativa
│       │   ├── IceSlider (Confidence)
│       │   │   └── ... idéntico
│       │   └── IceSlider (Ease)
│       │       └── ... idéntico
│       ├── ScoreDisplay
│       │   ├── Número destacado (48/100)
│       │   ├── Barra de progreso
│       │   └── Label color-coded (BAJA/MEDIA/ALTA)
│       └── ActionButtons
│           ├── Cancel
│           ├── AnalyzeAgain (opcional)
│           └── Confirm (primario)
│
├── EditTaskModal (condicional: si showEdit === true)
│   └── [Similar a PriorityModal, pero editable descripción]
│
├── ConfirmDeleteModal (condicional: si showDelete === true)
│   ├── Mensaje: "¿Eliminar esta tarea?"
│   └── Botones: Cancel | Delete (rojo)
│
├── ChangeStateDropdown (condicional: si showStateMenu === true)
│   ├── Opción: "Esperando"
│   ├── Opción: "En curso"
│   └── Opción: "Hecha"
│
└── Toast (condicional: si showToast === true)
    └── Mensaje dinámico (success/error/info)
```

---

## Decisiones de diseño UX clave

### 1. Modal overlay vs. in-line form
**Decisión:** Modal overlay para crear/editar tareas  
**Justificación:**
- Usuario se enfoca en la descripción sin distracciones visuales
- El patrón modal es estándar en React (fácil de entender)
- Al cerrar, sensación de "tarea añadida" es clara

### 2. Sliders vs. inputs numéricos solo
**Decisión:** Sliders principales + inputs numéricos secundarios  
**Justificación:**
- Principiantes entienden mejor sliders (feedback visual inmediato)
- Inputs para control fino (escribir exactamente 7, no 7.5)
- Ambos actualizan score en tiempo real

### 3. Confirmación de ICE obligatoria
**Decisión:** PriorityModal es mandatoria después de "Analizar" (no bypass)  
**Justificación:**
- Usuario revisa análisis IA antes de guardar
- Builds confianza, educativo (aprende sobre ICE)
- Oportunidad para ajustar valores

### 4. Sin filtros ni búsqueda en MVP
**Decisión:** Lista simple, ordenada por score descendente  
**Justificación:**
- Simplicidad para principiantes
- Si hay >50 tareas, se recomienda agregar búsqueda (post-MVP)
- Focus en core: crear y priorizar

### 5. Estados de tarea (esperando/en curso/hecha)
**Decisión:** Dropdown/select discreto en TaskCard  
**Justificación:**
- Es funcionalidad secundaria (no distrae del flujo principal)
- Cambio rápido, no requiere modal
- Visual: icono con color acorde al estado

### 6. Score visual color-coded
**Decisión:** Colores progresivos (rojo → naranja → verde, 0-100)  
**Justificación:**
- Aprendizaje visual rápido
- User entiende prioridad sin leer números
- Escalable: fácil agregar más información después

---

## Paleta visual sugerida

**Colores:**
- Primario (acciones): `#0066CC` azul claro
- Fondo modal: `#FFFFFF` blanco
- Border: `#E5E5E5` gris muy claro
- Texto principal: `#1F1F1F` gris oscuro
- Texto secundario: `#666666` gris medium
- Score bajo (0-33): `#EF4444` rojo
- Score medio (34-66): `#F59E0B` naranja
- Score alto (67-100): `#10B981` verde
- Estado "Esperando": `#9CA3AF` gris
- Estado "En curso": `#3B82F6` azul
- Estado "Hecha": `#10B981` verde
- Error: `#DC2626` rojo oscuro

**Tipografía:**
- Navbar: 18px, weight 600, sans-serif
- Modal títulos: 20px, weight 600
- Labels: 14px, weight 500
- Body: 16px, weight 400
- Microcopy: 12px, weight 400, color gris

**Espaciado:**
- Container padding: 24px
- Modal padding: 20px
- Card padding: 16px
- Gap entre elementos: 12-16px

---

## Transiciones y micro-interacciones

| Acción | Feedback | Duración |
|--------|----------|----------|
| Click "Nueva Tarea" | Modal desliza desde arriba + overlay fade | 0.3s |
| Escribir descripción | Contador actualiza, borde focus tenue | instant |
| Exceder 200 caracteres | Contador rojo, botón "Analizar" deshabilitado | instant |
| Click "Analizar" | Spinner en botón, textarea opaco | 2-5s |
| Completar análisis IA | Modal transiciona a PriorityModal |  0.3s |
| Mover slider ICE | Score badge y color actualizan | 100ms |
| Click "Confirmar" | Modal cierra, tarea aparece en lista | 0.5s total |
| Nueva tarea en lista | Slide-in desde arriba + toast "✓ Añadida" | 0.5s + toast 2s |
| Cambiar estado en dropdown | Icono color y badge actualizan | 0.2s |
| Eliminar tarea | Fade-out + slide-left, lista reajusta | 0.3s |

---

## Flujos alternativos y edge cases

### Caso: Error en API Gemini
1. Usuario ingresa descripción, click "Analizar"
2. Timeout o error (ej. rate limit excedido)
3. Toast rojo: "⚠️ No se pudo analizar. Usa valores por defecto (I:5 C:5 E:5)"
4. Modal transiciona mostrando valores `{5, 5, 5}`
5. Usuario puede ajustar manualmente

### Caso: Usuario edita descripción después de ICE
1. En PriorityModal, usuario hace click "Analizar de nuevo"
2. Se abre textarea editable con descripción actual
3. Usuario modifica texto
4. Click "Re-analizar"
5. Nueva llamada API, PriorityModal se actualiza

### Caso: Cambiar estado a "Hecha"
1. Usuario hace click ícono estado en TaskCard
2. Dropdown aparece (pequeño, 3 opciones)
3. Click "Hecha"
4. Badge cambia a verde checkmark, ícono estado actualiza
5. Tarea puede moverse a final de lista (opcional)

### Caso: Eliminar tarea
1. Usuario hace click 🗑️ en TaskCard
2. Confirmación modal: "¿Eliminar esta tarea? No se puede deshacer"
3. Botones: Cancelar | Sí, eliminar (rojo)
4. Si confirma: tarea fade-out + slide-left (0.3s)
5. Toast: "✓ Tarea eliminada" (opcionalmente con "Deshacer")

---

## Recomendaciones de implementación

1. **Estado global:** usar Context API para `tareas`, `showForm`, `showPriority`, `errorMsg`, `loading`
2. **Persistencia:** `localStorage` al crear/editar/eliminar tarea
3. **Validaciones cliente:** max 200 caracteres, valores I/C/E 0-10, antes de enviar a API
4. **Estilos:** TailwindCSS + componentes custom para modales (no dependencias pesadas)
5. **Accesibilidad:** focus visible, labels con `htmlFor`, ARIA si es necesario

---

**Fin de documento UX Design**

*Próxima fase: implementación de componentes React con este flujo y jerarquía.*
