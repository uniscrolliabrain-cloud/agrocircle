# 096 · Participación económica comunitaria — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** explorar participación local desde pequeñas aportaciones sin confundir inversión y donación.
**Arquetipo:** financiero comunitario · **Mercado:** vecinos y promotores · **Veredicto:** NO COMPILABLE AÚN.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-096` |
| operationKey | `op-2026-096-r96` |
| nombre | Participación Comunitaria |
| dominio | `comunidad.agntiapro.com` |
| zona | `ES` |
| owner | `owner+096@agntiapro.com` |

## 2. Bundle V1

- **Personas:** cumplimiento (`cumplimiento+096@`) y comunidad (`comunidad+096@`).
- **Membresías:** owner, admin y member; tercera cuenta de auditoría.
- **Automatización:** `cron` mensual → aportaciones, documentación y riesgo.
- **Conexiones:** `stripe` (api_key), `kyc-provider` (api_key), `dataset-proyectos` (dataset).

## 3. Perfil comercial

- **Oferta:** canal de aportaciones a proyectos comunitarios con distinción explícita entre donación, préstamo y participación.
- **ICP:** vecinos y promotores de proyectos locales.
- **Precios (hipótesis):** aportación desde 20 €; comisión 2 %; alta de proyecto 300 €.
- **Tono:** comunitario y legal; sin prometer retorno.
- **Límites:** no captar inversión sin licencia; no mezclar donación y participación; no custodiar sin contrato.

## 4. Modelo de negocio

Entidades: `proyecto`, `aportación`, `aportante`, `tipo`, `riesgo`, `documento`.
Estados: borrador → revisión legal → autorizado → campaña → cerrado.
**Desvío:** el schema fijo no cubre aportación ni tipo; además falta el vehículo jurídico.

## 5. Operación

1. `sop-proyecto` (manual): uso de fondos, riesgo y tipo.
2. `sop-legal` (manual): donación, préstamo o participación.
3. `sop-seguimiento` (manual): hitos, cuentas y comunicación.

Automatización: recordatorio mensual de documentación y cierre.

## 6. Conocimiento y agentes

- Docs: guía legal, modelo de aportación y política de riesgo.
- Memorias: oferta, ICP, precios y límites.
- Skill: `expediente-aportante`.
- Agentes: agente de cumplimiento y agente de comunidad.

## 7. Simulación

`plan` técnicamente válido; `apply` no debe abrir captación. `check` queda `incomplete` en el requisito legal, no en el software.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | aportación/tipo |
| SOPs | OK | — |
| Legal | BLOQUEO | captación, custodia y licencia |

## 9. Riesgos y decisión

1. **Frontera difusa:** llamar «participación» a una donación o a un préstamo es fraude o infracción.
2. **Custodia:** el dinero de terceros no puede estar en la cuenta operativa.
3. **Expectativa:** el aportante cree que recupera; la información debe ser explícita.

**Criterio de parada:** sin vehículo jurídico y revisión regulatoria, no se abre campaña.
**Decisión:** no compilar para operar; solo simulador y lista de interés sin dinero.
