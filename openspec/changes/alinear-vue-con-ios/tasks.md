# Tasks

## 1. Alumno (Vue) — persistencia manual en lugar de auto-reconexión

- [ ] 1.1 En `vue/turnoclase/src/stores/conexion.ts`, eliminar `reconectar()` y la clave `LS_AULA_ACTUAL`
  (definiciones, escrituras en `conectar()`, borrado en `abandonarCola()`), y en `conectar()` pasar el
  timeout de `signInAnonymously` de 10 s a 20 s. Verificación: `vue-tsc`/build de la app pasa sin errores y
  el fichero no tiene referencias a `LS_AULA_ACTUAL` ni a `reconectar`.
- [ ] 1.2 En `vue/turnoclase/src/views/TurnoView.vue`, quitar la llamada a `store.reconectar()` en `onMounted`
  y redirigir a `/` cuando no haya sesión viva en memoria (`!store.codigoAulaActual`). Verificación: build de la
  app pasa y recargar la página directa en `/turno` muestra la pantalla inicial con código y nombre guardados.
- [ ] 1.3 En `vue/turnoclase/src/stores/conexion.ts`, confirmar que `conectar()` sigue persistiendo y mostrando
  código y nombre en la pantalla inicial y que `cancelar()` sigue redirigiendo a `/`. Verificación: revisar el
  flujo de conexión y de cancelación en el navegador.

## 2. Profesor (Vue) — crear el aula sin etiqueta

- [ ] 2.1 En `vue/turnoclaseprofesor/src/stores/aula.ts`, quitar `etiqueta: ''` de `addDoc` en `crearAula()`
  y en `anyadirAula()`. Verificación: build de la app pasa y los documentos creados no contienen `etiqueta`
  (verificar en el listener/UI que lee `etiqueta` con fallback `''`).

## 3. Verificación y commits

- [ ] 3.1 Ejecutar `npm run build` (o `npm run type-check` + `build-only`) en `vue/turnoclase/` y
  `vue/turnoclaseprofesor/`. Verificación: ambos builds pasan sin errores.
- [ ] 3.2 Verificación manual en navegador de los flujos de alumno (conectar, encolar, cancelar, recarga en
  `/turno`) y profesor (crear/borrar aula, etiqueta, invitado). Verificación: comportamiento consistente con iOS.
- [ ] 3.3 Generar un commit por flujo en los repos `vue/` (alumno y profesor) en español, imperativo y con
  el trailer de coautoría del agente. Verificación: `git log` en cada repositorio muestra el commit.

## Workflow follow-up

- Ejecutar el change completo antes de archivarlo (ítems 1.1–3.3).
- Cerrar y archivar el change tras la revisión (`openspec archive` con `--store specs`).
