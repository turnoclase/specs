# estructura-del-proyecto Specification

## Purpose

Define la estructura del monorepo de TurnoClase (repositorios independientes), el lugar de la fuente de verdad
(el store `turnoclase-specs`) y las convenciones que gobiernan el desarrollo de cada sub-repositorio.

## Requirements

### Requirement: Sub-repositorios independientes
Cada sub-repositorio del proyecto SHALL ser un repositorio Git independiente (`backend/`, `android/`, `ios/`,
`vue/`, `web/`, `shared/`, `specs/`), operativo como unidad propia de versión.

#### Scenario: Estructura del monorepo
- **WHEN** se inspecciona el proyecto
- **THEN** cada sub-repositorio SHALL tener su propio `.git/` y su propio historial

### Requirement: Raíz con contenido mínimo
La raíz SHALL versionar únicamente la guía operativa (`AGENTS.md`), el `README.md`, la `LICENSE` y la
configuración de metadatos; todo lo demás (`private/`, `specs/`, sub-repositorios y ficheros de servidor local)
SHALL estar excluido del control de versiones raíz mediante `.gitignore` (`*`).

#### Scenario: Repo raíz
- **WHEN** se inspecciona el repositorio raíz
- **THEN** SHALL rastrear solo `AGENTS.md`, `README.md`, `LICENSE` y archivos de configuración de metadatos

### Requirement: Fuente de verdad en el store `turnoclase-specs`
Los requisitos del proyecto SHALL vivir en el store standalone `turnoclase-specs` (registrado en la máquina; carpeta `specs/`); cada sub-repositorio
SHALL conservar un `AGENTS.md` como guía operativa mínima que referencia los specs de los que depende.

#### Scenario: Agente consulta la estructura
- **WHEN** un agente lee el `AGENTS.md` de un sub-repositorio
- **THEN** encuentra un enlace al spec fuente correspondiente y la convención «la spec manda»

### Requirement: Protección de `private/`
Los agentes SHALL NO leer ni exponer el contenido de ningún fichero del repositorio `private/` (claves, certificados,
keystores...); solo se SHALL citar por ruta.

#### Scenario: Agente quiere usar un certificado
- **WHEN** un agente necesita un certificado de `private/`
- **THEN** SHALL citar la ruta del fichero y SHALL NO leer ni mostrar su contenido

### Requirement: Convenciones de commits
Cada sub-repositorio SHALL usar Conventional Commits (`tipo(alcance): descripción`), en español, con un commit por
funcionalidad cohesionada, subject de ≤72 caracteres y el trailer de coautoría LLM al final del mensaje.

#### Scenario: Commit por funcionalidad
- **WHEN** se completa una funcionalidad en un sub-repositorio
- **THEN** se crea un commit propio en ese repo con el formato indicado

### Requirement: Sin Arduino
El proyecto SHALL NO contener referencias a Arduino (el repositorio se ha eliminado).

#### Scenario: Inspección del monorepo
- **WHEN** un agente recorre el proyecto
- **THEN** no SHALL encontrar referencias a Arduino en la raíz ni en los sub-repositorios activos
