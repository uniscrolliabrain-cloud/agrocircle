# 076 · Red de operadores humanos — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** red de especialistas humanos que ejecutan lo que el agente no debe hacer solo.
**Arquetipo:** marketplace de servicios · **Mercado:** profesionales y pymes · **Veredicto:** COMPILABLE CON EXTENSIÓN.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-076` |
| operationKey | `op-2026-076-x76` |
| nombre | Red de Operadores |
| dominio | `operadores.agntiapro.com` |
| zona | `ES` |
| owner | `owner+076@agntiapro.com` |

## 2. Bundle V1

- **Personas:** operaciones (`operaciones+076@`) y cumplimiento (`cumplimiento+076@`).
- **Membresías:** owner, admin y member; tercera cuenta de operador.
- **Automatización:** `cron` semanal → asignaciones, SLA y pagos.
- **Conexiones:** `stripe` (api_key), `google-calendar` (oauth), `whatsapp` (api_key).

## 3. Perfil comercial

- **Oferta:** acceso a especialistas verificados por tarea, con alcance, plazo y pago contra entrega.
- **ICP:** pymes que necesitan una tarea puntual y operadores que buscan encargos.
- **Precios (hipótesis):** comisión 18 %; tarea media 250 €; suscripción 120 €/mes.
- **Tono:** profesional y claro; sin prometer disponibilidad inmediata.
- **Límites:** no intermediar trabajo no declarado; verificar identidad y seguro.

## 4. Modelo de negocio

Entidades: `operador`, `tarea`, `asignación`, `entrega`, `pago`, `incidencia`.
Estados: publicada → asignada → en curso → entregada → pagada.
**Desvío:** el schema fijo no cubre operador ni asignación.

## 5. Operación

1. `sop-alta` (manual): identidad, especialidad y seguro.
2. `sop-asignación` (manual): tarea, plazo y conflicto.
3. `sop-pago` (manual): entrega, aceptación y factura.

Automatización: aviso semanal de tarea vencida y pago pendiente.

## 6. Conocimiento y agentes

- Docs: guía de operador, código de conducta y checklist legal.
- Memorias: oferta, ICP, precios y límites.
- Skill: `brief-tarea`.
- Agentes: agente de operaciones y agente de cumplimiento.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. La relación con el operador y el pago son externos.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | operador/asignación |
| SOPs | OK | — |
| Legal | BLOQUEO | laboral, seguro y fiscal |

## 9. Riesgos y decisión

1. **Laboral:** una red con exclusividad y horario esplantilla encubierta.
2. **Seguro:** un operador sin cobertura deja a la plataforma expuesta.
3. **Calidad:** una mala entrega daña la marca; la verificación debe ser continua.

**Criterio de parada:** sin identidad, seguro y contrato marco, no se asigna.
**Decisión:** compilar para el directorio; operar tras validación legal.
