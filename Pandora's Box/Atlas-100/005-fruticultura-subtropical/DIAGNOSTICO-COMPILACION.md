# 005 · Fruticultura subtropical — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** producción diversificada de fruta subtropical con plan de cosecha y canal piloto.
**Arquetipo:** agro productivo físico · **Mercado:** comercios y consumidores · **Veredicto:** COMPILABLE CON EXTENSIÓN.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-005` |
| operationKey | `op-2026-005-e5` |
| nombre | Subtropical |
| dominio | `subtropical.agntiapro.com` |
| zona | `ES-CN` |
| owner | `owner+005@agntiapro.com` |

## 2. Bundle V1

- **Personas:** dirección de producción (`produccion+005@`) y responsable de canal (`canal+005@`).
- **Membresías:** owner, admin y member (canal).
- **Automatización:** `cron` semanal → previsión de maduración y pedidos.
- **Conexiones:** `stripe` (api_key), `whatsapp` (api_key), `dataset-precios` (dataset).

## 3. Perfil comercial

- **Oferta:** fruta de temporada clasificada, con plan de cosecha y entrega local.
- **ICP:** comercios de proximidad, restauración y consumidores por caja.
- **Precios (hipótesis):** caja 18 €; suscripción 45 €/mes; contrato a comercio 120 €/semana.
- **Tono:** fresco y local; sin prometer disponibilidad fuera de temporada.
- **Límites:** no vender fuera de canal autorizado; no ocultar merma ni calibre.

## 4. Modelo de negocio

Entidades: `variedad`, `parcela`, `cosecha`, `lote`, `pedido`, `entrega`.
Estados: floración → cuajado → maduración → cosechado → entregado.
Relaciones: variedad 1-N parcela; parcela 1-N cosecha; cosecha 1-N lote; lote 1-N pedido.
**Desvío:** el schema fijo no modela lote, calibre ni cadena de frío.

## 5. Operación

1. `sop-plan-cosecha` (manual): variedad, ventana, volumen y canal.
2. `sop-clasificacion` (manual): calibre, calidad, merma y lote.
3. `sop-entrega` (manual): ruta, frío, albarán y cobro.

Automatización: previsión semanal de maduración y aviso de exceso de stock.

## 6. Conocimiento y agentes

- Docs: calendario varietal, guía de calidad y protocolo de frío.
- Memorias: oferta, ICP, precios y límites.
- Skill: `plan-de-cosecha`.
- Agentes: agente de producción y agente de canal.

## 7. Simulación

`plan` 2/3/1 con tres conexiones. `apply` crea tenant y SOPs; `check` completo. La logística y el frío se documentan como SOP, no como entidad, hasta ampliar schema.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | lote y cadena de frío |
| SOPs | OK | — |
| Canales | PARCIAL | WhatsApp y Stripe por operador |
| Legal | RIESGO | sanidad alimentaria y etiquetado |

## 9. Riesgos y decisión

1. **Perecedero:** la fruta no vendida se pierde; el plan debe incluir merma y precio de liquidación.
2. **Frío y logística:** sin cadena de frío, el canal de comercio no es viable.
3. **Etiquetado:** origen, calibre y lote son obligatorios; un error expone a retirada.

**Criterio de parada:** si la merma supera el 20 % en dos ciclos, se replantea el canal.
**Decisión:** compilar para planificación y preventa; operar solo con frío verificado.
