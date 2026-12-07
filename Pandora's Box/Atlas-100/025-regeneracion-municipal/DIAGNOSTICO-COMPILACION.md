# 025 · Regeneración municipal — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** planes de regeneración para municipios con diagnóstico, priorización y seguimiento.
**Arquetipo:** servicios públicos · **Mercado:** administraciones · **Veredicto:** COMPILABLE CON EXTENSIÓN.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-025` |
| operationKey | `op-2026-025-y25` |
| nombre | Regeneración Municipal |
| dominio | `municipal.agntiapro.com` |
| zona | `ES` |
| owner | `owner+025@agntiapro.com` |

## 2. Bundle V1

- **Personas:** dirección de proyecto (`proyecto+025@`) y participación ciudadana (`participacion+025@`).
- **Membresías:** owner, admin y member; tercera cuenta de administración.
- **Automatización:** `cron` mensual → avance, indicadores y actas.
- **Conexiones:** `google-maps` (api_key), `dataset-municipal` (dataset), `stripe` (api_key).

## 3. Perfil comercial

- **Oferta:** diagnóstico territorial, cartera de actuaciones y panel de seguimiento para el municipio.
- **ICP:** ayuntamientos y cabildos con planes de regeneración o fondos europeos.
- **Precios (hipótesis):** diagnóstico 3.500 €; plan 9.000 €; seguimiento 450 €/mes.
- **Tono:** institucional y participativo; sin prometer financiación.
- **Límites:** no sustituir licitación; no decidir por el municipio.

## 4. Modelo de negocio

Entidades: `municipio`, `barrio`, `actuación`, `indicador`, `acta`, `financiación`.
Estados: diagnóstico → priorizado → aprobado → ejecución → evaluación.
**Desvío:** el schema fijo no cubre actuación ni indicador; se modela con documentos y `client`.

## 5. Operación

1. `sop-diagnostico` (manual): datos, visitas y actores.
2. `sop-priorizacion` (manual): criterios, coste y consenso.
3. `sop-seguimiento` (manual): indicador, acta y publicación.

Automatización: informe mensual de avance y alerta de hito.

## 6. Conocimiento y agentes

- Docs: metodología, cartera tipo y guía de participación.
- Memorias: oferta, ICP, precios y límites.
- Skill: `ficha-actuacion`.
- Agentes: agente de proyecto y agente de participación.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. La contratación pública y la aprobación política quedan fuera del bundle.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | actuación/indicador |
| SOPs | OK | — |
| Legal | RIESGO | licitación y transparencia |

## 9. Riesgos y decisión

1. **Licitación:** un contrato menor no puede fragmentarse para evitar concurso.
2. **Política:** el plan puede usarse como propaganda; los indicadores deben ser verificables.
3. **Participación:** sin actas y retorno, la ciudadanía pierde confianza.

**Criterio de parada:** si el encargo no tiene contrato o presupuesto aprobado, no se moviliza equipo.
**Decisión:** compilar para diagnóstico y seguimiento; la ejecución se licita aparte.
