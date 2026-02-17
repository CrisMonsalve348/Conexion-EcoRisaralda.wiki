# API Comunicaciones

Descripción General

La API del sistema está desarrollada bajo arquitectura REST utilizando el framework Laravel. Su finalidad es permitir la comunicación entre el frontend y el backend mediante el intercambio de datos en formato JSON a través del protocolo HTTP.

La API implementa autenticación basada en tokens utilizando middleware auth:sanctum, garantizando que únicamente usuarios autenticados puedan acceder a los recursos protegidos.

Servidor base (entorno local):

`http://localhost:5173/api`

# Documentación de End points(URL de la API)

## Endpoint de Usuario Autenticado
| Método                   | Endpoint       | Descripción                                       | Autenticación   |
|--------------------------|----------------|---------------------------------------------------|-----------------|
|GET                       | /users         |Retorna la información del usuario autenticado     | Sí (Token)      |


## Gestión de Usuarios (CRUD)

| Método                   | Endpoint       | Descripción                     | Autenticación   |
|--------------------------|----------------|---------------------------------|-----------------|
|GET                       | /users         |Obtiene listado de usuarios      | Sí              |
|GET                       | /users/{id}    |Obtiene un usuario específico    | Sí              |
|POST                      | /users         |Crea un nuevo usuario            | Sí              |
|PUT                       | /users/{id}    |Obtiene un usuario específico    | Sí              |
|DELETE                    | /users/{id}    |Crea un nuevo usuario            | Sí              |


# Estructura de Peticiones y Respuestas
**Formato de Solicitud (Request)**
Las solicitudes al servidor deben enviarse en formato JSON:

`{
  "name": "Juan Pérez",
  "email": "juan@email.com",
  "password": "123456"
}
`


**Encabezados requeridos:**

`Content-Type: application/json`

`Authorization: Bearer {token}`


**Las respuestas del servidor se entregan en formato JSON estructurado.**

`
{
  "id": 1,
  "name": "Juan Pérez",
  "email": "juan@email.com",
  "created_at": "2026-02-16T10:00:00.000000Z",
  "updated_at": "2026-02-16T10:00:00.000000Z"
}`


# Mensajes Asíncromos
Actualmente, la API opera bajo un modelo síncrono basado en solicitudes HTTP (Request-Response).

No se implementan mecanismos de mensajería asíncrona como colas (Queues), WebSockets o eventos distribuidos.

Sin embargo, Laravel permite la implementación futura de:

* Eventos del sistema

* Jobs en cola

* Notificaciones

* Broadcasting en tiempo real

Esto facilitaría una arquitectura más escalable y desacoplada.


# Contratos entre servicios 
El contrato entre el frontend y el backend está definido por:

* Las rutas expuestas en api.php

* El método HTTP utilizado

* La estructura JSON de entrada y salida

* El mecanismo de autenticación mediante token

El frontend debe respetar:

* La estructura de datos requerida en cada endpoint

* Los códigos de respuesta HTTP

* La autenticación obligatoria para endpoints protegidos
