# 014 · Control biológico — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** gestión integrada de plagas con biodiversidad, observación y umbrales por parcela.
**Arquetipo:** servicio agro-técnico · **Mercado:** productores agrícolas · **Veredicto:** COMPILABLE CON EXTENSIÓN.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-014` |
| operationKey | `op-2026-014-n14` |
| nombre | Biocontrol |
| dominio | `biocontrol.agntiapro.com` |
| zona | `ES-CN` |
| owner | `owner+014@agntiapro.com` |

## 2. Bundle V1

- **Personas:** entomología aplicada (`entomologia+014@`) y técnico de campo (`campo+014@`).
- **Membresías:** owner, admin y member; tercera cuenta de laboratorio.
- **Automatización:** `cron` semanal → plan de muestreo y alerta de umbral.
- **Conexiones:** `dataset-plagas` (dataset), `google-maps` (api_key), `stripe` (api_key).

## 3. Perfil comercial

- **Oferta:** diagnóstico de plaga, umbral de intervención y plan de auxiliares; seguimiento por parcela.
- **ICP:** productores hortícolas y frutícolas con presión de plaga recurrente.
- **Precios (hipótesis):** diagnóstico 250 €; seguimiento 90 €/mes; suelta de auxiliares a coste + margen.
- **Tono:** técnico y conservador; intervenir solo por encima del umbral.
- **Límites:** no sustituir la receta de un ingeniero agrónomo; no garantizar erradicación.

## 4. Modelo de negocio

Entidades: `parcela`, `plaga`, `muestreo`, `umbral`, `suelta`, `informe`.
Estados: monitorizado → bajo umbral → intervención → seguimiento.
Relaciones: parcela 1-N muestreo; muestreo 1-N plaga; plaga 1-1 umbral; umbral 1-N suelta.
**Desvío:** el schema fijo no cubre muestreo ni umbral.

## 5. Operación

1. `sop-monitoreo` (manual): transecto, trampa y conteo.
2. `sop-umbral` (manual): comparación, decisión y registro.
3. `sop-suelta` (manual): especie, dosis, fecha y seguimiento.

Automatización: aviso semanal de muestreo pendiente y umbral superado.

## 6. Conocimiento y agentes

- Docs: guía de plagas, tabla de umbrales y protocolo de suelta.
- Memorias: oferta, ICP, precios y límites.
- Skill: `clave-plaga`.
- Agentes: agente entomológico y agente de campo.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. El historial de muestreo vive en documentos; falta entidad.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | muestreo/umbral fuera |
| SOPs | OK | — |
| Canales | PARCIAL | — |
| Legal | RIESGO | registro de productos y sanidad vegetal |

## 9. Riesgos y decisión

1. **Umbral mal fijado:** intervenir antes de tiempo encarece y daña auxiliares.
2. **Productos vivos:** la suelta requiere proveedor registrado y condiciones de transporte.
3. **Responsabilidad:** una plaga no contenida puede costar la cosecha; el contrato debe delimitar el alcance.

**Criterio de parada:** si no hay identificación validada y umbral documentado, no se recomienda suelta.
**Decisión:** compilar para diagnóstico y seguimiento; las sueltas quedan sujetas a proveedor y permiso.
