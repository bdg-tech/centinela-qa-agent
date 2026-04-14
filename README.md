# Centinela — QA Agent for GitHub Copilot 🔍

**Versión:** 0.1.0  
**Última actualización:** 2026-04-14

Agente de QA portable para GitHub Copilot que ejecuta el ciclo completo de aseguramiento de calidad: análisis de requerimientos, diseño de casos de prueba, ejecución, reporte de bugs, regresión y estrategia de automatización.

---

## Instalación

### Requisitos

- VS Code con GitHub Copilot activo
- No requiere extensiones adicionales ni dependencias

### Instalar en un proyecto

Copiar las 4 carpetas dentro de `.github/` del proyecto destino:

```bash
git clone https://github.com/TU-USUARIO/centinela-qa-agent.git
cp -r centinela-qa-agent/.github/agents/     TU-PROYECTO/.github/agents/
cp -r centinela-qa-agent/.github/skills/     TU-PROYECTO/.github/skills/
cp -r centinela-qa-agent/.github/prompts/    TU-PROYECTO/.github/prompts/
cp -r centinela-qa-agent/.github/instructions/ TU-PROYECTO/.github/instructions/
```

**Windows (PowerShell):**

```powershell
git clone https://github.com/TU-USUARIO/centinela-qa-agent.git
xcopy /E /I centinela-qa-agent\.github\agents     TU-PROYECTO\.github\agents
xcopy /E /I centinela-qa-agent\.github\skills     TU-PROYECTO\.github\skills
xcopy /E /I centinela-qa-agent\.github\prompts    TU-PROYECTO\.github\prompts
xcopy /E /I centinela-qa-agent\.github\instructions TU-PROYECTO\.github\instructions
```

Abrir VS Code → Copilot Chat → seleccionar `@qa` → listo.

---

## Uso

### Invocar el agente

En Copilot Chat, seleccionar `@qa` en el dropdown de participantes o escribir `@qa` seguido de la instrucción.

### Slash-commands disponibles

| Comando | Descripción |
|---------|-------------|
| `@qa /requirements` | Analizar requerimientos y generar plan de pruebas |
| `@qa /test-design` | Diseñar casos de prueba con técnicas ISTQB |
| `@qa /execute` | Ejecutar pruebas y generar decisión Go/No-Go |
| `@qa /bug` | Reportar bug con clasificación profesional |
| `@qa /regression` | Retesting y pruebas de regresión |
| `@qa /automation` | Estrategia de automatización de pruebas |
| `@qa /full-cycle` | Ciclo completo de QA (orquesta todas las fases) |

### Ejemplos

```
@qa /full-cycle
@qa /requirements
@qa /test-design para el módulo de login
@qa /bug el checkout acepta emails sin @
@qa /automation
```

También se puede usar lenguaje natural:

```
@qa Analiza esta aplicación y genera un plan de pruebas
@qa Diseña casos de prueba para el carrito de compras
@qa Ejecuta ciclo completo de QA priorizando login y checkout
```

---

## Estructura

```
.github/
├── agents/
│   └── qa.agent.md                          # Agente principal (Centinela)
├── skills/
│   ├── qa-requirements-analysis/SKILL.md    # Análisis de requerimientos
│   ├── qa-test-case-design/SKILL.md         # Diseño de casos de prueba
│   ├── qa-test-execution/SKILL.md           # Ejecución de pruebas
│   ├── qa-bug-tracking/SKILL.md             # Reporte de bugs
│   ├── qa-regression/SKILL.md               # Pruebas de regresión
│   ├── qa-automation-strategy/SKILL.md      # Estrategia de automatización
│   └── qa-full-cycle/SKILL.md               # Ciclo completo (orquestador)
├── prompts/
│   ├── requirements.prompt.md               # /requirements
│   ├── test-design.prompt.md                # /test-design
│   ├── execute.prompt.md                    # /execute
│   ├── bug.prompt.md                        # /bug
│   ├── regression.prompt.md                 # /regression
│   ├── automation.prompt.md                 # /automation
│   └── full-cycle.prompt.md                 # /full-cycle
└── instructions/
    └── qa-knowledge.instructions.md         # Base de conocimiento ISTQB
```

---

## Ciclo de QA

Centinela sigue el ciclo completo de QA en 5 fases:

```
📋 Análisis de Requerimientos
    ↓ Evalúa testabilidad, detecta ambigüedades, genera plan
✍️ Diseño de Casos de Prueba
    ↓ Técnicas ISTQB: partición, límites, decisión, estados
▶️ Ejecución de Pruebas
    ↓ Registra Pass/Fail/Blocked, calcula métricas
🐛 Reporte de Bugs
    ↓ Severidad, prioridad, pasos, evidencia
📊 Reporte Final
    ↓ Métricas consolidadas, decisión Go/No-Go
```

---

## Compatibilidad

| Aspecto | Detalle |
|---------|---------|
| Proyectos | Cualquier proyecto (web, mobile, API, desktop) |
| Conflictos | No interfiere con `.github/workflows/`, `ISSUE_TEMPLATE/`, etc. |
| Dependencias | Ninguna — solo archivos `.md` |
| Lenguaje de salida | Español |

---

## Versionamiento

Este proyecto sigue [Semantic Versioning](https://semver.org/):

- **MAJOR** (1.0.0): Cambios incompatibles en la estructura de skills o agente
- **MINOR** (0.1.0): Nuevos skills, prompts o mejoras en lógica existente
- **PATCH** (0.0.1): Correcciones en instrucciones, typos, ajustes menores

Ver [CHANGELOG.md](CHANGELOG.md) para historial de cambios.

---

## Licencia

Uso interno. Todos los derechos reservados.
