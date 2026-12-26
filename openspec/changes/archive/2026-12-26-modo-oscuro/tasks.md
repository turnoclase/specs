# Tasks

## 1. Vue: configuración base y metas (ambas apps)

- [x] 1.1 Añadir tokens semánticos (`--bg`, `--surface`, `--text`, `--text-muted`, `--border`, `--hover`) en `:root` de `main.scss` y su override en `@media (prefers-color-scheme: dark)` (junto a body/html background y color), además de overrides de las variables Bootstrap (`--bs-body-bg`, `--bs-body-color`, `--bs-border-color`, `--bs-secondary-bg`, `--bs-text-muted`, tint de `.btn-close` y `.btn-outline-secondary`, fondo y color de `.form-control`/`.form-select`, borde/fondo de `.list-group-item`); verificar `main.scss` compila en ambas apps con `npm run build`.
- [x] 1.2 Añadir `<meta name="color-scheme" content="light dark">` y `<meta name="theme-color" content="#ffffff" media="(prefers-color-scheme: light)">` y `<meta name="theme-color" content="#000000" media="(prefers-color-scheme: dark)">` en `index.html` de `turnoclase/` y `turnoclaseprofesor/`; verificar que ambas metas aparecen en el HTML servido por `npm run preview`.

## 2. Vue: app del alumno

- [x] 2.1 Sustituir los colores literales fuera del círculo por tokens semánticos en `ConexionView.vue`, `TurnoView.vue`, `HistoricoView.vue`, `HistoricoPanel.vue`, `App.vue` y `AnimacionPuntos.vue` (manteniendo intactos círculo, inputs pills, etiquetas y textos sobre el círculo); panel izquierdo sin fondo blanco (dibujado sobre el fondo), divisor y separadores adaptados, variantes de hover/código badge sin tocar; offcanvas dibujado con `--surface`; verificar grep de `white`/`#333`/`#666`/`#888`/`#999`/`#bbb` residual en código fuera del círculo y build OK.
- [x] 2.2 Crear `e2e/modo-oscuro.spec.ts` (Playwright, contexto `colorScheme: 'dark'`): verifica que `.pantalla-completa` tiene fondo negro, que el texto del panel izquierdo y la cabecera son claros (legibles) y que `.circulo-principal` mantiene su fondo (gris `#DFE2E6`) y sus contenidos; verificar que `npm run test:e2e` pasa en `turnoclase/`.
- [x] 2.3 Revisión visual en ambos modos (claro y oscuro) en horizontal y vertical; verificar en el navegador que el panel izquierdo y el offcanvas se ven correctos en oscuro y sin cambios en claro.

## 3. Vue: app del profesor

- [x] 3.1 Sustituir los colores literales fuera del círculo por tokens semánticos en `ProfesorView.vue`, `ColaPanel.vue`, `ListaColaAlumnos.vue`, `MenuAccionesAula.vue`, `DialogoConexion.vue`, `DialogoEtiqueta.vue`, `DialogoTiempoEspera.vue`, `App.vue` y `AnimacionPuntos.vue` (manteniendo intactos botón cola, círculo amarillo y su contenido); verificar grep residual y build OK.
- [x] 3.2 Crear `e2e/modo-oscuro.spec.ts` (Playwright, contexto `colorScheme: 'dark'`): verifica fondo negro, texto claro del panel izquierdo y círculo amarillo con su contenido sin cambios; verificar que `npm run test:e2e` pasa en `turnoclaseprofesor/`.
- [x] 3.3 Revisión visual en ambos modos (claro y oscuro) en horizontal y vertical; verificar en el navegador que el panel izquierdo (cola), offcanvas y modales se ven correctos en oscuro y sin cambios en claro.

## 4. iOS y Android: verificación de cumplimiento (sin cambios de código)

- [x] 4.1 Verificar Android (alumno y profesor): fondo `colorScheme.background` + `values-night/styles.xml` negro en oscuro; paneles sobre el fondo con texto claro; círculo (`Gris`/`Amarillo`) y texto sobre él sin cambios; verificar revisión de código y capturas del modo oscuro; si algo no cumple, anotarlo como issue (no corregir aquí).
- [x] 4.2 Verificar iOS (alumno y profesor): fondo `.systemBackground` en oscuro; paneles sobre el fondo con texto claro; círculo (`gris`/`amarillo`) y texto sobre él sin cambios; verificar revisión de código y capturas del modo oscuro; si algo no cumple, anotarlo como issue (no corregir aquí).

## 5. Documentación y verificación final

- [x] 5.1 Actualizar `vue/AGENTS.md` (sección de diseño de UI / modo oscuro) documentando el criterio de modo oscuro; verificar que la documentación refleja la nueva convención.
- [x] 5.2 `npm run type-check` y `npm run build` en `turnoclase/` y `turnoclaseprofesor/`; verificar que ambas apps compilan sin errores.

## Workflow follow-up

- Archive the change after the project's review requirements are satisfied.
- Verify the archived result.
