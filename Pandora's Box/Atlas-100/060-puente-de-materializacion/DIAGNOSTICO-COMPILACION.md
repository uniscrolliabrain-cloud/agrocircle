# 060 · Puente de materialización — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** pasar de una idea simulada a un plan de negocio materializable, con presupuesto y criterios de parada.
**Arquetipo:** servicios empresariales · **Mercado:** emprendedores · **Veredicto:** COMPILABLE HOY.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-060` |
| operationKey | `op-2026-060-h60` |
| nombre | Puente de Materialización |
| dominio | `puente.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+060@agntiapro.com` |

## 2. Bundle V1

- **Personas:** estrategia (`estrategia+060@`) y operaciones (`operaciones+060@`).
- **Membresías:** owner, admin y member; tercera cuenta de cliente.
- **Automatización:** `cron` mensual → hitos, presupuesto y bloqueos.
- **Conexiones:** `stripe` (api_key), `google-sheets` (oauth), `llm-provider` (api_key).

## 3. Perfil comercial

- **Oferta:** plan de materialización con alcance, coste, permisos, riesgos y criterio de parada.
- **ICP:** emprendedores con una idea validada pero sin plan operativo.
- **Precios (hipótesis):** diagnóstico 390 €; plan 1.200 €; acompañamiento 450 €/mes.
- **Tono:** directo y realista; sin prometer éxito.
- **Límites:** no ejecutar compras ni contratos por el cliente; no sustituir asesoría legal.

## 4. Modelo de negocio

Entidades: `idea`, `plan`, `hito`, `presupuesto`, `riesgo`, `decisión`.
Estados: intake → diagnóstico → plan → ejecución → revisión.
**Desvío:** el schema fijo no cubre plan ni hito; se modela con documentos y `client`.

## 5. Operación

1. `sop-intake` (manual): idea, recursos y restricciones.
2. `sop-plan` (manual): alcance, coste y permisos.
3. `sop-revisión` (manual): hitos, desviación y decisión.

Automatización: recordatorio mensual de hito y presupuesto consumido.

## 6. Conocimiento y agentes

- Docs: metodología, plantilla de plan y checklist legal.
- Memorias: oferta, ICP, precios y límites.
- Skill: `plan-materializacion`.
- Agentes: agente de estrategia y agente de operaciones.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. La ejecución física y los contratos quedan fuera.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | plan/hito |
| SOPs | OK | — |
| Legal | OK | servicio de asesoría, sin ejecución |

## 9. Riesgos y decisión

1. **Expectativa:** el cliente cree que el plan garantiza el negocio; hay que separar plan de resultado.
2. **Alcance:** un plan sin límites se convierte en consultoría infinita.
3. **Datos:** el cliente comparte información sensible; el acceso debe limitarse.

**Criterio de parada:** si el cliente no puede financiar el primer hito, se detiene el plan.
**Decisión:** compilar ya; es el servicio más alineado con el kernel de Agntia.
