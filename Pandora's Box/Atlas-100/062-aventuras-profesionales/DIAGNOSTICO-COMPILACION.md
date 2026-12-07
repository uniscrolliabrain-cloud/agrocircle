# 062 · Aventuras profesionales — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** experiencias narrativas para explorar profesiones y decisiones de carrera.
**Arquetipo:** edutainment · **Mercado:** aprendices · **Veredicto:** COMPILABLE HOY.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-062` |
| operationKey | `op-2026-062-j62` |
| nombre | Aventuras Profesionales |
| dominio | `aventuras.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+062@agntiapro.com` |

## 2. Bundle V1

- **Personas:** diseño narrativo (`narrativa+062@`) y orientación (`orientacion+062@`).
- **Membresías:** owner, admin y member; tercera cuenta de centro.
- **Automatización:** `cron` semanal → progreso y recomendaciones.
- **Conexiones:** `stripe` (api_key), `llm-provider` (api_key), `dataset-profesiones` (dataset).

## 3. Perfil comercial

- **Oferta:** aventura de 30–60 min por profesión, con decisiones, feedback y cierre reflexivo.
- **ICP:** institutos, orientadores y adultos en transición.
- **Precios (hipótesis):** individual 12 €; aula 90 €; licencia centro 690 €/año.
- **Tono:** cercano y sin estereotipos; no prometer empleo.
- **Límites:** no evaluar personalidad; no orientar sin derivar a profesional.

## 4. Modelo de negocio

Entidades: `aventura`, `profesión`, `decisión`, `sesión`, `licencia`, `feedback`.
Estados: borrador → revisado → publicado → actualizado.
**Desvío:** el schema fijo no cubre aventura ni licencia.

## 5. Operación

1. `sop-profesión` (manual): tareas, dilemas y fuentes.
2. `sop-aventura` (manual): ramas, duración y cierre.
3. `sop-licencia` (manual): aula, centro y renovación.

Automatización: resumen semanal de sesiones y finalizaciones.

## 6. Conocimiento y agentes

- Docs: catálogo, guía de sesión y límites de orientación.
- Memorias: oferta, ICP, precios y límites.
- Skill: `brief-aventura`.
- Agentes: agente narrativo y agente de orientación.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. La plataforma de juego se distribuye aparte.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | aventura/licencia |
| SOPs | OK | — |
| Legal | OK | contenido educativo |

## 9. Riesgos y decisión

1. **Estereotipos:** una profesión mal representada refuerza sesgos; requiere revisión externa.
2. **Expectativa:** el alumno puede tomar la aventura como test vocacional; hay que decirlo.
3. **Coste:** narrativa ramificada es cara; vender por aula, no por alumno.

**Criterio de parada:** si una profesión no tiene fuentes y revisión, no se publica.
**Decisión:** compilar ya con licencia por centro.
