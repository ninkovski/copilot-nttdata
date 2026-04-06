# Guía Operativa para Documentación Jira y Contrato OpenAPI

Este proyecto define un flujo estándar para que los equipos documenten historias de usuario en Jira y generen contratos OpenAPI alineados con NTT DATA / BCP.

## Objetivo

Estandarizar la generación de artefactos funcionales y técnicos para:

- Historia de Usuario en formato Jira.
- Criterios de aceptación en formato Dado/Cuando/Entonces.
- Subtareas técnicas permitidas.
- Contrato OpenAPI 3.0.0 coherente con implementación reactiva (RxJava).

## Estructura del Proyecto

- INSTRUCTIONS.md: Reglas obligatorias de formato y estándares técnicos.
- TASK_CONTEXT.md: Contexto de negocio y parámetros de la tarea.
- PROMPT.md: Prompts oficiales para generar entregables.
- Generado/: Carpeta de salida de artefactos.

## Entregables Esperados

Todos los archivos generados deben quedar en la carpeta Generado.

- Generado/Historia de usuario.md
- Generado/openapi.yaml

## Flujo Recomendado para el Equipo

1. Completar contexto de tarea
- Abrir TASK_CONTEXT.md.
- Completar todos los campos entre corchetes [].
- Verificar que reglas de negocio y alcance estén claros.

2. Generar Historia de Usuario
- Abrir PROMPT.md.
- Ejecutar Prompt 1 en Copilot Chat.
- Validar que la salida se guarde en Generado/Historia de usuario.md.

3. Revisar calidad funcional de la HU
- Narrativa completa con rol, funcionalidad y beneficio.
- Al menos 5 criterios de aceptación en formato Dado/Cuando/Entonces.
- Subtareas solo de la lista permitida en INSTRUCTIONS.md.
- Cada subtarea con descripción de 100 caracteres.

4. Generar contrato OpenAPI
- Ejecutar Prompt 2 en Copilot Chat.
- Validar que la salida se guarde en Generado/openapi.yaml.

5. Revisar calidad técnica del contrato
- Versión OpenAPI: 3.0.0.
- Atributos y parámetros en camelCase.
- Seguridad Bearer Auth (JWT).
- Respuestas mínimas: 200, 400 y 500.
- Coherencia con flujo reactivo (no bloqueante) y con reglas del negocio.

## Reglas de Negocio Base del Caso Plan KM

- cuotaMensual = fixedAmount + variableAmount
- fixedAmount = 20.00
- variableAmount = traveledKm * 0.04
- consolidationDate = día 06 de cada mes

Los modelos de datos deben reflejar explícitamente estos elementos para asegurar trazabilidad.

## Definición de Hecho

Una tarea se considera lista cuando:

- Existe Historia de Usuario en Generado/Historia de usuario.md.
- Incluye 5 o más criterios Dado/Cuando/Entonces.
- Incluye subtareas técnicas permitidas con su descripción.
- Existe contrato en Generado/openapi.yaml.
- El contrato cumple reglas de INSTRUCTIONS.md.

## Checklist Rápido Antes de Cerrar la Tarea

- Se ACTUALIZÓ TASK_CONTEXT.md POR COMPLETO.
- Se usaron los prompts oficiales de PROMPT.md.
- Se generaron ambos archivos en Generado/.
- Se validó consistencia entre HU y OpenAPI.
- Se revisó nomenclatura camelCase y respuestas 200/400/500.

## Buenas Prácticas para Devs

- No editar manualmente criterios sin mantener formato Dado/Cuando/Entonces.
- No agregar tipos de subtarea fuera de la lista permitida.
- Mantener alineación entre reglas de cálculo y contrato.
- Versionar cambios de HU y OpenAPI en el mismo commit cuando estén relacionados.

## Solución de Problemas Comunes

- El archivo no se genera en Generado/
  - Ajustar el prompt para que indique explícitamente la ruta de salida en Generado.

- El contrato no cumple estándar
  - Releer INSTRUCTIONS.md y verificar seguridad JWT, respuestas base y camelCase.

- Criterios incompletos
  - Confirmar que existan al menos 5 criterios con Dado/Cuando/Entonces.

## Referencias

- INSTRUCTIONS.md
- TASK_CONTEXT.md
- PROMPT.md
- Generado/Historia de usuario.md
- Generado/openapi.yaml
