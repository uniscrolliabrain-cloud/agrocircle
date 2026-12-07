# 084 · Maitreya y Kassandra — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md` y dossier Intelbestial. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** pareja de asistentes archivadores con roles complementarios para estructurar imaginación abstracta.
**Arquetipo:** software/arte conversacional · **Mercado:** autores · **Veredicto:** COMPILABLE HOY.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-084` |
| operationKey | `op-2026-084-f84` |
| nombre | Maitreya y Kassandra |
| dominio | `bibliotecarios.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+084@agntiapro.com` |

## 2. Bundle V1

- **Personas:** diseño de agentes (`agentes+084@`) y archivo (`archivo+084@`).
- **Membresías:** owner, admin y member; tercera cuenta de autor.
- **Automatización:** `cron` semanal → conversaciones sin archivar y fuentes.
- **Conexiones:** `llm-provider` (api_key), `dataset-fuentes` (dataset), `stripe` (api_key).

## 3. Perfil comercial

- **Oferta:** dos asistentes con personalidad y función distinta (uno abre, otro ordena) sobre el mismo archivo.
- **ICP:** autores y equipos creativos con material disperso.
- **Precios (hipótesis):** 15 €/mes; 45 €/mes; estudio 190 €/mes.
- **Tono:** literario y respetuoso; sin atribuirles conciencia.
- **Límites:** no inventar contenido del autor; no publicar sin revisión.

## 4. Modelo de negocio

Entidades: `asistente`, `conversación`, `fuente`, `ficha`, `autor`, `suscripción`.
Estados: apertura → exploración → orden → archivo.
**Desvío:** el schema fijo no cubre asistente ni conversación.

## 5. Operación

1. `sop-apertura` (manual): pregunta, contexto y límites.
2. `sop-orden` (manual): conceptos, duplicados y fuentes.
3. `sop-archivo` (manual): ficha, versión y permiso.

Automatización: resumen semanal de material sin archivar.

## 6. Conocimiento y agentes

- Docs: guía de roles, política de fuentes y prompts.
- Memorias: oferta, ICP, precios y límites.
- Skill: `ficha-conversacion`.
- Agentes: Maitreya (apertura) y Kassandra (orden).

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. Dos roles de agente caben en el tenant; no requieren dos tenants.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | asistente/conversación |
| SOPs | OK | — |
| Legal | OK | con control de autor |

## 9. Riesgos y decisión

1. **Voz:** dos asistentes pueden sonar iguales; el valor está en la diferencia de función.
2. **Autoría:** el sistema no debe apropiarse del material; la atribución es del autor.
3. **Coste:** dos agentes por sesión duplican tokens; el precio debe cubrirlo.

**Criterio de parada:** si el coste por sesión supera el 35 % del ingreso, se reduce a un agente.
**Decisión:** compilar ya con roles y límites claros.
