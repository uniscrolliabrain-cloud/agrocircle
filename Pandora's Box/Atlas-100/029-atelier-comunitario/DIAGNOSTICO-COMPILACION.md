# 029 · Atelier comunitario — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** taller comunitario de oficios y creación con artesanos, materiales y programación.
**Arquetipo:** espacio creativo · **Mercado:** artesanos y vecinos · **Veredicto:** COMPILABLE CON EXTENSIÓN.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-029` |
| operationKey | `op-2026-029-c29` |
| nombre | Atelier Comunitario |
| dominio | `atelier.agntiapro.com` |
| zona | `ES` |
| owner | `owner+029@agntiapro.com` |

## 2. Bundle V1

- **Personas:** dirección de taller (`taller+029@`) y programación cultural (`programacion+029@`).
- **Membresías:** owner, admin y member; tercera cuenta de espacio.
- **Automatización:** `cron` semanal → agenda, materiales y plazas.
- **Conexiones:** `google-calendar` (oauth), `stripe` (api_key), `whatsapp` (api_key).

## 3. Perfil comercial

- **Oferta:** talleres de oficio con materiales incluidos, horario y pieza final.
- **ICP:** vecinos, artesanos y empresas que buscan actividad de equipo.
- **Precios (hipótesis):** taller 35 €; ciclo 120 €; evento privado 400 €.
- **Tono:** artesanal y accesible; sin prometer maestría.
- **Límites:** no usar herramientas peligrosas sin monitor; no vender piezas de terceros.

## 4. Modelo de negocio

Entidades: `taller`, `monitor`, `plaza`, `material`, `pieza`, `espacio`.
Estados: programado → abierto → lleno → realizado → cerrado.
**Desvío:** el schema fijo no cubre taller ni plaza; se modela con `client` y documentos.

## 5. Operación

1. `sop-programa` (manual): taller, monitor, coste y fecha.
2. `sop-materiales` (manual): stock, herramienta y seguridad.
3. `sop-taller` (manual): inscripción, ejecución y cierre.

Automatización: aviso semanal de plazas y materiales.

## 6. Conocimiento y agentes

- Docs: catálogo de talleres, protocolo de seguridad y guía de materiales.
- Memorias: oferta, ICP, precios y límites.
- Skill: `ficha-taller`.
- Agentes: agente de programación y agente de taller.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. El local, el seguro y la prevención quedan fuera.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | taller/plaza |
| SOPs | OK | — |
| Legal | RIESGO | seguro, prevención y propiedad intelectual |

## 9. Riesgos y decisión

1. **Accidente:** una herramienta mal usada lesiona; el monitor y el seguro son obligatorios.
2. **Ocupación:** el local debe tener uso compatible y salida de emergencia.
3. **Autoría:** la pieza del alumno es suya; el contrato no debe reclamarla.

**Criterio de parada:** sin seguro de responsabilidad civil y protocolo de seguridad, no se abre el taller.
**Decisión:** compilar para programación e inscripciones; operar solo en espacio habilitado.
