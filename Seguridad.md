# Modelos de Amenaza

# Medidas implementadas

| Medida           | Detalle                                                                 |
|------------------|-------------------------------------------------------------------------|
| **Autenticación** | Laravel Sanctum (para SPA) o JWT                                       |
| **Autorización**  | Roles y permisos gestionados con **Spatie Laravel Permission**         |
| **Validación**    | Reglas definidas en clases `FormRequest` para evitar datos maliciosos  |
| **Protección**    | HTTPS obligatorio en producción, rate limiting y logs sin información sensible |
| **Cifrado**       | Contraseñas cifradas con `bcrypt`; datos sensibles **nunca** se almacenan en logs |

# Historias de arquitectura de seguridad de software

| Historia                                                                 | Actor        | Restricción                                     |
|--------------------------------------------------------------------------|--------------|-------------------------------------------------|
| Solo los administradores pueden eliminar destinos                         | Admin        | Ruta `DELETE /api/destinations/{id}` protegida  |
| Los tokens de autenticación expiran tras 24 horas de inactividad         | Todos        | Sesión segura y rotación automática             |
| Las reservas solo pueden ser canceladas por el turista o un administrador | Turista/Admin| Acción `DELETE /api/bookings/{id}` validada por rol |