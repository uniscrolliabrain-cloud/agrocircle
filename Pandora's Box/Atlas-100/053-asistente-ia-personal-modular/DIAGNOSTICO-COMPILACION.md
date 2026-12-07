# 053 · Asistente IA personal modular — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** asistente personal que vive en los módulos del usuario, con memoria y permisos por contexto.
**Arquetipo:** software/IA · **Mercado:** usuarios de wearables · **Veredicto:** COMPILABLE HOY.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-053` |
| operationKey | `op-2026-053-a53` |
| nombre | Asistente Modular |
| dominio | `asistente.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+053@agntiapro.com` |

## 2. Bundle V1

- **Personas:** producto (`producto+053@`) y confianza/seguridad (`trust+053@`).
- **Membresías:** owner, admin y member; tercera cuenta de datos.
- **Automatización:** `cron` diario → resumen y permisos caducados.
- **Conexiones:** `llm-provider` (api_key), `stripe` (api_key), `dataset-dispositivos` (dataset).

## 3. Perfil comercial

- **Oferta:** asistente con memoria local, permisos por módulo y capacidad de olvidar.
- **ICP:** usuarios de wearables y profesionales que quieren asistencia discreta.
- **Precios (hipótesis):** gratis básico; Pro 9 €/mes; familia 19 €/mes.
- **Tono:** discreto y transparente; sin fingir emociones ni diagnosticar.
- **Límites:** no enviar datos sin consentimiento; no actuar en el mundo físico sin aprobación.

## 4. Modelo de negocio

Entidades: `usuario`, `módulo`, `permiso`, `memoria`, `acción`, `suscripción`.
Estados: invitado → activo → pausado → borrado.
**Desvío:** el schema fijo no cubre permiso ni memoria; se modela con configuración y documentos.

## 5. Operación

1. `sop-onboarding` (manual): módulos, permisos y memoria.
2. `sop-acción` (manual): propuesta, aprobación y ejecución.
3. `sop-borrado` (manual): exportar, olvidar y verificar.

Automatización: resumen diario y aviso de permiso caducado.

## 6. Conocimiento y agentes

- Docs: política de datos, modelo de permisos y guía de uso.
- Memorias: oferta, ICP, precios y límites.
- Skill: `resumen-personal`.
- Agentes: agente personal y agente de confianza.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. El LLM y los dispositivos son referencias; las claves las pone el operador.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | permiso/memoria |
| SOPs | OK | — |
| Legal | RIESGO | privacidad y datos sensibles |

## 9. Riesgos y decisión

1. **Memoria:** recordar demasiado es un pasivo; el borrado debe ser real y verificable.
2. **Permisos:** un módulo comprometido no debe acceder a todo.
3. **Expectativa:** el usuario cree que el asistente «sabe»; hay que mostrar fuentes y límites.

**Criterio de parada:** si el borrado no se puede demostrar, no se lanza.
**Decisión:** compilar ya con memoria local y permisos explícitos.
