---
name: "qa-regression"
description: "Pruebas de regresión, retesting, verificación de bugs corregidos, regression testing, estabilidad del build, smoke test, side effects, regresión completa, regresión parcial, bugs reabiertos"
---

# Retesting y Pruebas de Regresión

Este skill guía la ejecución de retesting de bugs corregidos y pruebas de regresión para evaluar la estabilidad del build.

## Fase 1: BUILD — Identificación de Bugs Corregidos y Alcance

### Preguntar al usuario

1. **Nombre del proyecto/sprint:** ¿Qué estamos validando?
2. **Lista de bugs corregidos:** IDs de los bugs que fueron arreglados
3. **Cambios realizados:** ¿Qué módulos fueron modificados?
4. **Build/Versión actual:** Versión con los fixes aplicados
5. **Build/Versión anterior:** Versión donde se encontraron los bugs
6. **Ambiente:** ¿Dónde validamos?
7. **¿Existe suite de regresión automatizada?** (Sí/No)

### Acciones

- Cargar bugs corregidos y verificar que cada uno tiene:
  - Bug ID original
  - Descripción del bug
  - Módulo afectado
  - Pasos de reproducción originales
  - Fix aplicado (descripción del cambio)

- Determinar alcance de regresión:
  - Módulos directamente modificados → Regresión completa
  - Módulos dependientes → Regresión parcial
  - Módulos no relacionados → Smoke test

## Fase 2: MEASURE — Ejecución de Retesting

### Protocolo de Retesting

Para cada bug corregido:

1. Reproducir el bug con los **pasos originales exactos**
2. Verificar que el resultado esperado ahora se cumple
3. Probar variaciones del escenario original
4. Verificar con diferentes datos de prueba
5. Registrar resultado:

| Bug ID | Título | Versión Fix | Resultado |
|--------|--------|-------------|-----------|
| BUG-XX | ... | vX.X | ✅ Verificado / ❌ No corregido / ⚠️ Parcial / 🔄 Nuevo bug |

**Posibles resultados:**
- ✅ **Verificado** — Bug corregido, funciona según lo esperado
- ❌ **No corregido** — Bug persiste, reabrir ticket
- ⚠️ **Parcialmente corregido** — Corregido para un escenario pero no para todos
- 🔄 **Nuevo bug** — El fix introdujo un nuevo problema (side effect)

### Para bugs reabiertos, documentar

- Evidencia de que persiste
- Diferencias con comportamiento anterior
- Detalles adicionales para el desarrollador

## Fase 3: ANALYZE — Ejecución de Pruebas de Regresión

### Niveles de regresión

**Nivel 1 — Smoke Test (15-30 min):**
- Aplicación carga correctamente
- Login/Logout funcional
- Navegación principal funciona
- Flujos críticos del negocio responden
- APIs principales responden

**Nivel 2 — Regresión Parcial (1-4 horas):**
- Todos los flujos del módulo modificado
- Flujos de módulos dependientes
- Integraciones afectadas

**Nivel 3 — Regresión Completa (4+ horas):**
- Suite completa de casos de prueba
- Todos los módulos
- Cross-browser/device si aplica

### Registrar resultados

| TC ID | Módulo | Resultado | Notas |
|-------|--------|-----------|-------|
| TC-XX | ... | ✅ Pass / ❌ Fail | ... |

### Identificar bugs de regresión

Nuevos bugs causados por los cambios:
- Funcionalidades que antes funcionaban y ahora no
- Side effects de las correcciones
- Problemas de rendimiento introducidos
- Incompatibilidades nuevas

### Calcular métricas

| Métrica | Valor |
|---------|-------|
| Total TC de regresión | — |
| TC Pass | — |
| TC Fail (regresiones) | — |
| Tasa de regresión | (Fail/Total) × 100 = — % |
| Bugs verificados | — / — |
| Bugs reabiertos | — |
| Nuevos bugs por fixes | — |
| Fix Effectiveness | (Verificados/Total bugs) × 100 = — % |

## Fase 4: DEPLOY — Reporte de Regresión

### Generar reporte con

- Resumen de retesting (bugs verificados vs reabiertos)
- Resultados de regresión (pass/fail)
- Nuevos bugs encontrados
- Análisis de estabilidad del build
- Recomendación de release

### Determinar estabilidad del build

- 🟢 **Estable** — Todos los bugs verificados, sin regresiones
- 🟡 **Aceptable** — Bugs verificados, regresiones menores con workaround
- 🔴 **Inestable** — Bugs reabiertos o regresiones críticas

### Guardar reporte

Guardar en `docs/REGRESSION_REPORT-YYYY-MM-DD.md`

### Preguntar al usuario

Presentar resumen con:
- Estabilidad del Build
- Bugs Verificados vs Total
- Regresiones encontradas

Opciones:
1. Ver detalle de bugs reabiertos
2. Crear reportes para nuevas regresiones (`/bug`)
3. Ejecutar pruebas adicionales en un módulo específico
4. Generar reporte para release sign-off
5. Finalizar y guardar

## Checklist de Validación

### Pre-Ejecución
- [ ] Build con fixes desplegado en ambiente de pruebas
- [ ] Módulos modificados identificados
- [ ] Suite de regresión actualizada
- [ ] Datos de prueba preparados

### Smoke Test
- [ ] Aplicación carga correctamente
- [ ] Login/Logout funcional
- [ ] Navegación principal funciona
- [ ] Feature principal del negocio responde

### Retesting
- [ ] Cada bug retesteado con pasos originales
- [ ] Variaciones del escenario probadas
- [ ] Resultado documentado: Verificado / No Corregido / Parcial
- [ ] Bugs reabiertos con evidencia actualizada

### Regresión
- [ ] CRUD completo funcional
- [ ] Validaciones de formularios intactas
- [ ] Permisos y roles correctos
- [ ] Mensajes de error/éxito correctos

### Post-Ejecución
- [ ] Métricas calculadas
- [ ] Nuevas regresiones reportadas
- [ ] Estabilidad del build evaluada
- [ ] Recomendación Go/No-Go documentada
- [ ] Reporte guardado en `docs/`
