---
name: "qa-full-cycle"
description: "Ciclo completo de QA, full QA cycle, análisis completo, todas las fases, ciclo de calidad, reporte consolidado, métricas globales, evaluación de madurez, orquestación de pruebas"
---

# Ciclo Completo de QA

Este skill orquesta todas las fases del ciclo de QA en secuencia, ejecutando cada skill especializado y consolidando resultados en un reporte final.

## Fase 1: BUILD — Definición del Proyecto y Alcance

### Preguntar al usuario

1. **Nombre del proyecto**
2. **Sprint/Release:** ¿Qué iteración es?
3. **Alcance:** ¿Qué features nuevos o cambios incluye?
4. **Requerimientos:** Pegar documentos o indicar que se explore el código
5. **Ambiente de pruebas:** URL/versión disponible
6. **Fecha límite:** ¿Cuándo es el release?
7. **Fases a ejecutar:** ¿Todas o seleccionar específicas?

Las fases del ciclo completo son:

1. 📋 **Análisis de Requerimientos** → Evaluar testabilidad y planificar
2. ✍️ **Diseño de Casos de Prueba** → Crear suite de pruebas
3. ▶️ **Ejecución de Pruebas** → Ejecutar y registrar resultados
4. 🐛 **Reporte de Bugs** → Documentar defectos encontrados
5. 🔄 **Regresión** → Verificar correcciones (post-fix)

## Fase 2: MEASURE — Ejecución Secuencial de Fases

### FASE 1: Análisis de Requerimientos

Ejecutar las instrucciones del skill `qa-requirements-analysis`:
- Explorar el código y documentación del proyecto
- Identificar requerimientos funcionales y no funcionales
- Evaluar testabilidad con criterios SMART
- Analizar riesgos por funcionalidad
- Generar plan de pruebas y matriz de trazabilidad inicial

**Al completar**, presentar resumen al usuario y **preguntar si aprueba el plan antes de continuar**.

### FASE 2: Diseño de Casos de Prueba

Ejecutar las instrucciones del skill `qa-test-case-design`:
- Usar los requerimientos analizados en la Fase 1 como input
- Aplicar técnicas de caja negra: Partición, Límites, Tabla de Decisión, Estados
- Diseñar TC con datos de prueba específicos
- Calcular cobertura de requerimientos
- Identificar candidatos para automatización

**Al completar**, presentar suite de TC al usuario y **preguntar si desea ajustes antes de ejecutar**.

### FASE 3: Ejecución de Pruebas

Ejecutar las instrucciones del skill `qa-test-execution`:
- Usar la suite de TC de la Fase 2
- Ejecutar pruebas (automáticamente leyendo código donde sea posible, guiando al usuario donde no)
- Registrar Pass/Fail/Blocked para cada TC
- Calcular métricas de ejecución
- Generar decisión Go/No-Go

**Al completar**, presentar resultados y decisión.

### FASE 4: Reporte de Bugs (si hay defectos)

Si hubo TCs con resultado FAIL:
- Ejecutar las instrucciones del skill `qa-bug-tracking` para cada defecto
- Generar reportes formales con clasificación de severidad/prioridad
- Crear tabla resumen de todos los bugs

**Al completar**, presentar resumen de bugs encontrados.

## Fase 3: ANALYZE — Métricas Consolidadas

### Calcular métricas del ciclo completo

**Métricas de Proceso:**

| Métrica | Valor |
|---------|-------|
| Requerimientos analizados | — |
| Score de testabilidad | — % |
| Casos de prueba diseñados | — |
| Cobertura de requerimientos | — % |
| TC ejecutados | — |
| Tasa de ejecución | — % |
| Tasa de éxito | — % |
| Defectos encontrados | — |
| Defectos críticos/altos | — |

**Métricas de Calidad del Producto:**

| Métrica | Valor | Target |
|---------|-------|--------|
| Densidad de defectos | — /feature | < 2 |
| Defect Removal Efficiency | — % | > 85% |
| Test Coverage | — % | > 90% |
| Critical Bug Rate | — % | 0% |

### Evaluar madurez del proceso de QA

| Área | Nivel (1-5) | Recomendación |
|------|-------------|---------------|
| Análisis de requerimientos | — | ... |
| Diseño de pruebas | — | ... |
| Ejecución | — | ... |
| Automatización | — | ... |
| Bug management | — | ... |
| Regresión | — | ... |

## Fase 4: DEPLOY — Reporte Final Consolidado

### Generar reporte ejecutivo con

- Resumen del ciclo completo
- Dashboard de métricas
- Estado de calidad del producto
- Defectos pendientes con riesgo
- Recomendación de release (GO / GO CONDICIONAL / NO GO)
- Lecciones aprendidas
- Plan de mejora para el siguiente ciclo

### Guardar reporte

Guardar en `docs/QA_CYCLE_REPORT-YYYY-MM-DD.md`

### Preguntar al usuario

Presentar resumen con:
- Recomendación de Release
- Métricas principales

Opciones:
1. Ejecutar pruebas de regresión post-fix (`/regression`)
2. Revisar métricas en detalle
3. Generar reporte ejecutivo para stakeholders
4. Planificar estrategia de automatización (`/automation`)
5. Finalizar y guardar
