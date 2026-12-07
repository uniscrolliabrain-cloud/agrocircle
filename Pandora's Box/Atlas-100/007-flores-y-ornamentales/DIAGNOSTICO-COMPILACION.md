# 007 · Flores y ornamentales — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** cultivo de flores y plantas ornamentales con catálogo piloto y ensayo de producción.
**Arquetipo:** agro productivo físico · **Mercado:** floristerías y jardines · **Veredicto:** COMPILABLE CON EXTENSIÓN.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-007` |
| operationKey | `op-2026-007-g7` |
| nombre | Flores y Ornamentales |
| dominio | `flores.agntiapro.com` |
| zona | `ES-CN` |
| owner | `owner+007@agntiapro.com` |

## 2. Bundle V1

- **Personas:** dirección de cultivo (`cultivo+007@`) y comercial de floristería (`comercial+007@`).
- **Membresías:** owner, admin y member; tercera cuenta de servicio para catálogo.
- **Automatización:** `cron` semanal → disponibilidad y pedidos de floristería.
- **Conexiones:** `stripe` (api_key), `whatsapp` (api_key), `dataset-especies` (dataset).

## 3. Perfil comercial

- **Oferta:** catálogo estacional de flor y planta ornamental con conservación y entrega pactada.
- **ICP:** floristerías, jardines y hoteles de Canarias.
- **Precios (hipótesis):** ramo 18 €; caja de temporada 65 €; contrato semanal 180 €.
- **Tono:** visual y estacional; sin prometer flor fuera de calendario.
- **Límites:** no vender especie invasora; no garantizar duración sin instrucciones de conservación.

## 4. Modelo de negocio

Entidades: `especie`, `variedad`, `lote`, `pedido`, `catálogo`, `entrega`.
Estados: plantado → cortado → acondicionado → vendido → entregado.
Relaciones: especie 1-N variedad; variedad 1-N lote; lote 1-N pedido; pedido 1-1 entrega.
**Desvío:** el schema fijo no cubre lote ni catálogo estacional.

## 5. Operación

1. `sop-catálogo` (manual): especie, temporada, foto y precio.
2. `sop-corte` (manual): punto de corte, conservación y merma.
3. `sop-pedido` (manual): reserva, preparación y entrega.

Automatización: disponibilidad semanal con aviso de fin de temporada.

## 6. Conocimiento y agentes

- Docs: catálogo, guía de conservación y protocolo de residuos vegetales.
- Memorias: oferta, ICP, precios y límites.
- Skill: `ficha-flor`.
- Agentes: agente de catálogo y agente de pedidos.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. La disponibilidad se documenta; no hay inventario vivo en el schema.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | lote y catálogo |
| SOPs | OK | — |
| Canales | PARCIAL | — |
| Legal | RIESGO | sanidad vegetal y especies invasoras |

## 9. Riesgos y decisión

1. **Perecedero y frágil:** la flor cortada no espera; el pedido debe cerrarse antes del corte.
2. **Especies invasoras:** vender o plantar fuera de normativa puede sancionarse; el catálogo debe filtrarse.
3. **Estacionalidad:** fuera de temporada el catálogo queda vacío y la relación comercial se enfría.

**Criterio de parada:** si la merma supera el 30 % del lote, se cambia de variedad o canal.
**Decisión:** compilar para catálogo y preventa; no producir a escala sin control fitosanitario.
