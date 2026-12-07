# 020 · Banco de tierras — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** intermediación y planificación de terrenos rurales infrautilizados con inventario piloto y contrato revisable.
**Arquetipo:** servicios inmobiliario-rurales · **Mercado:** propietarios y agricultores · **Veredicto:** COMPILABLE CON EXTENSIÓN.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-020` |
| operationKey | `op-2026-020-t20` |
| nombre | Banco de Tierras |
| dominio | `tierras.agntiapro.com` |
| zona | `ES-CN` |
| owner | `owner+020@agntiapro.com` |

## 2. Bundle V1

- **Personas:** dirección de intermediación (`intermediacion+020@`) y revisión jurídica (`juridico+020@`).
- **Membresías:** owner, admin y member; tercera cuenta de inventario.
- **Automatización:** `cron` semanal → terrenos sin actualizar y contratos por vencer.
- **Conexiones:** `google-maps` (api_key), `stripe` (api_key), `dataset-catastro` (dataset).

## 3. Perfil comercial

- **Oferta:** inventario de fincas disponibles, ficha de aptitud y acompañamiento de contrato de arrendamiento.
- **ICP:** propietarios de fincas infrautilizadas y agricultores sin tierra.
- **Precios (hipótesis):** alta de finca gratis; éxito 8 % de la renta anual; gestión 60 €/mes.
- **Tono:** sobrio y legal; no prometer arrendamiento.
- **Límites:** no intermediar sin titulación verificada; no redactar contrato sin abogado.

## 4. Modelo de negocio

Entidades: `finca`, `titular`, `aptitud`, `demandante`, `contrato`, `visita`.
Estados: captada → verificada → publicada → emparejada → contratada.
**Desvío:** el schema fijo no cubre finca ni contrato; se modela con `client` y documentos.

## 5. Operación

1. `sop-captacion` (manual): titularidad, superficie, agua y acceso.
2. `sop-aptitud` (manual): suelo, pendiente, uso y limitaciones.
3. `sop-contrato` (manual): revisión jurídica, condiciones y firma.

Automatización: aviso semanal de finca sin verificar y contrato próximo a vencer.

## 6. Conocimiento y agentes

- Docs: ficha de finca, checklist jurídico y guía de usos.
- Memorias: oferta, ICP, precios y límites.
- Skill: `ficha-aptitud`.
- Agentes: agente de inventario y agente jurídico.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. La intermediación real exige verificación registral y seguro, fuera del bundle.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | finca/contrato fuera |
| SOPs | OK | — |
| Legal | RIESGO | titulación, arrendamiento y comisión |

## 9. Riesgos y decisión

1. **Titularidad:** publicar una finca sin verificar el titular expone a fraude y reclamación.
2. **Arrendamiento:** un contrato mal redactado hipoteca 15 años; la revisión jurídica es obligatoria.
3. **Expectativa:** el propietario cree que el banco le garantiza inquilino; hay que pactar alcance.

**Criterio de parada:** sin nota registral y seguro de responsabilidad, no se publica la finca.
**Decisión:** compilar para inventario y captación; cerrar contratos solo con abogado.
