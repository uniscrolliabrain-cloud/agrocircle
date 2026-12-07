# 041 · Funda inteligente modular — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** funda de móvil tipo cartera con almacenamiento, alimentación y anclajes intercambiables.
**Arquetipo:** hardware de consumo · **Mercado:** usuarios de móviles · **Veredicto:** COMPILABLE CON EXTENSIÓN.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-041` |
| operationKey | `op-2026-041-o41` |
| nombre | Funda Modular |
| dominio | `funda.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+041@agntiapro.com` |

## 2. Bundle V1

- **Personas:** producto industrial (`producto+041@`) y cadena de suministro (`supply+041@`).
- **Membresías:** owner, admin y member; tercera cuenta de calidad.
- **Automatización:** `cron` semanal → BOM, stock y pedidos.
- **Conexiones:** `stripe` (api_key), `dataset-proveedores` (dataset), `whatsapp` (api_key).

## 3. Perfil comercial

- **Oferta:** funda con cartera, batería y anclaje magnético para módulos; garantía de 2 años.
- **ICP:** usuarios intensivos de móvil y viajeros.
- **Precios (hipótesis):** 49 €; pack con módulo 89 €; preventa 39 €.
- **Tono:** funcional y honesto con la compatibilidad.
- **Límites:** no prometer carga rápida sin certificación; no ignorar la garantía.

## 4. Modelo de negocio

Entidades: `producto`, `variante`, `bom`, `proveedor`, `pedido`, `garantía`.
Estados: diseño → prototipo → validación → preventa → producción.
**Desvío:** el schema fijo no cubre producto ni BOM; se modela con documentos y hojas.

## 5. Operación

1. `sop-bom` (manual): piezas, proveedor, coste y tolerancia.
2. `sop-piloto` (manual): muestras, ensayo y defectos.
3. `sop-pedido` (manual): preventa, producción y garantía.

Automatización: revisión semanal de BOM, stock y pedidos retrasados.

## 6. Conocimiento y agentes

- Docs: BOM, guía de compatibilidad y protocolo de garantía.
- Memorias: oferta, ICP, precios y límites.
- Skill: `ficha-producto`.
- Agentes: agente de producto y agente de suministro.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. La fabricación y la certificación quedan fuera.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | producto/BOM |
| SOPs | OK | — |
| Legal | RIESGO | CE, batería y garantía |

## 9. Riesgos y decisión

1. **Certificación:** batería y radio exigen CE/RED; sin ello no se vende en la UE.
2. **Compatibilidad:** un cambio de móvil invalida la funda; el diseño debe ser universal o por modelo.
3. **Capital:** el molde se paga antes de la primera venta.

**Criterio de parada:** sin prototipo validado y proveedor de batería certificado, no se abre preventa.
**Decisión:** compilar para BOM y preventa; fabricar solo tras ensayo y certificación.
