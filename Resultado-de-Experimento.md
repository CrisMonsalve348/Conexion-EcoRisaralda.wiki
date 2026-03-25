# **Hipótesis**
# **Pruebas Realizadas**
# **Métricas Recolectadas**
# **Conclusiones**
# **Mejoras de Propuestas**


# Hipótesis

Se planteó la siguiente hipótesis:

La plataforma web facilita a los usuarios encontrar sitios ecoturísticos dentro de los municipios de Risaralda de manera eficiente y accesible.

### Pruebas Realizadas

Para validar la hipótesis, se ejecutó un conjunto de pruebas automatizadas enfocadas en verificar el correcto funcionamiento del sistema.

Las pruebas incluyeron:

* **Pruebas unitarias:**

Validación de componentes individuales tanto en el backend (Laravel) como en el frontend (React), incluyendo modelos, relaciones, componentes de interfaz y lógica de autenticación.

*  **Pruebas de integración:**

Evaluación de la comunicación entre frontend y backend mediante simulación de peticiones HTTP y consumo de API.

*  **Pruebas funcionales:**

Verificación de flujos completos como:
* Registro de usuarios
* Inicio de sesión
* Visualización de municipios
* Consulta de sitios ecoturísticos
* Interacción mediante comentarios y calificaciones

*  **Pruebas de estrés (entorno académico):**

Simulación de múltiples usuarios interactuando simultáneamente con el sistema durante sesiones en el salón de clase.

Estas pruebas permitieron validar el comportamiento general del sistema en escenarios reales de uso.

### Métricas Recolectadas

Durante la ejecución de las pruebas se obtuvieron los siguientes resultados:

*  **Tiempo de ejecución:**
7.72 segundos para completar la ejecución total de pruebas automatizadas.

*  **Usuarios simulados:**
Aproximadamente 86 usuarios generados mediante User::factory(), incluyendo diferentes roles (turistas, operadores y administradores).

*  **Número de pruebas ejecutadas:**
86 pruebas automatizadas.

*  **Número de validaciones (assertions):**
168 validaciones realizadas.

* **Porcentaje de éxito:**
100% de las pruebas aprobadas (86/86).

*  **Errores encontrados:**
0 errores en la ejecución final.

### Conclusiones

A partir de los resultados obtenidos, se concluye que:

* El sistema funciona correctamente y cumple con los requerimientos establecidos.
* La plataforma permite a los usuarios encontrar sitios ecoturísticos de manera eficiente.
* La integración entre frontend y backend es estable y confiable.
* Las funcionalidades principales (registro, login, navegación, interacción) operan sin fallos.
* El sistema presenta un comportamiento estable incluso bajo condiciones de uso simultáneo en entorno académico.

Por lo tanto, la hipótesis planteada se valida exitosamente.

### Mejoras Propuestas

Aunque el sistema cumple con los objetivos planteados, se identifican oportunidades de mejora para futuras versiones:

* Optimizar tiempos de carga en escenarios de alta concurrencia
* Implementar pruebas de carga con herramientas especializadas (como JMeter)
* Incorporar mapas interactivos para mejorar la experiencia del usuario
* Agregar sistema de reservas o contacto con operadores turísticos
* Implementar notificaciones para interacción (comentarios, respuestas, etc.)
* Mejorar la interfaz gráfica (UI/UX) para una experiencia más intuitiva