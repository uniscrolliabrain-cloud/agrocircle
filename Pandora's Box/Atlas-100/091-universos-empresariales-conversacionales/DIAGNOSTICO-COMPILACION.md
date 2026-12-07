# 091 · Universos empresariales conversacionales — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** convertir conversaciones en mapas navegables de empresas y proyectos relacionados.
**Arquetipo:** software de exploración · **Mercado:** emprendedores · **Veredicto:** COMPILABLE HOY.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-091` |
| operationKey | `op-2026-091-m91` |
| nombre | Universos Empresariales |
| dominio | `universos.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+091@agntiapro.com` |

## 2. Bundle V1

- **Personas:** producto (`producto+091@`) y curaduría (`curaduria+091@`).
- **Membresías:** owner, admin y member; tercera cuenta de cliente.
- **Automatización:** `cron` semanal → nodos, relaciones y fuentes.
- **Conexiones:** `llm-provider` (api_key), `dataset-empresas` (dataset), `stripe` (api_key).

## 3. Perfil comercial

- **Oferta:** mapa conversacional de empresas, proyectos y personas, con fuentes y exportación.
- **ICP:** emprendedores, inversores y equipos de estrategia.
- **Precios (hipótesis):** 15 €/mes; 49 €/mes; estudio 190 €/mes.
- **Tono:** exploratorio y verificable; sin inventar relaciones.
- **Límites:** no usar datos personales sin base; marcar inferencia.

## 4. Modelo de negocio

Entidades: `universo`, `nodo`, `relación`, `fuente`, `consulta`, `suscripción`.
Estados: borrador → validado → publicado → archivado.
**Desvío:** el schema fijo no cubre nodo ni relación.

## 5. Operación

1. `sop-universo` (manual): tema, alcance y fuentes.
2. `sop-relación` (manual): evidencia, tipo y dirección.
3. `sop-publicación` (manual): revisión y exportación.

Automatización: revisión semanal de nodos sin fuente.

## 6. Conocimiento y agentes

- Docs: metodología, política de fuentes y guía de mapa.
- Memorias: oferta, ICP, precios y límites.
- Skill: `validar-relacion`.
- Agentes: agente de mapa y agente de curaduría.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. El mapa se indexa como documento; no hay entidad nueva.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | nodo/relación |
| SOPs | OK | — |
| Legal | OK | fuentes públicas y consentimiento |

## 9. Riesgos y decisión

1. **Inferencia:** una relación inventada entre empresas puede ser difamatoria.
2. **Datos personales:** mapear personas exige base legal; mejor empresas.
3. **Valor:** un mapa sin decisión es ruido; la consulta debe responder una pregunta.

**Criterio de parada:** si una relación no tiene fuente, se marca como hipótesis.
**Decisión:** compilar ya con fuentes visibles.
