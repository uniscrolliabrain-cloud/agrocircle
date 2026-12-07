# 065 · Código y pensamiento sistémico — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** enseñar pensamiento sistémico usando código como lenguaje expresivo y crítico.
**Arquetipo:** educación digital · **Mercado:** estudiantes · **Veredicto:** COMPILABLE HOY.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-065` |
| operationKey | `op-2026-065-m65` |
| nombre | Código Sistémico |
| dominio | `codigo.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+065@agntiapro.com` |

## 2. Bundle V1

- **Personas:** pedagogía (`pedagogia+065@`) y ingeniería (`ingenieria+065@`).
- **Membresías:** owner, admin y member; tercera cuenta de centro.
- **Automatización:** `cron` semanal → ejercicios, progreso y dudas.
- **Conexiones:** `llm-provider` (api_key), `github` (oauth), `stripe` (api_key).

## 3. Perfil comercial

- **Oferta:** curso con ejercicios de código, mapas sistémicos y proyectos guiados.
- **ICP:** estudiantes de secundaria, FP y adultos que aprenden a programar.
- **Precios (hipótesis):** módulo 29 €; curso 149 €; licencia aula 390 €/año.
- **Tono:** curioso y crítico; sin prometer empleo.
- **Límites:** no usar código de terceros sin licencia; no evaluar con IA sin revisión.

## 4. Modelo de negocio

Entidades: `curso`, `ejercicio`, `proyecto`, `alumno`, `evaluación`, `licencia`.
Estados: inscrito → en curso → evaluado → completado.
**Desvío:** el schema fijo no cubre curso ni ejercicio.

## 5. Operación

1. `sop-ejercicio` (manual): objetivo, código y dificultad.
2. `sop-tutoría` (manual): dudas, revisión y feedback.
3. `sop-proyecto` (manual): alcance, entrega y rúbrica.

Automatización: recordatorio semanal y resumen de progreso.

## 6. Conocimiento y agentes

- Docs: temario, repositorio de ejemplos y rúbrica.
- Memorias: oferta, ICP, precios y límites.
- Skill: `revisar-ejercicio`.
- Agentes: agente docente y agente de código.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. El repositorio se referencia; el alumno trabaja en su entorno.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | curso/ejercicio |
| SOPs | OK | — |
| Legal | OK | contenido propio |

## 9. Riesgos y decisión

1. **Abandono:** programar frustra; sin tutoría, la finalización cae.
2. **Sesgo:** el código no es neutro; los ejemplos deben revisarse.
3. **Herramientas:** depender de un proveedor de IA encarece el curso.

**Criterio de parada:** si la finalización cae por debajo del 25 %, se rediseña el módulo.
**Decisión:** compilar ya; producto digital de bajo riesgo.
