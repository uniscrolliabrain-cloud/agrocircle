# 075 · Gestión empresarial agéntica — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** agentes que preparan tareas, propuestas y seguimiento, con aprobación humana.
**Arquetipo:** software agéntico · **Mercado:** pymes · **Veredicto:** COMPILABLE HOY.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-075` |
| operationKey | `op-2026-075-w75` |
| nombre | Gestión Agéntica |
| dominio | `gestion.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+075@agntiapro.com` |

## 2. Bundle V1

- **Personas:** operaciones (`operaciones+075@`) y producto (`producto+075@`).
- **Membresías:** owner, admin y member; tercera cuenta de cliente.
- **Automatización:** `cron` diario → tareas, propuestas y aprobaciones.
- **Conexiones:** `llm-provider` (api_key), `stripe` (api_key), `google-calendar` (oauth).

## 3. Perfil comercial

- **Oferta:** agente que prepara seguimiento, borradores y alertas; el humano aprueba.
- **ICP:** pymes con dirección saturada y procesos repetitivos.
- **Precios (hipótesis):** 149 €/mes; 390 €/mes; implantación 900 €.
- **Tono:** ejecutivo y sobrio; sin prometer autonomía total.
- **Límites:** no enviar dinero ni firmar; no actuar sin aprobación.

## 4. Modelo de negocio

Entidades: `tarea`, `propuesta`, `aprobación`, `cliente`, `sop`, `incidencia`.
Estados: propuesta → aprobada → ejecutada → revisada.
**Desvío:** el schema fijo no cubre propuesta ni aprobación.

## 5. Operación

1. `sop-propuesta` (manual): contexto, borrador y riesgo.
2. `sop-aprobación` (manual): revisión, cambio y firma.
3. `sop-seguimiento` (manual): resultado, incidencia y ajuste.

Automatización: resumen diario de propuestas pendientes.

## 6. Conocimiento y agentes

- Docs: manual de operación, matriz de permisos y límites.
- Memorias: oferta, ICP, precios y límites.
- Skill: `preparar-propuesta`.
- Agentes: agente de operaciones y agente de calidad.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. Las integraciones son referencias; el humano mantiene la aprobación.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | propuesta/aprobación |
| SOPs | OK | — |
| Legal | OK | con límites de acción |

## 9. Riesgos y decisión

1. **Autonomía:** un agente que envía correos puede comprometer al cliente; la aprobación es obligatoria.
2. **Datos:** el contexto empresarial es sensible; el aislamiento por tenant es crítico.
3. **Expectativa:** «gestión agentica» suena a reemplazo; hay que vender aumento de capacidad.

**Criterio de parada:** si una acción externa no tiene aprobación registrada, se bloquea.
**Decisión:** compilar ya; es el núcleo del producto.
