# Design

## Context

Ver proposal.md — Why. El estado "aula conectada actualmente" vive en el store/ViewModel del alumno
(`codigoAulaActual`, en Vue/`AulaActual`, en iOS/Android): se fija en `conectar()` y en `cambiarDeAula()`.
La lista del histórico se muestra en dos vistas por app (panel del modo dividido y sheet/offcanvas); en iOS y
Android ambas vistas comparten la fila del aula, mientras que en Vue son dos plantillas duplicadas.

## Goals / Non-Goals

**Goals:**
- El badge del código del aula conectada se pinta en `#EC4338` con texto blanco; el resto de entradas conservan
  el aspecto gris.
- El resaltado sigue al aula actual y desaparece al abandonar la aula (`AbandonarCola` limpia
  `codigoAulaActual`).

**Non-Goals:**
- No cambia el texto, la etiqueta ni la fila completa de la lista (solo el badge).
- No se persiste el aula conectada entre sesiones (hoy no se persiste — fuera de alcance).

## Decisions

- **Badge como unidad resaltada** (no la fila completa): es el único elemento con forma y color propio
  (`.historico-codigo` / cápsula / cápsula de código) y el que ya existe en todas las apps para el código.
  Marcar toda la fila sería un cambio mayor de layout y de estilo.
- **`#EC4338` = mismo rojo que el botón de salir**: es la marca del proyecto (`--rojo` en Vue, `.rojo` en iOS,
  `Rojo = 0xFFEC4338` en Android). Mismo rojo que la ✕, sin introducir una nueva constante de color.
- **Estado en el store**: el badge se deriva de `codigoAulaActual`, no de una lista paralela — una única fuente
  de verdad que ya se usa en el botón amarillo del código actual.
- **Limpieza en `AbandonarCola`** (`cancelar()`): al desconectar se borra `codigoAulaActual` (antes quedaba
  obsoleto y el histórico mantendría resaltado un aula a la que ya no se estaba conectado).
- **Vue: dos plantillas** (`HistoricoPanel.vue`, `HistoricoView.vue`) — se actualizan ambas; no se introduce un
  componente nuevo ni se refactoriza antes de tiempo.
- **iOS/Android: fila compartida** — se modifica la fila compartida (`FilaAulaLegacy`/`FilaAula26` en iOS,
  `FilaAulaHistorico` en Android) pasando un booleano `esActual`; el panel y el sheet quedan alineados sin
  duplicar lógica.

## Risks / Trade-offs

- [Riesgo] `codigoAulaActual` obsoleto tras cancelar: hoy no se limpia en ninguna de las tres apps → Mitigación:
  limpiar en `AbandonarCola` antes de navegar a la pantalla inicial.
- [Riesgo] En iOS/Android el cambio de firma de la fila obliga a actualizar los call sites (panel + sheet) →
  Mitigación: añadir el parámetro con valor por defecto `false` y actualizar los call sites explícitamente.

## Migration Plan

Ninguna: cambio de UI + limpieza de estado local. Rollback = revertir el change.

## Open Questions

Ninguna.
