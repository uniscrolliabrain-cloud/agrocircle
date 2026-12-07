# 018 · Formación permacultura — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** aprendizaje práctico de diseño agroforestal con módulo interactivo y evaluación.
**Arquetipo:** educación digital · **Mercado:** particulares y técnicos · **Veredicto:** COMPILABLE HOY.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-018` |
| operationKey | `op-2026-018-r18` |
| nombre | Permacultura |
| dominio | `permacultura.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+018@agntiapro.com` |

## 2. Bundle V1

- **Personas:** dirección pedagógica (`pedagogia+018@`) y tutoría (`tutoria+018@`).
- **Membresías:** owner, admin y member; tercera cuenta de evaluación.
- **Automatización:** `cron` semanal → progreso y recordatorio de módulo.
- **Conexiones:** `stripe` (api_key), `google-calendar` (oauth), `dataset-casos` (dataset).

## 3. Perfil comercial

- **Oferta:** curso de diseño de parcela con casos, ejercicio interactivo y evaluación.
- **ICP:** particulares que quieren diseñar su finca y técnicos que buscan práctica.
- **Precios (hipótesis):** módulo 49 €; curso completo 190 €; taller de grupo 600 €.
- **Tono:** práctico y humilde; sin certificar competencias oficiales.
- **Límites:** no prometer título oficial; no usar casos de clientes sin permiso.

## 4. Modelo de negocio

Entidades: `curso`, `módulo`, `caso`, `alumno`, `evaluación`, `certificado`.
Estados: inscrito → en curso → evaluado → completado.
**Desvío:** el schema fijo no cubre curso ni alumno; se modela con documentos y `client`.

## 5. Operación

1. `sop-alta` (manual): inscripción, nivel y acceso.
2. `sop-tutoria` (manual): dudas, revisión de ejercicio y feedback.
3. `sop-evaluacion` (manual): rúbrica, nota y cierre.

Automatización: secuencia semanal de módulos y aviso de inactividad.

## 6. Conocimiento y agentes

- Docs: temario, casos sintéticos y rúbrica.
- Memorias: oferta, ICP, precios y límites.
- Skill: `evaluar-parcela`.
- Agentes: agente docente y agente de soporte.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. El contenido se indexa en RAG; la evaluación es documento.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | curso/alumno fuera |
| SOPs | OK | — |
| Legal | OK | sin título oficial |

## 9. Riesgos y decisión

1. **Promesa de empleo:** un curso no garantiza trabajo; el material debe evitarlo.
2. **Contenido perecedero:** variedades y normativa cambian; el temario necesita versión.
3. **Soporte:** el alumno espera respuesta rápida; sin tutoría, la evaluación se degrada.

**Criterio de parada:** si la tasa de finalización cae por debajo del 30 %, se rediseña el módulo.
**Decisión:** compilar ya; es el caso más limpio del bloque agro.
