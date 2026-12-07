# 031 · Reciclaje de plásticos — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** transformar residuo plástico en producto útil con trazabilidad de origen y calidad.
**Arquetipo:** circular industrial · **Mercado:** gestores de residuos · **Veredicto:** COMPILABLE CON EXTENSIÓN.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-031` |
| operationKey | `op-2026-031-e31` |
| nombre | Reciclaje de Plásticos |
| dominio | `plasticos.agntiapro.com` |
| zona | `ES-CN` |
| owner | `owner+031@agntiapro.com` |

## 2. Bundle V1

- **Personas:** dirección de planta (`planta+031@`) y calidad de material (`calidad+031@`).
- **Membresías:** owner, admin y member; tercera cuenta de trazabilidad.
- **Automatización:** `cron` semanal → entrada, lote y merma.
- **Conexiones:** `dataset-residuos` (dataset), `stripe` (api_key), `whatsapp` (api_key).

## 3. Perfil comercial

- **Oferta:** transformación de plástico reciclado en piezas o granza con ficha de composición.
- **ICP:** gestores de residuos, talleres y marcas que buscan material reciclado.
- **Precios (hipótesis):** 0,45 €/kg procesado; pieza a medida; análisis 120 €.
- **Tono:** industrial y verificable; sin llamar «reciclado» a lo que no lo es.
- **Límites:** no aceptar residuo peligroso; no vender sin ficha de material.

## 4. Modelo de negocio

Entidades: `residuo`, `tipo-plástico`, `lote`, `proceso`, `producto`, `análisis`.
Estados: recepción → selección → molienda → extrusión → producto.
**Desvío:** el schema fijo no cubre residuo ni lote; la trazabilidad vive en documento.

## 5. Operación

1. `sop-recepcion` (manual): código, cantidad, contaminación y rechazo.
2. `sop-proceso` (manual): selección, molienda, temperatura y merma.
3. `sop-calidad` (manual): ficha, ensayo y venta.

Automatización: parte semanal de entrada, merma y stock.

## 6. Conocimiento y agentes

- Docs: catálogo de plásticos, protocolo de calidad y límites de uso.
- Memorias: oferta, ICP, precios y límites.
- Skill: `ficha-material`.
- Agentes: agente de planta y agente de calidad.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. La nave, la maquinaria y la autorización de gestor quedan fuera.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | residuo/lote |
| SOPs | OK | — |
| Legal | BLOQUEO | autorización de gestor y residuos |

## 9. Riesgos y decisión

1. **Autorización:** manipular residuos ajenos exige inscripción y control; sin ella es ilegal.
2. **Calidad:** el plástico mezclado no da pieza estructural; la selección es el negocio.
3. **Mercado:** el virgen compite por precio; el reciclado debe vender trazabilidad, no solo material.

**Criterio de parada:** sin autorización de gestor y ficha de material, no se procesa.
**Decisión:** compilar para trazabilidad y preventa; procesar solo con planta autorizada.
