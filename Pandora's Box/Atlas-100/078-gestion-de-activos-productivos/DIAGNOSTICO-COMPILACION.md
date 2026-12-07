# 078 · Gestión de activos productivos — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** inventario y mantenimiento de activos (maquinaria, instalaciones, equipos) con historial y coste.
**Arquetipo:** software de mantenimiento · **Mercado:** propietarios · **Veredicto:** COMPILABLE HOY.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-078` |
| operationKey | `op-2026-078-z78` |
| nombre | Activos Productivos |
| dominio | `activos.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+078@agntiapro.com` |

## 2. Bundle V1

- **Personas:** operaciones (`operaciones+078@`) y mantenimiento (`mantenimiento+078@`).
- **Membresías:** owner, admin y member; tercera cuenta de cliente.
- **Automatización:** `cron` semanal → mantenimiento vencido y coste.
- **Conexiones:** `google-sheets` (oauth), `stripe` (api_key), `whatsapp` (api_key).

## 3. Perfil comercial

- **Oferta:** ficha de activo con historial, plan de mantenimiento, incidencias y coste total.
- **ICP:** pymes con maquinaria o instalaciones y mantenimiento disperso.
- **Precios (hipótesis):** 20 activos 49 €/mes; 100 activos 149 €/mes; implantación 390 €.
- **Tono:** práctico y basado en evidencia; sin prometer evitar averías.
- **Límites:** no sustituir al fabricante; no ocultar incidencias.

## 4. Modelo de negocio

Entidades: `activo`, `mantenimiento`, `incidencia`, `coste`, `proveedor`, `cliente`.
Estados: alta → operativo → mantenimiento → avería → baja.
**Desvío:** el schema fijo no cubre activo ni mantenimiento.

## 5. Operación

1. `sop-alta` (manual): activo, ubicación y garantía.
2. `sop-mantenimiento` (manual): plan, ejecución y coste.
3. `sop-avería` (manual): incidencia, proveedor y cierre.

Automatización: aviso semanal de mantenimiento vencido.

## 6. Conocimiento y agentes

- Docs: catálogo de activos, planes y guía de proveedores.
- Memorias: oferta, ICP, precios y límites.
- Skill: `ficha-activo`.
- Agentes: agente de operaciones y agente de mantenimiento.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. El historial vive en documentos y hojas; falta entidad.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | activo/mantenimiento |
| SOPs | OK | — |
| Legal | OK | software de gestión |

## 9. Riesgos y decisión

1. **Datos:** el historial debe ser fácil de exportar; si no, el cliente no entra.
2. **Adopción:** el operario no rellena formularios; la captura debe ser mínima.
3. **Valor:** sin coste total, es una lista; el informe es el producto.

**Criterio de parada:** si el cliente no carga 10 activos en 14 días, se cancela el piloto.
**Decisión:** compilar ya; software puro con adopción como riesgo.
