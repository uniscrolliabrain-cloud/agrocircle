# 048 · Bolsos y mochilas inteligentes — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** convertir mochilas y riñoneras en soportes de almacenamiento, carga y módulos.
**Arquetipo:** hardware/textil · **Mercado:** viajeros · **Veredicto:** COMPILABLE CON EXTENSIÓN.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-048` |
| operationKey | `op-2026-048-v48` |
| nombre | Mochilas Inteligentes |
| dominio | `mochilas.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+048@agntiapro.com` |

## 2. Bundle V1

- **Personas:** producto textil (`producto+048@`) y electrónica (`electronica+048@`).
- **Membresías:** owner, admin y member; tercera cuenta de calidad.
- **Automatización:** `cron` semanal → BOM, stock y garantía.
- **Conexiones:** `stripe` (api_key), `dataset-proveedores` (dataset), `whatsapp` (api_key).

## 3. Perfil comercial

- **Oferta:** mochila con bolsillo de carga, anclajes y módulo extraíble; tejido resistente.
- **ICP:** viajeros, commuters y regalo corporativo.
- **Precios (hipótesis):** 79 €; edición 119 €; módulo 39 €.
- **Tono:** práctico y resistente; sin prometer antirrobo total.
- **Límites:** no vender como equipaje de cabina sin medidas; no ocultar el peso.

## 4. Modelo de negocio

Entidades: `modelo`, `tejido`, `módulo`, `bom`, `pedido`, `garantía`.
Estados: diseño → prototipo → validación → producción → venta.
**Desvío:** el schema fijo no cubre modelo ni BOM.

## 5. Operación

1. `sop-diseño` (manual): medidas, peso y bolsillos.
2. `sop-piloto` (manual): costura, carga y caída.
3. `sop-pedido` (manual): producción, envío y garantía.

Automatización: aviso semanal de stock y devoluciones.

## 6. Conocimiento y agentes

- Docs: BOM textil, guía de medidas y protocolo de garantía.
- Memorias: oferta, ICP, precios y límites.
- Skill: `ficha-modelo`.
- Agentes: agente de producto y agente de suministro.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. La confección y la certificación quedan fuera.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | modelo/BOM |
| SOPs | OK | — |
| Legal | RIESGO | batería, textiles y garantía |

## 9. Riesgos y decisión

1. **Peso:** la electrónica suma y el usuario la culpa del dolor de espalda; hay que medir.
2. **Costura:** un prototipo bonito no resiste uso diario; el ensayo de carga es obligatorio.
3. **Batería:** bolsillo de carga exige ventilación y certificación.

**Criterio de parada:** sin ensayo de carga y proveedor certificado, no se produce.
**Decisión:** compilar para BOM y preventa; confeccionar con taller validado.
