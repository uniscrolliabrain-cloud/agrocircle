# 071 · Catálogo algorítmico de negocios — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** catálogo navegable de modelos de negocio con parámetros, costes y encaje personal.
**Arquetipo:** software de decisión · **Mercado:** emprendedores · **Veredicto:** COMPILABLE HOY.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-071` |
| operationKey | `op-2026-071-s71` |
| nombre | Catálogo de Negocios |
| dominio | `catalogo.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+071@agntiapro.com` |

## 2. Bundle V1

- **Personas:** producto (`producto+071@`) y curaduría (`curaduria+071@`).
- **Membresías:** owner, admin y member; tercera cuenta de suscripción.
- **Automatización:** `cron` mensual → modelos obsoletos y precios.
- **Conexiones:** `stripe` (api_key), `dataset-negocios` (dataset), `llm-provider` (api_key).

## 3. Perfil comercial

- **Oferta:** catálogo de modelos con inversión, margen, requisitos y filtro por perfil.
- **ICP:** emprendedores primerizos y orientadores.
- **Precios (hipótesis):** gratis 10 modelos; Pro 19 €/mes; informe 90 €.
- **Tono:** realista; sin prometer ingresos.
- **Límites:** no inventar datos de mercado; marcar supuestos.

## 4. Modelo de negocio

Entidades: `modelo`, `parámetro`, `requisito`, `perfil`, `informe`, `suscripción`.
Estados: borrador → validado → publicado → obsoleto.
**Desvío:** el schema fijo no cubre modelo ni perfil.

## 5. Operación

1. `sop-modelo` (manual): coste, margen y requisitos.
2. `sop-validación` (manual): fuentes y supuestos.
3. `sop-informe` (manual): filtro, comparación y salida.

Automatización: revisión mensual de modelos sin fuente.

## 6. Conocimiento y agentes

- Docs: fichas de modelo, metodología y fuentes.
- Memorias: oferta, ICP, precios y límites.
- Skill: `comparar-modelos`.
- Agentes: agente de catálogo y agente de curaduría.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. El catálogo se indexa en RAG; no hay entidad nueva.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | modelo/perfil |
| SOPs | OK | — |
| Legal | OK | contenido educativo |

## 9. Riesgos y decisión

1. **Promesa:** un catálogo parece garantizar éxito; el texto debe separar modelo de resultado.
2. **Datos:** los márgenes cambian por territorio; hay que fechar y citar.
3. **Copia:** el contenido es fácil de replicar; la ventaja es la curaduría viva.

**Criterio de parada:** si un modelo no tiene fuente y fecha, no se publica.
**Decisión:** compilar ya como producto de suscripción.
