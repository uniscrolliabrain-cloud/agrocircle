# 097 · Turismo cultural digital — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** difundir cultura española mediante experiencias digitales guiadas y licencias. tratos.
**Arquetipo:** turismo/cultura digital · **Mercado:** audiencias internacionales · **Veredicto:** COMPILABLE HOY.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-097` |
| operationKey | `op-2026-097-s97` |
| nombre | Turismo Cultural |
| dominio | `turismo.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+097@agntiapro.com` |

## 2. Bundle V1

- **Personas:** contenido (`contenido+097@`) y licencias (`licencias+097@`).
- **Membresías:** owner, admin y member; tercera cuenta de institución.
- **Automatización:** `cron` mensual → rutas, derechos y publicación.
- **Conexiones:** `stripe` (api_key), `google-maps` (api_key), `dataset-patrimonio` (dataset).

## 3. Perfil comercial

- **Oferta:** ruta digital guiada con mapa, audio, fuentes y licencia para turismo o aula.
- **ICP:** turistas culturales, museos y turoperadores.
- **Precios (hipótesis):** ruta 7 €; pack 19 €; licencia 490 €/año.
- **Tono:** divulgativo y riguroso; sin inventar historia.
- **Límites:** no usar imágenes de museos sin licencia; no simplificar hasta el error.

## 4. Modelo de negocio

Entidades: `ruta`, `parada`, `fuente`, `licencia`, `usuario`, `audio`.
Estados: documentada → revisada → publicada → licenciada.
**Desvío:** el schema fijo no cubre ruta ni parada.

## 5. Operación

1. `sop-ruta` (manual): recorrido, paradas y duración.
2. `sop-fuente` (manual): historiografía, imagen y crédito.
3. `sop-publicación` (manual): revisión, idioma y licencia.

Automatización: revisión mensual de derechos y enlaces.

## 6. Conocimiento y agentes

- Docs: guion, bibliografía y guía de licencias.
- Memorias: oferta, ICP, precios y límites.
- Skill: `ficha-parada`.
- Agentes: agente de contenido y agente de licencias.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. La app de ruta se distribuye aparte.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | ruta/parada |
| SOPs | OK | — |
| Legal | RIESGO | imágenes, patrimonio y créditos |

## 9. Riesgos y decisión

1. **Derechos:** las fotos de museos y obras tienen licencia propia; sin ella no se publica.
2. **Rigor:** una leyenda falsa se viraliza; la fuente es obligatoria.
3. **Accesibilidad:** audio y mapa deben funcionar sin conexión y con lectores de pantalla.

**Criterio de parada:** si una parada no tiene fuente y licencia, se retira.
**Decisión:** compilar ya con fuentes y créditos.
