# 013 · Compostaje rural — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** transformación de restos vegetales en enmiendas con balance de masa y lote piloto.
**Arquetipo:** circular físico · **Mercado:** fincas y comunidades · **Veredicto:** COMPILABLE CON EXTENSIÓN.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-013` |
| operationKey | `op-2026-013-m13` |
| nombre | Compostaje Rural |
| dominio | `compost.agntiapro.com` |
| zona | `ES-CN` |
| owner | `owner+013@agntiapro.com` |

## 2. Bundle V1

- **Personas:** dirección de planta (`planta+013@`) y operador de campo (`campo+013@`).
- **Membresías:** owner, admin y member; tercera cuenta de trazabilidad.
- **Automatización:** `cron` semanal → temperatura, volteo y merma.
- **Conexiones:** `dataset-residuos` (dataset), `stripe` (api_key), `whatsapp` (api_key).

## 3. Perfil comercial

- **Oferta:** compost vegetal trazado, con análisis y recomendación de dosis.
- **ICP:** fincas, comunidades y gestores de restos vegetales.
- **Precios (hipótesis):** 40 €/t; servicio de retirada 120 €/mes; análisis 90 €.
- **Tono:** técnico y sin promesas de fertilidad.
- **Límites:** no aceptar residuos no autorizados; no vender sin análisis de madurez.

## 4. Modelo de negocio

Entidades: `residuo`, `pila`, `lote`, `análisis`, `venta`, `transportista`.
Estados: recepción → fermentación → maduración → analizado → vendido.
Relaciones: residuo 1-N pila; pila 1-N lote; lote 1-1 análisis; lote 1-N venta.
**Desvío:** el schema fijo no cubre residuo, pila ni análisis.

## 5. Operación

1. `sop-recepcion` (manual): origen, cantidad, humedad y rechazo.
2. `sop-volteo` (manual): temperatura, oxígeno, olor y volteo.
3. `sop-venta` (manual): madurez, análisis, dosis y entrega.

Automatización: registro semanal de temperatura y alerta de anaerobiosis.

## 6. Conocimiento y agentes

- Docs: manual de compostaje, tabla de residuos y protocolo de análisis.
- Memorias: oferta, ICP, precios y límites.
- Skill: `balance-masa`.
- Agentes: agente de planta y agente de trazabilidad.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. El inventario de residuos y lotes se lleva en plantilla; no hay entidad.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | residuo/lote fuera |
| SOPs | OK | — |
| Canales | PARCIAL | — |
| Legal | RIESGO | licencia ambiental, olores y metales |

## 9. Riesgos y decisión

1. **Licencia:** una planta de compostaje necesita autorización y control de olores; sin ella es actividad clandestina.
2. **Calidad:** compost inmaduro daña el cultivo; el análisis es condición de venta, no adorno.
3. **Entrada contaminada:** plásticos o restos tratados arruinan el lote y obligan a rechazar el origen.

**Criterio de parada:** si el análisis de madurez o metales no es conforme, el lote no se vende.
**Decisión:** compilar para trazabilidad y preventa; operar solo con autorización y análisis.
