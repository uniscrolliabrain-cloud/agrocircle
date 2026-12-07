# 016 · Cestas agroforestales — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** distribución de cosechas diversificadas a hogares con suscripción y preventa sin cobro.
**Arquetipo:** agro-logística · **Mercado:** consumidores locales · **Veredicto:** COMPILABLE CON EXTENSIÓN.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-016` |
| operationKey | `op-2026-016-p16` |
| nombre | Cestas Agroforestales |
| dominio | `cestas.agntiapro.com` |
| zona | `ES-CN` |
| owner | `owner+016@agntiapro.com` |

## 2. Bundle V1

- **Personas:** dirección de operaciones (`operaciones+016@`) y logística de ruta (`ruta+016@`).
- **Membresías:** owner, admin y member; tercera cuenta de reparto.
- **Automatización:** `cron` semanal → preventa, ruta y merma.
- **Conexiones:** `stripe` (api_key), `whatsapp` (api_key), `google-maps` (api_key).

## 3. Perfil comercial

- **Oferta:** cesta de cosecha local con contenido variable, ventana de entrega y trazabilidad de origen.
- **ICP:** hogares del área metropolitana y comercios de barrio.
- **Precios (hipótesis):** cesta 24 €; suscripción 85 €/mes; caja comercio 150 €/semana.
- **Tono:** local y transparente sobre sustitución de productos.
- **Límites:** no cobrar sin stock confirmado; no prometer producto fuera de calendario.

## 4. Modelo de negocio

Entidades: `productor`, `cosecha`, `cesta`, `suscriptor`, `ruta`, `merma`.
Estados: preventa → confirmada → preparada → entregada.
**Desvío:** el schema fijo no cubre cesta ni ruta; se modela con `client` + pedido y hoja de reparto.

## 5. Operación

1. `sop-preventa` (manual): oferta semanal, stock y cierre.
2. `sop-ruta` (manual): agrupación, orden y ventana.
3. `sop-merma` (manual): sobrante, descuento y registro.

Automatización: cierre semanal con ocupación de ruta y aviso de merma.

## 6. Conocimiento y agentes

- Docs: calendario de cosecha, guía de conservación y protocolo de ruta.
- Memorias: oferta, ICP, precios y límites.
- Skill: `cerrar-preventa`.
- Agentes: agente de cesta y agente de ruta.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. La logística se documenta; no hay entidad de ruta.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | cesta/ruta fuera |
| SOPs | OK | — |
| Legal | RIESGO | sanidad y reparto |

## 9. Riesgos y decisión

1. **Sustitución:** el cliente paga por una promesa y recibe otra; hay que avisar antes del cobro.
2. **Ruta:** pocas cestas por km hacen inviable el margen; la preventa debe agrupar.
3. **Merma:** el sobrante sin canal se destruye; el descuento de última hora canibaliza precio.

**Criterio de parada:** si la ruta no alcanza 15 cestas por salida, se cambia a punto de recogida.
**Decisión:** compilar para preventa y reparto; operar solo con productores confirmados.
