# 009 · Polinizadores — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** hábitats y servicios de polinización con protocolo de biodiversidad y medición.
**Arquetipo:** servicio agroambiental · **Mercado:** fincas y municipios · **Veredicto:** COMPILABLE CON EXTENSIÓN.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-009` |
| operationKey | `op-2026-009-i9` |
| nombre | Polinizadores |
| dominio | `polinizadores.agntiapro.com` |
| zona | `ES-CN` |
| owner | `owner+009@agntiapro.com` |

## 2. Bundle V1

- **Personas:** dirección ecológica (`ecologia+009@`) y operaciones de campo (`campo+009@`).
- **Membresías:** owner, admin y member; tercera cuenta de seguimiento.
- **Automatización:** `cron` mensual → informe de biodiversidad por finca.
- **Conexiones:** `google-maps` (api_key), `dataset-especies` (dataset), `stripe` (api_key).

## 3. Perfil comercial

- **Oferta:** diseño de hábitat, siembra de corredores y protocolo de medición de polinizadores.
- **ICP:** fincas agrícolas y municipios con planes de biodiversidad.
- **Precios (hipótesis):** diagnóstico 350 €; corredor piloto 1.800 €; seguimiento 95 €/mes.
- **Tono:** científico y medido; sin atribuir cosechas a la intervención sin control.
- **Límites:** no introducir especies sin autorización; no vender compensaciones de biodiversidad sin verificación.

## 4. Modelo de negocio

Entidades: `finca`, `hábitat`, `corredor`, `muestreo`, `informe`, `contrato`.
Estados: diagnosticado → diseñado → sembrado → monitorizado.
Relaciones: finca 1-N hábitat; hábitat 1-N corredor; corredor 1-N muestreo; muestreo 1-1 informe.
**Desvío:** el schema fijo no cubre hábitat ni muestreo.

## 5. Operación

1. `sop-diagnostico` (manual): flora, suelo, plagas y especies auxiliares.
2. `sop-corredor` (manual): diseño, siembra y permisos.
3. `sop-muestreo` (manual): transecto, conteo, foto y análisis.

Automatización: informe mensual con tendencia y alerta de pérdida de hábitat.

## 6. Conocimiento y agentes

- Docs: guía de especies locales, protocolo de muestreo y límites del método.
- Memorias: oferta, ICP, precios y límites.
- Skill: `protocolo-muestreo`.
- Agentes: agente ecológico y agente de informes.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. El muestreo se registra en documentos y hojas; falta entidad propia.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | hábitat/muestreo fuera |
| SOPs | OK | — |
| Canales | PARCIAL | — |
| Legal | RIESGO | especies, permisos y greenwashing |

## 9. Riesgos y decisión

1. **Atribución:** sin grupo de control no se puede afirmar que la cosecha subió por el corredor.
2. **Especies:** introducir o mover poblaciones exige autorización; una especie mal elegida es invasora.
3. **Greenwashing:** vender «biodiversidad» sin métrica verificable daña la marca y puede incumplir publicidad.

**Criterio de parada:** si no hay permiso de introducción o método de muestreo replicable, no se vende el corredor.
**Decisión:** compilar para diagnóstico y seguimiento; la siembra queda condicionada a autorización.
