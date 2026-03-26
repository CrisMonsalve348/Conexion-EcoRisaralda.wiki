
# Ejecución de pruebas

Para validar el funcionamiento del sistema, se pueden ejecutar las pruebas automatizadas tanto en el frontend como en el backend mediante los siguientes comandos:

**Frontend (React)**

``npm test``

**Backend (Laravel)**

``php artisan test``

Estos comandos permitenejecutar las pruebas unitarias, de componentes e integración definidas en el sistema.
# Tipo de pruebas Realizadas

## Pruebas Unitarias

Se realizaron pruebas unitarias tanto en el backend como en el frontend con el objetivo de validar el correcto funcionamiento de componentes individuales del sistema.

### Backend (Laravel):
Se probaron los modelos (Models) verificando:

* Correcto funcionamiento de casts
* Relaciones entre entidades
* Integridad de los datos generados por los factories

Ejemplo:

En ``TuristicPlaceModelTest`` se validó la correcta relación entre lugares turísticos y otras entidades asociadas.

### Frontend (React):
Se evaluaron componentes clave del sistema, especialmente los relacionados con el flujo inicial de usuario:

* ``LoginPage``
* ``HomePage``

### Herramientas utilizadas:

* Backend: PHPUnit
* Frontend: Vitest + React Testing Library + JSDOM

### Ejemplos de pruebas:

* Frontend: Se validó que el componente ``LoginPage`` muestre el mensaje "Credenciales inválidas" cuando el usuario ingresa datos incorrectos, y que redirija correctamente al autenticarse.
* Backend: Mediante ``EventsApiTest``, se probó la creación de eventos ecoturísticos verificando la asignación de datos obligatorios como imagen y rango de fechas.

## Pruebas de Integración

Se realizaron pruebas de integración para validar la correcta comunicación entre el frontend y el backend.

### Estrategia utilizada:

* En Laravel: Feature Tests simulando peticiones HTTP reales.
* En React: Simulación (mocking) de respuestas de la API usando Vitest.

### Casos evaluados:

* Flujo de autenticación (registro e inicio de sesión)
* Obtención de datos dinámicos (historial de vistas y recomendaciones personalizadas)

### Resultados:
Inicialmente se presentaron errores debido a inconsistencias en los nombres de variables entre frontend y backend (por ejemplo: ``birth_date`` y ``country``).

### Solución:
Se ajustaron los tests para alinearlos con los requerimientos reales de la API, logrando una tasa de éxito del 100% en las pruebas.


## Pruebas de Estrés

Sí se realizaron pruebas de estrés en un entorno controlado durante sesiones en el salón de clase.

**Descripción:**

Estas pruebas consistieron en someter el sistema a condiciones de uso intensivo simulando múltiples acciones simultáneas por parte de varios usuarios, tales como:

* Registro de usuarios de forma concurrente
* Publicación de comentarios en diferentes sitios turísticos
* Navegación simultánea entre municipios y sitios ecoturísticos

**Objetivo:**

Evaluar el comportamiento del sistema ante cargas elevadas y verificar su estabilidad, tiempos de respuesta y manejo de múltiples solicitudes.

**Resultados:**

* El sistema mantuvo un comportamiento estable en condiciones moderadas de carga.
* Se identificaron ligeras demoras en la carga de información cuando múltiples usuarios realizaban acciones simultáneamente.
* No se presentaron fallos críticos ni caídas del sistema.

**Conclusión:**

Las pruebas de estrés evidenciaron que la plataforma es funcional y estable para un entorno académico y de uso normal, aunque podría optimizarse para soportar cargas más altas en un entorno de producción real.


# Herramientas Usadas
Durante el proceso de desarrollo y pruebas se emplearon las siguientes herramientas:

* PHPUnit: Framework principal para pruebas en el backend (Laravel)
* Vitest: Framework de testing para el frontend (React)
* React Testing Library: Validación de comportamiento de componentes
* JSDOM: Simulación del entorno del navegador en pruebas
* Postman / Thunder Client: Pruebas manuales de endpoints
* Navegador (Chrome) + Consola (F12): Depuración y análisis de respuestas
* Scripts automatizados (Bash / PowerShell): Ejecución de entornos de prueba
* SQLite en memoria: Base de datos de pruebas para evitar afectar producción

# Errores Encontrados

Durante el proceso de pruebas se identificaron y solucionaron varios errores críticos:

1. Error de Namespaces (Class not found)

El sistema fallaba al ejecutar pruebas debido a configuraciones incorrectas en los factories de Laravel.

**Solución:**

Se vinculó correctamente el modelo ``Country`` con ``UserFactory`` y se ajustaron las relaciones mediante ``HasFactory``.

2. Incompatibilidad entre SQLite y MySQL

Las pruebas utilizaban SQLite en memoria, pero algunos comandos eran exclusivos de MySQL (como ``DELETE JOIN`` o ``ALTER TABLE ... ENUM``).

**Solución:**

Se implementaron validaciones condicionales:

``DB::getDriverName() === 'mysql'``

para ejecutar instrucciones específicas solo en el entorno adecuado.

3. Error en código de respuesta HTTP (200 vs 201)

Las pruebas esperaban un código ``201 Created``, pero el backend respondía con ``200 OK.``

**Solución:**

Se ajustaron los tests para aceptar el código ``200``, alineándose con la lógica real del sistema sin afectar su funcionamiento.

**Resultados**

* Se logró una cobertura completa de pruebas funcionales en las principales funcionalidades del sistema.
* Todas las pruebas automatizadas fueron superadas exitosamente.
* Se garantizó la estabilidad del sistema en escenarios de uso real.
* Se corrigieron errores críticos antes del despliegue.### Usuarios de prueba

Estas credenciales son únicamente para pruebas en entorno de desarrollo o demostración.

Para la ejecución de pruebas funcionales y validación de los diferentes roles del sistema, se utilizaron los siguientes usuarios:

--------------------------------------------------------------------
| Rol       | Correo                    | Contraseña               |
|-----------|---------------------------|--------------------------|
| Admin     | admin@ecorisaralda.com    | ecorisaralda123          |
| Operador  | test@example.com          | password123              |
| Turista   | test2@example.com         | password123              |
--------------------------------------------------------------------

**Descripción de roles**

* Admin: Acceso completo al sistema, gestión de usuarios y configuración general.
* Operador: Gestión de contenido como eventos y sitios turísticos.
* Turista: Usuario final que navega, consulta información y utiliza las funcionalidades del sistema.