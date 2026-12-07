# 034 · Materiales constructivos circulares — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** materiales de construcción a partir de residuos, con probetas, ensayos y certificación.
**Arquetipo:** construcción circular · **Mercado:** constructores · **Veredicto:** COMPILABLE CON EXTENSIÓN.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-034` |
| operationKey | `op-2026-034-h34` |
| nombre | Materiales Circulares |
| dominio | `materiales.agntiapro.com` |
| zona | `ES` |
| owner | `owner+034@agntiapro.com` |

## 2. Bundle V1

- **Personas:** dirección técnica (`tecnica+034@`) y laboratorio (`laboratorio+034@`).
- **Membresías:** owner, admin y member; tercera cuenta de obra.
- **Automatización:** `cron` mensual → probetas, ensayos y caducidad de ficha.
- **Conexiones:** `dataset-residuos` (dataset), `stripe` (api_key), `google-sheets` (oauth).

## 3. Perfil comercial

- **Oferta:** probeta o panel con dosificación, ensayo y ficha de uso; acompañamiento en obra piloto.
- **ICP:** constructores, rehabilitación y estudios de arquitectura.
- **Precios (hipótesis):** probeta 180 €; panel 35 €/m²; piloto 3.500 €.
- **Tono:** técnico y normativo; sin vender como estructural sin ensayo.
- **Límites:** no sustituir dirección facultativa; no declarar prestaciones sin laboratorio acreditado.

## 4. Modelo de negocio

Entidades: `residuo`, `mezcla`, `probeta`, `ensayo`, `ficha`, `obra-piloto`.
Estados: formulación → probeta → ensayo → ficha → piloto.
**Desvío:** el schema fijo no cubre probeta ni ensayo.

## 5. Operación

1. `sop-formulacion` (manual): residuo, dosificación y agua.
2. `sop-probeta` (manual): moldeo, curado y trazabilidad.
3. `sop-ensayo` (manual): resistencia, durabilidad y ficha.

Automatización: aviso mensual de probeta sin ensayo y ficha caducada.

## 6. Conocimiento y agentes

- Docs: dosificaciones, normas de ensayo y guía de uso.
- Memorias: oferta, ICP, precios y límites.
- Skill: `ficha-probeta`.
- Agentes: agente técnico y agente de laboratorio.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. El laboratorio acreditado y la obra quedan fuera.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | probeta/ensayo |
| SOPs | OK | — |
| Legal | BLOQUEO | marcado CE y normativa de obra |

## 9. Riesgos y decisión

1. **Seguridad estructural:** un material no certificado puede provocar un colapso; nunca se vende como estructural sin ensayo.
2. **Normativa:** el CTE y el marcado CE no se sustituyen con una probeta interna.
3. **Escalado:** una probeta no garantiza el comportamiento de una producción industrial.

**Criterio de parada:** sin laboratorio acreditado y ficha conforme, no se entra en obra.
**Decisión:** compilar para formulación y trazabilidad; el material solo se vende tras certificación.
