# Spec Delta

## ADDED Requirements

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
