# Tasks

## 1. Modo dividido del alumno (conexión y turno)

- [x] 1.1 Añadir `modoDividido` (ancho >= alto) derivado del contenedor, en un helper común, y aplicar el pane 50/50 a `ConexionView.vue` y `TurnoView.vue` (círculo centrado en la mitad derecha); verificar visualmente en ambos modos (vertical/horizontal).
- [x] 1.2 Extraer el contenido del histórico (cabecera + Editar/Hecho + lista + edición de etiqueta + eliminar) en un componente compartido `HistoricoPanel` y usarlo en el modo dividido de ambas pantallas del alumno; verificar que el offcanvas actual (pantalla completa) sigue igual en vertical.
- [x] 1.3 Ocultar el botón de histórico (funnel) en modo dividido en la pantalla inicial; verificar que en vertical sigue visible cuando hay entradas en el historial.
- [x] 1.4 Añadir `eliminarPosicionActual()` y `cambiarDeAula(codigo)` a la store del alumno (`conexion.ts`) con la misma semántica que iOS/Android (desconectar listeners, borrar posición, reset de estado, persistir código, `signInAnonymously` → `actualizarAlumno` → `encolarAlumno`); verificar que al seleccionar un aula en turno se ejecuta el cambio y que tocar el aula actual no hace nada.

## 2. Modo dividido del profesor

- [x] 2.1 Añadir el pane 50/50 a `ProfesorView.vue`; verificar visualmente en ambos modos (vertical/horizontal).
- [x] 2.2 Crear `ColaPanel` (cabecera "Cola de espera" + Editar/Hecho + divisor + contenido de `ListaColaAlumnos` reutilizado) y usarlo en el modo dividido; verificar que el offcanvas de la cola sigue igual en vertical.
- [x] 2.3 Mantener el botón de cola visible pero inactivo en modo dividido; verificar que en vertical abre el offcanvas como hoy.

## 3. Verificación final

- [x] 3.1 Añadir la nota del modo dividido al `AGENTS.md` de `vue/` (sección de diseño de UI); verificar que se lee coherentemente con la versión actual de la doc.
- [x] 3.2 Ejecutar `npm run type-check` y `npm run build` en `turnoclase/` y `turnoclaseprofesor/`; verificar que ambas apps compilan sin errores.
- [x] 3.3 Verificación manual en ambos modos: conexión y turno (alumno), pantalla principal (profesor), y el cambio rápido de aula desde el turno; verificar que no hay regresiones en la pantalla completa vertical.

## Workflow follow-up

- Archive the change after the project's review requirements are satisfied.
- Verify the archived result.
