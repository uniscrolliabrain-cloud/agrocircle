# 058 · Ecovivero IA — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** mundo digital de vivero y agroecología, primero simulación y luego posible materialización.
**Arquetipo:** juego/simulación · **Mercado:** jugadores · **Veredicto:** COMPILABLE HOY.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-058` |
| operationKey | `op-2026-058-f58` |
| nombre | Ecovivero IA |
| dominio | `ecovivero.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+058@agntiapro.com` |

## 2. Bundle V1

- **Personas:** diseño de juego (`juego+058@`) y agronomía (`agronomia+058@`).
- **Membresías:** owner, admin y member; tercera cuenta de comunidad.
- **Automatización:** `cron` semanal → contenido, eventos y métricas.
- **Conexiones:** `stripe` (api_key), `llm-provider` (api_key), `dataset-especies` (dataset).

## 3. Perfil comercial

- **Oferta:** simulación de vivero con especies, clima, plagas y decisiones; modo libre y misiones.
- **ICP:** jugadores de gestión, estudiantes y aficionados a la agroecología.
- **Precios (hipótesis):** gratis; pase 5 €/mes; pack aula 90 €.
- **Tono:** lúdico y educativo; sin confundir simulación con cultivo real.
- **Límites:** no prometer resultados agrícolas; no usar datos reales de fincas sin permiso.

## 4. Modelo de negocio

Entidades: `mundo`, `especie`, `parcela`, `misión`, `jugador`, `evento`.
Estados: diseñado → publicado → activo → archivado.
**Desvío:** el schema fijo no cubre mundo ni misión.

## 5. Operación

1. `sop-especie` (manual): ficha, clima y dificultad.
2. `sop-misión` (manual): objetivo, recompensa y aprendizaje.
3. `sop-comunidad` (manual): moderación y reporte.

Automatización: resumen semanal de retención y eventos.

## 6. Conocimiento y agentes

- Docs: biblia del juego, fichas de especie y guía docente.
- Memorias: oferta, ICP, precios y límites.
- Skill: `brief-mision`.
- Agentes: agente de juego y agente agronómico.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. El motor y la tienda quedan fuera.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | mundo/misión |
| SOPs | OK | — |
| Legal | RIESGO | menores y propiedad intelectual |

## 9. Riesgos y decisión

1. **Confusión:** el jugador puede creer que el simulador garantiza cosecha; hay que rotular.
2. **Coste IA:** NPC y generación de contenido pueden comerse el margen.
3. **Menores:** si se usa en colegios, cambia la política de datos.

**Criterio de parada:** si el coste por sesión supera el ingreso, se limita la IA.
**Decisión:** compilar ya como operación de contenido; el motor se desarrolla aparte.
