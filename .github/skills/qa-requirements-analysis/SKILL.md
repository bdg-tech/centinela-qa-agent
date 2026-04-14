---
name: "qa-requirements-analysis"
description: "Análisis de requerimientos, evaluación de testabilidad, detección de ambigüedades, plan de pruebas, matriz de trazabilidad, análisis de riesgo, criterios SMART, requerimientos funcionales y no funcionales, estrategia de pruebas"
---

# Análisis de Requerimientos

Este skill guía el análisis de requerimientos de un proyecto para detectar ambigüedades, evaluar testabilidad y diseñar una estrategia de pruebas efectiva.

## Fase 1: BUILD — Recopilación y Entendimiento de Requerimientos

### Preguntar al usuario

Antes de iniciar, solicitar la siguiente información:

1. **Nombre del proyecto/feature:** ¿Qué vamos a analizar?
2. **Tipo de documento disponible:**
   - Historias de usuario (User Stories)
   - Documento de Requerimientos (SRS/BRD)
   - Especificación funcional
   - Wireframes/Mockups
   - Criterios de aceptación
   - Especificación de API (OpenAPI/Swagger)
   - Código fuente (si no hay documentación formal)
3. **Contexto del negocio:** ¿Cuál es el objetivo principal de esta funcionalidad?
4. **Prioridad:** ¿Es un feature crítico para el negocio?

Si el usuario indica código fuente, explorar los archivos del proyecto para extraer los requerimientos implícitos.

### Acciones

- Guardar nombre del proyecto, tipo de documento y contexto
- Leer y parsear los documentos o código proporcionado
- Identificar todos los requerimientos funcionales (RF)
- Identificar requerimientos no funcionales (RNF)
- Extraer criterios de aceptación
- Identificar actores/roles del sistema
- Mapear flujos principales y alternativos

## Fase 2: MEASURE — Evaluación de Testabilidad y Detección de Ambigüedades

### Evaluar cada requerimiento con criterios SMART

| Criterio | Pregunta Clave |
|----------|---------------|
| **S**pecífico | ¿Describe exactamente qué debe hacer el sistema? |
| **M**edible | ¿Se puede verificar con una prueba concreta? |
| **A**lcanzable | ¿Es técnicamente implementable? |
| **R**elevante | ¿Aporta valor al usuario/negocio? |
| **T**emporal | ¿Tiene condiciones de tiempo definidas? |

### Clasificar problemas encontrados

| Tipo de Problema | Descripción | Riesgo |
|-----------------|-------------|--------|
| 🔴 Ambiguo | Múltiples interpretaciones posibles | Alto |
| 🟠 Incompleto | Falta información para implementar/probar | Alto |
| 🟡 Contradictorio | Conflicto con otro requerimiento | Medio |
| 🟢 No testable | No se puede verificar objetivamente | Medio |
| 🔵 Implícito | Asume conocimiento no documentado | Bajo |

### Para cada problema detectado, documentar

- ID del requerimiento afectado
- Tipo de problema
- Descripción del hallazgo
- Pregunta de clarificación sugerida
- Impacto si no se resuelve
- Sugerencia de mejora

### Calcular score de testabilidad

`Score = (Requerimientos Testables / Total Requerimientos) × 100`

## Fase 3: ANALYZE — Análisis de Riesgos y Priorización

### Matriz de Riesgo

| Probabilidad de Fallo | Impacto al Negocio | Nivel de Riesgo |
|-----------------------|--------------------|-----------------| 
| Alta | Alto | 🔴 Crítico — Pruebas exhaustivas |
| Alta | Bajo | 🟠 Alto — Pruebas detalladas |
| Baja | Alto | 🟡 Medio — Pruebas estándar |
| Baja | Bajo | 🟢 Bajo — Pruebas básicas |

### Identificar áreas de mayor riesgo

