# 006 · Huerta diversificada — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** hortalizas de temporada en policultivo, con rotación, cesta piloto y venta directa.
**Arquetipo:** agro productivo físico · **Mercado:** hogares y restauración · **Veredicto:** COMPILABLE CON EXTENSIÓN.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-006` |
| operationKey | `op-2026-006-f6` |
| nombre | Huerta Diversificada |
| dominio | `huerta.agntiapro.com` |
| zona | `ES-CN` |
| owner | `owner+006@agntiapro.com` |

## 2. Bundle V1 (2/3/1)

- **Personas:** dirección de cultivo (`cultivo+006@`) y logística de cesta (`cesta+006@`).
- **Membresías:** owner, admin y member; tercera cuenta de servicio para reparto.
- **Automatización:** `cron` semanal → composición de cesta según cosecha.
- **Conexiones:** `stripe` (api_key), `whatsapp` (api_key), `google-sheets` (oauth).

## 3. Perfil comercial

- **Oferta:** cesta de temporada con 6–9 variedades, calendario de rotación y precio cerrado por ciclo.
- **ICP:** hogares del área metropolitana y restaurantes de proximidad.
- **Precios (hipótesis):** cesta semanal 22 €; suscripción mensual 80 €; contrato a restaurante 260 €/mes.
- **Tono:** cercano y honesto sobre lo que hay cada semana.
- **Límites:** no prometer variedades fuera de temporada; no ocultar merma ni sustituir productos sin aviso.

## 4. Modelo de negocio

Entidades: `parcela`, `cultivo`, `rotación`, `cosecha`, `cesta`, `suscriptor`.
Estados: planificado → sembrado → cosechado → en cesta → entregado.
Relaciones: parcela 1-N cultivo; cultivo N-M rotación; cosecha 1-N cesta; suscriptor 1-N entrega.
**Desvío:** `suscriptor` y `cesta` no existen en el schema fijo; se modelan como `client` + pedidos.

## 5. Operación

1. `sop-plan-rotacion` (manual): variedades, siembra y ventana de cosecha.
2. `sop-cosecha` (manual): parte diario, merma y calidad.
3. `sop-cesta` (cron): composición, aviso al suscriptor, ruta y cobro.

Automatización: cierre semanal de cesta con stock real y aviso de excedente.

## 6. Conocimiento y agentes

- Docs: calendario de rotación, guía de conservación y protocolo de reparto.
- Memorias: oferta, ICP, precios y límites.
- Skill: `componer-cesta`.
- Agentes: agente de cultivo y agente de suscripción.

## 7. Simulación

`plan` 2/3/1 con tres conexiones. `apply` crea tenant y SOPs; `check` completo. El stock de cesta se lleva en documento + hoja, no en entidad, hasta ampliar schema.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | precio y límites claros |
| Ontología | HUECO | — |
| Business schema | HUECO | cesta y suscriptor fuera |
| SOPs | OK | — |
| Canales | PARCIAL | Stripe/WhatsApp por operador |
| Legal | RIESGO | sanidad alimentaria y etiquetado |

## 9. Riesgos y decisión

1. **Merma y excedente:** la cesta cerrada obliga a compensar lo que no sale; sin margen de sustitución se pierde dinero.
2. **Estacionalidad:** la suscripción promete continuidad que el campo no garantiza; hay que pactar pausas.
3. **Sanidad:** manipulación y transporte exigen prácticas y trazabilidad mínimas.

**Criterio de parada:** si dos ciclos seguidos dejan excedente >25 %, se reduce el tamaño de cesta.
**Decisión:** compilar para preventa y reparto; operar solo con cocina y logística verificadas.
