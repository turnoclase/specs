# Proposal

## Why

La web Vue (alumno y profesor) es la única plataforma que no ofrece el modo pantalla dividida ni el
cambio rápido de aula desde el histórico. iOS/macOS y Android ya lo implementan (y el change
`alinear-android-con-ios` lo consolidó), por lo que Vue se queda desfasado frente a las demás.

## What Changes

- **Modo divido (split mode)** en ambas apps Vue: cuando la proporción de la pantalla sea horizontal,
  la pantalla se divide a partes iguales — panel izquierdo + círculo en la mitad derecha; en vertical,
  solo el círculo.
- **App del alumno**: panel histórico de aulas a la izquierda en la pantalla inicial (llenar código al
  seleccionar) y en la pantalla de turno (cambiar de aula en curso); botón de histórico (funnel) oculto
  en modo dividido.
- **App del profesor**: panel de cola de espera a la izquierda, con círculo a la derecha; el botón de
  “cola” se mantiene pero queda inactivo en modo dividido (como en iOS).
- **`cambiarDeAula`** (nueva acción, store del alumno): al seleccionar un aula del histórico en la
  pantalla de turno, se desconecta la sesión actual (se elimina la posición del aula anterior) y se
  solicita turno en el aula nueva, sin salir de la pantalla de turno. Misma semántica que iOS y Android.
- **Componente de panel reutilizable** (histórico / cola) que se usa tanto en el modo dividido como en
  el offcanvas/sheet de pantalla completa.

## Capabilities

### New Capabilities

- N/A

### Modified Capabilities

- `historial-de-aulas`: se añade un requisito para cambiar de aula desde el histórico en la pantalla de
  turno (la acción actual solo muestra el histórico como overlay).

## Impact

- Código Vue (sin servidor ni datos nuevos): `vue/turnoclase/src/views/ConexionView.vue`,
  `vue/turnoclase/src/views/TurnoView.vue`, `vue/turnoclase/src/stores/conexion.ts`,
  `vue/turnoclaseprofesor/src/views/ProfesorView.vue` y componentes nuevos de panel (histórico/cola).
- El backend y las specs de datos no cambian; solo se añade la nueva exigencia en `historial-de-aulas`.
- Las apps de iOS y Android ya implementan el comportamiento equivalente; no se tocan.
