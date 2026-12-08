# recursos-compartidos Specification

## Purpose

Almacena los recursos gráficos, diagramas y materiales de documentación compartidos por todas las apps de TurnoClase.

## Requirements

### Requirement: Organización de directorios
El repositorio SHALL contener `01_artwork/` (icono y marketing), `02_diagramas/` (modelo de datos y arquitectura)
y `04_migracion_v4/` (capturas de la migración).

#### Scenario: Estructura del repositorio
- **WHEN** se navega por el repositorio
- **THEN** las carpetas SHALL existir con ese nombre y su contenido

### Requirement: Diagramas fuente y exportación
Los diagramas SHALL mantenerse en formato `.graffle` (fuente) y SHALL incluir el PDF de exportación en el mismo directorio.

#### Scenario: Diagrama con PDF asociado
- **WHEN** un diagrama de `.graffle` se actualiza
- **THEN** el PDF correspondiente SHALL regenerarse en el mismo directorio

### Requirement: Convenciones de nombres
Las capturas de pantalla del simulador SHALL nombrarse con el formato `Simulator Screenshot - <dispositivo> - <fecha>.png`.

#### Scenario: Captura nueva
- **WHEN** se añade una captura de simulador
- **THEN** su nombre SHALL seguir el formato estándar Xcode

### Requirement: Sin edición directa de diagramas
Los diagramas `.graffle` SHALL NO modificarse desde un agente; los PDF SHALL regenerarse únicamente desde la fuente.

#### Scenario: Agente intenta editar un diagrama
- **WHEN** un agente intenta editar un `.graffle`
- **THEN** el agente SHALL NO escribir en la fuente ni en el PDF exportado
