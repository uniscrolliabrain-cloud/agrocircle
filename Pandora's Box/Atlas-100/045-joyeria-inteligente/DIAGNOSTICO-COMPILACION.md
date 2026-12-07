# 045 · Joyería inteligente — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** colgantes y pendientes que alojan módulos electrónicos intercambiables.
**Arquetipo:** hardware/joyería · **Mercado:** diseñadores y consumidores · **Veredicto:** COMPILABLE CON EXTENSIÓN.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-045` |
| operationKey | `op-2026-045-s45` |
| nombre | Joyería Inteligente |
| dominio | `joyeria.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+045@agntiapro.com` |

## 2. Bundle V1

- **Personas:** dirección creativa (`creativa+045@`) y producción (`produccion+045@`).
- **Membresías:** owner, admin y member; tercera cuenta de calidad.
- **Automatización:** `cron` mensual → colección, stock y pedidos.
- **Conexiones:** `stripe` (api_key), `dataset-proveedores` (dataset), `whatsapp` (api_key).

## 3. Perfil comercial

- **Oferta:** colección de joya con módulo extraíble; acabados en plata y acero.
- **ICP:** diseñadores, joyerías y regalo premium.
- **Precios (hipótesis):** colgante 89 €; pendientes 119 €; edición 190 €.
- **Tono:** cuidado y discreto; la tecnología no debe dominar la pieza.
- **Límites:** no usar materiales sin trazabilidad; no vender sin garantía.

## 4. Modelo de negocio

Entidades: `pieza`, `material`, `módulo`, `colección`, `pedido`, `garantía`.
Estados: diseño → prototipo → colección → venta → soporte.
**Desvío:** el schema fijo no cubre pieza ni colección.

## 5. Operación

1. `sop-diseño` (manual): forma, peso y alojamiento.
2. `sop-produccion` (manual): material, acabado y control.
3. `sop-venta` (manual): pedido, estuche y garantía.

Automatización: aviso mensual de stock por acabado.

## 6. Conocimiento y agentes

- Docs: catálogo, ficha de materiales y guía de cuidado.
- Memorias: oferta, ICP, precios y límites.
- Skill: `ficha-pieza`.
- Agentes: agente creativo y agente de producción.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. El taller y el ensayo quedan fuera.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | pieza/colección |
| SOPs | OK | — |
| Legal | RIESGO | metales, batería y garantía |

## 9. Riesgos y decisión

1. **Materiales:** plata y acero exigen trazabilidad y contraste; un lote falso destruye la marca.
2. **Peso:** un colgante con electrónica pesa; la ergonomía decide si se usa.
3. **Reparación:** la pieza no es desmontable por el cliente; el servicio debe estar definido.

**Criterio de parada:** sin contraste de material y ensayo de uso, no se lanza colección.
**Decisión:** compilar para catálogo y pedidos; producir con taller contrastado.
