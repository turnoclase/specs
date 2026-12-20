# Tasks

## 1. Infraestructura de emuladores

- [x] 1.1 Extender el `firebase.json` de `backend/` con la sección `emulators` (Auth `9099`, Firestore `8080`, Functions `5001`, UI `4000`) y verificar que `firebase emulators:start --only auth,firestore,functions` arranca sin errores.
- [x] 1.2 Documentar en `backend/AGENTS.md` cómo arrancar los emuladores (un comando, puertos, precondiciones) y verificar que el comando documentado se ejecuta como se escribe.

## 2. Android

- [x] 2.1 Añadir `src/test` por módulo (JUnit4 + `kotlinx-coroutines-test` + fake de `SharedPreferences`) y tests unitarios offline para `AulaHistoricoRepo` y `Nombres`; verificar que `./gradlew test` pasa sin red.
- [x] 2.2 Extraer la matemática de geometría de `recordarGeometricoCirculo` a una función pura y verificar que los tests unitarios cubren los casos vertical/horizontal y el offset óptico.
- [x] 2.3 Conectar los builds de debug/test a los emuladores (Auth/Firestore/Functions `useEmulator`); verificar que una build de debug conecta al emulador local (log/aservación en test).
- [x] 2.4 Reescribir `MainActivityTest` como test Compose instrumentado (`createComposeRule` + `testTag`s) con el modo demo explícito (argumento de lanzamiento/flag) y verificar que las capturas se generan offline sin red.
- [x] 2.5 Añadir feature tests de UI instrumentados (alumno y profesor, punta a punta) contra la suite de emuladores; verificar que `./gradlew connectedAndroidTest` pasa con los emuladores corriendo.
- [x] 2.6 Actualizar `android/AGENTS.md` con ambos flujos (unitario + feature + capturas) y verificar que los comandos documentados se ejecutan como se escriben.

## 3. iOS

- [x] 3.1 Crear targets `TurnoClaseTests` y `TurnoClaseProfesorTests` y ampliar `TurnoClaseSharedTests` con tests unitarios offline: `HistoricoAulas`, `Nombres`, `OperadorOpcional` (`???`), `KeychainHelper` (round-trip), `LayoutCirculo` (casos límite); verificar que `xcodebuild test -scheme TurnoClase` pasa sin conexión a internet.
- [x] 3.2 Conectar el target de test de ambos apps a los emuladores (Auth/Firestore/Functions `useEmulator`); verificar que `xcodebuild test` conecta al emulador local.
- [x] 3.3 Reescribir la target de UI tests: definir `setupSnapshot(app)`/`snapshot(name)` con argumento de lanzamiento `-demoMode` (demo con datos de muestra, sin red) y verificar que `xcodebuild test -scheme TurnoClase` genera las capturas con `snapshot(...)`.
- [x] 3.4 Añadir feature tests de UI (alumno y profesor, punta a punta) contra la suite de emuladores; verificar que `xcodebuild test` pasa con los emuladores corriendo.
- [x] 3.5 Actualizar `ios/AGENTS.md` con ambos flujos y verificar que los comandos documentados se ejecutan como se escriben.

## 4. Vue

- [x] 4.1 Añadir Vitest + jsdom + `@vue/test-utils` y tests unitarios offline de los stores/composables (`nombres.ts`, `useLayoutCirculo.ts`, stores `conexion`/`aula` con Firebase mockeado); verificar que `npm test` pasa sin red.
- [x] 4.2 Configurar la conexión a emuladores (`connectAuthEmulator`/`connectFirestoreEmulator`/`connectFunctionsEmulator`) detrás de un flag/env explícito; verificar que `npm run dev` conecta al emulador local.
- [x] 4.3 Añadir feature tests de UI (Playwright o equivalente) contra un preview servido contra el emulador; verificar que los feature tests pasan con los emuladores corriendo.
- [x] 4.4 Actualizar `vue/AGENTS.md` con ambos flujos y verificar que los comandos documentados se ejecutan como se escriben.

## 5. Integración end-to-end

- [x] 5.1 Verificar la secuencia completa: emuladores arrancando → unit tests por plataforma → feature tests de UI contra el emulador → capturas de pantalla (demo); verificar que todo pasa en orden.

## Workflow follow-up

- Archive the change after the project's review requirements are satisfied.
- Verify the archived result.
