# 089 · Biopsia documental — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** conservar conversaciones en unidades numeradas de prompt, respuesta y explicación retrospectiva.
**Arquetipo:** archivo documental · **Mercado:** autores y equipos · **Veredicto:** COMPILABLE HOY.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-089` |
| operationKey | `op-2026-089-k89` |
| nombre | Biopsia Documental |
| dominio | `biopsia.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+089@agntiapro.com` |

## 2. Bundle V1

- **Personas:** archivo (`archivo+089@`) y edición (`edicion+089@`).
- **Membresías:** owner, admin y member; tercera cuenta de autor.
- **Automatización:** `cron` semanal → integridad, índice y versiones.
- **Conexiones:** `dataset-conversaciones` (dataset), `stripe` (api_key), `llm-provider` (api_key).

## 3. Perfil comercial

- **Oferta:** exportación de una conversación en carpetas numeradas con índice, fuentes y comprobación de integridad.
- **ICP:** autores, investigadores y equipos que documentan decisiones.
- **Precios (hipótesis):** exportación 19 €; archivo 9 €/mes; servicio 90 €.
- **Tono:** archivístico y preciso; sin reinterpretar.
- **Límites:** no alterar el original; no publicar sin permiso; marcar interpretación.

## 4. Modelo de negocio

Entidades: `conversación`, `unidad`, `índice`, `fuente`, `versión`, `integridad`.
Estados: captura → numeración → índice → verificación → archivo.
**Desvío:** el schema fijo no cubre unidad ni índice.

## 5. Operación

1. `sop-captura` (manual): fuente, fecha y permiso.
2. `sop-numeración` (manual): unidad, prompt, respuesta y nota.
3. `sop-integridad` (manual): hash, índice y exportación.

Automatización: verificación semanal de integridad.

## 6. Conocimiento y agentes

- Docs: guía de archivo, formato y política de fuentes.
- Memorias: oferta, ICP, precios y límites.
- Skill: `ficha-unidad`.
- Agentes: agente de archivo y agente de edición.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. El archivo se guarda como ficheros; no hay entidad nueva.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | unidad/índice |
| SOPs | OK | — |
| Legal | OK | con permiso y original intacto |

## 9. Riesgos y decisión

1. **Fidelidad:** «explicación retrospectiva» no es el original; debe etiquetarse.
2. **Privacidad:** las conversaciones pueden contener datos de terceros.
3. **Volumen:** archivar todo sin índice no sirve; la numeración es el producto.

**Criterio de parada:** si el hash no coincide, no se publica el archivo.
**Decisión:** compilar ya; es un servicio documental claro.
