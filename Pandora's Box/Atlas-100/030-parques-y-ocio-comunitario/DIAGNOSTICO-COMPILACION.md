# 030 · Parques y ocio comunitario — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** diseño y dinamización de parques y ocio comunitario con jornadas y mantenimiento.
**Arquetipo:** espacio público · **Mercado:** municipios y familias · **Veredicto:** COMPILABLE CON EXTENSIÓN.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-030` |
| operationKey | `op-2026-030-d30` |
| nombre | Parques y Ocio |
| dominio | `parques.agntiapro.com` |
| zona | `ES` |
| owner | `owner+030@agntiapro.com` |

## 2. Bundle V1

- **Personas:** dirección de espacio público (`espacio+030@`) y dinamización (`dinamizacion+030@`).
- **Membresías:** owner, admin y member; tercera cuenta municipal.
- **Automatización:** `cron` mensual → mantenimiento, reservas y avisos.
- **Conexiones:** `google-calendar` (oauth), `google-maps` (api_key), `stripe` (api_key).

## 3. Perfil comercial

- **Oferta:** diseño de zonas de estancia y juego, programación de jornadas y plan de mantenimiento.
- **ICP:** ayuntamientos, comunidades de vecinos y colegios.
- **Precios (hipótesis):** diagnóstico 1.500 €; anteproyecto 4.000 €; dinamización 350 €/jornada.
- **Tono:** cívico y práctico; sin prometer subvención.
- **Límites:** no ocupar espacio público sin permiso; no instalar juego sin certificación.

## 4. Modelo de negocio

Entidades: `espacio`, `zona`, `elemento`, `jornada`, `reserva`, `mantenimiento`.
Estados: diagnosticado → diseñado → aprobado → instalado → mantenido.
**Desvío:** el schema fijo no cubre espacio ni elemento; se modela con documentos.

## 5. Operación

1. `sop-diagnostico` (manual): uso, accesibilidad y seguridad.
2. `sop-anteproyecto` (manual): zonas, coste y mantenimiento.
3. `sop-jornada` (manual): programa, permisos y cierre.

Automatización: aviso mensual de mantenimiento y reserva.

## 6. Conocimiento y agentes

- Docs: guía de accesibilidad, catálogo de elementos y protocolo de jornada.
- Memorias: oferta, ICP, precios y límites.
- Skill: `ficha-espacio`.
- Agentes: agente de diseño y agente de dinamización.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. La obra y la certificación de juegos quedan fuera.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | espacio/elemento |
| SOPs | OK | — |
| Legal | RIESGO | permiso, accesibilidad y certificación |

## 9. Riesgos y decisión

1. **Seguridad infantil:** un juego no certificado es responsabilidad directa.
2. **Permiso:** ocupar la vía pública exige autorización y seguro.
3. **Mantenimiento:** sin presupuesto recurrente, el parque se degrada y el proyecto se abandona.

**Criterio de parada:** sin certificación de elementos y permiso municipal, no se instala.
**Decisión:** compilar para diseño y jornadas; la instalación la ejecuta un contratista habilitado.
