# modelo-de-datos Specification

## Purpose

Fija el esquema de Firestore compartido por todas las apps de TurnoClase, de modo que la misma funcionalidad se implemente de forma idéntica en Android, iOS y la web.

## Requirements

### Requirement: Documento de alumno
Cada alumno SHALL tener un documento en `alumnos/{uid}` con el campo `nombre` (string).

#### Scenario: Alumno se conecta a un aula
- **WHEN** la app de alumno conecta a un aula
- **THEN** escribe (merge) `{ nombre }` en `alumnos/{uid}` con el uid de la sesión anónima

### Requirement: Documento de aula del profesor
Cada aula SHALL ser un documento en `profesores/{uid}/aulas/{aulaId}` con los campos `codigo` (string, 5 caracteres, único), `timestamp` (Timestamp), `pin` (string, 4 caracteres) y `espera` (número, minutos).
El documento también SHALL soportar `etiqueta` (string) como campo opcional.

#### Scenario: Profesor crea una aula
- **WHEN** el profesor crea un aula
- **THEN** la app crea el documento con `codigo` generado por el backend, `pin` aleatorio de 4 caracteres y
  `espera` inicial de 5 minutos; `etiqueta` no se escribe hasta que el profesor edita el aula

#### Scenario: Profesor edita la etiqueta
- **WHEN** el profesor edita la etiqueta del aula
- **THEN** la app escribe `etiqueta` en el documento

### Requirement: Cola de alumnos
La cola de un aula SHALL ser una subcolección `profesores/{uid}/aulas/{aulaId}/cola` donde cada documento tiene `alumno` (string, uid del alumno) y `timestamp` (Timestamp).

#### Scenario: Alumno se encola
- **WHEN** el alumno se añade a la cola de un aula
- **THEN** se crea un documento en `cola` con su UID y el timestamp del servidor

### Requirement: Espera post-turno
El estado de espera de un alumno SHALL ser un documento en `profesores/{uid}/aulas/{aulaId}/espera/{alumnoUid}` con el campo `timestamp` (Timestamp).

#### Scenario: Alumno es atendido
- **WHEN** el profesor avanza la cola
- **THEN** se escribe `espera/{alumnoId}` con un `timestamp` del servidor

### Requirement: Contador global de aulas
El backend SHALL mantener en `total/aulas` un documento con el campo `contador` (número) que representa el total de aulas creadas hasta el momento.

#### Scenario: Nuevo código generado
- **WHEN** el backend genera un código de aula
- **THEN** incrementa `total/aulas.contador` dentro de una transacción y lo lee en la misma transacción

#### Scenario: Contador inexistente
- **WHEN** el documento `total/aulas` o su campo `contador` no existe
- **THEN** el backend SHALL crear el documento con `contador: 1`

### Requirement: Búsqueda de aulas por código
Las apps cliente SHALL poder localizar una aula por su código sin conocer el path completo, mediante una consulta `collectionGroup('aulas')` con filtro `codigo == XXXXX`.

#### Scenario: Alumno busca su aula
- **WHEN** el alumno introduzca un código de 5 caracteres
- **THEN** la app localiza el aula por su código y se suscribe a sus cambios
