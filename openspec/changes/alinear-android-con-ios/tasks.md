# Tasks

## 1. Alumno (Android) — modo dividido e histórico

- [ ] 1.1 Crear la detección de modo dividido (`android/.../ui/theme` o `ui/components`) — landscape + `screenWidthDp >= 600` — y extraer la geometría del círculo (tamaño `0.7`, desplazamiento óptico vertical/horizontal, botones `72dp`) en un composable compartido. Verificación: ambos layouts se renderizan sin errores y el círculo coincide con iOS.
- [ ] 1.2 Extraer el contenido del histórico en un panel reutilizable (cabecera + botón editar + lista con swipe a eliminar) y montarlo al lado izquierdo en el modo dividido de `PantallaInicialScreen` y de `TurnoScreen`. Verificación: `ModalBottomSheet` existente se mantiene en pantalla completa; el panel izquierdo se muestra en modo dividido.
- [ ] 1.3 En `ConexionViewModel`, añadir `cambiarDeAula(codigo)` al estilo de iOS (`desconectarListeners`, `eliminarPosicionActual`, `iniciarCarga`, `signInAnonymously` + `refrescarTokens`, `actualizarAlumno`, `encolarAlumno`). En `TurnoScreen`, al seleccionar una fila del panel histórico, llamar a `cambiarDeAula`; en `PantallaInicialScreen`, seleccionar solo rellena el código. Verificación: build pasa; cambiar de aula desde el panel histórico funciona sin recargar la app.

## 2. Profesor (Android) — modo dividido y cola

- [ ] 2.1 Extraer el contenido de la cola (cabecera + botón editar + lista + "Vaciar cola") en un panel reutilizable y montarlo al lado izquierdo en el modo dividido de `PantallaPrincipalScreen`. Verificación: bottom sheet existente se mantiene en pantalla completa; el panel izquierdo se muestra en modo dividido.

## 3. Verificación y commits

- [ ] 3.1 Ejecutar build de ambos módulos (`./gradlew assembleDebug` desde `TurnoClase/`). Verificación: ambos builds pasan sin errores.
- [ ] 3.2 Verificar manualmente en el emulador (portrait y landscape): Pantalla inicial + turno (alumno), pantalla principal (profesor), con y sin modo dividido. Verificación: comportamiento idéntico a iOS.
- [ ] 3.3 Generar un commit por flujo (alumno y profesor) en el repo `android/` en español, imperativo y con el trailer de coautoría del agente. Verificación: `git log` en `android/` muestra el commit.

## Workflow follow-up

- Ejecutar el change completo antes de archivarlo (ítems 1.1–3.3).
- Cerrar y archivar el change tras la revisión (`openspec archive` con `--store specs`).
