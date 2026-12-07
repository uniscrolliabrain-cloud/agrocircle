# 019 · Retirada de invasoras — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** servicio de eliminación y gestión de caña y eucalipto donde proceda, con seguimiento de rebrote.
**Arquetipo:** servicio ambiental físico · **Mercado:** administraciones y propietarios · **Veredicto:** COMPILABLE CON EXTENSIÓN.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-019` |
| operationKey | `op-2026-019-s19` |
| nombre | Retirada de Invasoras |
| dominio | `invasoras.agntiapro.com` |
| zona | `ES-CN` |
| owner | `owner+019@agntiapro.com` |

## 2. Bundle V1

- **Personas:** dirección de obra (`obra+019@`) y jefatura de campo (`campo+019@`).
- **Membresías:** owner, admin y member; tercera cuenta de prevención.
- **Automatización:** `cron` semanal → parte de tajo y rebrote.
- **Conexiones:** `google-maps` (api_key), `whatsapp` (api_key), `stripe` (api_key).

## 3. Perfil comercial

- **Oferta:** propuesta de intervención por tramo, retirada y seguimiento de rebrote con destino de biomasa.
- **ICP:** municipios, cabildos y propietarios con obligación de control.
- **Precios (hipótesis):** diagnóstico 400 €; tramo piloto 2.500 €; seguimiento 120 €/mes.
- **Tono:** operativo y administrativo; sin improvisar permisos.
- **Límites:** no intervenir sin autorización del titular; no transportar biomasa sin destino autorizado.

## 4. Modelo de negocio

Entidades: `tramo`, `especie-invasora`, `cuadrilla`, `parte`, `rebrote`, `gestor-biomasa`.
Estados: diagnosticado → autorizado → ejecutado → seguimiento → cerrado.
**Desvío:** el schema fijo no cubre tramo ni parte de trabajo.

## 5. Operación

1. `sop-tramo` (manual): titularidad, especie, acceso y permiso.
2. `sop-retirada` (manual): método, seguridad, parte y biomasa.
3. `sop-rebrote` (manual): muestreo, foto y decisión.

Automatización: parte semanal con avance, incidencias y rebrote detectado.

## 6. Conocimiento y agentes

- Docs: protocolo de especie, plan de seguridad y guía de biomasa.
- Memorias: oferta, ICP, precios y límites.
- Skill: `parte-tramo`.
- Agentes: agente de obra y agente de seguimiento.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. La ejecución física requiere permisos y seguro, fuera del bundle.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | tramo/parte fuera |
| SOPs | OK | — |
| Legal | BLOQUEO | permiso, residuos y seguridad |

## 9. Riesgos y decisión

1. **Permiso del titular:** entrar sin autorización es allanamiento; el contrato debe incluir acceso.
2. **Biomasa:** restos de invasora no son residuo común; su traslado puede propagar la especie.
3. **Seguridad:** motosierra y pendiente exigen prevención y seguro.

**Criterio de parada:** sin permiso escrito, seguro y gestor de biomasa, no se moviliza cuadrilla.
**Decisión:** compilar para propuestas y seguimiento; la ejecución se subcontrata con empresa autorizada.
