# 050 · Cámara personal modular — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** módulos de cámara extraíbles para usos voluntarios y visibles, con privacidad por diseño.
**Arquetipo:** hardware/cámara · **Mercado:** creadores · **Veredicto:** COMPILABLE CON EXTENSIÓN.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-050` |
| operationKey | `op-2026-050-x50` |
| nombre | Cámara Modular |
| dominio | `camara.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+050@agntiapro.com` |

## 2. Bundle V1

- **Personas:** producto (`producto+050@`) y privacidad (`privacidad+050@`).
- **Membresías:** owner, admin y member; tercera cuenta de calidad.
- **Automatización:** `cron` semanal → pedidos, firmware y garantía.
- **Conexiones:** `stripe` (api_key), `dataset-proveedores` (dataset), `whatsapp` (api_key).

## 3. Perfil comercial

- **Oferta:** cámara extraíble con indicador visible, almacenamiento local y soporte magnético.
- **ICP:** creadores de contenido y usuarios de accesorios.
- **Precios (hipótesis):** módulo 69 €; pack 109 €; soporte 15 €.
- **Tono:** transparente con la privacidad; sin grabación encubierta.
- **Límites:** no grabar a terceros sin consentimiento; no vender sin cifrado.

## 4. Modelo de negocio

Entidades: `módulo`, `soporte`, `firmware`, `pedido`, `garantía`, `incidencia-privacidad`.
Estados: diseño → prototipo → validación → venta → soporte.
**Desvío:** el schema fijo no cubre módulo ni firmware.

## 5. Operación

1. `sop-diseño` (manual): lente, indicador y almacenamiento.
2. `sop-privacidad` (manual): consentimiento, cifrado y borrado.
3. `sop-pedido` (manual): producción, envío y garantía.

Automatización: aviso semanal de incidencias y actualización de firmware.

## 6. Conocimiento y agentes

- Docs: BOM, política de privacidad y guía de uso.
- Memorias: oferta, ICP, precios y límites.
- Skill: `ficha-camara`.
- Agentes: agente de producto y agente de privacidad.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. La fabricación y el ensayo quedan fuera.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | módulo/firmware |
| SOPs | OK | — |
| Legal | BLOQUEO | privacidad y grabación |

## 9. Riesgos y decisión

1. **Grabación encubierta:** el producto puede usarse para espiar; el indicador visible y el consentimiento son obligatorios.
2. **Datos:** las imágenes son datos personales; el almacenamiento debe cifrarse y borrarse.
3. **Responsabilidad:** un fallo de firmware puede filtrar contenido íntimo.

**Criterio de parada:** sin evaluación de impacto y cifrado, no se vende.
**Decisión:** compilar para preventa; no producir hasta cerrar privacidad.
