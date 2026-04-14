# Changelog

Todos los cambios notables de Centinela se documentan aquí.

Formato basado en [Keep a Changelog](https://keepachangelog.com/es/1.1.0/).

---

## [0.1.0] - 2026-04-14

### Agregado

- **Agente principal** (`qa.agent.md`): Persona Centinela con 13 principios, 3 prompts embebidos, reglas de operación
- **Skill: qa-requirements-analysis**: Análisis de requerimientos con criterios SMART, detección de ambigüedades, análisis de riesgo, plan de pruebas, matriz de trazabilidad
- **Skill: qa-test-case-design**: Diseño de TC con técnicas de caja negra (Partición, Límites, Tabla de Decisión, Estados, Pairwise) y caja blanca, formato tabla y Gherkin/BDD
- **Skill: qa-test-execution**: Ejecución guiada de pruebas, registro Pass/Fail/Blocked, métricas de calidad, decisión Go/No-Go
- **Skill: qa-bug-tracking**: Reportes de bugs con severidad/prioridad estandarizada, pasos de reproducción, evidencia, clasificación
- **Skill: qa-regression**: Retesting de bugs corregidos, regresión en 3 niveles (Smoke/Parcial/Completa), evaluación de estabilidad del build
- **Skill: qa-automation-strategy**: Evaluación de herramientas, pirámide de testing, estimación de ROI, roadmap por fases
- **Skill: qa-full-cycle**: Orquestador del ciclo completo de QA (5 fases secuenciales), métricas consolidadas, evaluación de madurez
- **7 prompt files** (`/requirements`, `/test-design`, `/execute`, `/bug`, `/regression`, `/automation`, `/full-cycle`)
- **Base de conocimiento** (`qa-knowledge.instructions.md`): Principios ISTQB, niveles de prueba, técnicas de diseño, ciclo de vida de defectos, severidades, métricas, frameworks de automatización
