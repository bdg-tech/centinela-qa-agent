---
name: "qa-automation-strategy"
description: "Estrategia de automatización, automation strategy, Playwright, Cypress, Selenium, framework de pruebas, pirámide de testing, ROI, CI/CD, herramientas de automatización, selección de herramientas, roadmap"
---

# Estrategia de Automatización de Pruebas

Este skill guía el diseño de una estrategia de automatización de pruebas para el proyecto.

## Fase 1: BUILD — Evaluación del Contexto y Madurez Actual

### Preguntar al usuario

1. **Nombre del proyecto:** ¿Qué proyecto vamos a automatizar?
2. **Tipo de aplicación:** Web (SPA, MPA, PWA), Mobile (iOS, Android, Híbrida), API/Microservicios, Desktop, Combinación
3. **Stack tecnológico:** ¿Qué tecnologías usa? (React, Angular, Java, Node, etc.)
4. **Estado actual de automatización:**
   - Sin automatización (empezando desde cero)
   - Automatización parcial (indicar cobertura aproximada)
   - Suite existente que necesita mejora
5. **Equipo disponible:** ¿Cuántos QA? ¿Experiencia en automatización? ¿Developers participan en testing?
6. **CI/CD existente:** ¿Usan pipeline? (Jenkins, GitHub Actions, Azure DevOps, etc.)
7. **Presupuesto/Restricciones:** ¿Herramientas open source o licenciadas?

Si no hay respuesta detallada, explorar el código del proyecto para inferir stack tecnológico y tipo de aplicación.

## Fase 2: MEASURE — Selección de Herramientas y Framework

### Evaluar herramientas según contexto

**Para Aplicaciones Web:**

| Herramienta | Lenguaje | Fortaleza | Curva de Aprendizaje |
|-------------|----------|-----------|---------------------|
| Playwright | JS/TS, Python, Java, C# | Multi-browser, rápido, moderno | Media |
| Cypress | JavaScript/TypeScript | DX excelente, debugging fácil | Baja |
| Selenium | Java, Python, C#, JS | Madurez, comunidad masiva | Media-Alta |
| TestCafe | JavaScript/TypeScript | Sin WebDriver, fácil setup | Baja |

**Para APIs:**

| Herramienta | Fortaleza | Ideal Para |
|-------------|-----------|------------|
| Postman/Newman | Visual, colecciones, CI | Equipos mixtos |
| RestAssured | Java nativo, potente | Equipos Java |
| SuperTest | Node.js nativo, liviano | Equipos Node |
| k6 | Rendimiento + funcional | Load testing |

**Para Mobile:**

| Herramienta | Plataforma | Fortaleza |
|-------------|-----------|-----------|
| Appium | iOS + Android | Estándar de la industria |
| Detox | React Native | Rápido, confiable para RN |
| Maestro | iOS + Android | Simple, declarativo (YAML) |

### Recomendar framework y estructura

**Patrón de Diseño Recomendado:**
- **Page Object Model (POM)** para UI tests
- **API Client Pattern** para API tests
- **Data-Driven Testing** para múltiples escenarios
- **BDD con Cucumber** si el equipo trabaja con Gherkin

**Estructura de Proyecto Sugerida:**

```
tests/
├── e2e/              # Tests end-to-end
│   ├── pages/        # Page Objects
│   ├── specs/        # Test specs
│   └── fixtures/     # Test data
├── api/              # API tests
│   ├── clients/      # API clients
│   └── specs/        # API test specs
├── utils/            # Helpers y utilities
├── config/           # Configuración por ambiente
└── reports/          # Reportes generados
```

## Fase 3: ANALYZE — Pirámide de Pruebas y Priorización

### Definir pirámide de pruebas

```
        /  E2E  \        (10-20%) - Flujos críticos end-to-end
       /  API/Int \      (20-30%) - Integración y API tests
      / Unit Tests  \    (50-70%) - Tests unitarios (developers)
```

| Nivel | % Automatizado | Responsable | Frecuencia |
|-------|---------------|-------------|------------|
| Unit | 70-80% | Developers | Cada commit |
| API/Integration | 60-70% | QA + Dev | Cada PR/merge |
| E2E/UI | 20-30% | QA Automation | Nightly / Pre-release |
| Manual exploratorio | 100% manual | QA Manual | Sprint |

### Criterios para automatizar

**Automatizar (alta prioridad):**
- ✅ Smoke tests (validación rápida post-deploy)
- ✅ Pruebas de regresión repetitivas
- ✅ Flujos críticos del negocio (login, compra, registro)
- ✅ Validaciones de API (CRUD, contratos)
- ✅ Pruebas de datos (múltiples combinaciones)
- ✅ Cross-browser testing

**Mantener manual:**
- ❌ Pruebas exploratorias
- ❌ Pruebas de UX/usabilidad
- ❌ Escenarios que cambian frecuentemente
- ❌ Pruebas de una sola vez
- ❌ Validación visual subjetiva

### Estimar ROI

```
Costo Manual = (Tiempo_ejecución_manual × Costo_hora × Frecuencia_año)
Costo Auto   = (Tiempo_desarrollo × Costo_hora) + (Mantenimiento_año)
ROI          = Costo Manual - Costo Auto
Breakeven    = Costo_desarrollo / (Costo_manual_por_ejecución - Costo_auto_por_ejecución)
```

## Fase 4: DEPLOY — Plan de Implementación y Roadmap

### Roadmap por fases

**Fase 1 — Foundation (Semanas 1-2):**
- Setup del framework y estructura del proyecto
- Configuración de CI/CD pipeline
- Primer smoke test automatizado
- Page Objects para flujos principales

**Fase 2 — Core Coverage (Semanas 3-6):**
- Automatizar flujos críticos del negocio
- API tests para servicios principales
- Integración con pipeline de CI/CD
- Reportes HTML automatizados

**Fase 3 — Expansion (Semanas 7-12):**
- Expandir cobertura a flujos secundarios
- Data-driven tests
- Cross-browser testing
- Pruebas de rendimiento básicas

**Fase 4 — Maturity (Mes 4+):**
- Dashboard de métricas
- Pruebas de rendimiento avanzadas
- Visual regression testing
- Mantenimiento y optimización

### Métricas de éxito

| Métrica | Target Fase 1 | Target Fase 4 |
|---------|---------------|---------------|
| Cobertura automatizada | 30% | 70% |
| Tiempo de ejecución de suite | < 30 min | < 15 min |
| Estabilidad (no-flaky) | > 90% | > 98% |
| Defectos detectados por auto | 10% | 40% |
| Tiempo de regresión manual | -30% | -70% |

### Guardar reporte

Guardar en `docs/AUTOMATION_STRATEGY_REPORT-YYYY-MM-DD.md`

### Preguntar al usuario

Presentar resumen con:
- Herramienta recomendada
- Cobertura objetivo (%)
- Tiempo estimado para Fase 1

Opciones:
1. Profundizar en alguna herramienta específica
2. Generar código boilerplate del framework
3. Crear plan de capacitación para el equipo
4. Ajustar presupuesto o restricciones
5. Finalizar y guardar
