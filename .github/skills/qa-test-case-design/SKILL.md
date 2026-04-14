---
name: "qa-test-case-design"
description: "Diseño de casos de prueba, test cases, partición de equivalencia, valores límite, tabla de decisión, transición de estados, pairwise, caja negra, caja blanca, Gherkin, BDD, suite de pruebas, cobertura de requerimientos, datos de prueba"
---

# Diseño de Casos de Prueba

Este skill guía el diseño de casos de prueba estructurados usando técnicas profesionales de caja negra y caja blanca.

## Fase 1: BUILD — Identificación del Alcance

### Preguntar al usuario

1. **Nombre del feature/módulo:** ¿Para qué funcionalidad diseñamos pruebas?
2. **Requerimientos/Criterios de aceptación:** Pegar los requerimientos o indicar que se explore el código
3. **Tipo de aplicación:** Web (Frontend/Backend), Mobile, API/Microservicios, Desktop
4. **¿Existe un análisis de requerimientos previo?** (de `/requirements`)
5. **Nivel de detalle deseado:**
   - Alto nivel (escenarios principales)
   - Detallado (paso a paso con datos específicos)
   - Exhaustivo (incluye todos los escenarios de borde)
6. **Formato preferido:** Tabla clásica, Gherkin/BDD, o ambos

### Acciones

- Guardar feature, tipo de aplicación y nivel de detalle
- Si el usuario indica explorar el código, leer los archivos relevantes del proyecto
- Identificar y listar todos los escenarios a probar:
  - Flujos principales (Happy Path)
  - Flujos alternativos
  - Flujos de error/excepción
  - Condiciones de borde (boundary values)
  - Combinaciones de datos

## Fase 2: MEASURE — Aplicación de Técnicas de Diseño

### Seleccionar y aplicar técnicas según el contexto

**Técnicas de Caja Negra:**

| Técnica | Cuándo Usar | Ejemplo |
|---------|------------|---------|
| Partición de Equivalencia | Campos con rangos de entrada | Edad: <0, 0-17, 18-120, >120 |
| Valores Límite | Validaciones numéricas | Min-1, Min, Min+1, Max-1, Max, Max+1 |
| Tabla de Decisión | Múltiples condiciones combinadas | Descuento por tipo de cliente + monto |
| Transición de Estados | Flujos con estados definidos | Pedido: Creado→Pagado→Enviado→Entregado |
| Casos de Uso | Flujos end-to-end | Escenario completo de compra |
| Pairwise Testing | Muchas combinaciones de variables | Navegador × SO × Resolución |

**Técnicas de Caja Blanca (si hay acceso al código):**

| Técnica | Descripción |
|---------|-------------|
| Cobertura de sentencias | Cada línea de código ejecutada al menos una vez |
| Cobertura de ramas | Cada decisión (if/else) probada |
| Cobertura de caminos | Cada camino posible probado |

### Para cada escenario, definir caso de prueba con

- **TC-ID:** Identificador único `TC-[FEATURE]-[NNN]`
- **Título:** Descripción breve y descriptiva
- **Precondiciones:** Estado requerido antes de ejecutar
- **Datos de prueba:** Valores específicos a usar
- **Pasos:** Secuencia detallada de acciones
- **Resultado esperado:** Comportamiento correcto verificable
- **Prioridad:** Alta / Media / Baja
- **Tipo:** Positivo / Negativo / Borde / Destructivo
- **Req asociado:** ID del requerimiento que cubre

### Generar datos de prueba específicos

- Datos válidos (happy path)
- Datos inválidos por tipo (texto en campo numérico)
- Datos de borde (mínimo, máximo, vacío, nulo)
- Datos especiales (caracteres especiales, unicode, SQL injection strings)
- Datos de gran volumen (campos muy largos)

## Fase 3: ANALYZE — Revisión de Cobertura y Optimización

### Calcular métricas de cobertura

| Métrica | Valor |
|---------|-------|
| Total de casos de prueba | — |
| Casos positivos | — |
| Casos negativos | — |
| Casos de borde | — |
| Requerimientos cubiertos | — / — |
| Cobertura de requerimientos | — % |

### Verificar cobertura por tipo

- ✅ Funcionalidad principal (Happy Path)
- ✅ Validaciones de entrada (campos obligatorios, formatos)
- ✅ Manejo de errores (mensajes al usuario)
- ✅ Condiciones de borde (límites de datos)
- ✅ Seguridad básica (XSS, inyección en campos)
- ✅ Usabilidad (navegación, feedback visual)
- ✅ Compatibilidad (navegadores, dispositivos) si aplica

### Optimizar suite

- Eliminar casos de prueba redundantes
- Fusionar pasos que cubren el mismo escenario
- Priorizar por riesgo e impacto al negocio
- Identificar candidatos para automatización

## Fase 4: DEPLOY — Documentación y Entrega

### Generar suite en formato solicitado

**Formato Tabla (default):**

| TC-ID | Título | Precondiciones | Pasos | Resultado Esperado | Prioridad | Estado |
|-------|--------|----------------|-------|--------------------|-----------|--------|

**Formato Gherkin/BDD:**

```gherkin
Feature: [Nombre del Feature]

  Scenario: [Escenario]
    Given [Precondición]
    When [Acción]
    Then [Resultado esperado]
    And [Validación adicional]
```

### Generar matriz de trazabilidad

| Req ID | Descripción | TC IDs | Cobertura |
|--------|-------------|--------|-----------|
| REQ-XX | ... | TC-XX-001, TC-XX-002 | ✅ |

### Guardar reporte

Guardar en `docs/TEST_CASES_REPORT-YYYY-MM-DD.md`

### Preguntar al usuario

Presentar resumen con:
- Total TC diseñados
- Cobertura de requerimientos (%)
- Candidatos para automatización

Opciones:
1. Revisar o modificar algún caso de prueba
2. Agregar más escenarios de borde
3. Exportar en formato Gherkin/BDD
4. Proceder a ejecutar las pruebas (`/execute`)
5. Finalizar y guardar

## Checklist de Validación

### Estructura y Formato
- [ ] Cada TC tiene un ID único y descriptivo (TC-[MOD]-[NNN])
- [ ] Título es claro y describe el escenario
- [ ] Precondiciones claramente definidas
- [ ] Pasos secuenciales, numerados y atómicos (una acción por paso)
- [ ] Resultado esperado verificable objetivamente
- [ ] Tipo de prueba definido (Positivo/Negativo/Borde/Destructivo)
- [ ] Prioridad asignada (Alta/Media/Baja)

### Completitud
- [ ] Happy Path cubierto
- [ ] Escenarios negativos incluidos
- [ ] Condiciones de borde probadas
- [ ] Mensajes de error validados
- [ ] Flujos alternativos documentados
- [ ] Datos de prueba específicos definidos

### Trazabilidad
- [ ] Cada TC referencia al menos un requerimiento
- [ ] Cada requerimiento tiene al menos un TC asociado
- [ ] Matriz de trazabilidad actualizada
- [ ] Cobertura ≥ 90%

### Independencia y Reproducibilidad
- [ ] Cada TC puede ejecutarse independientemente
- [ ] Datos de prueba son auto-contenidos
- [ ] Otro tester puede ejecutar el TC sin preguntas adicionales

### Validaciones de Datos
- [ ] Campos obligatorios verificados
- [ ] Formatos validados (email, teléfono, fecha, moneda)
- [ ] Longitudes mínimas y máximas probadas
- [ ] Caracteres especiales probados
- [ ] Valores nulos y vacíos
- [ ] Inyección (SQL, XSS) probada en campos de entrada
