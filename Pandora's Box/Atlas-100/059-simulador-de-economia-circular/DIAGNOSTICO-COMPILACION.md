# 059 · Simulador de economía circular — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** simulador para enseñar flujos de materia, costes y decisiones de economía circular.
**Arquetipo:** simulación educativa · **Mercado:** estudiantes · **Veredicto:** COMPILABLE HOY.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-059` |
| operationKey | `op-2026-059-g59` |
| nombre | Economía Circular |
| dominio | `circular.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+059@agntiapro.com` |

## 2. Bundle V1

- **Personas:** diseño pedagógico (`pedagogia+059@`) y datos (`datos+059@`).
- **Membresías:** owner, admin y member; tercera cuenta de centro.
- **Automatización:** `cron` semanal → escenarios y progreso.
- **Conexiones:** `stripe` (api_key), `dataset-materiales` (dataset), `google-sheets` (oauth).

## 3. Perfil comercial

- **Oferta:** simulador de flujos con escenarios, costes y evaluación; licencia por aula.
- **ICP:** universidades, FP y empresas que forman en circularidad.
- **Precios (hipótesis):** individual 29 €; aula 190 €/año; empresa 690 €.
- **Tono:** didáctico y cuantificado; sin prometer resultados reales.
- **Límites:** no usar datos confidenciales de empresa; declarar supuestos.

## 4. Modelo de negocio

Entidades: `escenario`, `flujo`, `material`, `decisión`, `resultado`, `licencia`.
Estados: diseñado → validado → publicado → actualizado.
**Desvío:** el schema fijo no cubre escenario ni licencia.

## 5. Operación

1. `sop-escenario` (manual): material, flujo y coste.
2. `sop-validación` (manual): coherencia y límites.
3. `sop-evaluación` (manual): rúbrica y feedback.

Automatización: aviso semanal de licencia y uso.

## 6. Conocimiento y agentes

- Docs: manual, catálogo de escenarios y guía docente.
- Memorias: oferta, ICP, precios y límites.
- Skill: `brief-escenario`.
- Agentes: agente pedagógico y agente de datos.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. El simulador se distribuye como aplicación; el tenant gestiona licencias.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | escenario/licencia |
| SOPs | OK | — |
| Legal | OK | datos agregados |

## 9. Riesgos y decisión

1. **Realismo:** un modelo demasiado simple enseña mal; hay que declarar supuestos.
2. **Datos:** mezclar datos reales de empresa exige permiso.
3. **Precio:** las universidades compran por curso; el ciclo de venta es largo.

**Criterio de parada:** si el escenario no tiene supuestos documentados, no se publica.
**Decisión:** compilar ya como producto educativo.
