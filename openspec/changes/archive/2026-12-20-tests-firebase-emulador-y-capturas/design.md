# Design — Tests de aplicaciones con emuladores de Firebase y modo de capturas

Ver `proposal.md` (Why/What/Impact) y `specs/tests-de-aplicaciones/spec.md` (comportamiento esperado).

## Context

Tres repos de aplicaciones Cliente (Android/Kotlin+Compose, iOS/Swift+SwiftUI, Vue/TypeScript+Pinia)
que comparten el backend de producción (`turnoclase-eu`, región `europe-west1`): Auth anónima,
Firestore (colecciones `aulas`, `alumnos`, `espera`, `cola`) y la función `nuevoCodigo` (Cloud Function
en `backend/functions/`). App Check se usa en producción (Play Integrity / reCAPTCHA v3). Hoy no hay
infraestructura de tests real: Android carece de `src/test`, iOS solo tiene 3 tests reales en
`TurnoClaseSharedTests`, y Vue no tiene nada. Los flujos de capturas para Fastlane están rotos: Android
(`MainActivityTest` referencia `R.id.*` inexistentes — la app es Compose y no emite ids) e iOS (`snapshot()` y
`setupSnapshot()` no existen; la target no compila).

## Goals / Non-Goals

**Goals**
- Flujo auténtico: tests unitarios offline + feature tests de UI contra la suite local de emuladores
  de Firebase (Auth, Firestore, Functions) — nunca contra producción.
- Flujo demo/capturas: renovar el arneses de capturas Fastlane con datos de muestra y modo demo aislado.
- Documentación de ambos flujos en el `AGENTS.md` de cada sub-repositorio.

**Non-Goals**
- Cambios al backend o a la producción (funciones, reglas de Firestore, hosting).
- Tests de rendimiento o de accesibilidad automatizados.
- Integración con CI (`.github/workflows/`) — queda como follow-up explícito.
- Refactor de las ViewModels para inyección de dependencias completa (se testean vía UI, ver Decisions).

## Decisions

### D1. Suite de emuladores como orquestación única desde `backend/`
Extender el `firebase.json` de `backend/` (que ya declara la función `nuevoCodigo`) con la sección
`emulators`: Auth (`9099`), Firestore (`8080`), Functions (`5001`/puerto estándar), UI (`4000`).
`firebase emulators:start --only auth,firestore,functions` desde `backend/` arranca todo lo necesario
para los tests auténticos.

*Alternativas*: (a) un `firebase.json` por sub-repositorio de apps → se descarta porque replicaría la
definición de Functions en tres repos; (b) un `docker-compose` → añade complejidad sin ganar nada sobre
la suite oficial.

### D2. Las apps apuntan a los emuladores en modo test
Cada repo configura los endpoints de emulador **solo en configuración de test**:
- **Android**: `FirebaseAuth.useEmulator(host, port)`, `Firestore.useEmulator(host, port)`,
  `Functions.useEmulator(host, port)` en builds de debug/test (no en release).
- **iOS**: `Auth.useEmulator(...)`, `Firestore.useEmulator(...)`, `Functions.useEmulator(...)` en el
  target de test o detrás de "modo QA" activado por argumento de lanzamiento.
- **Vue**: `connectAuthEmulator(...)`, `connectFirestoreEmulator(...)`, `connectFunctionsEmulator(...)`
  en `firebase.ts` cuando el env/flag lo indique (p. ej. `VITE_USE_EMULATORS=true` o en modo test).

Host destino: `127.0.0.1` para simulador de iOS y navegador; `10.0.2.2` para el emulador de Android;
`localhost` para tests de backend.

### D3. Unit tests: lógica pura offline (sin emuladores)
- Android: `src/test` por módulo con JUnit4 (+ `kotlinx-coroutines-test` para ViewModels si un seam de
  test los permite). Prioridad a la lógica pura ya testeable: `AulaHistoricoRepo`, geometría de círculo
  (extraer la matemática a una función pura), `Nombres`, `AlumnoCola`.
- iOS: targets nuevos `TurnoClaseTests` / `TurnoClaseProfesorTests` + ampliación de
  `TurnoClaseSharedTests`. Prioridad: `HistoricoAulas` (igual que Android), `Nombres`, `OperadorOpcional`
  (`???`), `KeychainHelper` (round-trip), y seguir cubriendo `LayoutCirculo` (casos límite de oclusión/división).
- Vue: Vitest + jsdom. Los stores/composables se testean con Firebase mockeado a nivel de módulo
  (`firebase/auth`, `firebase/firestore`) — nunca contra la red.

