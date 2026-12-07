# 001 · Bosques productivos — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`; no se ha ejecutado provisión.

**Idea:** bosque multiestrato subtropical con planificación, balance hídrico y escenarios de producción.
**Arquetipo:** agro productivo físico · **Mercado:** propietarios de fincas · **Veredicto:** COMPILABLE CON EXTENSIÓN.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-001` |
| operationKey | `op-2026-001-a1` |
| nombre | Bosques Productivos |
| dominio | `bosques.agntiapro.com` (propuesto, disponibilidad pendiente) |
| zona | `ES-CN` |
| owner | `owner+001@agntiapro.com` (placeholder) |

## 2. Bundle V1 (2 personas / 3 membresías / 1 automatización)

- **Personas:** dirección agronómica (`direccion+001@`) y operaciones de campo (`campo+001@`).
- **Membresías:** owner (fundador), admin (dirección) y member (campo); la tercera cuenta es la de servicio `auditor` porque el contrato exige 3 membresías con solo 2 personas. Desvío estructural del V1.
- **Automatización:** `cron` semanal → parte de campaña.
- **Conexiones:** `google-calendar` (oauth), `stripe` (api_key), `whatsapp` (api_key). Solo referencias.

## 3. Perfil comercial

- **Oferta:** diseño y operación de bosque comestible; piloto de parcela con inventario de agua, suelo y especies, balance hídrico y escenarios de cosecha.
- **ICP:** propietarios de fincas degradadas en Tenerife, La Palma o El Hierro.
- **Precios (hipótesis):** diagnóstico 480 €; piloto de parcela 2.400 €; gestión 180 €/mes + porcentaje de cosecha.
- **Tono:** técnico, prudente, sin promesas de rentabilidad.
- **Límites:** no intervenir sin permisos; no afirmar financiación ni terreno disponible; no sustituir asesoría agronómica presencial.

## 4. Modelo de negocio

Entidades: `finca`, `parcela`, `especie`, `campaña`, `cosecha`, `contrato`.
Estados: propuesta → piloto → activo → pausado.
Relaciones: finca 1-N parcela; parcela N-M especie; campaña 1-N cosecha; contrato 1-N campaña.
**Desvío:** el business schema fijo (`lead/client/invoice/call`) no representa parcela ni cosecha; haría falta sobrescribirlo por API.

## 5. Operación

1. `sop-alta-finca` (manual): cartografía, derechos de agua, análisis de suelo y permisos.
2. `sop-plan-parcela` (manual): estratos, balance hídrico, escenarios y coste.
3. `sop-campana` (cron): calendario, partes de campo, cosecha y factura.

Automatización: parte semanal con alertas de riego, desviación de coste y siguiente tarea.

## 6. Conocimiento y agentes

- Docs: tres fichas de parcela, guía de especies y protocolo de seguridad en campo.
- Memorias: `agencia-oferta`, `agencia-icp`, `agencia-precios`, `agencia-limites`.
- Skill: `generar-plan-parcela`.
- Agentes: planificador agronómico y operador de campo, cada uno con sus SOPs.

## 7. Simulación

`plan` → 1 tenant, 2 personas, 3 membresías, 1 automatización y 3 conexiones. `apply` → `tenant` → `actors` → `complete`. `check` → completo salvo business schema. Si falta un email verificado, el paso `actors` queda `incomplete` y es reanudable.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad y acceso | OK | slug, owner y zona válidos |
| Perfil comercial | OK | datos suficientes en las fichas |
| Ontología | HUECO | el runtime solo carga `clientes/default/ontology.json` |
| Business schema | HUECO | faltan parcela, especie y cosecha |
| SOPs | OK | tres SOPs caben en el contrato |
| Canales | PARCIAL | Stripe y WhatsApp requieren operador |
| Legal | RIESGO | agua, suelo y permisos de intervención |

## 9. Riesgos y decisión

1. **Permisos y agua:** sin título y concesión, el piloto no puede ejecutarse; el tenant sí puede crearse.
2. **Estacionalidad:** el flujo de caja depende de cosecha; el bundle no modela inventario vivo.
3. **Expectativa:** vender «bosque productivo» sin datos locales puede leerse como promesa de rentabilidad.

**Criterio de parada:** si no hay una parcela autorizada y un responsable agronómico con seguro, no se pasa de simulación.
**Decisión:** compilar el tenant y operar solo la capa digital (plan, escenarios y seguimiento) hasta cerrar permisos.
