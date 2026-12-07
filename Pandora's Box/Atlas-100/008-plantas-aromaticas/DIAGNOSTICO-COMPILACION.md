# 008 · Plantas aromáticas — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** cultivo de aromáticas como estrato complementario, con secado y venta fresca o seca.
**Arquetipo:** agro productivo físico · **Mercado:** restauración y comercios · **Veredicto:** COMPILABLE CON EXTENSIÓN.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-008` |
| operationKey | `op-2026-008-h8` |
| nombre | Aromáticas |
| dominio | `aromaticas.agntiapro.com` |
| zona | `ES-CN` |
| owner | `owner+008@agntiapro.com` |

## 2. Bundle V1

- **Personas:** responsable de cultivo (`cultivo+008@`) y responsable de secado (`secado+008@`).
- **Membresías:** owner, admin y member; tercera cuenta de trazabilidad.
- **Automatización:** `cron` semanal → lote de secado y stock vendible.
- **Conexiones:** `stripe` (api_key), `whatsapp` (api_key), `dataset-especies` (dataset).

## 3. Perfil comercial

- **Oferta:** aromáticas frescas y secas con ficha de origen, secado y vida útil.
- **ICP:** restauración, herbolarios y comercios de proximidad.
- **Precios (hipótesis):** manojo fresco 4 €; bolsa seca 9 €; lote a restaurante 60 €/mes.
- **Tono:** sensorial y preciso; sin propiedades medicinales no probadas.
- **Límites:** no atribuir efectos terapéuticos; no vender sin etiquetado y lote.

## 4. Modelo de negocio

Entidades: `especie`, `parcela`, `corte`, `lote-secado`, `pedido`, `ficha-calidad`.
Estados: plantado → cortado → secándose → envasado → vendido.
Relaciones: especie 1-N parcela; parcela 1-N corte; corte 1-N lote-secado; lote 1-N pedido.
**Desvío:** el schema fijo no cubre lote-secado ni ficha de calidad.

## 5. Operación

1. `sop-cultivo` (manual): especie, riego y punto de corte.
2. `sop-secado` (manual): temperatura, humedad, tiempo y merma.
3. `sop-envasado` (manual): lote, etiqueta, vida útil y pedido.

Automatización: control semanal de humedad y stock envasado.

## 6. Conocimiento y agentes

- Docs: fichas de especie, protocolo de secado y guía de etiquetado.
- Memorias: oferta, ICP, precios y límites.
- Skill: `ficha-lote-secado`.
- Agentes: agente de cultivo y agente de calidad.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. El secado se controla por SOP y documento; no hay entidad de lote.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | lote-secado fuera |
| SOPs | OK | — |
| Canales | PARCIAL | — |
| Legal | RIESGO | etiquetado y declaraciones de salud |

## 9. Riesgos y decisión

1. **Humedad y moho:** un secado mal controlado arruina el lote y puede ser inseguro.
2. **Declaraciones de salud:** decir «medicinal» sin respaldo regulatorio expone a sanción.
3. **Precio bajo:** el manojo compite con importación; el diferencial debe ser frescura y trazabilidad.

**Criterio de parada:** si un lote supera el 10 % de humedad o aparece moho, se destruye y se revisa el protocolo.
**Decisión:** compilar para catálogo y pedidos; producir solo con protocolo de secado validado.
