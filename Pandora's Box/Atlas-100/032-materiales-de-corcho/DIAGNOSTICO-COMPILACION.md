# 032 · Materiales de corcho — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** paneles y acabados de corcho con trazabilidad de origen y prestaciones declaradas.
**Arquetipo:** circular industrial · **Mercado:** diseñadores y constructores · **Veredicto:** COMPILABLE CON EXTENSIÓN.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-032` |
| operationKey | `op-2026-032-f32` |
| nombre | Materiales de Corcho |
| dominio | `corcho.agntiapro.com` |
| zona | `ES` |
| owner | `owner+032@agntiapro.com` |

## 2. Bundle V1

- **Personas:** dirección de producto (`producto+032@`) y calidad técnica (`calidad+032@`).
- **Membresías:** owner, admin y member; tercera cuenta de trazabilidad.
- **Automatización:** `cron` mensual → stock, lote y ficha técnica.
- **Conexiones:** `dataset-proveedores` (dataset), `stripe` (api_key), `google-sheets` (oauth).

## 3. Perfil comercial

- **Oferta:** panel de corcho para aislamiento o acabado, con densidad, reacción al fuego y origen.
- **ICP:** estudios de diseño, constructores y rehabilitación.
- **Precios (hipótesis):** 28 €/m²; lote de proyecto 1.200 €; muestra 15 €.
- **Tono:** técnico y material; sin declarar prestaciones no ensayadas.
- **Límites:** no vender para uso estructural sin certificado; no ocultar resinas.

## 4. Modelo de negocio

Entidades: `proveedor`, `lote`, `panel`, `ficha-técnica`, `pedido`, `muestra`.
Estados: recepción → corte → acabado → ensayo → venta.
**Desvío:** el schema fijo no cubre lote ni ficha técnica.

## 5. Operación

1. `sop-proveedor` (manual): origen, humedad y granulometría.
2. `sop-transformacion` (manual): corte, resina y acabado.
3. `sop-ficha` (manual): densidad, fuego y uso recomendado.

Automatización: parte mensual de stock y lote sin ficha.

## 6. Conocimiento y agentes

- Docs: catálogo, fichas técnicas y guía de instalación.
- Memorias: oferta, ICP, precios y límites.
- Skill: `ficha-panel`.
- Agentes: agente de producto y agente técnico.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. El ensayo de fuego y la nave quedan fuera.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | lote/ficha |
| SOPs | OK | — |
| Legal | RIESGO | marcado CE y reacción al fuego |

## 9. Riesgos y decisión

1. **Marcado CE:** un panel de construcción necesita declaración de prestaciones; sin ella no se instala legalmente.
2. **Resinas:** el aglomerante puede emitir COV; hay que declararlo.
3. **Humedad:** el corcho mal secado deforma el panel y arruina el lote.

**Criterio de parada:** sin ensayo de fuego y ficha técnica, no se vende para obra.
**Decisión:** compilar para catálogo y pedidos; el ensayo se subcontrata antes de la primera venta.
