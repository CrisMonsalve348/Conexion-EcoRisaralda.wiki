El sistema Conexión EcoRisaralda implementa un conjunto de estrategias de monitoreo y recolección de métricas con el fin de garantizar su correcto funcionamiento, detectar errores oportunamente y analizar el comportamiento de los usuarios dentro de la plataforma.

# Herramientas
### Desarrollo y programación
* **Laravel:** Framework backend utilizado para la lógica del sistema y gestión de solicitudes.
* **React:** Utilizado para la interfaz de usuario dinámica e interactiva.
* **MySQL:** Sistema de gestión de base de datos para almacenamiento de la información.

### Gestión documental
* GitHub: Control de versiones del proyecto y documentación en la Wiki.
* Documentación técnica y manuales organizados dentro del repositorio.

### Monitoreo y despliegue
* Servidor web: Encargado de alojar el sistema y gestionar las peticiones.
* Logs de Laravel: Registro de errores, excepciones y eventos importantes del sistema.
* Logs del servidor: Permiten identificar fallos a nivel de infraestructura.

### Documentación y colaboración
* Uso de la Wiki del repositorio para documentar procesos, arquitectura y funcionalidades.
* Trabajo colaborativo mediante control de versiones.


# Métricas del sistema

A continuación, se describen las principales métricas implementadas en el sistema y su origen:

### Usuarios registrados

Permite conocer la cantidad total de usuarios en la plataforma.

**Origen de la métrica:**

Se obtiene directamente de la base de datos MySQL, específicamente de la tabla users.

**Consulta de ejemplo:**

``SELECT COUNT(*) FROM users;``

### Inicios de sesión

Mide la cantidad de accesos al sistema por parte de los usuarios.

**Origen de la métrica:**

Se obtiene a partir del sistema de autenticación de Laravel. Puede registrarse mediante logs o una tabla adicional que almacene los accesos (por ejemplo, `login_logs`).

**Uso:**

Permite analizar la frecuencia de uso de la plataforma.

### Publicaciones de sitios turísticos

Indica la cantidad de lugares turísticos registrados en el sistema.

**Origen de la métrica:**

Se obtiene desde la base de datos, en la tabla correspondiente a los sitios turísticos (por ejemplo, turistic_places).

**Consulta de ejemplo:**

``SELECT COUNT(*) FROM turistic_places;``

### Eventos ecoturísticos creados

Mide la cantidad de eventos registrados en la plataforma.

**Origen de la métrica:**

Se obtiene desde la tabla events en la base de datos.

**Consulta de ejemplo:**

``SELECT COUNT(*) FROM events;``

### Errores del sistema

Permite identificar fallos y problemas dentro del sistema.

**Origen de la métrica:**

Se obtiene de los logs generados automáticamente por Laravel.

**Ubicación:**

``storage/logs/laravel.log``

**Contenido:**

Incluye errores, excepciones, fallos de conexión y problemas en la ejecución del sistema.

### Rendimiento del sistema

Evalúa la velocidad y eficiencia de la aplicación.

**Origen de la métrica:**

* Herramientas del navegador (tiempos de carga en React)
* Respuesta del servidor (Laravel)
* Logs del servidor

**Uso:**

Permite identificar tiempos de carga altos y optimizar la experiencia del usuario.

### Actividad de usuarios

Permite analizar el comportamiento de los usuarios dentro del sistema.

**Origen de la métrica:**

Se obtiene mediante la interacción de los usuarios con el sistema, como:

* Creación de publicaciones
* Registro de eventos
* Inicios de sesión

**Uso:**

Ayuda a entender qué funcionalidades son más utilizadas.

### Estrategia de monitoreo

El monitoreo del sistema se realiza mediante:

* Consultas periódicas a la base de datos
* Revisión de logs generados por Laravel
* Supervisión del servidor
* Análisis del comportamiento de los usuarios en el frontend

### Objetivo del monitoreo

El monitoreo del sistema tiene como propósito:

* Garantizar la estabilidad de la aplicación
* Detectar errores de forma temprana
* Mejorar la experiencia del usuario
* Optimizar el rendimiento del sistema
* Apoyar la toma de decisiones basada en datos

### Conclusión

El uso de métricas en el sistema Conexión EcoRisaralda permite tener un control adecuado sobre su funcionamiento, facilitando la identificación de problemas y la mejora continua de la plataforma.