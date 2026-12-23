# tests-de-aplicaciones Specification

## Purpose

Define el sistema de pruebas de TurnoClase: dos flujos separados y documentados — tests auténticos
(contra la suite de emuladores de Firebase en local) y un flujo especial demo/capturas de pantalla
(Fastlane, sin red) — con tests unitarios y feature tests de UI para las aplicaciones de Android,
iOS y Vue.

## Requirements

### Requirement: Test auténtico contra emuladores de Firebase
Las aplicaciones SHALL operar en modo de test conectándose a la suite de emuladores de Firebase
(Auth, Firestore y Functions) ejecutándose en el entorno local, nunca al proyecto de producción.

#### Scenario: Sesión de Auth contra el emulador
- **WHEN** un test auténtico inicia sesión anónimamente
- **THEN** la app valida el token contra el emulador de Auth, no contra el proyecto de producción

#### Scenario: Datos contra el emulador de Firestore
- **WHEN** un test lee o escribe datos de aulas, colecciones de cola o alumnos
- **THEN** las operaciones se ejecutan contra el emulador de Firestore y no contra la instancia de producción

#### Scenario: Generación de código contra el emulador de Functions
- **WHEN** un test solicita un nuevo código de aula
- **THEN** la función `nuevoCodigo` se ejecuta en el emulador de Functions local

### Requirement: Permiso de red local en Android 17
Las aplicaciones SHALL declarar y solicitar `ACCESS_LOCAL_NETWORK` en builds de debug/test (conectar a los
emuladores locales) cuando se orienten a Android 17 (SDK 37) o superior. En builds de release no lo SHALL solicitar
(conectan a Firebase de producción, sin acceso a la red local).

#### Scenario: Otorgamiento automático en tests
- **WHEN** un test auténtico se ejecuta en Android 17 (SDK 37) o superior
- **THEN** el test otorga `ACCESS_LOCAL_NETWORK` a la app antes de lanzarla, y la app lo solicita en tiempo de ejecución si no fue otorgado

#### Scenario: Desactivado en SDK 36 o anteriores
- **WHEN** un test auténtico o una app de debug se ejecutan en SDK 36 o anterior
- **THEN** no se solicita `ACCESS_LOCAL_NETWORK` (no existe ni es necesario) y el flujo funciona con `INTERNET`

### Requirement: Tests unitarios sin red
Las aplicaciones SHALL incluir tests unitarios que ejerciten su lógica pura sin depender de red ni
de Firebase.

#### Scenario: Suite unitaria offline
- **WHEN** se ejecuta la suite de tests unitarios de una aplicación
- **THEN** los tests pasan sin conexión a Internet ni a Firebase

#### Scenario: Cobertura de la lógica pura
- **WHEN** se revisa la suite de tests unitarios
- **THEN** los tests cubren el histórico de aulas (Android e iOS), la geometría del círculo, los
  nombres aleatorios, la lógica de operadores opcionales y los stores/composables de las apps web

### Requirement: Feature tests de UI contra la suite de emuladores
Las aplicaciones SHALL incluir tests de UI que ejerciten los flujos alumno y profesor de punta a
punta contra la suite de emuladores de Firebase.

#### Scenario: Flujo alumno de punta a punta
- **WHEN** se ejecuta el test de UI del alumno
- **THEN** la app se conecta al emulador, entra al aula y muestra el turno correctamente

#### Scenario: Flujo profesor de punta a punta
- **WHEN** se ejecuta el test de UI del profesor
- **THEN** el profesor puede crear un aula (vía Functions), encolar y atender alumnos contra el emulador

### Requirement: Flujo especial de demo/capturas de pantalla
La app SHALL ofrecer un flujo especial de demostración que permite capturar las capturas de pantalla
(Fastlane) sin red ni emuladores de Firebase, aislado del flujo auténtico de tests.

#### Scenario: Modo demo al lanzar
- **WHEN** la app se lanza con el modo demo activo
- **THEN** la app muestra datos de muestra y ningún test depende de la red real

#### Scenario: Aislar el modo demo del flujo auténtico
- **WHEN** se ejecuta cualquier test auténtico
- **THEN** la app NO se encuentra en modo demo, y viceversa

### Requirement: Documentación de ambos flujos
Los dos flujos (test auténtico y modo demo/capturas) SHALL estar documentados en el AGENTS.md de cada
sub-repositorio, con sus comandos y precondiciones.

#### Scenario: Documentación actualizada
- **WHEN** un desarrollador o agente abre el sub-repositorio
- **THEN** encuentra los dos flujos documentados con sus comandos y precondiciones
