# 080 · Dirección empresarial conversacional — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** el propietario dirige su empresa hablando con IA y aprobando decisiones relevantes.
**Arquetipo:** software agéntico · **Mercado:** propietarios · **Veredicto:** COMPILABLE HOY.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-080` |
| operationKey | `op-2026-080-b80` |
| nombre | Dirección Conversacional |
| dominio | `direccion.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+080@agntiapro.com` |

## 2. Bundle V1

- **Personas:** producto (`producto+080@`) y confianza (`trust+080@`).
- **Membresías:** owner, admin y member; tercera cuenta de cliente.
- **Automatización:** `cron` diario → resumen, propuestas y aprobaciones.
- **Conexiones:** `llm-provider` (api_key), `google-calendar` (oauth), `stripe` (api_key).

## 3. Perfil comercial

- **Oferta:** chat que resume el estado, prepara acciones y exige aprobación antes de ejecutar.
- **ICP:** propietarios de pymes sin tiempo para dashboards.
- **Precios (hipótesis):** 99 €/mes; 249 €/mes; implantación 690 €.
- **Tono:** ejecutivo y breve; sin adulación.
- **Límites:** no firmar, no pagar, no actuar sin confirmación; mostrar fuente.

## 4. Modelo de negocio

Entidades: `conversación`, `propuesta`, `aprobación`, `acción`, `métrica`, `cliente`.
Estados: pregunta → propuesta → aprobada → ejecutada → revisada.
**Desvío:** el schema fijo no cubre propuesta ni aprobación.

## 5. Operación

1. `sop-resumen` (manual): métricas del día y alertas.
2. `sop-propuesta` (manual): acción, coste y riesgo.
3. `sop-ejecución` (manual): aprobación, ejecución y registro.

Automatización: resumen diario y propuestas pendientes.

## 6. Conocimiento y agentes

- Docs: manual de dirección, matriz de permisos y auditoría.
- Memorias: oferta, ICP, precios y límites.
- Skill: `resumen-direccion`.
- Agentes: agente de dirección y agente de confianza.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. Las acciones externas se referencian y requieren aprobación.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | propuesta/aprobación |
| SOPs | OK | — |
| Legal | OK | con auditoría y límites |

## 9. Riesgos y decisión

1. **Confianza:** una acción no aprobada destruye el producto; el registro es obligatorio.
2. **Sesgo:** el resumen puede ocultar malas noticias; debe mostrar todo.
3. **Dependencia:** el dueño deja de mirar datos; hay que fomentar verificación.

**Criterio de parada:** si una acción se ejecuta sin aprobación, se desactiva el modo autónomo.
**Decisión:** compilar ya; es la interfaz natural del kernel.
