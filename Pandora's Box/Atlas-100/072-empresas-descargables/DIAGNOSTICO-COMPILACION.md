# 072 · Empresas descargables — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** empaquetar una empresa completa (marca, SOPs, agentes, web) como plantilla instalable.
**Arquetipo:** producto/plantilla · **Mercado:** emprendedores · **Veredicto:** COMPILABLE HOY.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-072` |
| operationKey | `op-2026-072-t72` |
| nombre | Empresas Descargables |
| dominio | `descargables.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+072@agntiapro.com` |

## 2. Bundle V1

- **Personas:** producto (`producto+072@`) y soporte de instalación (`soporte+072@`).
- **Membresías:** owner, admin y member; tercera cuenta de licencia.
- **Automatización:** `cron` semanal → instalaciones y versiones.
- **Conexiones:** `stripe` (api_key), `dataset-plantillas` (dataset), `llm-provider` (api_key).

## 3. Perfil comercial

- **Oferta:** plantilla de empresa con marca, oferta, SOPs, agentes y web; instalación guiada.
- **ICP:** emprendedores que quieren empezar con estructura, no con una hoja en blanco.
- **Precios (hipótesis):** plantilla 190 €; pack 490 €; instalación 290 €.
- **Tono:** práctico y sin humo; la plantilla no es una empresa constituida.
- **Límites:** no vender como sociedad ni como ingresos garantizados; excluir datos y secretos.

## 4. Modelo de negocio

Entidades: `plantilla`, `versión`, `licencia`, `instalación`, `cliente`, `soporte`.
Estados: borrador → validada → publicada → instalada.
**Desvío:** el schema fijo no cubre plantilla ni licencia.

## 5. Operación

1. `sop-plantilla` (manual): marca, oferta y SOPs.
2. `sop-validación` (manual): instalación limpia y datos sintéticos.
3. `sop-instalación` (manual): tenant, owner y soporte.

Automatización: aviso semanal de versión y instalación pendiente.

## 6. Conocimiento y agentes

- Docs: manual de plantilla, checklist de instalación y licencia.
- Memorias: oferta, ICP, precios y límites.
- Skill: `instalar-plantilla`.
- Agentes: agente de producto y agente de soporte.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. La plantilla se empaqueta sin secretos; el comprador pone su owner.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | plantilla/licencia |
| SOPs | OK | — |
| Legal | OK | licencia de software |

## 9. Riesgos y decisión

1. **Expectativa:** el comprador cree que la plantilla factura sola; hay que vender estructura, no ingresos.
2. **Datos:** una plantilla con datos de un cliente real filtra información; el saneado es obligatorio.
3. **Soporte:** instalar no es trivial; sin soporte, la reseña es mala.

**Criterio de parada:** si la plantilla no se instala limpia en un tenant vacío, no se vende.
**Decisión:** compilar ya; es el producto más alineado con el compilador de tenants.
