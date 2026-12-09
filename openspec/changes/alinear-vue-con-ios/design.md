# Design

## Context

Las specs (store `specs`) ya están alineadas con la app iOS (commit `028e3fe`). Las apps de Vue no
implementan hoy ese contrato:

- **Alumno**: `TurnoView.vue` reconecta automáticamente al montar si no hay sesión viva en memoria
  (`if (!store.codigoAulaActual) store.reconectar()`), lo que restaura la sesión completa desde
  `localStorage`. La spec exige restaurar solo código y nombre en la pantalla inicial y que el alumno
  pulse "conectar" de nuevo. Además `conectar()` aplica `withTimeout(10)` a `signInAnonymously`, mientras la
  spec describe hasta 20 s en el arranque en frío.
- **Profesor**: `crearAula()` y `anyadirAula()` escriben `etiqueta: ''` en el documento dentro del `addDoc`.
  La spec exige que el documento se cree sin etiqueta (campo opcional); la etiqueta se escribe solo al editar.

El resto de Vue (menú de invitado, navegación sin crear aula, borrado de aula, histórico) ya coincide con la
spec, como ya lo hace Android, que no necesita cambios.

Ver `proposal.md` para el porqué.

## Goals / Non-Goals

**Goals:**
- `turnoclase` (alumno): quitar la auto-reconexión; restaurar código y nombre en la pantalla inicial; `conectar()` con 20 s.
- `turnoclaseprofesor` (profesor): `crearAula` y `anyadirAula` sin `etiqueta: ''`.
- Mantener intactos el resto de flujos (histórico, cola, reintentar, modo invitado).

**Non-Goals:**
- Cambiar la navegación del alumno (agregar `cambiarDeAula` como panel/área de acceso directo en Vue).
- Tocar Android, iOS ni el store `specs`.
- Reescribir las specs: ya fueron alineadas por separado.

## Decisions

- **Quitamos `reconectar()` por completo, en lugar de dejar un segundo flujo de lectura**:
  mantiene un único camino de conexión (`conectar()`) y evita duplicar la lógica de arranque. Alternativa
  considerada: reusar `reconectar()` con flags; descartada por complejidad innecesaria.
- **`LS_AULA_ACTUAL` se elimina, en vez de reutilizarlo**: es la clave que alimentaba la auto-reconexión y
  duplica el código guardado (`codigoAula`). La spec solo persiste código y nombre.
- **TurnoView redirige a `/` cuando no hay sesión viva**: reproduce el comportamiento de iOS (reabrir la app
  muestra la pantalla inicial) en una SPA, en vez de auto-conectar. Unavento menos intrusivo: redirigir solo
  si no hay sesión en memoria; si la sesión existe (navegación normal dentro de la SPA), no se toca nada.
- **Sin cambio en `conectar()` para mantener `codigoAulaActual` en vivo**: el estado en memoria (`codigoAulaActual`)
  se mantiene; solo se elimina la persistencia/escritura específica para auto-reconexión.

## Risks / Trade-offs

- [Risk] La app Vue es SPA con hash-router: al recargar `/turno` directamente, el alumno aterriza en TurnoView
  sin sesión en memoria y termina en la pantalla inicial (`/`) — comportamiento deseado, pero hay que verificar
  que la sesión anterior en `cola` se crea de nuevo desde cero al pulsar conectar (no se restaura el doc de
  cola anterior). → Mitigation: verificación manual de la secuencia conectar → encolar → cancelar.
- [Risk] `abandonarCola` en Vue borra `LS_AULA_ACTUAL` y emite router a `/`: al quitar la clave, hay que
  simplificar ese código para no fallar ni dejar restos de estado. → Mitigation: inspección del flujo y prueba
  de cancelar desde la pantalla de turno.
- [Risk] El timeout de 20 s en `conectar()` retrasa el error de conexión (pero la spec así lo pide para el
  arranque en frío). → Mitigation: nada; verificación manual cuando el token está caducado.

## Migration Plan

1. Implementar DRIFT-1 (alumno) y DRIFT-3 (profesor) en el repo `vue/`.
2. Ejecutar build de cada app (`npm run build` / `vue-tsc`) para validar el tipado.
3. Verificación manual en navegador: conectar, encolar, cancelar, recarga directa en `/turno`, edición de etiqueta.

Rollback: los commits pueden revertirse con `git revert` sobre `vue/`; no hay cambios de datos.

## Open Questions

Ninguna que afecte al spec ni al plan: los comportamientos están definidos en la spec y verificados contra iOS/Android.
