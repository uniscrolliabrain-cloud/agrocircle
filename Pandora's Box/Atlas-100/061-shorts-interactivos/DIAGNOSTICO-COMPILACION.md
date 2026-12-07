# 061 · Shorts interactivos — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** piezas breves interactivas para explicar proyectos y decisiones, con ramificación y llamada a la acción.
**Arquetipo:** contenido interactivo · **Mercado:** educadores · **Veredicto:** COMPILABLE HOY.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-061` |
| operationKey | `op-2026-061-i61` |
| nombre | Shorts Interactivos |
| dominio | `shorts.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+061@agntiapro.com` |

## 2. Bundle V1

- **Personas:** dirección creativa (`creativa+061@`) y producción (`produccion+061@`).
- **Membresías:** owner, admin y member; tercera cuenta de cliente.
- **Automatización:** `cron` semanal → calendario, publi y métricas.
- **Conexiones:** `stripe` (api_key), `llm-provider` (api_key), `dataset-contenido` (dataset).

## 3. Perfil comercial

- **Oferta:** short interactivo con guion, ramas, subtítulos y métricas; entrega en HTML o vídeo.
- **ICP:** escuelas, proyectos y marcas que explican algo complejo.
- **Precios (hipótesis):** pieza 350 €; pack 5 1.400 €; suscripción 290 €/mes.
- **Tono:** claro y breve; sin prometer viralidad.
- **Límites:** no usar imágenes de terceros sin licencia; no manipular citas.

## 4. Modelo de negocio

Entidades: `pieza`, `guion`, `rama`, `cliente`, `entrega`, `métrica`.
Estados: brief → guion → producción → revisión → publicado.
**Desvío:** el schema fijo no cubre pieza ni rama.

## 5. Operación

1. `sop-brief` (manual): objetivo, público y duración.
2. `sop-guion` (manual): ramas, fuentes y CTA.
3. `sop-entrega` (manual): revisión, formato y métricas.

Automatización: resumen semanal de piezas y rendimiento.

## 6. Conocimiento y agentes

- Docs: guía de guion, licencias y checklist de accesibilidad.
- Memorias: oferta, ICP, precios y límites.
- Skill: `brief-short`.
- Agentes: agente creativo y agente de producción.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. La edición y publicación son externas.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | pieza/rama |
| SOPs | OK | — |
| Legal | OK | licencias de contenido |

## 9. Riesgos y decisión

1. **Viralidad:** no se puede prometer alcance; el precio debe pagar la pieza, no el milagro.
2. **Derechos:** música e imágenes son la causa más común de bloqueo.
3. **Accesibilidad:** sin subtítulos, se pierde audiencia y se incumple en algunos clientes.

**Criterio de parada:** si una pieza no tiene fuentes y licencias, no se publica.
**Decisión:** compilar ya; producción externalizable y riesgo bajo.