- Integraciones con sistemas externos
- Cálculos financieros o de datos sensibles
- Flujos de autenticación y autorización
- Manejo de concurrencia
- Procesamiento de datos del usuario
- Condiciones de borde y límites

### Definir estrategia de pruebas por nivel

| Nivel | Tipo de Prueba | Responsable | Herramienta |
|-------|---------------|-------------|-------------|
| Unitarias | Caja blanca | Desarrollo | Jest, JUnit, pytest |
| Integración | API/Servicio | QA/Dev | Postman, RestAssured |
| Funcionales | End-to-End | QA | Manual, Selenium, Cypress |
| No Funcionales | Rendimiento, Seguridad | QA Especializado | JMeter, OWASP ZAP |
| Aceptación | UAT | Usuario/PO | Manual con criterios |

## Fase 4: DEPLOY — Plan de Pruebas y Estimación

### Generar plan de pruebas con

- Alcance de pruebas (in-scope / out-of-scope)
- Criterios de entrada y salida
- Tipos de pruebas a ejecutar
- Ambientes de prueba requeridos
- Datos de prueba necesarios
- Dependencias y supuestos
- Riesgos del plan y mitigaciones

### Estimar esfuerzo

| Actividad | Horas Estimadas |
|-----------|----------------|
| Diseño de casos de prueba | — |
| Preparación de datos | — |
| Ejecución manual | — |
| Automatización (si aplica) | — |
| Retesting y regresión | — |
| Reportes | — |
| **Total** | **—** |

### Generar matriz de trazabilidad inicial

| ID Req | Descripción | Prioridad | Riesgo | # TC Estimados | Estado |
|--------|-------------|-----------|--------|----------------|--------|
| REQ-XX | ... | Alta/Media/Baja | Crítico/Alto/Medio/Bajo | N | Pendiente |

### Guardar reporte

Guardar el reporte en `docs/REQUIREMENTS_ANALYSIS_REPORT-YYYY-MM-DD.md`

### Preguntar al usuario

Presentar resumen con:
- Total de requerimientos analizados
- Ambigüedades encontradas
- Score de testabilidad

Opciones:
1. Revisar algún requerimiento específico en detalle
2. Proceder al diseño de casos de prueba (`/test-design`)
3. Enviar preguntas de clarificación al equipo
4. Finalizar y guardar

## Checklist de Validación

### Fase 1: Recopilación
- [ ] Nombre del proyecto definido
- [ ] Tipo de documento identificado
- [ ] Contexto del negocio documentado
- [ ] Requerimientos funcionales extraídos
- [ ] Requerimientos no funcionales extraídos
- [ ] Criterios de aceptación identificados
- [ ] Actores/roles mapeados
- [ ] Flujos principales y alternativos identificados

### Fase 2: Evaluación de Testabilidad
- [ ] Cada requerimiento evaluado con criterios SMART
- [ ] Ambigüedades identificadas y documentadas
- [ ] Requerimientos incompletos detectados
- [ ] Contradicciones encontradas
- [ ] Preguntas de clarificación formuladas
- [ ] Score de testabilidad calculado

### Fase 3: Análisis de Riesgos
- [ ] Matriz de riesgo por funcionalidad completada
- [ ] Áreas de mayor riesgo identificadas
- [ ] Estrategia de pruebas definida por nivel

### Fase 4: Plan y Estimación
- [ ] Alcance de pruebas definido (in/out scope)
- [ ] Criterios de entrada y salida establecidos
- [ ] Esfuerzo estimado por actividad
- [ ] Matriz de trazabilidad inicial creada
- [ ] Ambiente de pruebas especificado
- [ ] Riesgos del plan documentados con mitigaciones
- [ ] Reporte guardado en `docs/`

### Validación Final
- [ ] Reporte incluye preguntas accionables para el equipo
- [ ] Prioridades de prueba claras y justificadas
- [ ] Matriz de trazabilidad cubre todos los requerimientos
