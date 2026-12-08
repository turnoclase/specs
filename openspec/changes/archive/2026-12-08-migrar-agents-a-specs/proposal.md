# Proposal — Migrar los AGENTS.md a specs funcionales

## Why

TurnoClase se controla hoy mediante un fichero AGENTS.md por sub-repositorio. Es una fuente de verdad pobre: las
guías se han quedado desactualizadas respecto al código (p. ej. `backend` cita Hashids cuando el código usa Sqids,
y `android` cita `compileSdk 36` cuando el build usa `37`), no hay trazabilidad entre las apps y una funcionalidad
compartida (p. ej. el turno del alumno) no tiene una única fuente de verdad: al cambiarla en iOS no se refleja en
Android ni en la web. Queremos que todo lo funcional viva en specs detallados del store `specs/`, compartidos por
todas las aplicaciones, para poder actualizarlas a la vez.

## What Changes

- El repo `specs/` se configura como **store standalone** de OpenSpec en la máquina del agente.
- Se crean **specs funcionales granulares** en `openspec/specs/<capability>/spec.md` (9 capacidades nuevas),
  una por funcionalidad o por repo contenido, con requisitos testables (GIVEN/WHEN/THEN).
- Cada `AGENTS.md` de sub-repositorio queda como **guía operativa mínima** (stack, comandos, estructura, commits)
  que referencia los specs de los que depende. La lógica funcional vive en el spec, no en el AGENTS.md.
- El `AGENTS.md` raíz (y el README raíz si corresponde) se actualizan: alcance histórico sin Arduino,
  registro y uso del store, y convención «la spec manda».
- Arduino desaparece: se eliminan sus referencias (el repositorio se ha borrado).
- `private/` queda excluido por completo: solo se referencia por ruta, nunca exponiendo contenido.

## Capabilities

### New Capabilities

- `autenticacion-anonima`: autenticación anónima de Firebase que usan todas las apps cliente (Android, iOS, Vue).
- `modelo-de-datos`: esquema de Firestore compartido (`alumnos`, `profesores/{uid}/aulas/{aulaId}`, `cola`, `espera`).
- `generacion-de-codigos`: contrato de la Cloud Function callable `nuevoCodigo` (App Check, contador global, código de 5 caracteres).
- `gestion-de-aulas`: ciclo de vida del aula del profesor (crear, configurar tiempo de espera, etiqueta, PIN, modo invitado).
- `cola-de-turnos`: comportamiento del alumno (unirse a un aula por código, cola, posición, turno, cronómetro de espera, cancelar/reconectar).
- `historial-de-aulas`: historial local del alumno de las aulas visitadas.
- `sitio-web`: sitio estático Jekyll (`web/`) — páginas, i18n, despliegue.
- `recursos-compartidos`: recursos gráficos y diagramas (`shared/`).
- `estructura-del-proyecto`: estructura del monorepo (sub-repos Git independientes, raíz, convenciones).

### Modified Capabilities

- Ninguna: no existe ninguna spec en el store hoy.

## Impact

- **Código afectado:** ninguno (es una migración de documentación/especificación). Los specs deben fijar la
  realidad del código; cualquier discrepancia se corrige en el spec, no en la funcionalidad.
- **Consumidores:** `android/`, `ios/`, `vue/` (usan `autenticacion-anonima`, `modelo-de-datos`,
  `generacion-de-codigos`, `gestion-de-aulas`, `cola-de-turnos`, `historial-de-aulas`);
  `web/` (sitio-web); `shared/` (recursos-compartidos); raíz (estructura-del-proyecto).
- **`private/`:** sin cambios ni lectura; solo se cita por ruta.
