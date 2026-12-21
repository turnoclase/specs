# generacion-de-codigos Specification

## Purpose

Fija el contrato de la Cloud Function callable `nuevoCodigo` que genera el código de cada aula nueva, compartido por todas las apps de TurnoClase.

## Requirements

### Requirement: App Check obligatoria
La Cloud Function `nuevoCodigo` SHALL requerir un token de App Check válido; toda llamada sin él SHALL ser rechazada.

#### Scenario: Llamada no verificada
- **WHEN** una app llama a `nuevoCodigo` sin token de App Check válido
- **THEN** la función SHALL rechazar la llamada con un error de precondition

### Requirement: Código único determinista
Cada llamada exitosa SHALL incrementar `total/aulas.contador` dentro de una transacción y SHALL derivar de ese contador un código alfanumérico de al menos 5 caracteres, determinista (mismo contador ⇒ mismo código).

#### Scenario: Prueba de generación
- **WHEN** se llama a `nuevoCodigo` con App Check válido y contador actual 42
- **THEN** la función SHALL incrementar el contador a 43 y SHALL retornar `{ codigo: "<5+ caracteres>" }` derivado de 43

#### Scenario: Contador inexistente
- **WHEN** la función se invoca y el documento `total/aulas` o el campo `contador` no existe
- **THEN** la función SHALL tratar el contador como 0, crear el documento si no existe, incrementarlo a 1 y SHALL retornar `{ codigo: "<5+ caracteres>" }` derivado de 1

### Requirement: Sin reutilización de códigos
El sistema SHALL no reutilizar códigos ya emitidos; cada aula nueva SHALL recibir un código correspondiente a un valor de contador distinto.

#### Scenario: Dos llamadas consecutivas
- **WHEN** se generan dos códigos en llamadas consecutivas
- **THEN** ambos códigos SHALL ser distintos entre sí

### Requirement: Fallback seguro
Si la transacción falla o ocurre cualquier error, la función SHALL retornar `{ codigo: "?" }` en lugar de fallar el flujo.

#### Scenario: Error de backend
- **WHEN** la transacción de Firestore falla (p. ej. pérdida de conectividad)
- **THEN** la función SHALL retornar `{ codigo: "?" }`

### Requirement: Región y despliegue fijos
La función SHALL desplegarse en la región `europe-west1` (proyecto `turnoclase-eu`).

#### Scenario: Despliegue
- **WHEN** el backend se despliega a Firebase
- **THEN** `nuevoCodigo` SHALL estar disponible en `europe-west1`
