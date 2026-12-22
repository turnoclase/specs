# Proposal

## Why

Cuando el alumno navega por su lista de aulas visitadas (panel del modo dividido o sheet/offcanvas), no puede
distinguir de un vistazo cuál de las aulas tiene actualmente conectada. El aviso visual existe en otra parte de la
pantalla (el botón rojo de salir del aula), pero la lista del histórico no la refleja: cada fila muestra el código
con una badge gris, sin señal de cuál es la actual.

## What Changes

- En la lista de aulas del alumno, el badge del código del aula actualmente conectada se muestra en el mismo
  rojo que el botón de salir del aula (`#EC4338`), con texto blanco; las demás filas conservan el badge gris
  por defecto.
- El resaltado sigue al aula conectada (panel y sheet/offcanvas, en las tres apps) y desaparece al desconectar:
  al abandonar la aula, ninguna entrada aparece resaltada.

## Capabilities

Ninguna: la spec `historial-de-aulas` ya incluye el requisito "Resaltado del aula actualmente conectada" (se
actualizó directamente en el store antes de crear este change). El cambio es de implementación; lleva
`skip_specs: true` en `.openspec.yaml`.

## Impact

- `vue/turnoclase/` (alumno): `HistoricoPanel.vue` y `HistoricoView.vue` (badge rojo condicional) y
  `stores/conexion.ts` (limpiar `codigoAulaActual` al abandonar la aula).
- `ios/TurnoClase/` (alumno): `HistoricoAulasView.swift` (badge rojo en las filas `FilaAulaLegacy`/`FilaAula26`,
  compartidas por el panel y el sheet) y `ConexionViewModel.swift` (limpiar `codigoAulaActual` al abandonar).
- `android/TurnoClase/` (alumno): `HistoricoPanel.kt` (badge rojo en `FilaAulaHistorico`, compartido por el
  panel y el sheet) y `ConexionViewModel.kt` (limpiar `codigoAulaActual` al abandonar).
