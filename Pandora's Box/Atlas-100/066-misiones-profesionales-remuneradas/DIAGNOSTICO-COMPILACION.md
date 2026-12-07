# 066 · Misiones profesionales remuneradas — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** misiones reales para aprendices, con pago por entrega y evaluación.
**Arquetipo:** marketplace de trabajo · **Mercado:** empresas y aprendices · **Veredicto:** COMPILABLE CON EXTENSIÓN.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-066` |
| operationKey | `op-2026-066-n66` |
| nombre | Misiones Remuneradas |
| dominio | `misiones.agntiapro.com` |
| zona | `ES` |
| owner | `owner+066@agntiapro.com` |

## 2. Bundle V1

- **Personas:** operaciones (`operaciones+066@`) y cumplimiento laboral (`cumplimiento+066@`).
- **Membresías:** owner, admin y member; tercera cuenta de empresa.
- **Automatización:** `cron` semanal → misiones abiertas y pagos pendientes.
- **Conexiones:** `stripe` (api_key), `dataset-empresas` (dataset), `whatsapp` (api_key).

## 3. Perfil comercial

- **Oferta:** misión acotada con entregable, plazo, precio y evaluación; pago contra aceptación.
- **ICP:** pymes con tareas digitales y aprendices que buscan experiencia.
- **Precios (hipótesis):** comisión 15 %; misión media 150 €; suscripción empresa 90 €/mes.
- **Tono:** profesional y claro; sin prometer empleo.
- **Límites:** no sustituir un contrato laboral; no pagar en negro; no usar menores sin autorización.

## 4. Modelo de negocio

Entidades: `misión`, `empresa`, `aprendiz`, `entrega`, `pago`, `evaluación`.
Estados: publicada → asignada → entregada → aceptada → pagada.
**Desvío:** el schema fijo no cubre misión ni pago; se modela con `client` + documentos.

## 5. Operación

1. `sop-misión` (manual): alcance, plazo y criterio de aceptación.
2. `sop-asignación` (manual): perfil, capacidad y conflicto.
3. `sop-pago` (manual): entrega, aceptación y factura.

Automatización: aviso semanal de misión vencida y pago pendiente.

## 6. Conocimiento y agentes

- Docs: guía de misión, política de pago y checklist laboral.
- Memorias: oferta, ICP, precios y límites.
- Skill: `brief-mision`.
- Agentes: agente de operaciones y agente de cumplimiento.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. La relación laboral y el pago son externos al bundle.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | misión/pago |
| SOPs | OK | — |
| Legal | BLOQUEO | laboral, fiscal y menores |

## 9. Riesgos y decisión

1. **Laboral:** una misión continua puede ser relación laboral encubierta; hay que limitar duración y dependencia.
2. **Pago:** sin retención, el aprendiz entrega y no cobra; el escrow es necesario.
3. **Menores:** trabajar con menores exige autorización y límites de horas.

**Criterio de parada:** sin contrato marco, escrow y revisión fiscal, no se abren misiones.
**Decisión:** compilar para el catálogo; operar solo con estructura legal validada.
