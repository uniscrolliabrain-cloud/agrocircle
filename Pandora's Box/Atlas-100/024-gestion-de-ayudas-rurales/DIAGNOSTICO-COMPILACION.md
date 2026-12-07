# 024 · Gestión de ayudas rurales — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** tramitación y seguimiento de subvenciones rurales con expediente y calendario.
**Arquetipo:** servicios administrativos · **Mercado:** agricultores · **Veredicto:** COMPILABLE CON EXTENSIÓN.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-024` |
| operationKey | `op-2026-024-x24` |
| nombre | Ayudas Rurales |
| dominio | `ayudas.agntiapro.com` |
| zona | `ES` |
| owner | `owner+024@agntiapro.com` |

## 2. Bundle V1

- **Personas:** gestión de expedientes (`expedientes+024@`) y revisión normativa (`normativa+024@`).
- **Membresías:** owner, admin y member; tercera cuenta de cliente.
- **Automatización:** `cron` semanal → plazos y documentación faltante.
- **Conexiones:** `google-calendar` (oauth), `stripe` (api_key), `dataset-ayudas` (dataset).

## 3. Perfil comercial

- **Oferta:** diagnóstico de elegibilidad, expediente y seguimiento de subvención.
- **ICP:** agricultores y cooperativas que no pueden seguir bases reguladoras.
- **Precios (hipótesis):** diagnóstico 150 €; expediente 450 €; éxito 6 % del importe.
- **Tono:** administrativo y claro; sin prometer concesión.
- **Límites:** no presentar datos falsos; no cobrar éxito sin resolución.

## 4. Modelo de negocio

Entidades: `convocatoria`, `cliente`, `expediente`, `requisito`, `documento`, `resolución`.
Estados: elegible → preparado → presentado → requerido → resuelto.
**Desvío:** el schema fijo no cubre expediente ni requisito; se modela con documento y `client`.

## 5. Operación

1. `sop-elegibilidad` (manual): convocatoria, requisitos y plazo.
2. `sop-expediente` (manual): documentos, verificación y presentación.
3. `sop-requerimiento` (manual): subsanación y respuesta.

Automatización: alerta semanal de plazo, requerimiento y documentación.

## 6. Conocimiento y agentes

- Docs: bases reguladoras, checklist y plantillas.
- Memorias: oferta, ICP, precios y límites.
- Skill: `checklist-expediente`.
- Agentes: agente de expediente y agente normativo.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. La presentación oficial se hace fuera del tenant; el expediente vive en documentos.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | expediente fuera |
| SOPs | OK | — |
| Legal | RIESGO | representación y responsabilidad |

## 9. Riesgos y decisión

1. **Responsabilidad:** un plazo perdido o un dato falso perjudica al cliente; el contrato debe delimitar.
2. **Normativa cambiante:** las bases cambian cada convocatoria; el RAG necesita versión y fecha.
3. **Éxito:** cobrar un porcentaje de la subvención puede tener límites; revisar antes de ofrecerlo.

**Criterio de parada:** si la convocatoria no está publicada y verificada, no se cobra diagnóstico.
**Decisión:** compilar para expediente y calendario; la firma y presentación quedan en manos del cliente.
