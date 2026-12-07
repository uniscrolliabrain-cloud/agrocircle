# 069 · Tickets gamificados — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** convertir incidencias de soporte en misiones con progreso, recompensa y cierre.
**Arquetipo:** software de soporte · **Mercado:** equipos de soporte · **Veredicto:** COMPILABLE HOY.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-069` |
| operationKey | `op-2026-069-q69` |
| nombre | Tickets Gamificados |
| dominio | `tickets.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+069@agntiapro.com` |

## 2. Bundle V1

- **Personas:** producto (`producto+069@`) y soporte (`soporte+069@`).
- **Membresías:** owner, admin y member; tercera cuenta de cliente.
- **Automatización:** `cron` diario → tickets sin movimiento y recompensas.
- **Conexiones:** `stripe` (api_key), `dataset-tickets` (dataset), `whatsapp` (api_key).

## 3. Perfil comercial

- **Oferta:** bandeja de tickets con misiones, niveles y recompensas para el equipo; SLA visible.
- **ICP:** equipos de soporte pequeños y agencias.
- **Precios (hipótesis):** 5 agentes 49 €/mes; 20 agentes 149 €/mes; enterprise.
- **Tono:** motivador sin frivolizar el problema del cliente.
- **Límites:** no ocultar incidencias graves tras puntos; no gamificar seguridad.

## 4. Modelo de negocio

Entidades: `ticket`, `misión`, `agente`, `recompensa`, `sla`, `cliente`.
Estados: abierto → asignado → en curso → resuelto → cerrado.
**Desvío:** el schema fijo ya tiene `client`; faltan ticket y SLA.

## 5. Operación

1. `sop-ticket` (manual): prioridad, categoría y SLA.
2. `sop-misión` (manual): asignación, pista y cierre.
3. `sop-recompensa` (manual): criterio, entrega y registro.

Automatización: alerta diaria de ticket sin movimiento.

## 6. Conocimiento y agentes

- Docs: guía de prioridad, reglas y política de recompensas.
- Memorias: oferta, ICP, precios y límites.
- Skill: `clasificar-ticket`.
- Agentes: agente de soporte y agente de calidad.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. La integración con helpdesk es una conexión.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | PARCIAL | client sirve; ticket no |
| SOPs | OK | — |
| Legal | OK | software interno |

## 9. Riesgos y decisión

1. **Pervertir prioridades:** el equipo persigue puntos y deja lo grave; el SLA debe mandar.
2. **Clientes:** gamificar su problema puede parecer burla; la interfaz debe ser sobria.
3. **Datos:** los tickets contienen información sensible; el acceso debe limitarse.

**Criterio de parada:** si un ticket crítico se retrasa por una misión, se desactiva la gamificación.
**Decisión:** compilar ya con SLA por encima de puntos.
