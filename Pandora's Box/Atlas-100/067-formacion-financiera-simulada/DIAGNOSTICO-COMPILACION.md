# 067 · Formación financiera simulada — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** enseñar finanzas personales con simuladores, decisiones y consecuencias, sin dar asesoramiento.
**Arquetipo:** educación financiera · **Mercado:** adultos · **Veredicto:** COMPILABLE HOY.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-067` |
| operationKey | `op-2026-067-o67` |
| nombre | Finanzas Simuladas |
| dominio | `finanzas.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+067@agntiapro.com` |

## 2. Bundle V1

- **Personas:** pedagogía (`pedagogia+067@`) y contenidos (`contenidos+067@`).
- **Membresías:** owner, admin y member; tercera cuenta de centro.
- **Automatización:** `cron` semanal → progreso y recordatorio.
- **Conexiones:** `stripe` (api_key), `dataset-precios` (dataset), `llm-provider` (api_key).

## 3. Perfil comercial

- **Oferta:** simulador de presupuesto, deuda e inversión con escenarios y feedback educativo.
- **ICP:** adultos jóvenes, escuelas y empresas con plan de bienestar financiero.
- **Precios (hipótesis):** módulo 19 €; curso 79 €; licencia empresa 490 €/año.
- **Tono:** claro y sin juicio; no es asesoramiento financiero.
- **Límites:** no recomendar productos concretos; no pedir datos bancarios reales.

## 4. Modelo de negocio

Entidades: `simulación`, `decisión`, `escenario`, `alumno`, `licencia`, `resultado`.
Estados: inscrito → simulando → evaluado → completado.
**Desvío:** el schema fijo no cubre simulación ni licencia.

## 5. Operación

1. `sop-simulación` (manual): supuestos, datos y escenario.
2. `sop-feedback` (manual): explicación, no recomendación.
3. `sop-licencia` (manual): aula o empresa.

Automatización: resumen semanal de progreso.

## 6. Conocimiento y agentes

- Docs: guía didáctica, supuestos y aviso legal.
- Memorias: oferta, ICP, precios y límites.
- Skill: `brief-simulacion`.
- Agentes: agente docente y agente de contenidos.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. No se conecta a bancos ni se ejecutan operaciones.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | simulación/licencia |
| SOPs | OK | — |
| Legal | OK | con aviso de no asesoramiento |

## 9. Riesgos y decisión

1. **Frontera:** un simulador puede parecer asesoramiento; el aviso debe ser visible.
2. **Datos:** pedir extractos reales convierte el producto en tratamiento sensible.
3. **Promesa:** «mejora tus finanzas» sin evidencia es publicidad engañosa.

**Criterio de parada:** si se piden credenciales bancarias, se detiene el producto.
**Decisión:** compilar ya con datos ficticios y aviso legal.
