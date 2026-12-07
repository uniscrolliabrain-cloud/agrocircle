# 086 · Metalenguaje postcuántico — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** taller de expresión metafórica que combina código, arte, naturaleza y pensamiento.
**Arquetipo:** formación creativa · **Mercado:** artistas · **Veredicto:** COMPILABLE HOY.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-086` |
| operationKey | `op-2026-086-h86` |
| nombre | Metalenguaje |
| dominio | `metalenguaje.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+086@agntiapro.com` |

## 2. Bundle V1

- **Personas:** taller (`taller+086@`) y edición (`edicion+086@`).
- **Membresías:** owner, admin y member; tercera cuenta de alumno.
- **Automatización:** `cron` semanal → ejercicios, progreso y publicación.
- **Conexiones:** `stripe` (api_key), `llm-provider` (api_key), `dataset-ejemplos` (dataset).

## 3. Perfil comercial

- **Oferta:** taller de 4 sesiones con cuaderno de metáforas, ejemplos de código y edición final.
- **ICP:** artistas, estudiantes y docentes de lenguaje.
- **Precios (hipótesis):** taller 90 €; cuaderno 25 €; edición 190 €.
- **Tono:** poético y riguroso; sin presentar metáfora como teoría física.
- **Límites:** no atribuir validez científica; no publicar material de alumnos sin permiso.

## 4. Modelo de negocio

Entidades: `taller`, `sesión`, `ejercicio`, `cuaderno`, `alumno`, `edición`.
Estados: inscrito → en taller → cuaderno → editado.
**Desvío:** el schema fijo no cubre taller ni cuaderno.

## 5. Operación

1. `sop-sesión` (manual): concepto, ejemplo y ejercicio.
2. `sop-cuaderno` (manual): selección, edición y permiso.
3. `sop-cierre` (manual): lectura y devolución.

Automatización: recordatorio semanal y estado del cuaderno.

## 6. Conocimiento y agentes

- Docs: temario, ejemplos y guía de edición.
- Memorias: oferta, ICP, precios y límites.
- Skill: `brief-ejercicio`.
- Agentes: agente de taller y agente de edición.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. El taller es digital; la edición es humana.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | taller/cuaderno |
| SOPs | OK | — |
| Legal | OK | propiedad de alumnos |

## 9. Riesgos y decisión

1. **Pseudociencia:** el nombre «postcuántico» invita a confusión; el marco debe aclarar que es arte.
2. **Autoría:** el cuaderno del alumno es suyo; la licencia debe respetarlo.
3. **Precio:** un taller pequeño no escala; el producto es el cuaderno y la edición.

**Criterio de parada:** si el material se presenta como física, se retira.
**Decisión:** compilar ya con marco artístico explícito.
