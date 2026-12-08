# Design — Migrar AGENTS.md a specs funcionales

## Context

Ver proposal.md (Why). El `specs/` repo era un store local sin registrar y una sola `openspec/config.yaml`; los requisitos del proyecto estaban repartido en ficheros AGENTS.md por sub-repositorio, desactualizados respecto al código (p. ej. backend cita Hashids cuando el código usa Sqids, android cita compileSdk 36 cuando el build usa 37). Ninguna de las funcionalidades compartidas por las apps Android, iOS y Vue tiene una fuente de verdad única, así que un cambio de funcionalidad en una app no se propaga a las otras.

## Goals / Non-Goals

**Goals:**
- Store `specs` registrado en la máquina (`openspec store register`), con el `openspec/config.yaml` ya en uso.
- 9 specs nuevos en granularidad funcional (`autenticacion-anonima`, `generacion-de-codigos`, `modelo-de-datos`, `gestion-de-aulas`, `cola-de-turnos`, `historial-de-aulas`, `sitio-web`, `recursos-compartidos`, `estructura-del-proyecto`), cada uno con requisitos testeables (GIVEN/WHEN/THEN).
- Cada `AGENTS.md` de sub-repositorio queda como guía operativa mínima (stack, comandos, estructura, commits) que referencia los specs de los que depende.
- Root `AGENTS.md`/`README.md` actualizados (sin Arduino, con el tema del store).

**Non-Goals:**
- No cambiar código de producción, ni abrir/cerrar tareas de funcionalidad del producto.
- No reescribir ni migrar `private/` — queda excluido (solo rutas, nunca contenido).
- No migrar `arduino/` — el repo se ha eliminado; solo se eliminan referencias.
- No crear specs de `private/`.

## Decisions

**1. Fuente de verdad granular por funcionalidad, no por sub-repositorio.**
Alternativa: un spec por repo (backend/android/ios/vue/web/shared) como en el plan SDD previo.
Decisión: specs por funcionalidad transversal (`autenticacion-anonima`, `modelo-de-datos`, `generacion-de-codigos`, `gestion-de-aulas`, `cola-de-turnos`, `historial-de-aulas`) + una por repo de contenido (`sitio-web`, `recursos-compartidos`) + una de monorepo (`estructura-del-proyecto`).
Razón: el problema declarado era que un cambio de funcionalidad no se propaga entre apps; un spec por repo repetaría la misma funcionalidad en 3-4 sitios.

**2. Registro del store standalone.**
Alternativa: dejar `specs/` como carpeta sin registrar y referenciar por ruta relativa.
Decisión: `openspec store register specs/ --yes` (idem `specs`), así los comandos (`openspec list`, `status`, `instructions`, `show`, `validate`) funcionan desde cualquier directorio con `--store specs`.

**3. AGENTS.md = guía operativa mínima.**
Se eliminan del AGENTS.md los detalles funcionales ya cubiertos por los specs (p. ej. modelo de datos, flujo de turnos, contratos del backend) y se conserva lo que sigue siendo operativo: stack, comandos, estructura, convenciones de commits. La referencia se hace por ruta relativa (`../specs/openspec/specs/<capability>/spec.md`) para que cualquier sub-repo la lea sin depender de openspec en caliente.

**4. Sin specs de `private/`.**
Se refuerza la exclusión: `private/` solo se cita por ruta; los agentes nunca leen ni exponen su contenido.

**5. Sin Arduino.**
El repo ha desaparecido; se eliminan sus referencias en la raíz, README, AGENTS.md y el plan obsoleto en `.hermes/plans/`.

## Risks / Trade-offs

- [Riesgo: el AGENTS.md vuelve a acumular narrativa funcional a lo largo del tiempo] → Mitigación: en cada tarea de apply, la regla «la spec manda» se reescribe en cada AGENTS.md y se verifica antes de commitear.
- [Riesgo: los specs describen funcionalidades de las tres apps, que pueden divergir en detalle] → Mitigación: los specs fijan el comportamiento mínimo compartido; cada repo conserva sus detalles de implementación en su AGENTS.md o en el propio código.
- [Riesgo: deriva entre specs y código en el futuro] → Mitigación: la convención «specs primero» en el AGENTS.md y la revisión de coherencia como checklist antes de commit.

## Migration Plan

1. Store registrado (hecho: `openspec store register specs/ --yes`).
2. Specs creados en el change (hecho: 9 archivos bajo `specs/<capability-path>/spec.md`).
3. Adaptar los 6 AGENTS.md de sub-repositorio + raíz AGENTS.md + README; eliminar referencias a Arduino.
4. Commit por sub-repo (raíz + cada repo), con la convención de commits del config del store.

## Open Questions

- Ninguna bloqueante. Las tareas de apply resuelven detalles (p. ej. qué secciones del AGENTS.md viejo se conservan) en el momento de la edición.
