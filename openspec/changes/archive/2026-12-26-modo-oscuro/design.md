# Design

## Context

Las apps Vue (`turnoclase` y `turnoclaseprofesor`) hoy pintan todo con blanco fijo (`background: white`) y texto de gris oscuro (`#333`, `#666`, `#888`), sin `prefers-color-scheme` ni `color-scheme`. Los paneles izquierdos de modo dividido (histórico/cola) tienen su propio `background: white`. iOS y Android ya implementan el criterio objetivo: fondo del sistema (negro en oscuro), paneles dibujados sobre ese fondo, círculo y texto sobre él inalterados, badges y botones de marca sin cambios. Ver proposal.md - Why.

## Goals / Non-Goals

**Goals:**
- Ambas apps web aplican la preferencia de modo oscuro del sistema en cuanto a fondo y a todas las superficies/textos fuera del círculo.
- Identidad visual intacta del círculo y de todo lo que se dibuja sobre él.

**Non-Goals:**
- No tocar iOS/Android (verificación sólo lectura) ni el backend.
- No añadir un selector manual de tema ni animaciones de transición.
- No introducir paquetes nuevos (tema Bootstrap, etc.).

## Decisions

- **`prefers-color-scheme: dark` para todo, sin interruptor manual**: es exactamente el criterio de iOS (`.systemBackground`) y Android (`isSystemInDarkTheme()`), que mandan sobre la spec. Alternativa considerada: un toggle en `localStorage` — se descarta porque cambia el comportamiento de las apps ya existentes y rompe la consistencia entre plataformas.
- **Tokens semánticos en `main.scss`** (`--bg`, `--surface`, `--text`, `--text-muted`, `--border`, `--overlay`) con override en el media query, además de las variables de marca existentes: mantiene el patrón CSS-var actual de la app y evita dispersar literal `white`/`#333` por cada componente. Alternativa considerada: solo overrides Bootstrap `--bs-*` — se descarta como solución única porque los tokens propios (bordes del panel, hover, badge) no existen en Bootstrap.
- **Overrides Bootstrap con variables `--bs-*` dentro del media query** (`body`/`font-color`, `.form-control`, `.form-select`, `.list-group-item`, `.btn-close`, `text-muted`, `.btn-outline-secondary`, badges): Bootstrap 5 lee sus variables, así que cambiarlas en el media query basta sin `!important`. Alternative considerada: importar un tema oscuro de terceros — se descarta por añadir dependencia por una sola función.
- **Panel izquierdo dibujado sobre el fondo de pantalla** (sin fondo blanco propio, como Android/iOS); separador y bordes neutros claros en oscuro. El offcanvas/modal conservan una superficie oscura (`#1a1a1a`) para distinguirlos del fondo y mantener el contraste de sus textos.
- **Meta `color-scheme`/`theme-color` en `index.html`** (ambas apps): habilita el pintado nativo oscuro (controles de formulario, barras de desplazamiento) y evita que el navegador fuerce un fondo claro tras el viewport en pantallas oscuras.
- **Test e2e de modo oscuro** (`e2e/modo-oscuro.spec.ts` por app): contexto Playwright `colorScheme: 'dark'`; verifica que el fondo de pantalla es negro, el texto de los paneles es claro y el círculo (gris/amarillo) y su contenido no cambian. Corre con el harness e2e estándar de la app.
- **Duplicar el cambio en ambas apps** (`turnoclase` y `turnoclaseprofesor`): los componentes se duplican intencionadamente por diseño del repo; no hay paquete compartido. El CSS es idéntico; las vistas varían solo en sus estilos propios.

## Risks / Trade-offs

- [Riesgo] Precedencia de estilos en componentes Vue con `<style scoped>`: si un `white`/`#333` sobrevive en algún componente, se verá en oscuro → Mitigación: grep exhaustivo de `white`/`#333`/`#666`/`#888`/`#999`/`#bbb` en las vistas y componentes de ambas apps y sustitución por variables; verificación visual en ambos modos.
- [Riesgo] Flujo de navegación del teclado en modo oscuro (inputs pills blancos dentro del círculo) → Mitigación: inputs y textos sobre el círculo no se tocan (verificados en las capturas iOS).
- [Riesgo] `color-scheme: dark` puede cambiar el color nativo de ajustes que no hemos definido (scrollbar, `<input>` base) → Mitigación: redefinición explícita de `body`/`.form-control`/`.form-select` en el media query; verificación visual.
- [Riesgo] El nuevo test e2e de modo oscuro necesita el harness estándar (vite preview + emuladores), igual que el resto → Mitigación: se ejecuta con la misma configuración y puede seguir la misma documentación de precondiciones.

## Migration Plan

1. `main.scss` + `index.html` de ambas apps (tokens + media query + metas).
2. Vistas y componentes de ambas apps (sustitución por variables; panel izquierdo sobre el fondo; offcanvas/modal con superficie oscura).
3. Verificación visual en ambos modos (alumno: pantalla inicial + turno; profesor: pantalla principal) en horizontal y vertical; `type-check` y `build` de ambas apps.

Rollback: revert del commit en `vue/` (las dos apps); sin cambios de datos ni de backend.

