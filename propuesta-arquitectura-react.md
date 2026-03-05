# Propuesta de Arquitectura para el Gestor de Tareas ICE (React + TypeScript)

**Fecha:** 5 de Marzo de 2026  
**Autor:** Programador React Senior  
**Proyecto:** Gestor de Tareas Inteligente con modelo ICE (MVP)

---

## Resumen Ejecutivo

Esta propuesta define la arquitectura técnica para el Gestor de Tareas ICE, un proyecto React con TypeScript que integra Gemini AI para priorización automática. La arquitectura se basa en:

- **Especificación completa** del MVP (sin backend, localStorage, 100% cliente)
- **Diagramas de flujo** (proceso de creación, navegación, mapa de pantallas)
- **Wireframes interactivos** de alta fidelidad
- **Principios React modernos**: separación de responsabilidades, hooks personalizados, Context API

El enfoque es minimalista y escalable: componentes modulares, estado simple sin librerías externas, y estructura clara para un proyecto de curso.

---

## 1. Estructura de Carpetas


La estructura propuesta sigue buenas prácticas modernas de React + TypeScript, optimizada para claridad, escalabilidad y mantenibilidad. Se organiza por dominio y funcionalidad, y facilita la reutilización y el testing.

```
src/
├── components/           # Componentes UI reutilizables y de dominio
│   ├── common/           # Elementos atómicos y genéricos (Button, Modal, Toast, Spinner, Input)
│   ├── layout/           # Estructura visual (Navbar, FloatingButton, PageContainer)
│   ├── tasks/            # TaskCard, TaskList, EmptyState, StateDropdown
│   └── modals/           # TaskFormModal, PriorityModal, EditTaskModal, DeleteConfirmModal
├── context/              # Contextos globales
│   ├── TaskContext.tsx
│   └── ModalContext.tsx  # Opcional, solo si hay lógica compleja de modales
├── hooks/                # Custom hooks
│   ├── useTasks.ts
│   ├── useModal.ts
│   └── useLocalStorage.ts
├── services/             # Lógica de negocio y APIs
│   ├── geminiApi.ts      # Cliente Gemini (nombre explícito)
│   └── storage.ts
├── types/                # Tipos y contratos TS
│   ├── task.d.ts         # Task, IceValues, TaskState, etc.
│   ├── modal.d.ts
│   └── gemini.d.ts
├── utils/                # Funciones auxiliares puras
│   ├── ice.ts
│   └── validation.ts
├── styles/               # Tailwind config, estilos globales opcionales
│   └── index.css
├── App.tsx
├── main.tsx
└── index.html
```

### Cambios y mejoras:
- **layout/**: Añadido para separar componentes estructurales (Navbar, FloatingButton, PageContainer) de los de dominio.
- **types/**: Usa archivos `.d.ts` para contratos claros y autocompletado.
- **services/geminiApi.ts**: Nombre explícito para el cliente Gemini.
- **styles/**: Carpeta para Tailwind y estilos globales, mejor que tener solo index.css suelto.
- **index.html**: Siempre presente en proyectos Vite/CRA.

---

---

## 2. División en Componentes


La aplicación se divide en componentes modulares, organizados por atomicidad y dominio. Cada componente tiene una responsabilidad única (SRP) y se agrupa para facilitar el mantenimiento y la escalabilidad.

### components/common/
- **Button.tsx**: Botón reutilizable con variantes (primary, secondary, danger)
- **Input.tsx**: Input genérico
- **Modal.tsx**: Base para todos los modales (backdrop, animaciones, close button)
- **Toast.tsx**: Notificaciones temporales (éxito, error)
- **Spinner.tsx**: Indicador de carga

### components/layout/
- **Navbar.tsx**: Barra superior fija con título, contador de tareas y botón de info
- **FloatingButton.tsx**: Botón flotante para crear tarea
- **PageContainer.tsx**: Wrapper para layout principal

### components/tasks/
- **TaskList.tsx**: Contenedor que mapea `TaskCard` sobre la lista de tareas
- **TaskCard.tsx**: Representa una tarea individual (título, descripción, ICE, estado, score, acciones)
- **EmptyState.tsx**: Vista cuando no hay tareas
- **StateDropdown.tsx**: Dropdown para cambiar estado de tarea

### components/modals/
- **TaskFormModal.tsx**: Modal para crear tarea (textarea, contador, validación, botón IA)
- **PriorityModal.tsx**: Modal para revisar ICE (sliders, explicación IA, score, barra progreso)
- **EditTaskModal.tsx**: Modal para editar tarea existente
- **DeleteConfirmModal.tsx**: Modal de confirmación (Sí/No)

**Ventajas:**
- Facilita el testing y la reutilización
- Permite escalar a más vistas o features sin mezclar dominios

**Flujo de componentes:**
- `App` → `Navbar` + (`EmptyState` | `TaskList`)
- `TaskList` → `TaskCard[]`
- `TaskCard` → `StateDropdown`
- Cualquier vista → Modal (via Context) → `TaskFormModal` | `PriorityModal` | etc.
- Modales → `Toast` (onSuccess/Error)

---

---

## 3. Gestión del Estado (sin Librerías Externas)


Se recomienda usar React nativo (`useState`, `useReducer`, `useContext`, `useEffect`). El estado se divide en global (tareas) y local (modales, formularios).

### Estado Global (TaskContext)
- `TaskContext` envuelve `App` y proporciona el estado de tareas a todos los componentes.
- Estado principal:
  - `tasks: Task[]` — Lista de tareas ordenadas por ICE score descendente
  - `loading: boolean` — Para llamadas a Gemini
  - `error: string | null` — Mensajes de error
- Acciones: Usar `useReducer` para manejar CRUD y side effects:
  - `ADD_TASK`, `UPDATE_TASK`, `DELETE_TASK`, `SET_LOADING`, `SET_ERROR`
- Persistencia: `useEffect` en el Context para guardar/cargar de localStorage automáticamente

### Estado Local (useState en componentes)
- Modales: Cada modal usa `useState` para su estado interno (sliders, texto, etc.)
- Formularios: Validación en tiempo real con `useState` para errores locales
- Dropdowns: `useState` para estado abierto/cerrado

### Hooks personalizados
- `useTasks`: Encapsula lógica de tareas (CRUD, validaciones, persistencia)
- `useModal`: Encapsula lógica de apertura/cierre de modales
- `useLocalStorage`: Persistencia genérica

### Flujo de estado
- Usuario interactúa → Componente dispara acción → `useTasks` actualiza estado → Context re-renderiza → UI refleja cambios
- Para modales: `ModalContext` opcional para estado de "modal abierto" (tipo, datos), evitando prop drilling

Esta gestión es simple, escalable para MVP, y evita complejidad innecesaria. El estado se sincroniza con localStorage en cada cambio, y las llamadas a Gemini se manejan con promesas en `useEffect`.

---

---


## 4. Extras recomendados

- **Testing**: Añadir carpeta `__tests__/` o `tests/` a nivel raíz para pruebas unitarias de hooks y utils.
- **Documentación**: README.md y comentarios JSDoc en hooks y servicios.
- **Accesibilidad**: Usar roles ARIA y focus management en modales y formularios.
- **Internacionalización**: Si el proyecto crece, considerar carpeta `i18n/` para textos.

---

## 5. Resumen de mejoras

- Separación clara entre componentes atómicos, de layout y de dominio.
- Tipos TypeScript organizados y explícitos.
- Servicios y hooks con nombres semánticos.
- Estructura preparada para testing y escalabilidad.
- Mejor mantenibilidad y onboarding para nuevos desarrolladores.