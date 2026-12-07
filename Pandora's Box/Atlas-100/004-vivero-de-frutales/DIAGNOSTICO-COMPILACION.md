# 004 · Vivero de frutales — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** producción de plantones para bosques productivos con trazabilidad y supervivencia.
**Arquetipo:** agro productivo físico · **Mercado:** agricultores · **Veredicto:** COMPILABLE CON EXTENSIÓN.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-004` |
| operationKey | `op-2026-004-d4` |
| nombre | Vivero de Frutales |
| dominio | `frutales.agntiapro.com` |
| zona | `ES-CN` |
| owner | `owner+004@agntiapro.com` |

## 2. Bundle V1

- **Personas:** dirección de vivero (`direccion+004@`) y técnica de propagación (`propagacion+004@`).
- **Membresías:** owner, admin y member; tercera cuenta de servicio para trazabilidad.
- **Automatización:** `cron` semanal → parte de germinación y sanidad.
- **Conexiones:** `stripe` (api_key), `whatsapp` (api_key), `dataset-especies` (dataset).

## 3. Perfil comercial

- **Oferta:** lote de plantones trazado, con variedad, porta­injetro, fecha y supervivencia esperada.
- **ICP:** agricultores y promotores de bosques productivos en Canarias.
- **Precios (hipótesis):** 25 plantones 120 €; 250 plantones 950 €; contrato de temporada 3.500 €.
- **Tono:** práctico y verificable; sin prometer supervivencia.
- **Límites:** no vender variedades sin registro; no sustituir el asesoramiento veterinario o fitosanitario.

## 4. Modelo de negocio

Entidades: `especie`, `variedad`, `lote`, `planta`, `pedido`, `registro-saneamiento`.
Estados: semilla → germinación → endurecimiento → listo → entregado.
Relaciones: especie 1-N variedad; variedad 1-N lote; lote 1-N planta; pedido 1-N lote.
**Desvío:** el schema fijo no cubre lote ni trazabilidad sanitaria.

## 5. Operación

1. `sop-propagacion` (manual): semilla, sustrato, riego y condiciones.
2. `sop-lote` (manual): identificación, sanidad, merma y fotografía.
3. `sop-pedido` (manual): reserva, preparación, entrega y factura.

Automatización: alerta semanal de germinación, merma y stock vendible.

## 6. Conocimiento y agentes

- Docs: catálogo de variedades, protocolo de sanidad y guía de entrega.
- Memorias: oferta, ICP, precios y límites.
- Skill: `ficha-de-lote`.
- Agentes: agente de catálogo y agente de pedidos.

## 7. Simulación

`plan` incluye 2 personas, 3 membresías y 1 automatización. `apply` crea el tenant; `check` completo salvo schema. El registro fitosanitario y la trazabilidad quedan como SOP + documento, no como entidad.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | precios y límites |
| Ontología | HUECO | — |
| Business schema | HUECO | lote y sanidad fuera |
| SOPs | OK | tres procesos claros |
| Canales | PARCIAL | WhatsApp requiere operador |
| Legal | RIESGO | registro de vivero y sanidad vegetal |

## 9. Riesgos y decisión

1. **Registro de vivero:** producir y vender plantones puede exigir inscripción y controles; sin ellos no hay operación legal.
2. **Merma:** la germinación no es determinista; el precio debe cubrir pérdida y el stock debe ser real, no prometido.
3. **Sanidad:** una plaga en un lote contamina la reputación y obliga a inmovilizar stock.

**Criterio de parada:** sin registro y protocolo sanitario, el vivero no pasa de simulación.
**Decisión:** compilar el tenant para catálogo y pedidos; no producir hasta tener autorización.
