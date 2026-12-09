# Design

## Context

El diseño y el comportamiento de iOS son la referencia: el círculo principal se posiciona con geometría
calculada (`LayoutCirculo`), con tamaño `0.70 ×` el tamaño mínimo del pane, desplazamiento óptico
(`(8, -30)` en vertical y `(8, -20)` en horizontal) y botones a los bordes. En pantalla completa (vertical o
en compacto) dibuja el círculo a toda la pantalla; en modo dividido (`regular` + horizontal) lo centra en la
mitad derecha y pone el panel izquierdo a la izquierda (histórico en el alumno; cola en el profesor).

Android implementa hoy el mismo layout pantalla completa (círculo centrado, botones a los bordes) pero sin
split-pane. El alumno y el profesor comparten el patrón — incluso la geometría del círculo y los botones —
pero cada uno tiene sus propios composables.

Ver `proposal.md` para el porqué.

## Goals / Non-Goals

**Goals:**
- Modo dividido en Android (alumno y profesor): panel izquierdo persistente + círculo a la derecha.
- Cambio rápido de aula (`cambiarDeAula`) en el panel histórico del alumno (pantalla de turno).
- Comportamiento funcional sin cambios: verificación de que no se hayan roto flujos.

**Non-Goals:**
- No portar `Liquid Glass` (iOS 26) — no aplica en Android (usar Material 3 con su propio lenguaje visual).
- No cambiar el histórico ni la cola fuera del modo dividido (bottom sheets existentes se mantienen).
- No tocar `vue/` (change `alinear-vue-con-ios`) ni `ios/` ni el store `specs`.

## Decisions

- **Detección de modo dividido con heurística local, sin nueva dependencia**: `landscape + screenWidthDp ≥ 600`
  (iOS activa el modo dividido en regular horizontal; una heurística `WindowSizeClass` requeriría la librería
  WindowManager y la calidad/compatibilidad con minSdk 24 hay que validarla). Alternativa considerada:
  `androidx.window:window-size-class`; se descarta por el coste de la librería y la incertidumbre de esquema.
- **Extraer el contenido del panel** (`HistoricoPanel`/`ColaPanel` en Android) en un composable reutilizable
  con cabecera + botón de editar + lista; usar el mismo contenido en el panel izquierdo (modo dividido) y
  en el bottom sheet (pantalla completa). Alternativa: duplicar el contenido; se descarta por complejidad.
- **Refactor de la geometría del círculo** en un composable compartido dentro de cada app (mismo algoritmo
  que iOS: tamaño `0.7`, desplazamiento óptico, botones `72dp`). Mantiene el mismo "aspecto" en ambos layouts.
- **`cambiarDeAula` en el coordinador de aulas del alumno**: mismo flujo que iOS — `desconectarListeners`,
  eliminar la posición actual, `iniciarCarga`, `signInAnonymously` + `refrescarTokens`, `actualizarAlumno`,
  `encolarAlumno`. Se diferencia del `conectar()` (el alumno no vuelve a la pantalla inicial).
- **El histórico en la pantalla inicial rellena el código** (como en iOS/Vue/Android hoy); el cambio rápido
  solo aplica en la pantalla de turno (como en iOS).

## Risks / Trade-offs

- [Risk] Split-pane en dispositivos compactos Tablet/Phone puede desbordar el círculo (radio/tamaño por
  pane izquierdo + derecho). → Mitigation: mismo factor `0.7` sobre el tamaño del pane derecho y margen `4dp`;
  verificar en pantallas de 600–800 px de ancho.
- [Risk] `cambiarDeAula` sin posición anterior puede creer una nueva posición de cola antes de tiempo;
  el historial es solo de cara al usuario. → Mitigation: igual que iOS — `guardarUltimasPosiciones` no existe;
  la posición se crea de nuevo en cada aula nueva (mismo patrón del producto).
- [Risk] Refactor de composables durante la migración rompe la pantalla completa. → Mitigation: paneles nuevos
  se montan solo en el modo dividido; los layouts existentes quedan intactos y se verifican con ambos.
- [Risk] Heurística de pantalla puede fallar en tablet grande en retrato (p. ej. 800dp portrait). → Mitigation:
  la condición también exige landscape explícito; para Android, `screen.widthDp >= heightDp`.

## Migration Plan

1. Extraer el círculo + botones a un composable compartido en ambos apps y verificar visualmente en landscape
   y portrait.
2. Añadir el panel izquierdo + divisor por bisagra (alumno: histórico con `cambiarDeAula`; profesor: cola).
3. Verificar el flujo completo manualmente en el emulador.

Rollback: revert de los commits en `android/`; no hay cambios de datos.

## Open Questions

Ninguna que cambie la spec ni el plan: el diseño se basa 1:1 en iOS y el comportamiento ya está spec-ado.
