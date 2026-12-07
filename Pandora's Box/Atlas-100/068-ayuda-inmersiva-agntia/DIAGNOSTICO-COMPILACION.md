# 068 · Ayuda inmersiva Agntia — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** convertir la ayuda de Agntia en una experiencia guiada, contextual y conversacional.
**Arquetipo:** soporte/producto · **Mercado:** clientes · **Veredicto:** COMPILABLE HOY.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-068` |
| operationKey | `op-2026-068-p68` |
| nombre | Ayuda Inmersiva |
| dominio | `ayuda.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+068@agntiapro.com` |

## 2. Bundle V1

- **Personas:** documentación (`docs+068@`) y soporte (`soporte+068@`).
- **Membresías:** owner, admin y member; tercera cuenta de producto.
- **Automatización:** `cron` semanal → preguntas sin respuesta y artículos obsoletos.
- **Conexiones:** `llm-provider` (api_key), `dataset-docs` (dataset), `stripe` (api_key).

## 3. Perfil comercial

- **Oferta:** ayuda contextual con recorridos, ejemplos y respuesta basada en documentación oficial.
- **ICP:** clientes de Agntia y equipos que implantan tenants.
- **Precios (hipótesis):** incluido en Agntia; módulo premium 29 €/mes.
- **Tono:** claro y paciente; sin inventar pasos.
- **Límites:** no ejecutar cambios sin confirmación; no exponer datos de otro tenant.

## 4. Modelo de negocio

Entidades: `artículo`, `recorrido`, `pregunta`, `tenant`, `incidencia`, `feedback`.
Estados: borrador → revisado → publicado → obsoleto.
**Desvío:** el schema fijo no cubre artículo ni recorrido.

## 5. Operación

1. `sop-artículo` (manual): fuente, pasos y captura.
2. `sop-recorrido` (manual): contexto, objetivo y salida.
3. `sop-feedback` (manual): pregunta sin respuesta y mejora.

Automatización: informe semanal de preguntas sin respuesta.

## 6. Conocimiento y agentes

- Docs: base de ayuda, guía de estilo y política de datos.
- Memorias: oferta, ICP, precios y límites.
- Skill: `respuesta-docs`.
- Agentes: agente de ayuda y agente de soporte.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. El RAG debe cargarse por API; el bundle no sube docs.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | artículo/recorrido |
| SOPs | OK | — |
| Legal | OK | datos internos |

## 9. Riesgos y decisión

1. **Alucinación:** una respuesta inventada en ayuda rompe la confianza; debe citar fuente.
2. **Aislamiento:** el agente no puede ver datos de otro tenant.
3. **Mantenimiento:** la ayuda envejece con el producto; el ciclo de revisión es obligatorio.

**Criterio de parada:** si una respuesta no cita documentación, se marca como no verificada.
**Decisión:** compilar ya; es el caso de uso natural del kernel.
