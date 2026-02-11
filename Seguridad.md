# Modelos de Amenaza
Entre las principales amenazas consideradas se encuentran:

* Acceso no autorizado a funciones administrativas.

* Robo o suplantación de identidad de usuarios.

* Inyección de código malicioso (SQL Injection).

* Manipulación de datos en formularios.

* Exposición de información sensible en logs o respuestas del sistema.

* Ataques de fuerza bruta al sistema de autenticación.

Con base en estas amenazas, se implementaron diferentes mecanismos de protección tanto en el backend (Laravel) como en el frontend (React).

# Medidas implementadas

| Medida           | Detalle                                                                 |
|------------------|-------------------------------------------------------------------------|
| **Autenticación** | Implementada mediante Laravel Sanctum (para SPA) o JWT para el manejo de sesiones seguras mediante tokens. |
| **Autorización**  | Control de acceso basado en roles y permisos gestionados con Spatie Laravel Permission.  |
| **Validación**    | Reglas definidas en clases FormRequest para evitar datos maliciosos  |
| **Protección**    | HTTPS obligatorio en producción, rate limiting y logs sin información sensible |
| **Cifrado**       | Contraseñas cifradas mediante bcrypt. Los datos sensibles no se almacenan en logs del sistema. |


# Historias de arquitectura de seguridad de software

| Historia                                                                 | Actor        | Restricción                                     |
|--------------------------------------------------------------------------|--------------|-------------------------------------------------|
| Solo los administradores pueden restringir destinos turísticos           | Admin        | Ruta `DELETE /api/destinations/{id}` protegida  |
| Los tokens de autenticación expiran tras 24 horas de inactividad         | Todos        | Sesión segura y rotación automática             |
| Los operadores solo pueden editar sus propios destinos                   | Operador     | Validación de propiedad del recurso antes de actualizar|
| Los usuarios deben estar autenticados para comentar o calificar          | Usuario      | Rutas protegidas mediante middleware auth       |
