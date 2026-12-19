# Tasks

## 1. Implementación iOS

- [x] 1.1 En `ios/TurnoClase/TurnoClase/ConexionViewModel.swift`: en `conectar()`, establecer `mostrandoTurno = true`
  inmediatamente después de `iniciarCarga()` y antes de la tarea de red; `actualizarAlumno` pasa a fire-and-forget
  (`Task { await actualizarAlumno(nombre: nombre) }`); quitar el `mostrandoTurno = true` redundante del `Task` de
  red y del `catch`; verificar con `xcodebuild -workspace TurnoClase.xcworkspace -scheme TurnoClase -destination
  'platform=iOS Simulator,name=iPhone 17 Pro' build` (sin errores).

## 2. Implementación Android

- [x] 2.1 En `android/TurnoClase/turnoclase/src/main/java/com/jaureguialzo/turnoclase/viewmodel/ConexionViewModel.kt`:
  en `conectar()`, establecer `mostrandoTurno = true` inmediatamente después de `iniciarCarga()` y antes del
  `viewModelScope.launch`; `actualizarAlumno` pasa a fire-and-forget (`viewModelScope.launch { actualizarAlumno(...) }`);
  quitar el `mostrandoTurno = true` redundante del launch y del `catch`; verificar con
  `./gradlew assembleDebug` en `android/TurnoClase/` (compila sin errores).

## 3. Verificación de comportamiento

- [x] 3.1 Comportamiento inmediato: en ambas apps, pulsar el botón de conectar y confirmar que la transición a la
  pantalla de turno y el indicador de carga son instantáneos (sin esperar a la red), incluso con la red caída.
- [x] 3.2 Comportamiento de error: con la red caída, confirmar que la pantalla de turno muestra el error de conexión
  (y el botón de reintentar) en vez de quedar congelada en la pantalla inicial; y que el botón de recargar vuelve a
  lanzar la conexión al pulsarlo.

## Workflow follow-up

- Tras validar la implementación, archivar el change con `openspec archive transicion-inmediata-al-conectar --store
  turnoclase-specs` (antes de eso, verificar con `openspec validate transicion-inmediata-al-conectar --store
  turnoclase-specs`).
