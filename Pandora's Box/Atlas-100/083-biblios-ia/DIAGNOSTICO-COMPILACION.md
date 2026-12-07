# 083 · Biblios IA — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md` y dossier Intelbestial. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** asistente bibliotecario sobrio para organizar conversaciones y documentos con fuentes.
**Arquetipo:** software documental · **Mercado:** profesionales · **Veredicto:** COMPILABLE HOY.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-083` |
| operationKey | `op-2026-083-e83` |
| nombre | Biblios IA |
| dominio | `biblios.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+083@agntiapro.com` |

## 2. Bundle V1

- **Personas:** producto (`producto+083@`) y documentación (`docs+083@`).
- **Membresías:** owner, admin y member; tercera cuenta de cliente.
- **Automatización:** `cron` semanal → fuentes rotas y documentos huérfanos.
- **Conexiones:** `llm-provider` (api_key), `dataset-docs` (dataset), `stripe` (api_key).

## 3. Perfil comercial

- **Oferta:** chat documental con recuperación de fuentes, citas y exportación; sin ruido.
- **ICP:** profesionales, investigadores y equipos con archivo propio.
- **Precios (hipótesis):** 12 €/mes; 39 €/mes; empresa 149 €/mes.
- **Tono:** sobrio y verificable; cada respuesta con fuente.
- **Límites:** no inventar citas; no mezclar documentos de clientes.

## 4. Modelo de negocio

Entidades: `documento`, `colección`, `consulta`, `cita`, `cliente`, `suscripción`.
Estados: importado → indexado → consultable → archivado.
**Desvío:** el schema fijo no cubre documento ni colección.

## 5. Operación

1. `sop-importación` (manual): formato, permisos y duplicados.
2. `sop-consulta` (manual): pregunta, recuperación y cita.
3. `sop-exportación` (manual): selección y formato.

Automatización: revisión semanal de fuentes rotas.

## 6. Conocimiento y agentes

- Docs: guía de importación, política de citas y límites.
- Memorias: oferta, ICP, precios y límites.
- Skill: `citar-fuente`.
- Agentes: agente documental y agente de calidad.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. El RAG se carga por API; el bundle no sube docs.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | documento/colección |
| SOPs | OK | — |
| Legal | OK | documentos del cliente |

## 9. Riesgos y decisión

1. **Citas falsas:** el producto vive de la confianza; sin cita verificable, no hay valor.
2. **Aislamiento:** un documento de otro cliente sería fatal; el filtro por tenant es obligatorio.
3. **Formatos:** PDF escaneado sin OCR no se recupera; hay que declararlo.

**Criterio de parada:** si una respuesta no puede citar, se marca como no concluyente.
**Decisión:** compilar ya; es el caso de uso más claro de RAG.
