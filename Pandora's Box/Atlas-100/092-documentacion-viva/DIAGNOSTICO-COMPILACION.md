# 092 · Documentación viva — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** registrar intervenciones y resultados reales de proyectos, con evidencia y versión.
**Arquetipo:** software documental · **Mercado:** equipos · **Veredicto:** COMPILABLE HOY.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-092` |
| operationKey | `op-2026-092-n92` |
| nombre | Documentación Viva |
| dominio | `documental.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+092@agntiapro.com` |

## 2. Bundle V1

- **Personas:** documentación (`docs+092@`) y operaciones (`operaciones+092@`).
- **Membresías:** owner, admin y member; tercera cuenta de cliente.
- **Automatización:** `cron` semanal → hitos sin evidencia y versiones.
- **Conexiones:** `dataset-proyectos` (dataset), `stripe` (api_key), `llm-provider` (api_key).

## 3. Perfil comercial

- **Oferta:** bitácora de proyecto con intervención, evidencia, resultado y decisión; exportable.
- **ICP:** equipos de obra, desarrollo y consultoría que necesitan trazabilidad.
- **Precios (hipótesis):** 29 €/mes; 99 €/mes; implantación 390 €.
- **Tono:** factual y sobrio; sin adornos.
- **Límites:** no registrar datos personales innecesarios; no borrar evidencia.

## 4. Modelo de negocio

Entidades: `proyecto`, `intervención`, `evidencia`, `resultado`, `decisión`, `versión`.
Estados: abierto → en curso → revisado → cerrado.
**Desvío:** el schema fijo no cubre intervención ni evidencia.

## 5. Operación

1. `sop-registro` (manual): qué, cuándo, quién y evidencia.
2. `sop-revisión` (manual): coherencia y resultado.
3. `sop-cierre` (manual): lecciones y exportación.

Automatización: aviso semanal de hito sin evidencia.

## 6. Conocimiento y agentes

- Docs: guía de registro, plantilla y política de datos.
- Memorias: oferta, ICP, precios y límites.
- Skill: `ficha-intervencion`.
- Agentes: agente documental y agente de operaciones.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. La evidencia se guarda como fichero; el índice en documento.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | intervención/evidencia |
| SOPs | OK | — |
| Legal | OK | datos mínimos |

## 9. Riesgos y decisión

1. **Adopción:** registrar cuesta; si el formulario es largo, nadie lo usa.
2. **Evidencia:** una foto sin fecha no prueba nada; el hash y la fecha son necesarios.
3. **Versionado:** sobrescribir borra la historia; hay que append-only.

**Criterio de parada:** si un proyecto no registra evidencia en 14 días, se revisa el proceso.
**Decisión:** compilar ya; es el complemento natural del tenant.
