# autenticacion-anonima Specification

## Purpose

Las aplicaciones cliente de TurnoClase operan sin cuentas propias: se autentican con sesión anónima de Firebase para identificar a cada usuario en tiempo real, de forma idéntica en Android, iOS y la web.

## Requirements

### Requirement: Sesión anónima antes de operar
Cada app cliente SHALL autenticarse con Firebase Auth (sign-in anónimo) antes de leer o escribir datos, y SHALL usar el UID obtenido para asociar al usuario actual a sus datos.

#### Scenario: Primera conexión
- **WHEN** el alumno inicia sesión al conectar a un aula
- **THEN** la app obtiene un UID anónimo y lo usa para actualizar su registro en `alumnos/{uid}`

#### Scenario: Fallo de autenticación
- **WHEN** la respuesta de Firebase no llega en el límite de tiempo (unos 10 s para las consultas;
  hasta 20 s para la renovación de sesión en arranque en frío)
- **THEN** la app SHALL mostrar un estado de error de conexión en lugar de quedarse bloqueada

### Requirement: Sesión renovada al reconectar
Cada app cliente SHALL renovar la sesión con un ID token fresco cada vez que se reconecte a un aula,
independientemente de si ya existía un UID previo.

#### Scenario: Reconexión tras recarga
- **WHEN** la app se recarga y encuentra guardada la sesión (almacenamiento local del dispositivo)
- **THEN** la app se autentica de nuevo con un ID token fresco y reutiliza las credenciales guardadas

### Requirement: Sesiones aisladas por entorno
Las apps web SHALL conservar por separado las credenciales de Auth y los datos locales de cada entorno,
de modo que alternar entre Firebase de producción y Emulator Suite no reutilice credenciales del otro entorno.
La separación SHALL mantener la persistencia de cada sesión al recargar dentro del mismo entorno.

#### Scenario: Cambio de producción al emulador
- **WHEN** una app web se ejecuta contra el emulador después de haber usado producción en el mismo navegador
- **THEN** inicia o recupera una sesión propia del emulador sin utilizar el refresh token ni los datos locales de producción

#### Scenario: Recarga dentro del mismo entorno
- **WHEN** una app web se recarga sin cambiar entre producción y emulador
- **THEN** conserva la sesión y los datos locales correspondientes a ese entorno

### Requirement: Token de depuración de App Check en desarrollo
Las apps web en desarrollo local SHALL generar un token de depuración de App Check (UUID v4) impreso en la
consola del navegador, y SHALL registrarlo con el CLI de Firebase antes de poder autenticar de verdad. El token
SHALL tratarse como secreto: nunca versionado ni citado aquí (solo el procedimiento).

#### Scenario: Registro del token de desarrollo
- **WHEN** un desarrollador ejecuta las apps web en local y la consola muestra el token de depuración
- **THEN** registra el token con `firebase appcheck:debugtokens:create <token> --project turnoclase-eu --app 1:370468907896:web:b4b56f850efea03de5768d` (dentro del workspace de `backend/`) y la app puede conectarse de nuevo a Firebase

### Requirement: UID del profesor persistente
La app del profesor SHALL conservar el UID del profesor entre sesiones (almacenamiento local del dispositivo)
y SHALL usarlo para localizar y operar sobre sus aulas.

#### Scenario: Volver al profesor después de cerrar
- **WHEN** el profesor vuelve a abrir la app
- **THEN** la app restaura el UID guardado y continúa sobre sus aulas con él
