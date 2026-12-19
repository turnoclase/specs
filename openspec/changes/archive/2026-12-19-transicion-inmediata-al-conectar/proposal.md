# Proposal

## Why

Al pulsar el botón de conectar, la transición a la pantalla de turno solo ocurre **después** de esperar la sesión
anónima, el refresco de tokens y el registro del alumno en Firestore (hasta 20 s en arranque en frío). Con una red
inestable o lenta, el alumno pulsa el botón y la pantalla inicial se queda congelada sin feedback, y reintenta sin
necesidad, aunque el turno ya haya sido solicitado. La spec `cola-de-turnos` ya exige mostrar la carga, pero el
código nunca llega a mostrarla a tiempo.

## What Changes

- Al pulsar el botón de conectar, la app cambia **inmediatamente** a la pantalla de turno mostrando el indicador de
  carga, sin esperar a la respuesta de los servidores.
- La autenticación, el refresco de tokens y el registro del alumno siguen siendo asíncronos en segundo plano.
- Si la conexión falla o expira el límite de tiempo, la pantalla de turno muestra el estado de error de conexión
  (con la opción de reintentar) en lugar de la pantalla inicial.
- El delta de spec deja explícito ese requisito en `cola-de-turnos`.

## Capabilities

### New Capabilities

Ninguna.

### Modified Capabilities

- `cola-de-turnos`: el requisito "Unirse a un aula por código" deja de esperar a la red para cambiar de pantalla;
  exige la transición inmediata a la pantalla de carga al pulsar el botón.

## Impact

- Código iOS (`ConexionViewModel.swift`, `ContentView.swift`) e Android
  (`ConexionViewModel.kt`, `PantallaInicialScreen.kt`): `mostrandoTurno = true` pasa a antes de la cadena de red.
- Web (Vue) ya navega antes del await; sin cambios de código.
- Spec `cola-de-turnos`: MODIFIED requirement "Unirse a un aula por código" (delta en `specs/cola-de-turnos/spec.md`).
