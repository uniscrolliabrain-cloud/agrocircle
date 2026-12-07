# 098 · Localización internacional — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** adaptar contenidos y software a idiomas y mercados, con control de calidad y contexto. tratos.
**Arquetipo:** servicios lingüísticos · **Mercado:** empresas digitales · **Veredicto:** COMPILABLE HOY.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-098` |
| operationKey | `op-2026-098-t98` |
| nombre | Localización |
| dominio | `localizacion.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+098@agntiapro.com` |

## 2. Bundle V1

- **Personas:** dirección lingüística (`lingua+098@`) y control de calidad (`calidad+098@`).
- **Membresías:** owner, admin y member; tercera cuenta de cliente.
- **Automatización:** `cron` semanal → encargos, revisión y entrega.
- **Conexiones:** `llm-provider` (api_key), `stripe` (api_key), `dataset-glosarios` (dataset).

## 3. Perfil comercial

- **Oferta:** localización de web, app y documentación con glosario, contexto y revisión humana.
- **ICP:** empresas digitales que entran en un mercado nuevo.
- **Precios (hipótesis):** 0,09 €/palabra; pack web 390 €; revisión 0,04 €/palabra.
- **Tono:** preciso y cultural; sin traducción literal.
- **Límites:** no traducir contenido médico o legal sin especialista; no ocultar el uso de IA.

## 4. Modelo de negocio

Entidades: `proyecto`, `idioma`, `glosario`, `segmento`, `revisión`, `entrega`.
Estados: intake → traducción → revisión → entrega → mantenimiento.
**Desvío:** el schema fijo no cubre proyecto ni glosario.

## 5. Operación

1. `sop-intake` (manual): idioma, contexto y glosario.
2. `sop-traducción` (manual): segmento, memoria y estilo.
3. `sop-revisión` (manual): calidad, cultural y entrega.

Automatización: recordatorio semanal de encargo y revisión.

## 6. Conocimiento y agentes

- Docs: guía de estilo, glosarios y checklist cultural.
- Memorias: oferta, ICP, precios y límites.
- Skill: `glosario-cliente`.
- Agentes: agente lingüístico y agente de calidad.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. La memoria de traducción es un dataset; no hay entidad nueva.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | proyecto/glosario |
| SOPs | OK | — |
| Legal | OK | derechos del texto del cliente |

## 9. Riesgos y decisión

1. **Calidad:** la IA sin revisión produce errores culturales; el revisor es el producto.
2. **Confidencialidad:** el contenido puede ser no publicado; el acceso debe limitarse.
3. **Precio:** competir por palabra es una carrera al fondo; vender contexto y revisión.

**Criterio de parada:** si el cliente no acepta revisión humana, no se entrega.
**Decisión:** compilar ya con revisión obligatoria.
