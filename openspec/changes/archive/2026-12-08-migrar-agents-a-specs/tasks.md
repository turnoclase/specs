# Tasks — Migrar AGENTS.md a specs funcionales

Referencia: design.md (Decisions) y specs/ (la fuente de verdad en `openspec/specs/<capability>/spec.md`).

## 1. Store y specs (creado durante la captura del plan)

- [x] 1.1 Store `specs` registrado en la máquina (`openspec store register specs/ --yes`) — verificar con `openspec store list --json`
- [x] 1.2 Capacidades creadas (9 `spec.md` bajo `specs/<capability-path>/`) — verificar con `openspec validate "migrar-agents-a-specs" --store specs`

## 2. Adaptar los AGENTS.md de los sub-repositorios

- [x] 2.1 `android/`: reescribir `AGENTS.md` como guía operativa mínima que enlace a los specs funcionales: `autenticacion-anonima`, `modelo-de-datos`, `gestion-de-aulas`, `cola-de-turnos`, `historial-de-aulas` — verificar que los enlaces a `../specs/openspec/specs/.../spec.md` existen y no se duplican reglas funcionales ya cubiertas por los specs
- [x] 2.2 `backend/`: reescribir `AGENTS.md` con guía operativa mínima que enlace a `generacion-de-codigos` y `modelo-de-datos`; corregir la deriva Hashids/Sqids — verificar que el spec y el código coinciden (Sqids, `minLength: 5`, `europe-west1`, App Check) y que los enlaces existen
- [x] 2.3 `ios/`: reescribir `AGENTS.md` con guía operativa mínima que enlace a `autenticacion-anonima`, `modelo-de-datos`, `gestion-de-aulas`, `cola-de-turnos`, `historial-de-aulas` — verificar enlaces y coherencia
- [x] 2.4 `vue/`: reescribir `AGENTS.md` con guía operativa mínima que enlace a los mismos 5 specs funcionales que android/ios (`autenticacion-anonima`, `modelo-de-datos`, `generacion-de-codigos`, `gestion-de-aulas`, `cola-de-turnos`, `historial-de-aulas`) — verificar enlaces y coherencia
- [x] 2.5 `web/`: reescribir `AGENTS.md` con guía operativa mínima que enlace a `sitio-web` — verificar enlaces
- [x] 2.6 `shared/`: reescribir `AGENTS.md` con guía operativa mínima que enlace a `recursos-compartidos` — verificar enlaces

## 3. Raíz y limpieza

- [x] 3.1 `AGENTS.md` raíz: eliminar la sección de Arduino (no existe), añadir el bloque "Store `specs`" (dónde mirar: el store registrado, ruta relativa del spec, convención «la spec manda») y actualizar la tabla de sub-repositorios (añadir `specs/`, quitar `arduino/`) — verificar con `cat` + `grep -i arduino` (sin coincidencias)
- [x] 3.2 `README.md` raíz: mencionar el store `specs` como fuente de verdad y el uso de los AGENTS.md — verificar con `cat`
- [x] 3.3 Eliminar referencias a Arduino del plan obsoleto en `.hermes/plans/2026-09-23_sdd-tdd-refactorizcion.md` — verificar con `grep -ri arduino` (sin coincidencias)

## 4. Verificación final

- [x] 4.1 `openspec validate "migrar-agents-a-specs" --store specs` — salida "is valid" sin errores
- [x] 4.2 `openspec status --change "migrar-agents-a-specs" --json --store specs` — todas las tareas `done`/`skipped`
- [x] 4.3 `git status` limpio en `private/` (sin modificaciones) — verificar con `git -C private status --porcelain`

## Workflow follow-up

- Commit por sub-repositorio (raíz + cada repo) al terminar cada funcionalidad, con la convención de commits del config del store (`operations.apply`).
- Archivar el change tras la aceptación (`openspec archive migrar-agents-a-specs --store specs`).
