# 079 · Expansión empresarial internacional — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** adaptar negocios existentes a nuevos mercados con apoyo de IA y especialistas.
**Arquetipo:** consultoría internacional · **Mercado:** pymes · **Veredicto:** COMPILABLE CON EXTENSIÓN.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-079` |
| operationKey | `op-2026-079-a79` |
| nombre | Expansión Internacional |
| dominio | `expansion.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+079@agntiapro.com` |

## 2. Bundle V1

- **Personas:** estrategia (`estrategia+079@`) y cumplimiento (`cumplimiento+079@`).
- **Membresías:** owner, admin y member; tercera cuenta de cliente.
- **Automatización:** `cron` mensual → hitos, permisos y presupuesto.
- **Conexiones:** `google-sheets` (oauth), `stripe` (api_key), `llm-provider` (api_key).

## 3. Perfil comercial

- **Oferta:** plan comparativo de entrada en dos mercados con costes, fiscalidad y criterios de parada.
- **ICP:** pymes con producto validado que quieren internacionalizar.
- **Precios (hipótesis):** diagnóstico 1.200 €; plan 3.900 €; acompañamiento 690 €/mes.
- **Tono:** riguroso y local; sin prometer éxito.
- **Límites:** no sustituir asesoría fiscal local; no firmar por el cliente.

## 4. Modelo de negocio

Entidades: `mercado`, `requisito`, `coste`, `socio`, `hito`, `riesgo`.
Estados: evaluación → plan → piloto → decisión.
**Desvío:** el schema fijo no cubre mercado ni requisito.

## 5. Operación

1. `sop-mercado` (manual): demanda, competencia y canal.
2. `sop-legal` (manual): fiscal, laboral y datos.
3. `sop-plan` (manual): coste, hito y parada.

Automatización: revisión mensual de supuestos y permisos.

## 6. Conocimiento y agentes

- Docs: guía de mercado, checklist legal y plantilla de plan.
- Memorias: oferta, ICP, precios y límites.
- Skill: `ficha-mercado`.
- Agentes: agente de estrategia y agente de cumplimiento.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. La constitución y los contratos locales quedan fuera.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | mercado/requisito |
| SOPs | OK | — |
| Legal | BLOQUEO | fiscal, laboral y datos por país |

## 9. Riesgos y decisión

1. **Fiscalidad:** una estructura mal elegida duplica impuestos; se necesita asesor local.
2. **Datos:** transferir datos a otro país exige base legal y garantías.
3. **Promesa:** «expandirse» sin cliente ancla es un plan de papel.

**Criterio de parada:** sin asesor local y cliente dispuesto a financiar el piloto, no se ejecuta.
**Decisión:** compilar para diagnóstico y plan; la ejecución se hace con socios locales.
