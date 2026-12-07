# 090 · Fanzine digital metamórfico — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md` y dossier Westpain. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** medio cultural interactivo que conecta humor, arte, juegos y proyectos, con edición y escena.
**Arquetipo:** medio editorial · **Mercado:** audiencias culturales · **Veredicto:** COMPILABLE HOY.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-090` |
| operationKey | `op-2026-090-l90` |
| nombre | Fanzine Metamórfico |
| dominio | `fanzine.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+090@agntiapro.com` |

## 2. Bundle V1

- **Personas:** dirección editorial (`editorial+090@`) y producción (`produccion+090@`).
- **Membresías:** owner, admin y member; tercera cuenta de colaborador.
- **Automatización:** `cron` mensual → edición, derechos y publicación.
- **Conexiones:** `stripe` (api_key), `llm-provider` (api_key), `dataset-colaboradores` (dataset).

## 3. Perfil comercial

- **Oferta:** edición digital con escena interactiva, pieza documental y colaboraciones; suscripción.
- **ICP:** audiencias culturales, educativas y marcas con afinidad.
- **Precios (hipótesis):** número 5 €; suscripción 4 €/mes; patrocinio 300 €.
- **Tono:** irreverente y cuidado; sin confundir sátira con información.
- **Límites:** no publicar sin derechos; no usar marcas ajenas; marcar publicidad.

## 4. Modelo de negocio

Entidades: `edición`, `pieza`, `colaborador`, `derecho`, `suscripción`, `patrocinio`.
Estados: idea → edición → revisión → publicado → archivado.
**Desvío:** el schema fijo no cubre edición ni pieza.

## 5. Operación

1. `sop-edición` (manual): tema, piezas y tono.
2. `sop-derechos` (manual): autor, licencia y crédito.
3. `sop-publicación` (manual): revisión, maquetación y difusión.

Automatización: recordatorio mensual de cierre y derechos pendientes.

## 6. Conocimiento y agentes

- Docs: línea editorial, guía de derechos y manual de estilo.
- Memorias: oferta, ICP, precios y límites.
- Skill: `brief-pieza`.
- Agentes: agente editorial y agente de producción.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. La maquetación y difusión son externas.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | edición/pieza |
| SOPs | OK | — |
| Legal | RIESGO | derechos, marcas y publicidad |

## 9. Riesgos y decisión

1. **Derechos:** un fanzine vive de colaboraciones; sin cesión, no se publica.
2. **Sátira:** el humor puede difamar; revisión legal antes de publicar.
3. **Ingresos:** la suscripción cultural es frágil; el patrocinio debe ser transparente.

**Criterio de parada:** si una pieza no tiene derechos, se retira del número.
**Decisión:** compilar ya con revisión y créditos.
