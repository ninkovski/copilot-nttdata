# Estándar de Generación de Artefactos de Software - NTT DATA / BCP

Este documento establece las reglas obligatorias para la generación de documentación técnica, historias de usuario y diseño de contratos API utilizando GitHub Copilot.

---

## 1. Estándar de Historia de Usuario (Jira)
Toda historia de usuario debe redactarse bajo el siguiente esquema:

**Estructura de Narrativa:**
- **Rol:** Como Product Owner del Squad [SQUAD_NAME]
- **Funcionalidad:** Quiero [ACCIÓN/FUNCIONALIDAD]
- **Beneficio:** Para [VALOR DE NEGOCIO O IMPACTO]

**Criterios de Aceptación (Mínimo 5):**
Se deben generar al menos 5 criterios siguiendo este formato estricto:
- **Criterio de aceptación n° X: [Nombre descriptivo]**
  - **Dado:** [Contexto previo o precondición]
  - **Cuando:** [Acción ejecutada por el usuario o evento del sistema]
  - **Entonces:** [Resultado esperado o validación]

---

## 2. Estándar de Subtareas Técnicas
Para el desglose de tareas en Jira, utiliza únicamente el siguiente Tipo de actividades y agrega una descripcion de 100 caracteres a las subtareas:
* Análisis y diseño
* Codificación evolutivo
* Codificación mantenimiento
* Codificación o corrección de defecto
* Configuración de componente
* Revisión de código
* Pruebas de integración
* Soporte de pruebas
* Gestión de congelamiento o pase a producción
* Soporte running
* Documentación

---

## 3. Estándar de Contratos (OpenAPI / Swagger)
Al generar archivos `yaml` o `json` de OpenAPI:
- **Versión:** OpenAPI 3.0.0.
- **Convención de nombres:** `camelCase` para todos los atributos y parámetros.
- **Seguridad:** Definir esquemas de seguridad tipo Bearer Auth (JWT).
- **Respuestas base:** Incluir siempre 200 (éxito), 400 (error de negocio/cliente) y 500 (error de servidor).
- **Enfoque Técnico:** El diseño debe permitir una implementación **Reactiva (RxJava)**.

---

## 4. Instrucciones para la Implementación (Código)
- **Framework:** Spring Boot.
- **Librería Reactiva:** RxJava.
- **Persistencia:** Base de datos relacional (acceso reactivo).
- **Lógica de Negocio:** Separada del controlador (Service Layer).
- **Validaciones:** Deben realizarse de forma no bloqueante.

---

> **Nota para Copilot:** Utiliza este archivo como contexto base (`@INSTRUCTIONS.md`) y combínalo con el archivo `@TASK_CONTEXT.md` para generar los entregables solicitados.