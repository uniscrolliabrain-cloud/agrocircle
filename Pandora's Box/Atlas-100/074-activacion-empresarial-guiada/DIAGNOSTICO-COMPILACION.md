# 074 · Activación empresarial guiada — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** acompañar al cliente desde la compra de la plantilla hasta la primera operación real.
**Arquetipo:** servicio de implantación · **Mercado:** nuevos clientes · **Veredicto:** COMPILABLE HOY.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-074` |
| operationKey | `op-2026-074-v74` |
| nombre | Activación Guiada |
| dominio | `activacion.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+074@agntiapro.com` |

## 2. Bundle V1

- **Personas:** implantación (`implantacion+074@`) y soporte (`soporte+074@`).
- **Membresías:** owner, admin y member; tercera cuenta de cliente.
- **Automatización:** `cron` semanal → checklist, bloqueos y primer hito.
- **Conexiones:** `google-calendar` (oauth), `stripe` (api_key), `llm-provider` (api_key).

## 3. Perfil comercial

- **Oferta:** activación en 14 días con checklist, sesiones y primera operación verificada.
- **ICP:** compradores de plantilla y pymes que no saben por dónde empezar.
- **Precios (hipótesis):** activación 490 €; acompañamiento 190 €/mes; prisa 790 €.
- **Tono:** guía y paciencia; sin hacer por el cliente lo que debe aprender.
- **Límites:** no prometer facturación; no acceder a cuentas sin permiso.

## 4. Modelo de negocio

Entidades: `cliente`, `checklist`, `sesión`, `hito`, `bloqueo`, `entrega`.
Estados: comprado → kickoff → configurado → primera operación → cierre.
**Desvío:** el schema fijo no cubre checklist ni hito.

## 5. Operación

1. `sop-kickoff` (manual): alcance, accesos y expectativa.
2. `sop-configuración` (manual): tenant, perfil y SOPs.
3. `sop-primera-operación` (manual): prueba, evidencia y cierre.

Automatización: checklist semanal con bloqueos y siguiente paso.

## 6. Conocimiento y agentes

- Docs: manual de activación, checklist y preguntas frecuentes.
- Memorias: oferta, ICP, precios y límites.
- Skill: `checklist-activacion`.
- Agentes: agente de implantación y agente de soporte.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. El acceso al tenant del cliente es externo y con permiso.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | checklist/hito |
| SOPs | OK | — |
| Legal | OK | servicio profesional |

## 9. Riesgos y decisión

1. **Dependencia:** si el cliente no configura, el hito no llega; hay que delimitar responsabilidad.
2. **Accesos:** el consultor ve datos del cliente; el permiso debe ser temporal y auditado.
3. **Precio:** 14 días es una promesa; sin equipo, se incumple.

**Criterio de parada:** si el cliente no aporta accesos en 5 días, se reprograma.
**Decisión:** compilar ya con checklist y límite de alcance.
