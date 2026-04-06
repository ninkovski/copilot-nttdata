ID de Historia/Task: Por generar
Título sugerido: Consulta de pago mensual del Plan KM en canal digital

Narrativa

Rol: Como Product Owner del Squad NTTDATA-squad
Funcionalidad: Quiero que el cliente consulte su pago mensual del Plan KM mediante un endpoint de consulta
Beneficio: Para que entienda de forma clara y trazable cuánto pagará, qué kilómetros se consideraron y la fecha de consolidación
Descripción funcional
La solución debe exponer una consulta del pago mensual del Plan KM calculando la cuota con la regla:

Pago mensual = Monto fijo + (km recorridos x monto por km)
Monto fijo = $20.00
Monto por km = $0.04
Fecha de consolidación = día 06 de cada mes
Debe implementarse con Spring Boot y RxJava, validaciones no bloqueantes, lógica en capa de servicio y persistencia relacional con consumo reactivo.

Criterios de Aceptación

Criterio de aceptación n° 1: Cálculo correcto de cuota mensual

Dado: un cliente con kilómetros consolidados del período mensual vigente
Cuando: consulta su pago mensual del Plan KM
Entonces: el sistema calcula la cuota como $20.00 + (km recorridos x $0.04) y retorna el monto total correcto
Criterio de aceptación n° 2: Visualización de trazabilidad del cobro

Dado: un cálculo mensual generado para el cliente
Cuando: se obtiene la respuesta de la consulta
Entonces: se muestran monto fijo, kilómetros considerados, monto variable y total mensual de forma explícita
Criterio de aceptación n° 3: Fecha de consolidación informada

Dado: una liquidación mensual disponible para consulta
Cuando: el cliente revisa el detalle del cobro
Entonces: el sistema informa la fecha de consolidación correspondiente al día 06 del mes procesado
Criterio de aceptación n° 4: Validación de entrada y manejo de error de negocio

Dado: una solicitud con datos inválidos o incompletos del cliente/período
Cuando: se invoca el endpoint de consulta
Entonces: el sistema responde error controlado de cliente/negocio (HTTP 400) con mensaje claro
Criterio de aceptación n° 5: Resiliencia técnica y contrato de respuesta

Dado: una solicitud válida al endpoint de consulta
Cuando: ocurre procesamiento normal o falla inesperada en backend
Entonces: el servicio retorna HTTP 200 en éxito y HTTP 500 ante error interno, respetando el contrato OpenAPI definido
Subtareas Técnicas (permitidas y aplicables)

Análisis y diseño
Descripción (100 caracteres): Definir flujo de consulta Plan KM, reglas de cálculo, campos del contrato y criterios de trazabilidad.

Configuración de componente
Descripción (100 caracteres): Configurar proyecto Spring Boot con RxJava, conexión reactiva a BD relacional y seguridad JWT base.

Codificación evolutivo
Descripción (100 caracteres): Implementar endpoint de consulta y capa service reactiva con cálculo $20 + km*0.04 no bloqueante.

Codificación evolutivo
Descripción (100 caracteres): Desarrollar repositorio reactivo para lectura de kilómetros consolidados y datos de fecha de corte mensual.

Codificación o corrección de defecto
Descripción (100 caracteres): Ajustar validaciones de entrada y manejo de errores 400/500 para cumplir contrato y mensajes funcionales.

Pruebas de integración
Descripción (100 caracteres): Ejecutar pruebas de integración con Postman/Swagger validando cálculo, consolidación y respuestas 200/400/500.

Revisión de código
Descripción (100 caracteres): Revisar arquitectura por capas, uso reactivo RxJava, calidad de código y cumplimiento de estándares BCP.

Documentación
Descripción (100 caracteres): Documentar HU, criterios, supuestos técnicos y evidencia funcional para trazabilidad y pase de conocimiento.

Soporte de pruebas
Descripción (100 caracteres): Acompañar QA en ejecución de casos, análisis de incidencias y validación de resultados esperados del Plan KM.

Gestión de congelamiento o pase a producción
Descripción (100 caracteres): Preparar checklist de despliegue, ventana de pase, validación postproducción y plan de reversa controlada.