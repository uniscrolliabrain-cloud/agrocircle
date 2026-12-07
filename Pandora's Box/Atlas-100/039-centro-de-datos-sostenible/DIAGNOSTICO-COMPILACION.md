# 039 · Centro de datos sostenible — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** nodo de cómputo pequeño alimentado con renovables y refrigeración eficiente.
**Arquetipo:** infraestructura digital · **Mercado:** operadores digitales · **Veredicto:** COMPILABLE CON EXTENSIÓN.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-039` |
| operationKey | `op-2026-039-m39` |
| nombre | Centro de Datos Sostenible |
| dominio | `datacenter.agntiapro.com` |
| zona | `ES-CN` |
| owner | `owner+039@agntiapro.com` |

## 2. Bundle V1

- **Personas:** dirección de infraestructura (`infraestructura+039@`) y operaciones (`operaciones+039@`).
- **Membresías:** owner, admin y member; tercera cuenta de cliente.
- **Automatización:** `cron` diario → consumo, temperatura y disponibilidad.
- **Conexiones:** `dataset-energia` (dataset), `stripe` (api_key), `monitoring` (api_key).

## 3. Perfil comercial

- **Oferta:** capacidad de cómputo con energía renovable, SLA y precio por kWh/rack.
- **ICP:** operadores digitales y empresas con requisitos de sostenibilidad.
- **Precios (hipótesis):** rack 450 €/mes; kWh 0,18 €; instalación 2.500 €.
- **Tono:** técnico y medido; sin prometer disponibilidad sin redundancia.
- **Límites:** no alojar datos sin contrato y encargado de tratamiento; no vender «verde» sin certificado.

## 4. Modelo de negocio

Entidades: `nodo`, `rack`, `cliente`, `consumo`, `sla`, `incidencia`.
Estados: diseño → permisos → construcción → operación → mantenimiento.
**Desvío:** el schema fijo no cubre rack ni SLA.

## 5. Operación

1. `sop-capacidad` (manual): energía, refrigeración y redundancia.
2. `sop-cliente` (manual): alta, contrato y acceso.
3. `sop-incidencia` (manual): detección, escalado y postmortem.

Automatización: alerta diaria de consumo, temperatura y disponibilidad.

## 6. Conocimiento y agentes

- Docs: arquitectura, política de energía y runbook de incidentes.
- Memorias: oferta, ICP, precios y límites.
- Skill: `capacidad-nodo`.
- Agentes: agente de infraestructura y agente de cliente.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. La nave, la energía y la certificación quedan fuera.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | rack/SLA |
| SOPs | OK | — |
| Legal | RIESGO | protección de datos y energía |

## 9. Riesgos y decisión

1. **Capital:** un nodo exige inversión y clientes antes de operar; el bundle no financia.
2. **Datos:** alojar datos personales exige contrato de encargado y seguridad; un fallo es grave.
3. **Energía:** sin generación propia o PPA, el precio es el de la red.

**Criterio de parada:** sin cliente ancla y contrato de energía, no se construye.
**Decisión:** compilar para diseño y preventa; construir solo con demanda firmada.
