# 064 · Mentores NPC IA — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** mentores NPC con personalidad y memoria para practicar conversaciones profesionales.
**Arquetipo:** IA educativa · **Mercado:** educadores · **Veredicto:** COMPILABLE HOY.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-064` |
| operationKey | `op-2026-064-l64` |
| nombre | Mentores NPC |
| dominio | `mentores.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+064@agntiapro.com` |

## 2. Bundle V1

- **Personas:** diseño de personajes (`personajes+064@`) y calidad pedagógica (`calidad+064@`).
- **Membresías:** owner, admin y member; tercera cuenta de centro.
- **Automatización:** `cron` semanal → sesiones, coste y feedback.
- **Conexiones:** `llm-provider` (api_key), `stripe` (api_key), `dataset-casos` (dataset).

## 3. Perfil comercial

- **Oferta:** NPC mentor con rol, objetivos y memoria de sesión; escenarios de entrevista o negociación.
- **ICP:** escuelas de negocio, FP y equipos de ventas.
- **Precios (hipótesis):** sesión 9 €; pack 10 69 €; licencia centro 490 €/mes.
- **Tono:** exigente y respetuoso; sin manipular emocionalmente.
- **Límites:** no simular una persona real; no evaluar salud mental; avisar de que es IA.

## 4. Modelo de negocio

Entidades: `mentor`, `escenario`, `sesión`, `alumno`, `evaluación`, `licencia`.
Estados: borrador → probado → publicado → licenciado.
**Desvío:** el schema fijo no cubre mentor ni sesión.

## 5. Operación

1. `sop-personaje` (manual): rol, límites y voz.
2. `sop-escenario` (manual): objetivo, dificultad y cierre.
3. `sop-evaluación` (manual): rúbrica y feedback humano.

Automatización: resumen semanal de sesiones y coste por alumno.

## 6. Conocimiento y agentes

- Docs: guía de personajes, escenarios y política de IA.
- Memorias: oferta, ICP, precios y límites.
- Skill: `brief-escenario`.
- Agentes: agente de personaje y agente de calidad.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. El LLM es una conexión; el coste por sesión debe medirse.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | mentor/sesión |
| SOPs | OK | — |
| Legal | RIESGO | IA, menores y evaluación |

## 9. Riesgos y decisión

1. **Manipulación:** un NPC que presiona emocionalmente puede dañar; los límites deben estar en el prompt y en la UI.
2. **Coste:** una sesión larga con modelo grande puede costar más que el precio.
3. **Evaluación:** la IA no debe decidir la nota final sin revisión humana.

**Criterio de parada:** si el coste por sesión supera el 40 % del precio, se cambia de modelo.
**Decisión:** compilar ya con límites y revisión humana.
