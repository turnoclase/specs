# Tasks

## 1. Vue (app del alumno)

- [x] 1.1 En `vue/turnoclase/src/components/HistoricoPanel.vue` y
  `vue/turnoclase/src/views/HistoricoView.vue`: aplicar la clase
  `historico-codigo--activa` (fundamento `var(--rojo)`, texto blanco, nueva regla en el CSS de cada
  componente) a la badge del código cuando `aula.codigo === store.codigoAulaActual`; verificar la regla
  con `npm run build` en `vue/turnoclase/`.
- [x] 1.2 En `vue/turnoclase/src/stores/conexion.ts`: en `abandonarCola()`, limpiar
  `codigoAulaActual` (`codigoAulaActual.value = ''`) junto al `router.push('/')`; verificar con
  `npm test` y `npm run build` en `vue/turnoclase/`.

## 2. iOS (app del alumno)

- [x] 2.1 En `ios/TurnoClase/TurnoClase/ConexionViewModel.swift`: en `abandonarCola()`, limpiar
  `codigoAulaActual = ""`; verificar la compilación de la app con
  `xcodebuild -workspace TurnoClase.xcworkspace -scheme TurnoClase -destination 'platform=iOS Simulator,name=iPhone 17 Pro' build`.
- [x] 2.2 En `ios/TurnoClase/TurnoClase/HistoricoAulasView.swift`: añadir a `FilaAulaLegacy` y
  `FilaAula26` un `esActual: Bool = false`; la cápsula del código pasa a `.rojo` con texto blanco
  cuando `esActual` (y gris + texto negro en caso contrario); las filas internas reciben
  `esActual: aula.codigo == codigoActual`; `HistoricoAulasView`/`HistoricoAulasViewLegacy`/`HistoricoAulasView26`
  reciben `codigoActual: String = ""` y pasan la comparación a las filas; verificar con el mismo
  `xcodebuild`.
- [x] 2.3 En `ios/TurnoClase/TurnoClase/HistoricoPanel.swift`, `ContentView.swift` y `TurnoView.swift`:
  pasar `codigoActual: vm.codigoAulaActual` a `HistoricoPanel` y `HistoricoAulasView` (call sites) y a las
  filas internas que construye el panel; verificar con el mismo `xcodebuild`.
- [x] 2.4 Prueba de compilación completa del proyecto (`xcodebuild` de arriba) y comprobar que las tres vistas
  (`ContentView`, `TurnoView`, panel y sheet) compilan sin errores.

## 3. Android (app del alumno)

- [x] 3.1 En `android/TurnoClase/turnoclase/src/main/java/com/jaureguialzo/turnoclase/viewmodel/ConexionViewModel.kt`:
  en `abandonarCola()`, limpiar `codigoAulaActual = ""`; verificar la compilación con
  `./gradlew assembleDebug` en `android/TurnoClase/`.
- [x] 3.2 En `android/TurnoClase/turnoclase/src/main/java/com/jaureguialzo/turnoclase/ui/components/HistoricoPanel.kt`:
  `FilaAulaHistorico` acepta `esActual: Boolean = false`; la caja del código pasa a
  `Rojo` con texto blanco cuando `esActual` (y `Gris` + texto negro en caso contrario); `HistoricoContenido`
  acepta `codigoActual: String = ""` y pasa `esActual = (aula.codigo == codigoActual)` a cada fila; verificar
  con `./gradlew assembleDebug`.
- [x] 3.3 En `android/TurnoClase/turnoclase/src/main/java/com/jaureguialzo/turnoclase/ui/components/HistoricoPanel.kt`
  (el componible `HistoricoPanel`), `ui/screens/HistoricoAulasScreen.kt`,
  `ui/screens/PantallaInicialScreen.kt` y `ui/screens/TurnoScreen.kt`: pasar `codigoActual: vm.codigoAulaActual`
  a `HistoricoPanel`, `HistoricoContenido` y `HistoricoAulasScreen` (call sites); verificar con `./gradlew assembleDebug`.

## 4. Verificación conjunta

- [x] 4.1 Resaltado en las 3 apps: con un aula conectada, el badge del código del aula actual aparece en
  `#EC4338` con texto blanco en el panel y en el sheet/offcanvas; el resto de badges siguen grises
  (Vue: build + tests escritos; iOS/Android: `xcodebuild`/`./gradlew assembleDebug`).
- [x] 4.2 Desconexión: tras pulsar el botón de salir del aula, ninguna fila aparece resaltada (todas grises)
  en las 3 apps; tras cambiar de aula desde el histórico, el badge rojo se mueve al aula nueva.

## Workflow follow-up

- Tras validar la implementación en las tres apps, archivar el change con
  `openspec archive resaltado-aula-actual --store turnoclase-specs` (antes de eso, verificar con
  `openspec validate resaltado-aula-actual --store turnoclase-specs`).
