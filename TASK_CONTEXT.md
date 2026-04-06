> **Instrucciones para el Dev:** Completa los campos entre corchetes `[]` antes de iniciar el chat con GitHub Copilot. Referencia este archivo como `@TASK_CONTEXT.md`.

---

## 1. Información General del Squad
- **Squad Name:** [NTTDATA-squad]
- **ID de la Historia/Task:** [por generar]
- **Nombre de la Funcionalidad:** [Ej: Consulta de Pago Mensual Plan KM]

## 2. Detalle del Negocio (Caso Plan KM)
- **Contexto:** La aseguradora requiere que el cliente pueda consultar su pago mensual de forma clara y trazable en el canal digital.
- **Reglas de Cálculo:**
  - **Cuota Mensual:** Pago Fijo + Pago por Kilómetro.
  - **Monto Fijo:** $20.00.
  - **Monto Variable:** Km recorridos multiplicado por $0.04.
  - **Fecha de Consolidación:** Los cálculos se realizan el 06 de cada mes.
- **Objetivo de Usuario:** El cliente debe entender cuánto va a pagar, qué kilómetros se tomaron en cuenta y en qué fecha se consolidó el cobro.

## 3. Especificaciones Técnicas de la Tarea
- **Tipo de Desarrollo:** [Ej: Desarrollo de Microservicio de Negocio / Endpoint de Consulta]
- **Input del Contrato:** Archivo `openapi.yaml` basado en la Sesión 1 de Análisis.
- **Tecnología Obligatoria:** RxJava (Programación Reactiva).
- **Persistencia:** Base de Datos Relacional (Consumo Reactivo).
- **Herramientas de Validación:** Postman / Swagger UI.

## 4. Alcance de la Entrega (Checklist)
- [ ] Historia de Usuario en Jira (Formato Estándar)
- [ ] 5 Criterios de Aceptación (Gherkin)
- [ ] Desglose de Subtareas Técnicas
- [ ] Contrato OpenAPI (.yaml)