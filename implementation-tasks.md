# Plan de Implementación en 8 Tareas

Basado en la propuesta de arquitectura (`propuesta-arquitectura-react.md`) y los entregables de la carpeta `design/`, a continuación se desglosa la implementación de la aplicación en ocho tareas que pueden automatizarse posteriormente.

## Tarea 1: Configuración del proyecto
- Inicializar repositorio con Vite + React + TypeScript
- Instalar dependencias: TailwindCSS, librerías de desarrollo (ESLint, Prettier, etc.)
- Configurar `tailwind.config.js` y CSS global en `styles/index.css`
- Añadir estructuras básicas de carpetas según arquitectura

## Tarea 2: Definición de tipos TypeScript
- Crear `src/types/task.d.ts`, `modal.d.ts`, `gemini.d.ts`
- Definir interfaces: `Task`, `IceValues`, estados (`TaskState`), `GeminiResponse`
- Exportar desde `src/types/index.ts` para uso global

## Tarea 3: Servicios y utilidades
- Implementar `src/services/geminiApi.ts` con funciones `analyzeTask(desc)`
- Crear `src/services/storage.ts` para wrappers de localStorage
- Añadir utilitarios en `src/utils/ice.ts` (cálculo de puntaje) y `validation.ts`

## Tarea 4: Hooks personalizados
- Desarrollar `src/hooks/useLocalStorage.ts` genérico
- Crear `src/hooks/useTasks.ts` con estado, acciones CRUD y persistencia
- Implementar `src/hooks/useModal.ts` para abrir/cerrar modales

## Tarea 5: Contextos y estado global
- Implementar `src/context/TaskContext.tsx` usando `useReducer`
- Añadir opcional `ModalContext.tsx` si necesario
- Proveer contextos en `App.tsx` y escribir lógica de carga/inicialización

## Tarea 6: Componentes base y de layout
- Crear en `components/common/` Button, Input, Modal, Toast, Spinner
- Construir en `components/layout/` Navbar, FloatingButton, PageContainer
- Asegurar estilos Tailwind y props de variantes

## Tarea 7: Componentes de dominio y modales
- Implementar `components/tasks/TaskList.tsx`, `TaskCard.tsx`, `EmptyState.tsx`, `StateDropdown.tsx`
- Desarrollar `components/modals/TaskFormModal.tsx`, `PriorityModal.tsx`, `EditTaskModal.tsx`, `DeleteConfirmModal.tsx`
- Integrar interactividad básica (estado, eventos)

## Tarea 8: Conexión y flujos finales
- Construir `App.tsx` con navegación condicional (Empty vs List)
- Integrar modales usando context/hooks
- Añadir notificaciones (Toast) y manejo de errores
- Probar flujo completo: crear, analizar, ajustar, guardar, editar, eliminar
- Añadir pruebas unitarias básicas para hooks y utils

---

Esta división en ocho tareas cubre todo el ciclo de desarrollo de la aplicación, desde la configuración inicial hasta el flujo final de usuario. Cada tarea puede convertirse en un generador automatizado para scaffolding de código en el futuro.