# Design

## Context

Las apps Vue (`turnoclase` del alumno y `turnoclaseprofesor`) hoy dibujan el círculo a tamaño completo:
`min(ancho, alto) × 0.70`, centro en `(ancho/2 + 8, alto/2 - 12)`, botones a los bordes. Las dos apps
comparten el patrón pero tienen sus propios views. iOS/macOS y Android ya implementan el modo dividido
(paneles 50/50, círculo en la mitad derecha, divisor centrado en la bisagra) y, en la pantalla de turno,
el cambio rápido de aula desde el histórico (`cambiarDeAula`).

Ver proposal.md - Why. Las dos apps Vue viven en `vue/` y se despliegan en GitHub Pages (hash router).

## Goals / Non-Goals

**Goals:**
- Modo dividido en ambas apps Vue cuando la proporción de la pantalla es horizontal (`ancho >= alto`).
- Panel histórico a la izquierda en el alumno (pantalla inicial y turno) y panel de cola a la izquierda en el profesor.
- `cambiarDeAula` equivalente para el alumno (pantalla de turno), con la misma semántica que iOS/Android.
- Reutilización del contenido del panel con el offcanvas/sheet actual de pantalla completa.

**Non-Goals:**
- No cambiar el comportamiento de pantalla completa (vertical) en ninguna de las dos apps.
- No tocar las apps de iOS y Android (ya tienen el comportamiento).
- No tocar el backend ni las specs de datos.
- No añadir animaciones, transiciones ni componentes 3D (ni Liquid Glass).

## Decisions

- **Detección por proporción del contenedor en JS** (`ancho >= alto`): la app ya derivaba el tamaño del círculo con `ResizeObserver`; añadir un `modoDividido` derivado de esa misma medición evita duplicar la lógica entre CSS y JS. Alternativa considerada: `@media (min-aspect-ratio: 1/1)` — se descarta porque el círculo y los paneles se posicionan con coordenadas absolutas calculadas en JS.
- **Paneles 50/50** (`pane = mitad`): el pane del círculo es exactamente la mitad derecha; el panel izquierdo cruza todo el alto; divisor de 1px centrado en la bisagra. Misma geometría que iOS/Android, sin la heurística `>= 600dp` de Android (diseño igual a macOS, tal como pidió el usuario).
- **Geometría del círculo en el pane**: el tamaño y el offset siguen el algoritmo actual de Vue (`0.70 × min(pane)`, desplazamiento `(8, -12)`) aplicada al pane. La estética de pantalla completa no cambia; en modo dividido el círculo se posiciona idéntico a la pantalla completa, solo con el origen del pane. Alternativa considerada: replicar los offsets de iOS (`(8,-30)` vertical / `(8,-20)` horizontal) — se deja como Open Question (cosmético, sin efecto en specs ni en la task breakdown).
- **`cambiarDeAula` en la store del alumno** (`vue/turnoclase/src/stores/conexion.ts`): replicar la semántica de iOS/Android — `desconectarListeners()`, borrado de la posición del aula actual (best-effort, sin navegar), reset de estado interno (`pedirTurno = true`, `atendido = false`, `encolando = false`, `ultimaPeticion = null`, `errorRed = false`, `estadoTurno = enCola(0)`), persistencia del código nuevo en `localStorage`, `reiniciarCronometro()`, `iniciarCarga()` y luego `signInAnonymously` → `actualizarAlumno` → `encolarAlumno(nuevo)`. Nueva función auxiliar `eliminarPosicionActual()` (sin `router.push`), porque `abandonarCola()` navega a `/` y no sirve.
- **Panel histórico del alumno reutilizable**: extraer un componente compartido de contenido (cabecera + botón Editar/Hecho + lista + edición de etiqueta + eliminar) usado tanto en el panel dividido como en el offcanvas actual (`HistoricoView`). El offcanvas no cambia visualmente.
- **Panel de cola del profesor reutilizable**: componente nuevo (cabecera "Cola de espera" + botón Editar/Hecho + divisor) que envuelve el contenido actual del `ListaColaAlumnos` (código aula + fecha + lista + vaciar). El offcanvas del profesor también lo reutiliza.
- **En modo dividido los botones históricos/cola quedan inertes** (como en iOS): el botón de funnel (alumno, pantalla inicial) se oculta y el botón de cola (profesor) se mantiene visible pero sin efecto; el `ListaColaAlumnos`/historial solo se muestran en el panel izquierdo.
- **La pantalla de turno del alumno en modo dividido**: al seleccionar un aula del panel, llama a `cambiarDeAula` (no solo llena el código). En la pantalla inicial, seleccionar un aula solo rellena el código (como hoy).

## Risks / Trade-offs

- [Riesgo] Cambiar de aula desde el turno deja la sesión de otras aulas inconsistente → Mitigacion: mismo flujo que iOS/Android (reset de estado + borrar posición + reconectar); verificación manual en ambos modos.
- [Riesgo] Refactorizar el contenido del panel rompe el offcanvas de pantalla completa → Mitigacion: el contenido se extrae sin cambiar la estructura del offcanvas; verificación manual en vertical.
- [Riesgo] El teclado o el foco pueden recalcular tamaño al rotar la pantalla → Mitigacion: `ResizeObserver` ya se ocupa del resize; el modo dividido es reactivo al contenedor.
- [Riesgo] Botón cola/funnel inerte en modo dividido confunde al usuario → Mitigacion: mismo comportamiento que iOS (oculto/no-op); el panel ya muestra el contenido al lado.

## Migration Plan

1. Alumno: layout dividido (composable `useLayoutCirculo` común en las dos views) + panel histórico + `cambiarDeAula`.
2. Profesor: layout dividido + panel de cola reutilizable.
3. Verificación manual en ambos modos (vertical/horizontal), type-check y build de cada app, commits.

Rollback: revert de los commits en `vue/`; no hay cambios de datos ni de backend.

## Open Questions

- Offset óptico en modo dividido: mantener `(8, -12)` (estética Vue actual) o replicar los offsets de iOS/Android por proporción del pane. Es cosmético; se puede iterar después sin cambiar la spec.
