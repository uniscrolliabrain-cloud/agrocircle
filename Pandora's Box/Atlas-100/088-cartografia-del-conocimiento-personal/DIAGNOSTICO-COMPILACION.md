# 088 · Cartografía del conocimiento personal — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** mapa local de proyectos, ideas, hábitos y decisiones para orientación personal, sin diagnóstico psicológico.
**Arquetipo:** software personal · **Mercado:** creadores · **Veredicto:** COMPILABLE HOY.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-088` |
| operationKey | `op-2026-088-j88` |
| nombre | Cartografía Personal |
| dominio | `cartografia.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+088@agntiapro.com` |

## 2. Bundle V1

- **Personas:** producto (`producto+088@`) y privacidad (`privacidad+088@`).
- **Membresías:** owner, admin y member; tercera cuenta de usuario.
- **Automatización:** `cron` semanal → nodos sin revisar y exportación.
- **Conexiones:** `llm-provider` (api_key), `stripe` (api_key), `dataset-plantillas` (dataset).

## 3. Perfil comercial

- **Oferta:** grafo editable de proyectos y decisiones, con vistas y exportación local.
- **ICP:** creadores y profesionales que necesitan ver su mapa.
- **Precios (hipótesis):** gratis local; 7 €/mes nube; 19 €/mes equipo.
- **Tono:** introspectivo y sobrio; no es terapia.
- **Límites:** no diagnosticar; no inferir emociones; el dato es del usuario.

## 4. Modelo de negocio

Entidades: `nodo`, `relación`, `vista`, `usuario`, `exportación`, `suscripción`.
Estados: borrador → revisado → archivado.
**Desvío:** el schema fijo no cubre nodo ni relación.

## 5. Operación

1. `sop-alta` (manual): nodo, tipo y relación.
2. `sop-vista` (manual): filtro, foco y decisión.
3. `sop-exportación` (manual): formato, borrado y permiso.

Automatización: recordatorio semanal de revisión.

## 6. Conocimiento y agentes

- Docs: guía de uso, política de datos y límites.
- Memorias: oferta, ICP, precios y límites.
- Skill: `resumen-mapa`.
- Agentes: agente de mapa y agente de privacidad.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. El grafo se guarda local o en el tenant; no se comparte.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | nodo/relación |
| SOPs | OK | — |
| Legal | RIESGO | datos personales sensibles |

## 9. Riesgos y decisión

1. **Salud mental:** el mapa puede interpretarse como diagnóstico; el aviso es obligatorio.
2. **Privacidad:** es el dato más íntimo del usuario; cifrado y borrado real.
3. **Valor:** un grafo bonito sin decisión es decoración; la vista debe llevar a acción.

**Criterio de parada:** si se añade inferencia emocional, se detiene el producto.
**Decisión:** compilar ya con almacenamiento local por defecto.
