# 070 · Ventas inmersivas — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** presentar productos y empresas en experiencias inmersivas con recorrido y compra.
**Arquetipo:** software comercial · **Mercado:** comercios · **Veredicto:** COMPILABLE HOY.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-070` |
| operationKey | `op-2026-070-r70` |
| nombre | Ventas Inmersivas |
| dominio | `ventas.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+070@agntiapro.com` |

## 2. Bundle V1

- **Personas:** producto (`producto+070@`) y éxito de cliente (`exito+070@`).
- **Membresías:** owner, admin y member; tercera cuenta de comercio.
- **Automatización:** `cron` semanal → visitas, conversión y seguimiento.
- **Conexiones:** `stripe` (api_key), `llm-provider` (api_key), `dataset-catalogo` (dataset).

## 3. Perfil comercial

- **Oferta:** recorrido inmersivo del producto con preguntas, comparador y compra; analítica de interés.
- **ICP:** comercios con catálogo complejo y marcas que venden a distancia.
- **Precios (hipótesis):** 99 €/mes; 399 €/mes; montaje 900 €.
- **Tono:** sensorial pero honesto; sin presión de venta.
- **Límites:** no simular disponibilidad; no usar datos de visita sin consentimiento.

## 4. Modelo de negocio

Entidades: `experiencia`, `producto`, `visita`, `interacción`, `pedido`, `cliente`.
Estados: borrador → publicado → activo → archivado.
**Desvío:** el schema fijo no cubre experiencia ni visita.

## 5. Operación

1. `sop-experiencia` (manual): guion, producto y CTA.
2. `sop-publicación` (manual): enlace, métricas y A/B.
3. `sop-seguimiento` (manual): interés, objeción y venta.

Automatización: resumen semanal de visitas y conversión.

## 6. Conocimiento y agentes

- Docs: catálogo, guía de experiencia y política de datos.
- Memorias: oferta, ICP, precios y límites.
- Skill: `brief-experiencia`.
- Agentes: agente de producto y agente comercial.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. El motor 3D y la pasarela quedan fuera.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | PARCIAL | client/pedido sirven |
| SOPs | OK | — |
| Legal | RIESGO | cookies, precios y publicidad |

## 9. Riesgos y decisión

1. **Conversión:** una experiencia bonita sin compra es coste; hay que medir y cortar.
2. **Precio:** el escaparate debe mostrar el precio real, no un señuelo.
3. **Privacidad:** el seguimiento de visitas requiere consentimiento.

**Criterio de parada:** si en 60 días no hay conversión medible, se retira la experiencia.
**Decisión:** compilar ya con analítica y consentimiento.
