# 051 · Minidrones personales — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** minidron personal de uso recreativo con cámara y control por app.
**Arquetipo:** hardware/aeronáutica · **Mercado:** usuarios recreativos · **Veredicto:** COMPILABLE CON EXTENSIÓN.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-051` |
| operationKey | `op-2026-051-y51` |
| nombre | Minidrones |
| dominio | `drones.agntiapro.com` |
| zona | `ES` |
| owner | `owner+051@agntiapro.com` |

## 2. Bundle V1

- **Personas:** producto (`producto+051@`) y cumplimiento (`cumplimiento+051@`).
- **Membresías:** owner, admin y member; tercera cuenta de calidad.
- **Automatización:** `cron` semanal → firmware, pedidos y garantía.
- **Conexiones:** `stripe` (api_key), `dataset-proveedores` (dataset), `whatsapp` (api_key).

## 3. Perfil comercial

- **Oferta:** minidron de menos de 250 g con cámara, control por app y modo principiante.
- **ICP:** usuarios recreativos y regalo tecnológico.
- **Precios (hipótesis):** 149 €; pack 199 €; seguro 29 €/año.
- **Tono:** lúdico y responsable; sin prometer vuelo libre.
- **Límites:** no volar en zonas restringidas; no vender sin aviso de registro.

## 4. Modelo de negocio

Entidades: `modelo`, `bom`, `pedido`, `garantía`, `incidencia`, `registro`.
Estados: diseño → prototipo → certificación → venta → soporte.
**Desvío:** el schema fijo no cubre modelo ni incidencia.

## 5. Operación

1. `sop-diseño` (manual): peso, hélices y batería.
2. `sop-piloto` (manual): vuelo, estabilidad y ruido.
3. `sop-soporte` (manual): garantía, piezas y registro.

Automatización: aviso semanal de incidencias y firmware.

## 6. Conocimiento y agentes

- Docs: manual de vuelo, BOM y guía de zonas.
- Memorias: oferta, ICP, precios y límites.
- Skill: `ficha-dron`.
- Agentes: agente de producto y agente de cumplimiento.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. La certificación y la fabricación quedan fuera.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | modelo/incidencia |
| SOPs | OK | — |
| Legal | BLOQUEO | aeronavegabilidad, seguro y privacidad |

## 9. Riesgos y decisión

1. **Regulación:** drones requieren registro, seguro y zonas permitidas; el usuario debe estar informado.
2. **Seguridad:** una hélice o batería fallida puede causar lesiones.
3. **Privacidad:** la cámara puede grabar sin permiso; el manual debe prohibirlo.

**Criterio de parada:** sin certificación y seguro, no se vende.
**Decisión:** compilar para preventa y soporte; no producir hasta cerrar cumplimiento.
