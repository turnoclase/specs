# cola-de-turnos Specification

## Purpose

Define cómo un alumno se une a un aula por código de 5 caracteres, espera su turno y reaccionar a cada estado
de la cola (en cola, es mi turno, espera, error), idénticamente en Android, iOS y la web.

## Requirements

### Requirement: Unirse a un aula por código
El alumno SHALL poder introducir un código de aula de 5 caracteres y unirse al aula correspondiente.

#### Scenario: Código válido
- **WHEN** el alumno escribe un código de 5 caracteres de un aula existente
- **THEN** la app busca la aula y muestra su estado (cargando)

#### Scenario: Aula no encontrada
- **WHEN** el código no corresponde a ninguna aula existente
- **THEN** la app muestra un error "Aula no encontrada"

### Requirement: Encolado idempotente
Si el alumno aún no está en la cola, la app SHALL añadirlo con su UID y el timestamp del servidor; si ya está,
la app SHALL NO duplicar la entrada.

#### Scenario: Primera encolada
- **WHEN** el alumno pasa por el flujo de conexión sin estar en la cola
- **THEN** la app crea su entrada en `cola`

#### Scenario: Ya en la cola
- **WHEN** el alumno vuelve a disparar el flujo sin ser atendido
- **THEN** la app muestra su posición en lugar de crear otra entrada

### Requirement: Posición y turno en pantalla
La app SHALL mostrar la posición del alumno en la cola; cuando quede un solo documento de cola, SHALL mostrar
"es tu turno".

#### Scenario: Hay alumnos delante
- **WHEN** el alumno tiene posiciones delante en la cola
- **THEN** la app muestra `enCola` con su número de posición

#### Scenario: Es mi turno
- **WHEN** ya no hay nadie delante del alumno en la cola
- **THEN** la app muestra "es tu turno"

### Requirement: Cronómetro de espera tras el turno
Tras ser atendido, la app SHALL mostrar un cronómetro de espera calculado a partir del `espera` del aula (minutos
× 60 segundos); al agotarse, SHALL volver a permitir pedir el turno.

#### Scenario: Alumno atendido con tiempo de espera
- **WHEN** el profesor avanza la cola y el alumno es atendido y el aula tiene tiempo de espera > 0
- **THEN** la app muestra "esperando" con el cronómetro en marcha

#### Scenario: Espera agotada
- **WHEN** el cronómetro de espera llega a cero
- **THEN** la app pasa a "volver a empezar" y muestra el botón para pedir el turno de nuevo

### Requirement: Cancelar la sesión de cola
El alumno SHALL poder cancelar su turno: la app SHALL borrar su entrada de la cola y volver a la pantalla de conexión.

#### Scenario: Alumno cancela
- **WHEN** el alumno pulsa cancelar durante el turno
- **THEN** la app elimina su documento de `cola` y vuelve a la pantalla de conexión

### Requirement: Persistencia de credenciales entre arranques
La app SHALL persistir el código y el nombre del alumno entre sesiones (almacenamiento local del dispositivo)
y restaurarlos al abrirse.

#### Scenario: Alumno reabre la app
- **WHEN** el alumno reabre la app y existe un aula guardada
- **THEN** la app restaura el código y el nombre guardados en la pantalla inicial, y el alumno debe volver a
  pulsar conectar para restablecer la sesión en la cola

### Requirement: Errores de conexión
La app SHALL mostrar un error de conexión si Firebase no responde o la búsqueda falla.

#### Scenario: Firestore inaccesible
- **WHEN** la consulta falla o expira el límite de tiempo (~10 s)
- **THEN** la app muestra un estado de error "Error de conexión"
