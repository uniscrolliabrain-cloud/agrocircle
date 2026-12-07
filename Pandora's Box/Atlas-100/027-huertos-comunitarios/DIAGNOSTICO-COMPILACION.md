# 027 · Huertos comunitarios — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** diseño y gestión de huertos comunitarios con parcelas, normas y acompañamiento.
**Arquetipo:** servicio comunitario · **Mercado:** asociaciones vecinales · **Veredicto:** COMPILABLE CON EXTENSIÓN.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-027` |
| operationKey | `op-2026-027-a27` |
| nombre | Huertos Comunitarios |
| dominio | `huertos.agntiapro.com` |
| zona | `ES` |
| owner | `owner+027@agntiapro.com` |

## 2. Bundle V1

- **Personas:** coordinación de huerto (`coordinacion+027@`) y dinamización (`dinamizacion+027@`).
- **Membresías:** owner, admin y member; tercera cuenta de asociación.
- **Automatización:** `cron` semanal → tareas, riego y avisos.
- **Conexiones:** `google-calendar` (oauth), `whatsapp` (api_key), `stripe` (api_key).

## 3. Perfil comercial

- **Oferta:** diseño del huerto, reglamento de uso y acompañamiento de la asociación.
- **ICP:** asociaciones vecinales, colegios y ayuntamientos.
- **Precios (hipótesis):** diseño 800 €; acompañamiento 180 €/mes; formación 250 €.
- **Tono:** comunitario y claro; sin prometer subvención.
- **Límites:** no gestionar suelo ajeno sin cesión; no excluir a vecinos por cuota.

## 4. Modelo de negocio

Entidades: `espacio`, `parcela`, `socio`, `tarea`, `cosecha`, `norma`.
Estados: solicitado → asignado → cultivando → renovado/baja.
**Desvío:** el schema fijo no cubre parcela ni socio; se modela con `client` y documentos.

## 5. Operación

1. `sop-espacio` (manual): suelo, agua, acceso y cesión.
2. `sop-asignacion` (manual): parcela, socio y normas.
3. `sop-tareas` (cron): calendario, riego y avisos.

Automatización: recordatorio semanal de tareas y riego por turno.

## 6. Conocimiento y agentes

- Docs: reglamento, calendario de cultivo y guía de convivencia.
- Memorias: oferta, ICP, precios y límites.
- Skill: `calendario-huerto`.
- Agentes: coordinador y dinamizador.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. La cesión del suelo y el seguro de la asociación quedan fuera.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | parcela/socio |
| SOPs | OK | — |
| Legal | RIESGO | cesión, seguro y agua |

## 9. Riesgos y decisión

1. **Titularidad:** el huerto en suelo municipal exige cesión o convenio; sin él, la asociación no puede invertir.
2. **Conflicto:** la asignación de parcelas genera tensión; el reglamento debe aprobarse antes.
3. **Sostenibilidad:** sin cuota o apoyo, el riego y las herramientas no se pagan.

**Criterio de parada:** sin cesión escrita y seguro, no se abre el huerto.
**Decisión:** compilar para diseño y dinamización; la obra y la cesión se tramitan aparte.
