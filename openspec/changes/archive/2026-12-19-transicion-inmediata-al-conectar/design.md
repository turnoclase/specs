# Design

## Context

`conectar()` (iOS y Android) ejecuta una cadena larga de espera de red y solo al final de ella establece
`mostrandoTurno = true` (iOS = `@Published` en `ConexionViewModel`, Android = `lateinit` en `ConexionViewModel`).
`mostrandoTurno = true` es lo que muestra la pantalla de turno con su indicador de carga
(`AnimacionPuntos`). Hoy la transición queda bloqueada por la red:

```
[Pulsar botón] -> iniciarCarga() -> signInAnonymously (<=20 s) -> refrescarTokens() -> actualizarAlumno() -> mostrandoTurno = true
```

La web (Vue) ya navega antes del await (`router.push('/turno')` al principio de `conectar()`), por lo que no se toca.

La spec `cola-de-turnos` (MODIFIED) exige: al pulsar el botón, la pantalla cambia inmediatamente y se muestra la
carga sin esperar a la red. Ver proposal.md para la motivación.

## Goals / Non-Goals

**Goals:**
- La transición a la pantalla de turno (y el indicador de carga) es inmediata, dentro de la misma pulsación del botón.
- La autenticación, refresco de tokens y registro del alumno ocurren en segundo plano; la pantalla de turno funciona
  con ello sin esperar a la red.
- Si la conexión falla, la pantalla de turno muestra el error de conexión y el botón de reintentar, en vez de la
  pantalla inicial congelada.
- Comportamiento idéntico en iOS y Android.

**Non-Goals:**
- No cambiar el timeout de signIn (20 s, arranque en frío) ni el flujo de listeners/colas.
- No cambiar comportamiento de la web.
- No cambiar la UX de los botones (cancelar/actualizar/reintentar) salvo lo necesario para que la pantalla quede en
  estado inicial antes de que termine la conexión.

## Decisions

### 1. `mostrandoTurno = true` antes de la tarea de red

En `conectar()`, justo después de `iniciarCarga()` y antes de la tarea de red:

```
iniciarCarga()        // cargando = true (la pantalla de turno mostrará la animación)
mostrandoTurno = true // transición inmediata
Task { signIn ... }
```

**Rationale:** es lo único que cambia la experiencia; el estado de carga (`cargando = true`) ya está puesto y la
pantalla de turno compone el indicador de carga por defecto. La app ya es reactiva en este punto (callbacks sobre
`@Published`/`State`), así que no hay trabajo extra en la vista.

**Alternativa considerada:** mostrar un estado "pendiente" en la pantalla inicial y transicionar después. Rechazada:
duplicaría la UI de carga en la pantalla de conexión y contradice la spec (la spec exige la pantalla de turno con
carga, no la pantalla inicial).

### 2. `actualizarAlumno()` pasa a fire-and-forget

Hoy es `.await()` dentro de la tarea (o suspend). Tras mover la transición antes, hay que asegurar que el registro
de alumno no bloquee ni la navegación ni el paso a la siguiente fase (`encolarAlumno`). Se lanza como tarea en
segundo plano (Swift: `Task { await actualizarAlumno(...) }`; Android: `viewModelScope.launch { actualizarAlumno(...) }`)
y su fallo se sigue registrando en logs como hoy.

**Rationale:** el alumno solo se registra para guardar su nombre (best-effort); la cola no depende de él. Si su
await se queda colgado (p. ej. Firestore sin respuesta), el flujo se bloquearía en silencio y la pantalla de turno
mostraría carga para siempre. Fire-and-forget garantiza que `encolarAlumno()` se invoca al instante.

**Alternativa considerada:** acotarlo con un timeout propio. Rechazada por ahora: añade una constante nueva sin
beneficio distintivo frente a fire-and-forget (el write sigue ocurriendo en segundo plano), y el diseño de la
lectura de la cola (listeners de aula/cola) no depende de este write.

### 3. El catch de error se mantiene, sin el `mostrandoTurno = true` redundante

Tras el movimiento, el catch de `conectar()` ya no necesita establecer `mostrandoTurno = true` (ya es true). Mantiene
el resto del manejo de error: `errorRed = true`, estado de error, `actualizarUI()` (con `terminarCarga()`).

### 4. Comportamiento de red/retry inalterado

El callback de disponibilidad de red (Android) y el botón de recargar reintentan cuando la red vuelve; la lógica de
listeners (`listenerAula`/`listenerCola`/`listenerPosicion`) no cambia. En Android, `onAvailable` ya reintenta cuando
`mostrandoTurno && errorRed` — sigue funcionando igual (ahora `mostrandoTurno` es true en la misma pulsación).

### 5. La web no cambia (ya hace la transición antes del await)

## Risks / Trade-offs

- [El error de red tarda hasta 20 s en mostrarse] → Es el trade-off inherente (el timeout de arranque en frío es del
  autenticación-anonima); ahora el alumno ve carga en vez de la pantalla inicial congelada. Reducir el timeout es
  un cambio distinto fuera de este alcance.
- [El alumno no queda registrado si el write falla] → No es crítico para la cola; el fallo se loguea, como hoy.
- [Carrera entre la transición y la tarea de red] → No aplica: los listeners se conectan en `encolarAlumno()`, que
  se invoca dentro de la tarea; la pantalla de turno compone carga/error de forma reactiva.
- [`actualizarAlumno` fire-and-forget pierde el orden entre login y write] → El write es independiente de cualquier
  flujo crítico; el log ya existe.

## Migration Plan

No hay migración de datos ni riesgo de producción: el cambio es de comportamiento de UI/flujo en la app. Rollback
improvisado = revertir el PR (el código anterior sigue existiendo en la rama anterior).

## Open Questions

Ninguna bloqueante para implementar; todas las decisiones se resolvieron en este documento.
