# historial-de-aulas Specification

## Purpose

Permite a las apps de alumno recordar, en cada dispositivo, las aulas visitadas, para que el alumno pueda volver
a ellas sin reintroducir el código.

## Requirements

### Requirement: Registro automático del historial
Cuando el alumno conecta a un aula, la app SHALL registrar esa aula (código + etiqueta) en el historial del
 dispositivo local, sin duplicar entradas ya registradas por código.

#### Scenario: Primera visita a una aula
- **WHEN** el alumno conecta a un aula nueva
- **THEN** la app añade una entrada (`código`, `etiqueta: ""`) al historial local

#### Scenario: Vuelta a un aula ya registrada
- **WHEN** el alumno conecta a un aula cuyo código ya existe en el historial
- **THEN** la app NO añade una segunda entrada y la existente se mantiene

### Requirement: Edición y borrado del historial
El alumno SHALL poder editar la etiqueta de una entrada y eliminarla del historial.

#### Scenario: Alumno etiqueta un aula visitada
- **WHEN** el alumno introduce una etiqueta en una entrada del historial
- **THEN** la app persiste la etiqueta asociada a esa entrada

#### Scenario: Alumno borra una entrada
- **WHEN** el alumno borra una entrada del historial
- **THEN** la entrada deja de aparecer en la lista de aulas visitadas

### Requirement: Persistencia del historial
El historial SHALL residir en almacenamiento local del dispositivo (no en el servidor) y SHALL sobrevivir a cierres
de la app.

#### Scenario: Alumno reinicia la app
- **WHEN** el alumno cierra y reabre la app
- **THEN** el historial de aulas visitadas se restaura íntegro

### Requirement: Cambiar de aula desde el histórico
Cuando el alumno selecciona una entrada del histórico en la pantalla de turno, la app SHALL desconectar la sesión del aula actual, eliminar su posición en la cola de ese aula y solicitar turno en el aula nueva, manteniéndose en la pantalla de turno.

#### Scenario: Selección de un aula distinta a la actual
- **WHEN** el alumno pulsa un aula del histórico en la pantalla de turno y ese aula no es la actual
- **THEN** la app cierra la sesión del aula anterior, borra su entrada de cola y solicita turno en el aula elegida

#### Scenario: aula ya conectado
- **WHEN** el alumno pulsa el aula del que ya está conectado
- **THEN** la app no realiza cambios (no borra su posición ni solicita turno de nuevo)

#### Scenario: Persistencia del aula elegida
- **WHEN** el alumno cambia de aula desde el histórico
- **THEN** el código del aula elegida queda persistido localmente como el aula actual del dispositivo
