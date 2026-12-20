# Proposal

## Why

Ninguna aplicación de TurnoClase tiene un test real que valide su comportamiento de negocio: los únicos "tests"
existentes en las apps móviles son arneses de screenshot para Fastlane que hoy están rotos (Android: `MainActivityTest`
referencia `R.id.*` inexistentes porque la app es Compose; iOS: `snapshot()`/`setupSnapshot()` no existen y la
target no compila), y en las apps web no hay infraestructura de tests en absoluto. Hace falta un flujo de tests auténtico
(con Firebase simulado localmente) y un flujo especial de demo/capturas, ambos documentados, para que los tests
valgan de verdad y los screenshots vuelvan a funcionar.

## What Changes

- **Nuevo flujo de tests auténtico ("test real")** para Android, iOS y Vue: los tests se ejecutan contra la suite de
  emuladores de Firebase (Auth, Firestore y Functions) corriendo en local, no contra el proyecto de producción.
- **Tests unitarios reales** en Android (`src/test`) e iOS (targets de tests por app), cubriendo la lógica pura
  (histórico de aulas, geometría, nombres, operador opcional) y las ViewModels por seams de inyección.
- **Feature tests de UI** contra la suite de emuladores (flujos alumno/profesor de extremo a extremo en local).
- **Reparación y separación del modo de capturas** (Fastlane): vuelve a funcionar con su propio modo demo aislado
  (datos de muestra, sin red) y documentado como flujo aparte del de tests auténticos.
- **Documentación** de ambos flujos en el `AGENTS.md` de cada sub-repositorio.

## Capabilities

### New Capabilities

- `tests-de-aplicaciones`: dos flujos de tests separados y documentados (test auténtico contra emuladores de Firebase
  y modo especial demo/capturas), con tests unitarios y feature tests de UI para las aplicaciones de Android, iOS y Vue.

### Modified Capabilities

- (ninguna)

## Impact

- **Repos afectados**: `android/`, `ios/`, `vue/` (código, config de tests), `specs/` (nuevo delta de specs).
- **Nuevos recursos de config**: `firebase.json` + suite de emuladores (Auth/Firestore/Functions) para el flujo auténtico;
  adaptadores de UI en Android/iOS para el modo demo; script de orquestación (p. ej. `make` o similar).
- **No cambia** el backend ni el comportamiento de producción de las apps; es un cambio de calidad/infra de tests.
- **Riesgo**: introducir emuladores añade una dependencia local (Java/Node) a los entornos de desarrollo; el modo
  demo debe quedar completamente aislado del flujo auténtico para que no se confundan.
