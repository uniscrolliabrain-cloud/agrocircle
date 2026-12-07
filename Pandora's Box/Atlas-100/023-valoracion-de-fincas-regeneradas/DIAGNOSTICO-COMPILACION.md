# 023 · Valoración de fincas regeneradas — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** estimar la revalorización de una finca tras prácticas regenerativas con metodología y evidencia.
**Arquetipo:** software/servicio de valoración · **Mercado:** propietarios y compradores · **Veredicto:** COMPILABLE HOY.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-023` |
| operationKey | `op-2026-023-w23` |
| nombre | Valoración Regenerada |
| dominio | `valoracion.agntiapro.com` |
| zona | `ES` |
| owner | `owner+023@agntiapro.com` |

## 2. Bundle V1

- **Personas:** analista de valoración (`analista+023@`) y revisor de campo (`campo+023@`).
- **Membresías:** owner, admin y member; tercera cuenta de auditoría.
- **Automatización:** `cron` trimestral → revisión de comparables y supuestos.
- **Conexiones:** `dataset-precios` (dataset), `google-maps` (api_key), `stripe` (api_key).

## 3. Perfil comercial

- **Oferta:** informe de valoración con línea base, prácticas, indicadores y rango de revalorización.
- **ICP:** propietarios que venden o hipotecan y compradores que comparan fincas.
- **Precios (hipótesis):** informe 450 €; seguimiento anual 180 €; due diligence 1.200 €.
- **Tono:** pericial y conservador; rango, no cifra única.
- **Límites:** no sustituir tasación oficial; no afirmar causalidad sin serie temporal.

## 4. Modelo de negocio

Entidades: `finca`, `línea-base`, `práctica`, `indicador`, `comparable`, `informe`.
Estados: línea base → seguimiento → valorado → actualizado.
**Desvío:** el schema fijo no cubre indicador ni comparable; se modela con documento y RAG.

## 5. Operación

1. `sop-linea-base` (manual): suelo, agua, biomasa y precio de partida.
2. `sop-indicadores` (manual): medición, fecha y método.
3. `sop-informe` (manual): comparables, rango y revisión.

Automatización: revisión trimestral de comparables y obsolescencia.

## 6. Conocimiento y agentes

- Docs: metodología, tabla de indicadores y fuentes de comparables.
- Memorias: oferta, ICP, precios y límites.
- Skill: `rango-valoracion`.
- Agentes: analista y revisor de campo.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. El informe es un documento; no hay entidad de valoración.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | indicador/comparable |
| SOPs | OK | — |
| Legal | RIESGO | tasación y publicidad |

## 9. Riesgos y decisión

1. **Causalidad:** atribuir el precio al compost sin control es una correlación disfrazada.
2. **Tasación:** un informe privado no vale ante banco o juzgado; hay que decirlo.
3. **Datos comparables:** sin transacciones reales, el rango es una opinión.

**Criterio de parada:** si no hay línea base y dos mediciones, no se emite rango.
**Decisión:** compilar ya como servicio de análisis, no como tasadora oficial.
