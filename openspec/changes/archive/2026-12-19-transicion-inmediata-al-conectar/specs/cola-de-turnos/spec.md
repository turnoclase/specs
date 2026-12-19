# Spec Delta

## MODIFIED Requirements

### Requirement: Unirse a un aula por código
El alumno SHALL poder introducir un código de aula de 5 caracteres y unirse al aula correspondiente. Al pulsar el botón de conectar, la app SHALL cambiar inmediatamente a la pantalla de turno y mostrar el estado de carga, sin esperar a que se complete la conexión.

#### Scenario: Código válido
- **WHEN** el alumno pulsa el botón de conectar con un código de aula de 5 caracteres de un aula existente
- **THEN** la app cambia de pantalla inmediatamente, muestra la carga y busca el aula en segundo plano

#### Scenario: Transición inmediata con conexión inestable
- **WHEN** el alumno pulsa el botón de conectar con una conexión inestable o inexistente
- **THEN** la pantalla de carga se muestra de inmediato, sin esperar a la respuesta de los servidores

#### Scenario: Fallo de conexión tras la carga
- **WHEN** la conexión falla o expira el límite de tiempo después de la navegación
- **THEN** la pantalla de turno muestra un error de conexión con la opción de reintentar

#### Scenario: Aula no encontrada
- **WHEN** el código no corresponde a ninguna aula existente
- **THEN** la app muestra en la pantalla de turno un error "Aula no encontrada"
