# 047 · Llaveros inteligentes — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** llavero modular para transportar y activar funciones personales.
**Arquetipo:** hardware de consumo · **Mercado:** usuarios móviles · **Veredicto:** COMPILABLE CON EXTENSIÓN.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-047` |
| operationKey | `op-2026-047-u47` |
| nombre | Llaveros Inteligentes |
| dominio | `llaveros.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+047@agntiapro.com` |

## 2. Bundle V1

- **Personas:** producto (`producto+047@`) y operaciones (`operaciones+047@`).
- **Membresías:** owner, admin y member; tercera cuenta de calidad.
- **Automatización:** `cron` semanal → pedidos y stock de módulos.
- **Conexiones:** `stripe` (api_key), `dataset-proveedores` (dataset), `whatsapp` (api_key).

## 3. Perfil comercial

- **Oferta:** llavero con módulo de alarma, localización o pago; acabado metálico o plástico.
- **ICP:** usuarios cotidianos y regalo corporativo.
- **Precios (hipótesis):** 19 €; pack 3 unidades 45 €; personalizado 29 €.
- **Tono:** útil y simple; sin prometer seguridad absoluta.
- **Límites:** no sustituir alarma certificada; no rastrear sin consentimiento.

## 4. Modelo de negocio

Entidades: `producto`, `módulo`, `pedido`, `personalización`, `garantía`, `devolución`.
Estados: diseño → prototipo → pedido → producción → entrega.
**Desvío:** el schema fijo no cubre producto ni personalización.

## 5. Operación

1. `sop-diseño` (manual): tamaño, enganche y botón.
2. `sop-piloto` (manual): caída, agua y batería.
3. `sop-pedido` (manual): personalización, envío y garantía.

Automatización: aviso semanal de pedidos personalizados.

## 6. Conocimiento y agentes

- Docs: BOM, guía de uso y política de privacidad.
- Memorias: oferta, ICP, precios y límites.
- Skill: `ficha-producto`.
- Agentes: agente de producto y agente de pedidos.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. La fabricación queda fuera.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | producto/personalización |
| SOPs | OK | — |
| Legal | RIESGO | privacidad, radio y batería |

## 9. Riesgos y decisión

1. **Localización:** rastrear a una persona sin consentimiento es ilegal; el módulo debe ser explícito.
2. **Precio:** un llavero se pierde; el margen debe cubrir reposición.
3. **Certificación:** radio y batería exigen CE.

**Criterio de parada:** sin política de privacidad y certificación, no se vende el módulo de localización.
**Decisión:** compilar para preventa; producir solo módulos certificados.
