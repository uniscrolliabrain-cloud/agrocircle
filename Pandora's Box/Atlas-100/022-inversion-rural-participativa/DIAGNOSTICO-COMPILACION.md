# 022 · Inversión rural participativa — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** facilitar pequeñas aportaciones (desde 50 €) a proyectos rurales formalizados, con posibles dividendos desde el tercer año y sin garantía.
**Arquetipo:** financiero regulado · **Mercado:** pequeños inversores y promotores · **Veredicto:** NO COMPILABLE AÚN.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-022` |
| operationKey | `op-2026-022-v22` |
| nombre | Inversión Rural Participativa |
| dominio | `inversionrural.agntiapro.com` |
| zona | `ES` |
| owner | `owner+022@agntiapro.com` |

## 2. Bundle V1

- **Personas:** dirección de cumplimiento (`cumplimiento+022@`) y relación con promotores (`promotores+022@`).
- **Membresías:** owner, admin y member; tercera cuenta de auditoría.
- **Automatización:** `cron` mensual → estado de expediente y documentación de riesgo.
- **Conexiones:** `stripe` (api_key), `dataset-proyectos` (dataset), `kyc-provider` (api_key).

## 3. Perfil comercial

- **Oferta:** canal de aportaciones a proyectos rurales con expediente, riesgo declarado y seguimiento.
- **ICP:** pequeños inversores y promotores con estructura jurídica.
- **Precios (hipótesis):** aportación desde 50 €; comisión de gestión 2 % anual; alta de proyecto 900 €.
- **Tono:** financiero y prudente; pérdida posible, no garantía.
- **Límites:** no captar sin prospecto o licencia; no prometer dividendos; no mezclar donación e inversión.

## 4. Modelo de negocio

Entidades: `proyecto`, `sociedad-vehículo`, `aportación`, `inversor`, `riesgo`, `distribución`.
Estados: borrador → due diligence → autorizado → captación → cerrado.
**Desvío:** el schema fijo no cubre aportación ni distribución; además falta el vehículo jurídico.

## 5. Operación

1. `sop-due-diligence` (manual): sociedad, uso de fondos y riesgo.
2. `sop-captacion` (manual): información, consentimiento y límites.
3. `sop-seguimiento` (manual): hitos, cuentas y comunicación.

Automatización: recordatorio mensual de documentación y vencimiento de campaña.

## 6. Conocimiento y agentes

- Docs: política de riesgo, modelo de información y checklist regulatorio.
- Memorias: oferta, ICP, precios y límites.
- Skill: `expediente-inversor`.
- Agentes: agente de cumplimiento y agente de promotores.

## 7. Simulación

`plan` técnicamente válido (2/3/1), pero `apply` no debe ejecutarse para captar: el paso `actors` no resuelve la autorización financiera. `check` quedaría `incomplete` en el requisito legal, no en el software.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | aportación/distribución |
| SOPs | OK | — |
| Legal | BLOQUEO | captación pública y prospecto |

## 9. Riesgos y decisión

1. **Regulación:** captar aportaciones del público puede exigir prospecto, licencia o vehículo supervisado; sin ello es oferta irregular.
2. **Pérdida:** el inversor puede perder todo; la información debe decirlo antes de cobrar.
3. **Custodia:** el dinero de terceros nunca debe pasar por la cuenta operativa del tenant.

**Criterio de parada:** sin estructura jurídica y revisión regulatoria, no se abre captación.
**Decisión:** no compilar para operar; solo simulador educativo y lista de espera sin dinero.
