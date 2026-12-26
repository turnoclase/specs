# modo-oscuro Specification

## Purpose

Define el comportamiento visual de modo oscuro de todas las apps de TurnoClase (iOS, Android y las dos apps web Vue): fondo de pantalla y elementos fuera del círculo principal adaptan, mientras el círculo principal y su contenido permanecen idénticos.

## Requirements

### Requirement: Tema según la preferencia del sistema
Todas las apps de TurnoClase (alumno y profesor, en iOS, Android y web) SHALL seguir la preferencia de modo oscuro del sistema, sin ningún selector manual de tema.

#### Scenario: Activación por el sistema
- **WHEN** el sistema operativo está en modo oscuro
- **THEN** la app muestra el fondo oscuro; el usuario no puede cambiarlo manualmente

#### Scenario: Cambio de tema en vivo
- **WHEN** el usuario cambia la preferencia del sistema entre claro y oscuro
- **THEN** la app refleja el cambio sin reiniciarse

### Requirement: Fondo de pantalla adaptado
El fondo de pantalla SHALL cambiar de blanco (modo claro) a negro puro (modo oscuro) en todas las apps.

#### Scenario: Fondo en modo claro
- **WHEN** el sistema está en modo claro
- **THEN** el fondo de pantalla es blanco

#### Scenario: Fondo en modo oscuro
- **WHEN** el sistema está en modo oscuro
- **THEN** el fondo de pantalla es negro (`#000000`)

### Requirement: Círculo principal sin cambios
El círculo principal (gris en el alumno, amarillo en el profesor) SHALL conservar su color en ambos modos, así como todo el contenido que se dibuja sobre él (etiquetas, inputs, texto del estado, nombre del alumno, icono de fondo tenue).

#### Scenario: Círculo en modo oscuro
- **WHEN** el sistema está en modo oscuro
- **THEN** el círculo principal y todo su contenido permanecen idénticos al modo claro

### Requirement: Superficies fuera del círculo adaptan fondo y texto
Los elementos fuera del círculo principal (panel izquierdo, listas, offcanvas/sheet, modales, cabeceras, divisores y textos de las listas) SHALL cambiar fondo y color de texto en modo oscuro: fondo oscuro y texto claro legible.

#### Scenario: Panel izquierdo en modo oscuro
- **WHEN** la app está en modo oscuro y el panel izquierdo es visible (modo dividido)
- **THEN** el panel no usa fondo blanco: usa fondo oscuro y texto claro

#### Scenario: Offcanvas o modal en modo oscuro
- **WHEN** la app está en modo oscuro y se despliega el offcanvas/sheet o un modal
- **THEN** su fondo es oscuro y su texto es claro

### Requirement: Colores de marca sin cambios
Los colores de marca (azul `#1076B9`, rojo `#EC4338`, amarillo `#FEC52E`, gris `#DFE2E6`) y los colores de los botones de marca (incluyendo el resaltado rojo del aula actual) SHALL NO cambiar en modo oscuro; únicamente cambian el fondo general y los elementos de superficie fuera del círculo.

#### Scenario: Botones de marca en modo oscuro
- **WHEN** el sistema está en modo oscuro
- **THEN** los botones de color y las superficies circulares conservan sus colores originales y su texto
