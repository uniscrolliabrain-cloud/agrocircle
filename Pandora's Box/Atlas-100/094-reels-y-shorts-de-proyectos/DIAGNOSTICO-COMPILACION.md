# 094 · Reels y shorts de proyectos — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** explicar proyectos reales en formatos breves, con serie y calendario.
**Arquetipo:** contenido de marketing · **Mercado:** empresas · **Veredicto:** COMPILABLE HOY.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-094` |
| operationKey | `op-2026-094-p94` |
| nombre | Reels de Proyectos |
| dominio | `reels.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+094@agntiapro.com` |

## 2. Bundle V1

- **Personas:** contenido (`contenido+094@`) y producción (`produccion+094@`).
- **Membresías:** owner, admin y member; tercera cuenta de cliente.
- **Automatización:** `cron` semanal → calendario, cortes y métricas.
- **Conexiones:** `stripe` (api_key), `llm-provider` (api_key), `dataset-material` (dataset).

## 3. Perfil comercial

- **Oferta:** serie de 4 shorts por proyecto con guion, subtítulos y adaptación a formato vertical.
- **ICP:** pymes y proyectos que necesitan explicar lo que hacen.
- **Precios (hipótesis):** pack 4 390 €; serie mensual 690 €; pieza 120 €.
- **Tono:** directo y visual; sin exagerar resultados.
- **Límites:** no usar testimonios sin permiso; no prometer viralidad.

## 4. Modelo de negocio

Entidades: `serie`, `pieza`, `guion`, `material`, `métrica`, `cliente`.
Estados: brief → guion → edición → revisión → publicado.
**Desvío:** el schema fijo no cubre serie ni pieza.

## 5. Operación

1. `sop-brief` (manual): proyecto, audiencia y prueba.
2. `sop-guion` (manual): gancho, desarrollo y cierre.
3. `sop-entrega` (manual): formatos, subtítulos y calendario.

Automatización: resumen semanal de publicación y métricas.

## 6. Conocimiento y agentes

- Docs: guía de formato, ejemplos y derechos.
- Memorias: oferta, ICP, precios y límites.
- Skill: `brief-short`.
- Agentes: agente de contenido y agente de producción.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. La edición y publicación son externas.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | serie/pieza |
| SOPs | OK | — |
| Legal | OK | derechos de material |

## 9. Riesgos y decisión

1. **Promesa:** los shorts no garantizan ventas; el contrato vende producción, no resultados.
2. **Saturación:** el cliente puede cansarse; la serie necesita datos.
3. **Coste:** muchas piezas por poco precio destruyen el margen.

**Criterio de parada:** si una serie no tiene métricas en 30 días, se replantea.
**Decisión:** compilar ya como servicio de producción.
