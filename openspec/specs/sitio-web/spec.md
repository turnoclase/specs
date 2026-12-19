# sitio-web Specification

## Purpose

Define el sitio web estático de TurnoClase (Jekyll + Firebase Hosting) que informa a profesores y alumnos sobre la
aplicación, en inglés, español y euskera.

## Requirements

### Requirement: Contenido del sitio
El sitio SHALL publicar la página principal, la página de información para profesores y la política de privacidad,
junto con una página 404.

#### Scenario: Página principal disponible
- **WHEN** un visitante abre el sitio
- **THEN** la página principal SHALL cargar con el contenido principal del proyecto

#### Scenario: Enlace a privacidad desde la página principal
- **WHEN** un visitante navega por el sitio
- **THEN** la política de privacidad SHALL estar accesible desde el contenido del sitio

### Requirement: Internacionalización
El sitio SHALL servir contenido en inglés, español y euskera (`en`/`es`/`eu`) mediante el plugin
`jekyll-multiple-languages-plugin`; las imágenes SHALL quedar excluidas de las localizaciones.

#### Scenario: Cambio de idioma
- **WHEN** un visitante abre la página en español
- **THEN** el contenido SHALL renderizarse en español

#### Scenario: Euskera disponible
- **WHEN** un visitante abre la página en euskera
- **THEN** el contenido SHALL renderizarse en euskera

#### Scenario: Inglés por defecto
- **WHEN** un visitante abre el sitio sin preferencia de idioma
- **THEN** el contenido SHALL servirse en inglés

### Requirement: Entorno de desarrollo
El desarrollo y la generación del sitio SHALL realizarse dentro de Docker (`make build`/`make serve`), sin tocar
`Gemfile.lock` a mano.

#### Scenario: Previsualización local
- **WHEN** un agente pulsa `make serve`
- **THEN** el sitio SHALL servirse en `http://localhost:4000`

### Requirement: Despliegue
El despliegue SHALL realizarse mediante `make deploy` hacia Firebase Hosting (proyecto `turnoclase-eu`), solo desde
el equipo con autenticación a Firebase.

#### Scenario: Despliegue manual
- **WHEN** se ejecuta `make deploy` desde el equipo autorizado
- **THEN** el sitio SHALL publicarse en Firebase Hosting
