# 042 · Anillo inteligente desmontable — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** anillo extraíble que funciona solo o como módulo del ecosistema, con talla y batería.
**Arquetipo:** hardware wearable · **Mercado:** usuarios de wearables · **Veredicto:** COMPILABLE CON EXTENSIÓN.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-042` |
| operationKey | `op-2026-042-p42` |
| nombre | Anillo Modular |
| dominio | `anillo.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+042@agntiapro.com` |

## 2. Bundle V1

- **Personas:** producto (`producto+042@`) y operaciones (`operaciones+042@`).
- **Membresías:** owner, admin y member; tercera cuenta de calidad.
- **Automatización:** `cron` semanal → pedidos, tallas y garantía.
- **Conexiones:** `stripe` (api_key), `dataset-proveedores` (dataset), `whatsapp` (api_key).

## 3. Perfil comercial

- **Oferta:** anillo desmontable con sensor, batería y tallas; acabado en dos materiales.
- **ICP:** usuarios de wearables y regalo tecnológico.
- **Precios (hipótesis):** 129 €; edición 179 €; pack de tallas 19 €.
- **Tono:** preciso y discreto; sin prometer salud médica.
- **Límites:** no diagnosticar; no vender sin certificación de radio y batería.

## 4. Modelo de negocio

Entidades: `producto`, `talla`, `bom`, `pedido`, `devolución`, `garantía`.
Estados: diseño → prototipo → validación → venta → soporte.
**Desvío:** el schema fijo no cubre producto ni talla.

## 5. Operación

1. `sop-diseno` (manual): ergonomía, cierre y estanqueidad.
2. `sop-piloto` (manual): tallas, batería y caída.
3. `sop-soporte` (manual): devolución, garantía y limpieza.

Automatización: aviso semanal de pedidos por talla y devoluciones.

## 6. Conocimiento y agentes

- Docs: guía de tallas, BOM y protocolo de garantía.
- Memorias: oferta, ICP, precios y límites.
- Skill: `guia-tallas`.
- Agentes: agente de producto y agente de soporte.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. La fabricación y el ensayo quedan fuera.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | producto/talla |
| SOPs | OK | — |
| Legal | RIESGO | salud, radio y batería |

## 9. Riesgos y decisión

1. **Salud:** un sensor de pulso no es un dispositivo médico; la comunicación debe evitarlo.
2. **Talla:** la devolución por talla puede superar el margen; el kit de tallas es obligatorio.
3. **Batería:** un fallo térmico en el dedo es grave; el proveedor debe estar certificado.

**Criterio de parada:** sin ensayo de batería y estanqueidad, no se vende.
**Decisión:** compilar para preventa y soporte; producir tras certificación.
