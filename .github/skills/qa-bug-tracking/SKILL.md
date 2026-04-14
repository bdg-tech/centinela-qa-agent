---
name: "qa-bug-tracking"
description: "Reporte de bugs, bug report, defectos, severidad, prioridad, pasos de reproducción, evidencia, tracking de bugs, reporte de defectos, clasificación de bugs, workaround, impacto"
---

# Reporte y Seguimiento de Bugs

Este skill guía la creación de reportes de bugs profesionales con clasificación estandarizada.

## Fase 1: BUILD — Identificación y Contexto del Defecto

### Preguntar al usuario

1. **¿Qué estabas haciendo?** (pasos que ejecutaste)
2. **¿Qué esperabas que pasara?**
3. **¿Qué pasó realmente?**
4. **¿Dónde ocurre?** (módulo, pantalla, URL)
5. **¿En qué ambiente?** (Dev/QA/Staging/Prod)
6. **¿Tienes capturas de pantalla o logs?**
7. **¿Es reproducible siempre o intermitente?**
8. **¿Está asociado a un caso de prueba?** (TC-ID si existe)
9. **Abreviatura del proyecto:** (ej: LOGIN, CART, API — para generar el Bug ID)

### Acciones

- Generar ID único: `BUG-[ABREVIATURA]-[NNN]` (ej: BUG-LOGIN-001)
- Guardar: Bug ID, título descriptivo (máx 80 caracteres), módulo afectado, ambiente, TC relacionado, reportador

## Fase 2: MEASURE — Documentación Detallada

### Estructurar pasos de reproducción

**Precondiciones:**
- Estado requerido antes de reproducir
- Datos necesarios
- Usuario/rol específico

**Pasos de Reproducción:**
1. [Acción precisa]
2. [Acción precisa]
3. ...
N. [Acción que desencadena el bug]

**Resultado Esperado:**
[Descripción clara de lo que debería ocurrir]

**Resultado Actual:**
[Descripción precisa de lo que ocurre, incluyendo mensajes de error]

**Frecuencia:**
- Siempre (100%)
- Frecuente (>50%)
- Intermitente (<50%)
- Rara vez (<10%)
- Una vez (no reproducido de nuevo)

### Recopilar evidencia

- Capturas de pantalla del error
- Video de reproducción (si es complejo)
- Logs del navegador (Console)
- Logs del servidor (si disponibles)
- Network requests relevantes (HAR)
- Stack trace (si visible)

### Documentar ambiente técnico

- Navegador y versión
- Sistema operativo
- Resolución de pantalla
- Dispositivo (si mobile)
- Versión de la aplicación / Build number
- Datos de prueba utilizados

## Fase 3: ANALYZE — Clasificación y Evaluación de Impacto

### Clasificar severidad

| Severidad | Criterio | Ejemplo |
|-----------|----------|---------|
| 🔴 **Crítica** | App no funcional, pérdida de datos, seguridad comprometida, sin workaround | Crash al iniciar, datos borrados, bypass de login |
| 🟠 **Alta** | Funcionalidad principal bloqueada, sin workaround viable | No se puede completar una compra, pagos fallan |
| 🟡 **Media** | Funcionalidad afectada pero con workaround | Filtro no funciona pero se puede buscar manualmente |
| 🟢 **Baja** | Cosmético, mejora menor, no bloquea funcionalidad | Typo en texto, alineación de UI, color incorrecto |

### Evaluar prioridad de corrección

| Prioridad | Criterio | SLA Sugerido |
|-----------|----------|--------------|
| P1 - Inmediata | Bloquea release, impacto masivo | 24 horas |
| P2 - Urgente | Afecta funcionalidad crítica | 48-72 horas |
| P3 - Normal | Afecta funcionalidad secundaria | Sprint actual |
| P4 - Baja | Mejora menor, cosmético | Backlog |

### Determinar tipo de defecto

- **Funcional** — No cumple con el requerimiento
- **UI/UX** — Problema visual o de usabilidad
- **Rendimiento** — Lentitud, timeout, consumo excesivo
- **Datos** — Información incorrecta, pérdida de datos
- **Seguridad** — Vulnerabilidad, exposición de datos
- **Integración** — Fallo entre componentes/servicios
- **Compatibilidad** — Solo ocurre en navegador/dispositivo específico

### Análisis de impacto

- ¿Cuántos usuarios están afectados?
- ¿Es un flujo crítico del negocio?
- ¿Hay workaround disponible?
- ¿Está en producción?
- ¿Bloquea otras pruebas o desarrollo?

## Fase 4: DEPLOY — Generación del Reporte Formal

### Generar reporte en formato estándar

```markdown
## BUG-XXXX: [Título del Bug]

**Severidad:** [Crítica/Alta/Media/Baja]
**Prioridad:** [P1/P2/P3/P4]
**Tipo:** [Funcional/UI/Rendimiento/Datos/Seguridad]
**Estado:** Nuevo
**Reportado por:** [nombre]
**Fecha:** [fecha]
**Ambiente:** [ambiente]
**Versión:** [build_version]
**Módulo:** [módulo]
**TC Relacionado:** [TC-ID]

### Descripción
[Resumen claro del problema]

### Pasos de Reproducción
1. ...

### Resultado Esperado
[...]

### Resultado Actual
[...]

### Evidencia
[Capturas, logs]

### Ambiente Técnico
[Navegador, SO, etc.]

### Workaround
[Si existe]
```

### Si hay múltiples bugs, generar tabla resumen

| Bug ID | Título | Severidad | Prioridad | Módulo | Estado |
|--------|--------|-----------|-----------|--------|--------|
| BUG-XX | ... | Crítica | P1 | ... | Nuevo |

### Guardar reporte

Guardar en `docs/BUG_REPORT-YYYY-MM-DD.md`

### Preguntar al usuario

Presentar resumen con:
- Bug ID y título
- Severidad y Prioridad

Opciones:
1. Reportar otro bug
2. Editar este reporte
3. Exportar en formato para Jira/Azure DevOps
4. Volver a la ejecución de pruebas (`/execute`)
5. Finalizar y guardar

## Checklist de Calidad del Reporte

### Identificación
- [ ] Bug ID único asignado
- [ ] Título descriptivo y conciso (máx 80 caracteres)
- [ ] Título incluye: [Módulo] Acción - Problema observado

### Clasificación
- [ ] Severidad asignada correctamente
- [ ] Prioridad definida
- [ ] Tipo de bug clasificado
- [ ] Módulo afectado identificado

### Reproducibilidad
- [ ] Precondiciones claramente especificadas
- [ ] Pasos numerados y atómicos
- [ ] Datos de prueba específicos incluidos
- [ ] Frecuencia de reproducción documentada
- [ ] Otro tester podría reproducir con solo leer el reporte

### Evidencia
- [ ] Captura de pantalla adjunta
- [ ] Logs del navegador copiados (si hay errores)
- [ ] Network request/response incluido (si aplica)

### Calidad
- [ ] Libre de juicios personales
- [ ] Lenguaje objetivo y técnico
- [ ] Completo pero conciso
