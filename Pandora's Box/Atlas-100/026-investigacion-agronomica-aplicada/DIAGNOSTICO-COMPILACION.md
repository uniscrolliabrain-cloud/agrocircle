# 026 · Investigación agronómica aplicada — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** ensayos agronómicos aplicados con universidades y productores, datos con procedencia y resultados publicables.
**Arquetipo:** I+D agro · **Mercado:** universidades y productores · **Veredicto:** COMPILABLE CON EXTENSIÓN.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-026` |
| operationKey | `op-2026-026-z26` |
| nombre | Investigación Aplicada |
| dominio | `investigacion.agntiapro.com` |
| zona | `ES-CN` |
| owner | `owner+026@agntiapro.com` |

## 2. Bundle V1

- **Personas:** dirección científica (`ciencia+026@`) y coordinación de campo (`campo+026@`).
- **Membresías:** owner, admin y member; tercera cuenta de revisión.
- **Automatización:** `cron` mensual → hitos de ensayo y datos pendientes.
- **Conexiones:** `dataset-clima` (dataset), `google-maps` (api_key), `stripe` (api_key).

## 3. Perfil comercial

- **Oferta:** diseño y ejecución de ensayos con protocolo, datos crudos e informe revisable.
- **ICP:** universidades, cooperativas y empresas agro que necesitan evidencia local.
- **Precios (hipótesis):** diseño 1.200 €; ensayo de campaña 4.500 €; informe 900 €.
- **Tono:** científico; toda afirmación con método y límite.
- **Límites:** no publicar sin revisión; no ocultar resultados negativos.

## 4. Modelo de negocio

Entidades: `ensayo`, `parcela`, `tratamiento`, `medición`, `dato`, `informe`.
Estados: diseñado → autorizado → en campo → analizado → publicado.
**Desvío:** el schema fijo no cubre ensayo ni medición; se modela con documentos y RAG.

## 5. Operación

1. `sop-protocolo` (manual): hipótesis, diseño, control y tamaño.
2. `sop-campo` (manual): parcela, tratamiento y medición.
3. `sop-informe` (manual): análisis, revisión y publicación.

Automatización: parte mensual de hitos, datos faltantes y desviación.

## 6. Conocimiento y agentes

- Docs: protocolo, cuaderno de campo y política de datos.
- Memorias: oferta, ICP, precios y límites.
- Skill: `cuaderno-ensayo`.
- Agentes: científico y coordinador de campo.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. La ejecución física y los permisos de ensayo quedan fuera.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | ensayo/medición |
| SOPs | OK | — |
| Legal | RIESGO | permisos, datos y publicación |

## 9. Riesgos y decisión

1. **Validez:** sin control ni repetición, el ensayo no prueba nada.
2. **Datos:** la titularidad de los resultados debe pactarse antes de empezar.
3. **Expectativa:** el productor espera una solución; el informe puede concluir que no hay efecto.

**Criterio de parada:** sin protocolo revisado y permiso del titular, no se instala ensayo.
**Decisión:** compilar para diseño y cuaderno; la ejecución se pacta con la universidad.
