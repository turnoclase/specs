# Proposal

## Why

Las specs del store `specs` fueron alineadas con el comportamiento real de la app iOS (alumno y profesor) en el
commit previo. Las apps de Vue (alumno y profesor) todavía se comportan según la versión anterior de las specs:
auto-reconectar la sesión al recargar, un timeout más corto en el sign-in y escribir `etiqueta` al crear el aula.
Consolidar Vue en ese comportamiento (la referencia actual) deja Android y Vue convergiendo de forma consistente
con iOS en los siguientes cambios.

## What Changes

- **Alumno (Vue)**: eliminar la auto-reconexión tras la recarga; al abrirse la app, restaurar únicamente el
  código y el nombre guardados y requerir que el alumno pulse "conectar" explícitamente para restablecer la sesión.
  Pasar el timeout del sign-in de 10 s a 20 s (arranque en frío).
- **Profesor (Vue)**: dejar de escribir `etiqueta: ''` al crear el aula (`crearAula` y `anyadirAula`); la
  etiqueta queda opcional y se escribe solo al editar el aula.
- **Sesión del profesor**: sin cambios (ya coincide con la spec: UID persistido, renovación de tokens y
  restauración de modo invitado).

## Capabilities

Ninguna: las specs no cambian (ya están alineadas con iOS y se versionaron por separado). Esta es una task de
implementación; el change lleva `skip_specs: true` en `.openspec.yaml`.

## Impact

- `vue/turnoclase/` (alumno): `src/stores/conexion.ts` (quitar `reconectar()` y `LS_AULA_ACTUAL`; `conectar()` a 20 s),
  `src/views/TurnoView.vue` (redirigir a `/` si la app se abre sin sesión activa).
- `vue/turnoclaseprofesor/` (profesor): `src/stores/aula.ts` (`crearAula` y `anyadirAula`: quitar `etiqueta: ''`).
- `android/`: sin cambios (ya coincide con la spec).
- Sin cambios en el store `specs` ni en `ios/`.
