# Proposal

## Why

La app de iOS es hoy la referencia funcional y de diseño de TurnoClase. Android mantiene el mismo contrato
de comportamiento (specs ya alineadas) pero se ha quedado atrás en diseño: no tiene el modo dividido
(círculo a la derecha + panel a la izquierda), no tiene el panel histórico persistente del modo dividido
y no tiene el cambio rápido de aula desde el histórico. Este change alinea Android en diseño y comportamiento
sin cambiar las specs (ya versionadas por separado en commit `028e3fe`).

## What Changes

- **Alumno (Android)**: modo dividido — panel izquierdo persistente con el histórico (cabecera + botón
  editar + lista con swipe-to-delete) y círculo a la derecha. Además, el panel histórico muestra un
  cambio rápido de aula (`cambiarDeAula`) al seleccionar una fila desde la pantalla de turno. En la pantalla inicial
  el panel histórico solo rellena el código, como en iOS.
- **Profesor (Android)**: modo dividido — panel izquierdo persistente con la cola (cabecera + botón editar +
  lista con swipe + "Vaciar cola") y círculo a la derecha, como en iOS. En pantalla completa se mantiene el layout actual.
- **Animación del círculo / tamaño / desplazamiento óptico**: replicar la geometría de iOS (tamaño 0.7,
  desplazamiento óptico vertical/horizontal) en ambos layouts.
- **Sin cambios de comportamiento funcional**: sesiones, cola, espera, historial y invitado ya coinciden con
  la spec y no se modifican.

## Capabilities

Ninguna: las specs no cambian (este es un cambio de diseño y de implementación). El change lleva
`skip_specs: true` en `.openspec.yaml`.

## Impact

- `android/TurnoClase/turnoclase/` (alumno): `ui/screens/PantallaInicialScreen.kt`, `ui/screens/TurnoScreen.kt`,
  `ui/screens/HistoricoAulasScreen.kt` (extraer el contenido del panel), `viewmodel/ConexionViewModel.kt`
  (nuevo `cambiarDeAula`), `ui/components/` (botón de panel compartido).
- `android/TurnoClase/turnoclaseprofesor/` (profesor): `ui/screens/PantallaPrincipalScreen.kt`,
  `ui/components/ListaColaAlumnos.kt` (extraer el contenido del panel), `ui/theme/` (cores/divisores).
- Sin cambios en `ios/`, `vue/` (gestionado por el change `alinear-vue-con-ios`) ni en el store `specs`.
