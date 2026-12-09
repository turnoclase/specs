# gestion-de-aulas Specification

## Purpose

Define el ciclo de vida del aula del profesor — creación, configuración (tiempo de espera, etiqueta, PIN), modo
 invitado y navegación entre aulas — de forma idéntica en Android, iOS y la web.

## Requirements

### Requirement: Crear un aula
El profesor SHALL poder crear un aula; al crearlo la app SHALL llamar a `nuevoCodigo` y crear un documento en
`profesores/{uid}/aulas` con `codigo`, `pin` aleatorio de 4 dígitos y `espera` inicial de 5 minutos.
La etiqueta no se escribe hasta que el profesor edita el aula.

#### Scenario: Profesor crea una aula nueva
- **WHEN** el profesor pide crear un aula
- **THEN** la app crea el documento de aula con el código devuelto por el backend y queda conectada a ella

### Requirement: Configurar tiempo de espera
El profesor SHALL poder cambiar el tiempo de espera (`espera`, en minutos) de su aula, que se aplica al cronómetro
de espera de los alumnos atendidos.

#### Scenario: Profesor cambia el tiempo de espera
- **WHEN** el profesor indica un nuevo tiempo de espera (p. ej. 3 minutos)
- **THEN** la app persiste `espera: 3` en el documento del aula

### Requirement: Etiquetar un aula
El profesor SHALL poder establecer una etiqueta descriptiva para su aula, persistida en el documento.

#### Scenario: Profesor edita la etiqueta
- **WHEN** el profesor escribe y confirma una etiqueta
- **THEN** la app persiste `etiqueta` en el documento del aula

### Requirement: PIN de invitado
El profesor SHALL ver el PIN de su aula (4 dígitos) que los invitados usar para unirse.

#### Scenario: Profesor consulta el PIN
- **WHEN** el profesor abre su aula
- **THEN** la app muestra el PIN del documento del aula

### Requirement: Modo invitado
Un invitado SHALL poder conectar a un aula introduciendo su código y PIN de 4 dígitos; en ese modo la app SHALL
conectar al aula sin ser su propietaria y SHALL conservar las credenciales hasta salir explícitamente.

#### Scenario: Invitado se conecta
- **WHEN** un invitado introduce código y PIN correctos
- **THEN** la app de invitado se conecta al aula y muestra su estado compartido

#### Scenario: Invitado sale
- **WHEN** el invitado cierra la sesión de modo invitado
- **THEN** la app descarta las credenciales guardadas y vuelve al propietario

#### Scenario: El invitado opera sobre la cola
- **WHEN** un invitado está conectado a un aula
- **THEN** la app muestra el estado compartido y permite operar sobre la cola; las acciones del propietario
  (etiquetar, tiempo de espera, añadir aulas, borrar y conectar a otra aula) se ocultan

### Requirement: Navegar entre aulas propias
El profesor SHALL poder navegar entre sus aulas (anterior/siguiente) sin crear una nueva.

#### Scenario: Profesor cambia de aula
- **WHEN** el profesor pulsa "siguiente" en sus aulas
- **THEN** la app conecta al siguiente aula propia
- **AND** si no queda ninguna aula siguiente, la navegación no crea ni modifica ninguna
  (la app permanece en el aula actual)

### Requirement: Borrar un aula
El profesor SHALL poder borrar un aula propia de su lista.

#### Scenario: Profesor borra un aula
- **WHEN** el profesor borra un aula
- **THEN** la app elimina el documento y reconecta al aula siguiente
