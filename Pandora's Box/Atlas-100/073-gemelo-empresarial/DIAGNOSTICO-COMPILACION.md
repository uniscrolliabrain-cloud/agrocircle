# 073 · Gemelo empresarial — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** representar una empresa real como modelo vivo para simular decisiones antes de ejecutarlas.
**Arquetipo:** software de simulación · **Mercado:** propietarios · **Veredicto:** COMPILABLE HOY.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-073` |
| operationKey | `op-2026-073-u73` |
| nombre | Gemelo Empresarial |
| dominio | `gemelo.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+073@agntiapro.com` |

## 2. Bundle V1

- **Personas:** modelado (`modelado+073@`) y éxito de cliente (`exito+073@`).
- **Membresías:** owner, admin y member; tercera cuenta de empresa.
- **Automatización:** `cron` mensual → supuestos, escenarios y desviación.
- **Conexiones:** `google-sheets` (oauth), `llm-provider` (api_key), `stripe` (api_key).

## 3. Perfil comercial

- **Oferta:** gemelo de la empresa con áreas, costes, capacidad y escenarios what-if.
- **ICP:** pymes con decisiones de inversión o capacidad.
- **Precios (hipótesis):** diagnóstico 900 €; suscripción 290 €/mes; proyecto 3.500 €.
- **Tono:** analítico y honesto con la incertidumbre.
- **Límites:** no sustituir la contabilidad; no prometer resultados.

## 4. Modelo de negocio

Entidades: `empresa`, `área`, `supuesto`, `escenario`, `decisión`, `resultado`.
Estados: intake → modelo → simulación → decisión → revisión.
**Desvío:** el schema fijo no cubre área ni escenario.

## 5. Operación

1. `sop-intake` (manual): áreas, costes y capacidad.
2. `sop-modelo` (manual): relaciones y supuestos.
3. `sop-escenario` (manual): what-if, rango y decisión.

Automatización: revisión mensual de supuestos y desviación.

## 6. Conocimiento y agentes

- Docs: metodología, plantilla y límites del modelo.
- Memorias: oferta, ICP, precios y límites.
- Skill: `modelar-empresa`.
- Agentes: agente de modelado y agente de cliente.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. Los datos llegan por hoja; no hay integración contable.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | área/escenario |
| SOPs | OK | — |
| Legal | OK | datos bajo contrato |

## 9. Riesgos y decisión

1. **Datos:** el cliente comparte márgenes y nóminas; el acceso debe ser mínimo y cifrado.
2. **Modelo:** un gemelo simplificado puede dar falsa precisión.
3. **Decisión:** el dueño puede culpar al modelo; el contrato debe separar análisis de decisión.

**Criterio de parada:** si no hay datos verificables, se entrega rango, no cifra.
**Decisión:** compilar ya con confidencialidad y rango.
