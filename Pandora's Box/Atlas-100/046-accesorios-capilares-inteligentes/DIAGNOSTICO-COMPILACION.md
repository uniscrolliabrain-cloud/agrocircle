# 046 · Accesorios capilares inteligentes — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** módulos ligeros y desmontables en gomas y accesorios para el pelo.
**Arquetipo:** hardware wearable · **Mercado:** consumidores · **Veredicto:** COMPILABLE CON EXTENSIÓN.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-046` |
| operationKey | `op-2026-046-t46` |
| nombre | Accesorios Capilares |
| dominio | `capilares.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+046@agntiapro.com` |

## 2. Bundle V1

- **Personas:** producto (`producto+046@`) y calidad (`calidad+046@`).
- **Membresías:** owner, admin y member; tercera cuenta de producción.
- **Automatización:** `cron` semanal → stock, pedidos y garantía.
- **Conexiones:** `stripe` (api_key), `dataset-proveedores` (dataset), `whatsapp` (api_key).

## 3. Perfil comercial

- **Oferta:** gomas y pinzas con módulo extraíble, peso mínimo y acabado lavable.
- **ICP:** consumidores jóvenes y tiendas de accesorios.
- **Precios (hipótesis):** 29 €; pack 49 €; edición 69 €.
- **Tono:** ligero y cuidado; la tecnología no debe tirar del pelo.
- **Límites:** no usar baterías no certificadas; no prometer función médica.

## 4. Modelo de negocio

Entidades: `producto`, `módulo`, `material`, `pedido`, `devolución`, `garantía`.
Estados: diseño → prototipo → validación → venta → soporte.
**Desvío:** el schema fijo no cubre producto ni módulo.

## 5. Operación

1. `sop-diseño` (manual): peso, agarre y estanqueidad.
2. `sop-piloto` (manual): uso, caída y lavado.
3. `sop-pedido` (manual): producción, envío y garantía.

Automatización: aviso semanal de devoluciones por rotura.

## 6. Conocimiento y agentes

- Docs: BOM, guía de cuidado y protocolo de garantía.
- Memorias: oferta, ICP, precios y límites.
- Skill: `ficha-producto`.
- Agentes: agente de producto y agente de calidad.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. La fabricación y el ensayo quedan fuera.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | producto/módulo |
| SOPs | OK | — |
| Legal | RIESGO | batería, higiene y CE |

## 9. Riesgos y decisión

1. **Peso:** un módulo pesado en el pelo se abandona; el diseño debe ser casi invisible.
2. **Higiene:** el accesorio toca cuero cabelludo; los materiales deben ser lavables y no irritantes.
3. **Batería:** pequeña y barata es propensa a fallo; el proveedor debe estar certificado.

**Criterio de parada:** sin ensayo de peso y lavado, no se vende.
**Decisión:** compilar para preventa y soporte; producir tras validación.
