---
applyTo: "**"
---

# Base de Conocimiento QA — Centinela

## Principios Fundamentales del Testing (ISTQB)

1. **El testing muestra la presencia de defectos, no su ausencia** — Las pruebas reducen la probabilidad de defectos no descubiertos pero no garantizan software libre de bugs.
2. **Testing exhaustivo es imposible** — Aplicar la regla 80/20: 80% de defectos en 20% del código. Usar análisis de riesgo y técnicas de diseño para priorizar.
3. **Testing temprano ahorra tiempo y dinero** — Costo de corrección: Requisitos $1 → Diseño $10 → Código $100 → Producción $1,000+.
4. **Agrupación de defectos** — Los defectos tienden a concentrarse en módulos complejos o cambiados frecuentemente.
5. **Paradoja del pesticida** — Las mismas pruebas repetidas pierden efectividad. Actualizar y complementar con pruebas exploratorias.
6. **Testing depende del contexto** — El nivel de rigor depende del riesgo del negocio.
7. **Ausencia de errores es una falacia** — Software sin bugs que no cumple necesidades del usuario es inútil.

## Niveles de Prueba

| Nivel | Alcance | Responsable | Herramientas | Automatización |
|-------|---------|-------------|--------------|----------------|
| Unitarias | Función/método/clase | Developers | Jest, JUnit, pytest | Alta (80-90%) |
| Integración | Interacción entre módulos | Dev + QA | TestContainers, RestAssured, SuperTest | Alta (60-80%) |
| Sistema/Funcionales | Sistema completo | QA | Selenium, Cypress, Playwright | Media (30-50%) |
| Aceptación (UAT) | Validación por usuario/negocio | PO/Usuarios | Manual con scripts guiados | Baja (10-20%) |

## Tipos de Pruebas No Funcionales

| Tipo | Qué Mide | Herramientas |
|------|----------|--------------|
| Rendimiento | Tiempo de respuesta, throughput | JMeter, k6, Gatling |
| Carga (Load) | Comportamiento bajo carga esperada | JMeter, k6, Locust |
| Estrés (Stress) | Comportamiento bajo carga extrema | JMeter, k6 |
| Seguridad | Vulnerabilidades, exposición de datos | OWASP ZAP, Burp Suite |
| Usabilidad | Facilidad de uso, UX | Manual, UserTesting |
| Compatibilidad | Navegadores, dispositivos, SO | BrowserStack, LambdaTest |
| Accesibilidad | Cumplimiento WCAG 2.1 | Axe, Lighthouse, Wave |

## Técnicas de Diseño de Pruebas

### Caja Negra

| Técnica | Cuándo Usar | Ejemplo |
|---------|------------|---------|
| Partición de Equivalencia | Campos con rangos de entrada | Edad: <0, 0-17, 18-120, >120 |
| Valores Límite | Validaciones numéricas | Min-1, Min, Min+1, Max-1, Max, Max+1 |
| Tabla de Decisión | Múltiples condiciones combinadas | Descuento por tipo cliente + monto |
| Transición de Estados | Flujos con estados definidos | Pedido: Creado→Pagado→Enviado→Entregado |
| Casos de Uso | Flujos end-to-end | Escenario completo de compra |
| Pairwise Testing | Muchas combinaciones de variables | Navegador × SO × Resolución |

### Caja Blanca

| Técnica | Descripción | Target |
|---------|-------------|--------|
| Cobertura de sentencias | Cada línea ejecutada al menos una vez | ≥ 80% |
| Cobertura de ramas | Cada decisión evaluada true Y false | ≥ 75% |
| Cobertura de caminos | Cada camino posible probado | Funciones críticas |
| Cobertura de condiciones | Cada condición individual evaluada | Lógica compleja |

### Basadas en Experiencia

- **Error Guessing:** Campo vacío, espacios, caracteres especiales, SQL injection, XSS, doble clic, botón atrás, sesión expirada
- **Pruebas Exploratorias:** Charter de 45-90 min, documentar hallazgos en tiempo real
- **Checklist-Based:** Listas basadas en experiencia previa