*Alternativa*: mockear las ViewModels complejas en Android/iOS con interfaces de Firebase → se descarta
como refactor masivo; las ViewModels se cubren a través de los feature tests de UI.

### D4. Feature tests de UI contra la suite de emuladores
- Android: `connectedAndroidTest` (o un test Compose instrumentado) corriendo contra el emulador de
  Firebase real. El alumno fluye por el flujo completo (entrar → encolar → es tu turno → terminar), y
  el profesor crea un aula y atiende la cola.
- iOS: `xcodebuild test` con el emulador de Auth/Firestore/Functions corriendo localmente; los UI tests
  ejecutan los mismos flujos contra el emulador en lugar de contra la producción.
- Vue: feature tests en navegador (Playwright) contra un preview servido contra el emulador
  (o Vitest + jsdom con el app montado y el backend emulado). Playwright es la decisión principal:
  es el equivalente real de "feature test de UI" para una app web.

### D5. Modo demo/capturas: aislado y explícito
El modo demo **no** se detecta por la existencia de clases de test (`isRunningTest()` en Android) ni por
límites de `UserDefaults` (`FASTLANE_SNAPSHOT` en iOS), sino por un **argumento de lanzamiento / env de
test explícito**:
- Android: `appComponentFactory`/manifest/config de test con un flag (p. ej. `demoMode`) leído al arrancar;
  la app arranca con datos de muestra (`BE131`, PIN `1234`, etc.) si el flag está activo.
- iOS: argumento de lanzamiento (p. ej. `-demoMode`) que el `AppDelegate` / `ConexionViewModel` lee para
  activar el demo con datos de muestra y marcadores de captura.
- Las capturas se generan con la librería ya existente (`tools.fastlane:screengrab` en Android, helper de
  snapshot en iOS), que es lo que Fastlane espera.

### D6. Cómo se reparan las capturas actuales
- **Android**: reescribir `MainActivityTest` como test Compose (`createComposeRule`) con `testTag`s en los
  elementos relevantes; las capturas por screenshot siguen funcionando a través de `Screengrab`.
- **iOS**: definir los helpers `setupSnapshot(app)`/`snapshot(name)` en el target de UI tests (detrás del
  argumento de demo) y arreglar el `n` state machine (ya presente, sin cambiar la semántica).

### D7. Documentación como parte del cambio
Cada repo actualiza su `AGENTS.md` con: (1) qué es cada flujo, (2) cómo arrancar los emuladores
(`firebase emulators:start --only auth,firestore,functions` desde `backend/`), (3) cómo lanzar tests
(unitarios y de feature) y capturas, (4) precondiciones. Volver al checklist de commits para cada sub-repo.

## Risks / Trade-offs

- [Emparejamiento de puertos/host entre emulador de Android (10.0.2.2) y simulador de iOS (127.0.0.1)] →
  Mitigation: centralizar el host en un `buildConfig`/env compartido por app, documentado en D2.
- [El modo demo y el flujo auténtico pueden mezclarse si el flag se lee mal] → Mitigation: el flag es
  exclusivo del bootstrap de la app y vive en un único punto por app; los tests de feature jamás activan
  el demo.
- [El emulador de Functions en local puede devolver errores distintos a la producción (p. ej. App Check
  no verificado en emulador)] → Mitigation: para el flujo auténtico, el modo debug de App Check
  (`firebase-appcheck-debug`) se registra a nivel de app; el modo demo no usa App Check en absoluto.
- [Reescribir `MainActivityTest` cambia el firmado de las capturas de Android] → Mitigation: mantener la
  misma secuencia de pantalla (`01-PantallaLogin`…`05-Terminado`) en los dos modos.
- [Los UI tests instrumentados (Android/iOS) requieren emulador/bot online] → Mitigation: documentar las
  precondiciones (emulator/bot/Fastlane) en el AGENTS.md y dejar el modo demo como alternativa offline.

## Migration Plan

Sin despliegue remoto: los tests se ejecutan localmente. En cada sub-repositorio se actualiza el `AGENTS.md`
y, si existe CI, se puede añadir un paso de tests como follow-up. Rollback: revertir el cambio (no toca
runtime en producción).

## Open Questions

- [El emparejamiento exacto de puertos del emulador entre Android/iOS/web] → seguir los valores de
  `firebase.json` (Auth 9099, Firestore 8080, Functions 5001).
- [Cuándo extender con CI (GitHub Actions / Bitrise)] → follow-up explícito, fuera de este cambio.
