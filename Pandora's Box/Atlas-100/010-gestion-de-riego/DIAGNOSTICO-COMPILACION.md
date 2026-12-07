# 010 · Gestión de riego — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** optimización de agua en fincas con sensores, caudal, alertas y mantenimiento.
**Arquetipo:** servicio agro-técnico · **Mercado:** agricultores · **Veredicto:** COMPILABLE CON EXTENSIÓN.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-010` |
| operationKey | `op-2026-010-j10` |
| nombre | Gestión de Riego |
| dominio | `riego.agntiapro.com` |
| zona | `ES-CN` |
| owner | `owner+010@agntiapro.com` |

## 2. Bundle V1

- **Personas:** ingeniería de riego (`ingenieria+010@`) y técnico de campo (`campo+010@`).
- **Membresías:** owner, admin y member; tercera cuenta de monitorización.
- **Automatización:** `cron` diario → alerta de consumo y fuga.
- **Conexiones:** `dataset-sensores` (dataset), `google-maps` (api_key), `stripe` (api_key).

## 3. Perfil comercial

- **Oferta:** auditoría de consumo, instalación de sensores y panel de alertas con mantenimiento.
- **ICP:** agricultores con riego localizado y factura de agua relevante.
- **Precios (hipótesis):** auditoría 290 €; instalación piloto 1.200 €; mantenimiento 75 €/mes.
- **Tono:** técnico y orientado a ahorro medido.
- **Límites:** no garantizar ahorro sin medición previa; no manipular la red sin permiso.

## 4. Modelo de negocio

Entidades: `finca`, `sector-riego`, `sensor`, `lectura`, `alerta`, `contrato`.
Estados: auditado → instalado → monitorizado → mantenimiento.
Relaciones: finca 1-N sector; sector 1-N sensor; sensor 1-N lectura; lectura 1-N alerta.
**Desvío:** el schema fijo no cubre sensor ni lectura; sin entidad, las alertas viven en documento.

## 5. Operación

1. `sop-auditoria` (manual): caudal, presión, suelo y horario.
2. `sop-instalacion` (manual): sensores, calibración y permiso de acceso.
3. `sop-alerta` (cron): umbral, aviso y parte de incidencia.

Automatización: alerta diaria por consumo anómalo o sensor sin señal.

## 6. Conocimiento y agentes

- Docs: manual de sensores, protocolo de calibración y guía de ahorro.
- Memorias: oferta, ICP, precios y límites.
- Skill: `diagnostico-riego`.
- Agentes: agente de ingeniería y agente de incidencias.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. La telemetría requiere integración externa; el bundle solo referencia el dataset.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | sensor/lectura fuera |
| SOPs | OK | — |
| Canales | PARCIAL | telemetría no incluida |
| Legal | RIESGO | concesión de agua y acceso a finca |

## 9. Riesgos y decisión

1. **Datos de sensores:** sin calibración, la alerta es ruido y el cliente pierde confianza.
2. **Responsabilidad:** un fallo de riego puede secar un cultivo; el contrato debe delimitar quién actúa.
3. **Concesión:** el agua es un derecho limitado; la auditoría no puede ignorar la legalidad del pozo o la red.

**Criterio de parada:** si el sensor no se calibra contra un contador real, no se emite recomendación de ahorro.
**Decisión:** compilar para auditoría y mantenimiento; no operar válvulas sin autorización escrita.
