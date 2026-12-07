# 100 · Distribución cultural internacional — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** distribuir experiencias educativas y culturales de Agntia internacionalmente con licencias. tratos.
**Arquetipo:** distribución cultural · **Mercado:** creadores y educadores · **Veredicto:** COMPILABLE HOY.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-100` |
| operationKey | `op-2026-100-v100` |
| nombre | Distribución Cultural |
| dominio | `cultura.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+100@agntiapro.com` |

## 2. Bundle V1

- **Personas:** distribución (`distribucion+100@`) y licencias (`licencias+100@`).
- **Membresías:** owner, admin y member; tercera cuenta de creador.
- **Automatización:** `cron` mensual → catálogo, territorios y liquidación.
- **Conexiones:** `stripe` (api_key), `dataset-catalogo` (dataset), `llm-provider` (api_key).

## 3. Perfil comercial

- **Oferta:** catálogo de experiencias con licencia por territorio, subtítulos y liquidación de regalías.
- **ICP:** creadores educativos y plataformas culturales.
- **Precios (hipótesis):** licencia 390 €/año; comisión 20 %; pack 1.200 €.
- **Tono:** cultural y claro; sin prometer audiencia.
- **Límites:** no distribuir sin derechos territoriales; no ocultar la comisión.

## 4. Modelo de negocio

Entidades: `experiencia`, `licencia`, `territorio`, `creador`, `regalía`, `contrato`.
Estados: alta → revisión → licencia → distribución → liquidación.
**Desvío:** el schema fijo no cubre licencia ni regalía.

## 5. Operación

1. `sop-alta` (manual): obra, derechos y territorios.
2. `sop-licencia` (manual): alcance, precio y exclusividad.
3. `sop-liquidación` (manual): uso, cálculo y pago.

Automatización: revisión mensual de licencias y liquidaciones.

## 6. Conocimiento y agentes

- Docs: catálogo, contrato tipo y guía de derechos.
- Memorias: oferta, ICP, precios y límites.
- Skill: `ficha-licencia`.
- Agentes: agente de distribución y agente de licencias.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. La distribución y el pago son externos.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | licencia/regalía |
| SOPs | OK | — |
| Legal | RIESGO | derechos territoriales y regalías |

## 9. Riesgos y decisión

1. **Territorio:** vender fuera de la licencia es infracción; el contrato debe mapear países.
2. **Regalías:** sin trazabilidad de uso, el creador desconfía.
3. **Audiencia:** la distribución no garantiza consumo; no prometer alcance.

**Criterio de parada:** sin derechos y contrato por territorio, no se distribuye.
**Decisión:** compilar ya con catálogo y liquidación transparente.
