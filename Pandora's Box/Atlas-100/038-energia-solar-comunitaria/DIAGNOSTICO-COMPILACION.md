# 038 · Energía solar comunitaria — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** instalaciones solares compartidas para comunidades, con reparto de producción y mantenimiento.
**Arquetipo:** energía distribuida · **Mercado:** comunidades · **Veredicto:** COMPILABLE CON EXTENSIÓN.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-038` |
| operationKey | `op-2026-038-l38` |
| nombre | Solar Comunitaria |
| dominio | `solar.agntiapro.com` |
| zona | `ES` |
| owner | `owner+038@agntiapro.com` |

## 2. Bundle V1

- **Personas:** dirección técnica (`tecnica+038@`) y gestión de comunidad (`comunidad+038@`).
- **Membresías:** owner, admin y member; tercera cuenta de mantenimiento.
- **Automatización:** `cron` mensual → producción, reparto y factura.
- **Conexiones:** `dataset-solar` (dataset), `stripe` (api_key), `google-maps` (api_key).

## 3. Perfil comercial

- **Oferta:** estudio de cubierta, instalación de autoconsumo compartido y reparto de ahorro.
- **ICP:** comunidades de vecinos, cooperativas y edificios municipales.
- **Precios (hipótesis):** estudio 900 €; instalación 18.000 €; mantenimiento 150 €/mes.
- **Tono:** técnico y legal; sin prometer ahorro sin simulación.
- **Límites:** no instalar sin acuerdo de comunidad; no verter sin legalizar.

## 4. Modelo de negocio

Entidades: `cubierta`, `instalación`, `socio`, `producción`, `reparto`, `contrato`.
Estados: estudio → acuerdo → legalización → instalación → explotación.
**Desvío:** el schema fijo no cubre instalación ni reparto.

## 5. Operación

1. `sop-estudio` (manual): cubierta, sombras y consumo.
2. `sop-legalizacion` (manual): permisos, boletín y vertido.
3. `sop-reparto` (manual): lectura, coeficiente y factura.

Automatización: informe mensual de producción y reparto.

## 6. Conocimiento y agentes

- Docs: guía de autoconsumo, modelo de acuerdo y protocolo de reparto.
- Memorias: oferta, ICP, precios y límites.
- Skill: `simulacion-solar`.
- Agentes: agente técnico y agente de comunidad.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. La legalización y la instalación física quedan fuera.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | instalación/reparto |
| SOPs | OK | — |
| Legal | RIESGO | autoconsumo, boletín y acuerdo |

## 9. Riesgos y decisión

1. **Acuerdo:** sin mayoría de comunidad, la instalación no se aprueba.
2. **Legalización:** verter sin contrato puede sancionarse.
3. **Reparto:** un coeficiente mal calculado genera conflicto permanente.

**Criterio de parada:** sin acuerdo, boletín y contrato de vertido, no se instala.
**Decisión:** compilar para estudio y reparto; la instalación la ejecuta instalador autorizado.
