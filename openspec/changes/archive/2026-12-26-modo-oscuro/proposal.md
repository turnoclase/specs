# Proposal

## Why

Las apps móviles (iOS y Android, alumno y profesor) ya aplican el mismo criterio de modo oscuro: el
fondo de pantalla se adapta a la preferencia del sistema, el panel izquierdo/listas se dibujan sobre
el fondo con fondo y texto adaptados, y el círculo principal (con su texto) permanece intacto. Las
apps web (`turnoclase` y `turnoclaseprofesor`, Vue 3) no implementan modo oscuro alguno —todo es
blanco y texto fijo—, por lo que se ven desfasadas frente a las demás plataformas.

## What Changes

- **Capacidad nueva `modo-oscuro`**: define el comportamiento común de todas las apps (fondo,
  panel izquierdo, elementos sobre el círculo y marca sin cambios) para iOS, Android y las apps web.
- **Apps web (`vue/`, ambas)**: modo oscuro por `prefers-color-scheme` (sin selector manual): fondo
  negro, panel izquierdo/offcanvas/modales con fondo y texto adaptados, Bootstrap en oscuro, meta
  `color-scheme`/`theme-color`.
- **iOS y Android**: verificación de que cumplen el mismo criterio (sin cambios de código).
- **Tests e2e de modo oscuro** en ambas apps Vue (Playwright, contexto `colorScheme: 'dark'`).

## Capabilities

### New Capabilities

- `modo-oscuro`: comportamiento visual común de todas las apps en modo claro y oscuro.

### Modified Capabilities

- N/A

## Impact

- Código web: `vue/turnoclase/` y `vue/turnoclaseprofesor/` (`main.scss`, `index.html`, vistas y
  componentes). Sin backend ni datos nuevos.
- iOS (`ios/`) y Android (`android/`): sin cambios de código; solo estatus de cumplimiento.
- Specs: nueva capacidad `modo-oscuro` en el store `turnoclase-specs`.