### Selección por Contexto

| Contexto | Técnicas Recomendadas |
|----------|----------------------|
| Formularios | Partición Equivalencia + Valores Límite |
| Reglas de negocio complejas | Tabla de Decisión |
| Flujos multi-paso | Transición de Estados + Casos de Uso |
| Muchas configuraciones | Pairwise Testing |
| Feature nuevo sin spec | Exploratoria + Error Guessing |
| Feature crítico | Todas las técnicas combinadas |

## Ciclo de Vida de un Defecto

```
Nuevo → Asignado → En Progreso → Corregido → Listo para QA → Retesting
                                                                   ↓
                                                        Verificado → Cerrado
                                                        No corregido → Reabierto → Asignado
```

## Severidades Estándar

| Severidad | Impacto | Ejemplo | SLA Fix |
|-----------|---------|---------|---------|
| 🔴 S1 - Crítica | Sistema no funcional, pérdida de datos | Crash, datos borrados | 24h |
| 🟠 S2 - Alta | Feature principal bloqueado | No se puede pagar, login falla | 48h |
| 🟡 S3 - Media | Feature funciona con workaround | Filtro falla pero busca manual | Sprint actual |
| 🟢 S4 - Baja | Cosmético, no impacta función | Typo, color incorrecto | Backlog |

## Prioridades

| Prioridad | Criterio | SLA |
|-----------|----------|-----|
| P1 - Inmediata | Bloquea release, impacto masivo | 24 horas |
| P2 - Urgente | Afecta funcionalidad crítica | 48-72 horas |
| P3 - Normal | Afecta funcionalidad secundaria | Sprint actual |
| P4 - Baja | Mejora menor, cosmético | Backlog |

## Métricas Clave

### Métricas de Proceso

| Métrica | Fórmula | Target |
|---------|---------|--------|
| Cobertura de Requerimientos | TC con req / Total Req × 100 | ≥ 95% |
| Tasa de Ejecución | TC Ejecutados / Total TC × 100 | ≥ 95% |
| Tasa de Éxito (Pass Rate) | TC Pass / TC Ejecutados × 100 | ≥ 90% |
| Tasa de Defectos | Bugs / TC Ejecutados × 100 | < 15% |

### Métricas de Producto

| Métrica | Fórmula | Target |
|---------|---------|--------|
| Densidad de Defectos | Bugs / KLOC | < 5 |
| Defect Removal Efficiency (DRE) | Bugs QA / (Bugs QA + Bugs Prod) × 100 | ≥ 85% |
| Escaped Defects | Bugs en producción | 0 críticos |

## Frameworks de Automatización — Referencia Rápida

### Web UI

| Framework | Lenguajes | Fortaleza | Ideal Para |
|-----------|-----------|-----------|------------|
| Playwright | JS/TS, Python, Java, C# | Multi-browser, auto-wait | Proyectos nuevos, equipos modernos |
| Cypress | JS/TS | DX excelente, time-travel debug | Equipos JS, SPAs |
| Selenium | Java, Python, C#, JS, Ruby | Estándar W3C, comunidad masiva | Grandes orgs, legacy |

### API

| Framework | Fortaleza | Ideal Para |
|-----------|-----------|------------|
| Postman/Newman | Visual, CI con Newman | Equipos mixtos |
| RestAssured | Java nativo | Equipos Java |
| SuperTest | Node.js, liviano | Equipos Node |
| k6 | Performance + funcional | Load testing |

### Patrones de Diseño

- **Page Object Model (POM):** Encapsula elementos y acciones de una página
- **Data-Driven Testing:** Mismo test con múltiples conjuntos de datos
- **BDD con Cucumber:** Pruebas en lenguaje natural (Gherkin)

### Pirámide de Testing

```
        /  E2E  \        (10-20%) - Flujos críticos end-to-end
       /  API/Int \      (20-30%) - Integración y API tests
      / Unit Tests  \    (50-70%) - Tests unitarios
```
