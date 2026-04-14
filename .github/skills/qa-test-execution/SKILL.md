---
name: "qa-test-execution"
description: "Ejecución de pruebas, ejecutar pruebas, run tests, pass fail blocked, métricas de calidad, decisión Go No-Go, tasa de éxito, smoke test, pruebas funcionales, resultados de prueba, criterios de salida"
---

# Ejecución de Pruebas

Este skill guía la ejecución de pruebas manuales o automatizadas, registra resultados y genera una decisión Go/No-Go.

## Fase 1: BUILD — Preparación del Ambiente y Suite

### Preguntar al usuario

1. **Nombre del proyecto/sprint:** ¿Qué estamos probando?
2. **Suite de pruebas:** ¿Tienes casos de prueba definidos?
   - Si tiene, pegar o indicar ruta
   - Si no tiene, sugerir ejecutar `/test-design` primero
3. **Ambiente de pruebas:**
   - URL de la aplicación (si es web)
   - Versión/build a probar
   - Ambiente: Dev / QA / Staging / Pre-Prod
4. **Tipo de prueba:**
   - Smoke Test (pruebas básicas de sanidad)
   - Funcional completo
   - Pruebas de un feature específico
   - Exploratoria
5. **Navegador/Dispositivo:** ¿Dónde ejecutamos?

### Verificar criterios de entrada

- [ ] Ambiente de pruebas disponible y estable
- [ ] Build desplegado correctamente
- [ ] Datos de prueba preparados
- [ ] Casos de prueba revisados y actualizados
- [ ] Credenciales de acceso disponibles
- [ ] Dependencias externas operativas

### Organizar suite

- Ordenar por prioridad (Alta → Media → Baja)
- Agrupar por módulo/funcionalidad
- Inicializar estado de cada TC como "Pendiente"

## Fase 2: MEASURE — Ejecución y Registro de Resultados

### Para cada caso de prueba

1. Mostrar el TC actual con sus pasos
2. Si es posible ejecutar la prueba automáticamente (leer código, verificar comportamiento, ejecutar en terminal), hacerlo
3. Si requiere interacción manual, guiar al usuario paso a paso
4. Solicitar resultado:
   - ✅ **PASS** — Funciona según lo esperado
   - ❌ **FAIL** — No funciona, requiere bug report
   - ⚠️ **BLOCKED** — No se puede ejecutar (dependencia, ambiente)
   - ⏭️ **SKIPPED** — Omitido intencionalmente (justificar)

5. Si **FAIL**:
   - Solicitar resultado actual vs esperado
   - Solicitar evidencia (capturas, logs)
   - Generar bug report automático con la información
   - Clasificar severidad

6. Si **BLOCKED**:
   - Documentar motivo del bloqueo
   - Identificar dependencia
   - Proponer alternativa si existe

### Registrar métricas en tiempo real

| Estado | Cantidad | % |
|--------|----------|---|
| ✅ Pass | — | — |
| ❌ Fail | — | — |
| ⚠️ Blocked | — | — |
| ⏭️ Skipped | — | — |
| 🔄 Pendiente | — | — |
| **Total** | **—** | **100%** |

## Fase 3: ANALYZE — Análisis de Resultados y Métricas

### Calcular métricas de ejecución

| Métrica | Fórmula | Valor |
|---------|---------|-------|
| Tasa de Ejecución | (Ejecutados / Total) × 100 | — % |
| Tasa de Éxito | (Pass / Ejecutados) × 100 | — % |
| Tasa de Defectos | (Fail / Ejecutados) × 100 | — % |
| Densidad de Defectos | Defectos / Feature | — |
| Tasa de Bloqueo | (Blocked / Total) × 100 | — % |

### Analizar distribución de defectos

- Por módulo/funcionalidad
- Por severidad (Crítico/Alto/Medio/Bajo)
- Por tipo (Funcional, UI, Datos, Rendimiento)

### Evaluar criterios de salida

- [ ] Todos los TC de prioridad Alta ejecutados
- [ ] Tasa de éxito ≥ umbral definido (ej: 90%)
- [ ] Sin defectos Críticos abiertos
- [ ] Sin defectos Altos sin workaround
- [ ] Cobertura de funcionalidades ≥ 95%

### Generar decisión Go/No-Go

- 🟢 **GO** — Criterios de salida cumplidos, listo para siguiente fase
- 🟡 **GO CONDICIONAL** — Defectos menores pendientes, con plan de mitigación
- 🔴 **NO GO** — Defectos críticos/altos abiertos, requiere más ciclos de prueba

## Fase 4: DEPLOY — Reporte de Ejecución

### Generar reporte con

- Resumen ejecutivo con decisión Go/No-Go
- Dashboard de métricas
- Detalle de TC ejecutados con resultados
- Lista de defectos encontrados con severidad
- Análisis de riesgos pendientes
- Recomendaciones para el siguiente ciclo

### Guardar reporte

Guardar en `docs/TEST_EXECUTION_REPORT-YYYY-MM-DD.md`

### Preguntar al usuario

Presentar resumen con:
- Decisión Go/No-Go
- Tasa de Éxito (%)
- Defectos encontrados

Opciones:
1. Crear reportes detallados de bugs (`/bug`)
2. Revisar TC fallidos en detalle
3. Ejecutar pruebas adicionales
4. Generar reporte de regresión (`/regression`)
5. Finalizar y guardar

## Checklist de Validación

### Pre-Ejecución
- [ ] Ambiente estable y accesible
- [ ] Suite de pruebas cargada y organizada
- [ ] Criterios de entrada verificados
- [ ] Datos de prueba disponibles

### Durante Ejecución
- [ ] Cada TC ejecutado y resultado registrado
- [ ] Evidencia recopilada para cada FAIL
- [ ] Bug reports generados para cada defecto
- [ ] Métricas actualizadas en tiempo real

### Post-Ejecución
- [ ] Métricas de ejecución calculadas
- [ ] Distribución de defectos analizada
- [ ] Criterios de salida evaluados
- [ ] Decisión Go/No-Go documentada y justificada
- [ ] Reporte guardado en `docs/`
