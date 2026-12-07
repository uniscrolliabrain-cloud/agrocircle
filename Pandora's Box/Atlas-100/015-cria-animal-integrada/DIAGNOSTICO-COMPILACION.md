# 015 · Cría animal integrada — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** integración responsable de animales en sistemas agroforestales; primero simulación, nunca piloto sin veterinario.
**Arquetipo:** agroganadero · **Mercado:** fincas diversificadas · **Veredicto:** COMPILABLE CON EXTENSIÓN (operación real bloqueada).

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-015` |
| operationKey | `op-2026-015-o15` |
| nombre | Cría Integrada |
| dominio | `animales.agntiapro.com` |
| zona | `ES-CN` |
| owner | `owner+015@agntiapro.com` |

## 2. Bundle V1

- **Personas:** dirección ganadera (`ganaderia+015@`) y veterinaria (`veterinaria+015@`).
- **Membresías:** owner, admin y member; tercera cuenta de bienestar animal.
- **Automatización:** `cron` semanal → plan sanitario y capacidad de carga.
- **Conexiones:** `dataset-especies` (dataset), `stripe` (api_key), `whatsapp` (api_key).

## 3. Perfil comercial

- **Oferta:** modelo de capacidad, plan veterinario y simulación de integración antes de comprar animales.
- **ICP:** fincas diversificadas que evalúan ganadería a pequeña escala.
- **Precios (hipótesis):** simulación 300 €; plan de integración 900 €; acompañamiento 150 €/mes.
- **Tono:** prudente y centrado en bienestar; sin romanticismo rural.
- **Límites:** no operar sin licencia ganadera y veterinario; no prometer rentabilidad.

## 4. Modelo de negocio

Entidades: `finca`, `especie`, `capacidad`, `plan-sanitario`, `lote`, `incidencia`.
Estados: simulado → autorizado → activo → cuarentena → baja.
Relaciones: finca 1-N especie; especie 1-N capacidad; capacidad 1-1 plan-sanitario; lote 1-N incidencia.
**Desvío:** el schema fijo no cubre animal, lote ni plan sanitario.

## 5. Operación

1. `sop-capacidad` (manual): superficie, agua, alimento y estiércol.
2. `sop-bienestar` (manual): espacio, sombra, manejo y enriquecimiento.
3. `sop-sanidad` (manual): calendario, cuarentena y registro veterinario.

Automatización: recordatorio semanal de plan sanitario y aviso de incidencia.

## 6. Conocimiento y agentes

- Docs: guía de capacidad, protocolo de bienestar y calendario sanitario.
- Memorias: oferta, ICP, precios y límites.
- Skill: `capacidad-carga`.
- Agentes: agente ganadero y agente veterinario.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. La simulación de capacidad es un documento; no se crea ningún animal ni explotación.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | animal/lote fuera |
| SOPs | OK | — |
| Canales | PARCIAL | — |
| Legal | BLOQUEO | licencia ganadera, sanidad y bienestar |

## 9. Riesgos y decisión

1. **Bienestar animal:** cualquier error es irreversible y puede ser delito; exige veterinario responsable.
2. **Sanidad:** cuarentena, vacunas y trazabilidad son obligatorias; sin ellas no hay venta legal.
3. **Coste oculto:** el animal enferma y come aunque no venda; la simulación debe incluir pérdida.

**Criterio de parada:** sin licencia, veterinario y plan de sacrificio/venta, no se compra el primer animal.
**Decisión:** compilar como simulador y servicio de planificación; la operación real queda fuera del tenant.
