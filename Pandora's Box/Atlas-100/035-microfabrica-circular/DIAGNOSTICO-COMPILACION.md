# 035 · Microfábrica circular — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** línea pequeña de producción bajo demanda con materiales recuperados y trazabilidad.
**Arquetipo:** circular industrial · **Mercado:** talleres y diseñadores · **Veredicto:** COMPILABLE CON EXTENSIÓN.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-035` |
| operationKey | `op-2026-035-i35` |
| nombre | Microfábrica Circular |
| dominio | `microfabrica.agntiapro.com` |
| zona | `ES` |
| owner | `owner+035@agntiapro.com` |

## 2. Bundle V1

- **Personas:** dirección de producción (`produccion+035@`) y diseño de producto (`diseno+035@`).
- **Membresías:** owner, admin y member; tercera cuenta de taller.
- **Automatización:** `cron` semanal → pedidos, material y capacidad.
- **Conexiones:** `dataset-materiales` (dataset), `stripe` (api_key), `google-sheets` (oauth).

## 3. Perfil comercial

- **Oferta:** series cortas de producto a partir de material recuperado, con ficha y plazo.
- **ICP:** talleres, diseñadores y marcas pequeñas con demanda variable.
- **Precios (hipótesis):** pieza 45 €; serie de 20 700 €; diseño a medida 900 €.
- **Tono:** maker y riguroso; sin prometer serie industrial.
- **Límites:** no producir sin ficha de material; no aceptar pedido fuera de capacidad.

## 4. Modelo de negocio

Entidades: `material`, `pedido`, `serie`, `molde`, `pieza`, `ficha`.
Estados: solicitud → diseño → producción → acabado → entrega.
**Desvío:** el schema fijo no cubre pedido de producción ni serie.

## 5. Operación

1. `sop-pedido` (manual): pieza, cantidad, material y plazo.
2. `sop-produccion` (manual): molde, lote, merma y calidad.
3. `sop-acabado` (manual): revisión, ficha y entrega.

Automatización: parte semanal de capacidad y pedidos en cola.

## 6. Conocimiento y agentes

- Docs: catálogo de piezas, fichas de material y guía de acabado.
- Memorias: oferta, ICP, precios y límites.
- Skill: `ficha-serie`.
- Agentes: agente de producción y agente de diseño.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. La nave, maquinaria y seguro quedan fuera.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | pedido/serie |
| SOPs | OK | — |
| Legal | RIESGO | seguridad de máquinas y residuos |

## 9. Riesgos y decisión

1. **Capacidad:** aceptar más pedidos de los que la línea puede hacer rompe el plazo y la calidad.
2. **Seguridad:** máquinas y polvo exigen formación y extracción.
3. **Material:** la variabilidad del recuperado obliga a validar cada lote antes de prometer acabado.

**Criterio de parada:** si la cola supera dos semanas o un lote no pasa ficha, se cierra la entrada de pedidos.
**Decisión:** compilar para pedidos y capacidad; producir solo con espacio y seguridad verificados.
