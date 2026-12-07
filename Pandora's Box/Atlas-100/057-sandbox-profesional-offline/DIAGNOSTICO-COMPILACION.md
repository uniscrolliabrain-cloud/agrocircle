# 057 · Sandbox profesional offline — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** entorno de práctica profesional sin conexión, con casos, herramientas y evaluación.
**Arquetipo:** software educativo · **Mercado:** aprendices y empresas · **Veredicto:** COMPILABLE HOY.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-057` |
| operationKey | `op-2026-057-e57` |
| nombre | Sandbox Profesional |
| dominio | `sandbox.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+057@agntiapro.com` |

## 2. Bundle V1

- **Personas:** producto (`producto+057@`) y contenidos (`contenidos+057@`).
- **Membresías:** owner, admin y member; tercera cuenta de empresa.
- **Automatización:** `cron` semanal → progreso y licencias.
- **Conexiones:** `stripe` (api_key), `dataset-casos` (dataset), `llm-provider` (api_key).

## 3. Perfil comercial

- **Oferta:** sandbox descargable con casos reales anonimizados, herramientas y rúbrica.
- **ICP:** aprendices, bootcamps y empresas que forman sin datos reales.
- **Precios (hipótesis):** individual 39 €; equipo 290 €/año; licencia 1.900 €.
- **Tono:** práctico y seguro; sin usar datos personales reales.
- **Límites:** no prometer empleo; no incluir datos de clientes sin anonimizar.

## 4. Modelo de negocio

Entidades: `caso`, `entorno`, `alumno`, `evaluación`, `licencia`, `versión`.
Estados: borrador → validado → publicado → actualizado.
**Desvío:** el schema fijo no cubre caso ni licencia.

## 5. Operación

1. `sop-caso` (manual): objetivo, datos y dificultad.
2. `sop-entorno` (manual): herramientas, permisos y offline.
3. `sop-evaluación` (manual): rúbrica, feedback y cierre.

Automatización: aviso semanal de versión y licencia.

## 6. Conocimiento y agentes

- Docs: catálogo de casos, guía de instalación y rúbrica.
- Memorias: oferta, ICP, precios y límites.
- Skill: `brief-caso`.
- Agentes: agente de producto y agente de contenidos.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. La distribución offline se hace fuera del tenant.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | caso/licencia |
| SOPs | OK | — |
| Legal | OK | datos anonimizados |

## 9. Riesgos y decisión

1. **Anonimización:** un caso real mal anonimizado filtra datos; hay que revisar cada uno.
2. **Piratería:** un sandbox offline se copia; la licencia debe aceptar esa realidad.
3. **Actualización:** sin conexión, el contenido envejece; hay que versionar y avisar.

**Criterio de parada:** si un caso no pasa revisión de anonimización, no se publica.
**Decisión:** compilar ya; es un producto digital con obligaciones manejables.
