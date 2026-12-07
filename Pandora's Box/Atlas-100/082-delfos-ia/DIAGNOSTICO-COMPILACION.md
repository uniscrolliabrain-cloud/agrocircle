# 082 · Delfos IA — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md` y dossier Intelbestial. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** templo mítico digital para conversar, imaginar y estructurar conocimiento, con salida a Biblios.
**Arquetipo:** experiencia cultural · **Mercado:** creadores · **Veredicto:** COMPILABLE HOY.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-082` |
| operationKey | `op-2026-082-d82` |
| nombre | Delfos IA |
| dominio | `delfos.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+082@agntiapro.com` |

## 2. Bundle V1

- **Personas:** experiencia (`experiencia+082@`) y archivo (`archivo+082@`).
- **Membresías:** owner, admin y member; tercera cuenta de comunidad.
- **Automatización:** `cron` semanal → sesiones, fuentes y salida.
- **Conexiones:** `llm-provider` (api_key), `dataset-fuentes` (dataset), `stripe` (api_key).

## 3. Perfil comercial

- **Oferta:** templo conversacional con recorridos, preguntas y exportación a biblioteca personal.
- **ICP:** creadores y usuarios de asistentes que quieren explorar ideas.
- **Precios (hipótesis):** gratis limitado; 9 €/mes; experiencia guiada 25 €.
- **Tono:** mítico y sobrio; sin atribuir poderes sobrenaturales.
- **Límites:** no diagnosticar; no retener conversaciones sin permiso; permitir salir.

## 4. Modelo de negocio

Entidades: `templo`, `recorrido`, `sesión`, `fuente`, `exportación`, `suscripción`.
Estados: entrada → recorrido → cierre → archivo.
**Desvío:** el schema fijo no cubre sesión ni recorrido.

## 5. Operación

1. `sop-recorrido` (manual): pregunta, ritmo y salida.
2. `sop-fuente` (manual): cita, versión y crédito.
3. `sop-exportación` (manual): formato, permiso y borrado.

Automatización: resumen semanal de sesiones y fuentes.

## 6. Conocimiento y agentes

- Docs: guía del templo, fuentes y política de datos.
- Memorias: oferta, ICP, precios y límites.
- Skill: `cierre-sesion`.
- Agentes: agente de experiencia y agente de archivo.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. El LLM y el archivo son referencias.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | sesión/recorrido |
| SOPs | OK | — |
| Legal | OK | con consentimiento y salida |

## 9. Riesgos y decisión

1. **Dependencia emocional:** un templo que «responde» puede crear apego; hay que marcar que es ficción.
2. **Datos:** las conversaciones son íntimas; el borrado debe ser real.
3. **Coste:** sesiones largas con LLM pueden superar la suscripción.

**Criterio de parada:** si el coste por sesión supera el ingreso, se limita el modelo.
**Decisión:** compilar ya con salida y borrado visibles.
