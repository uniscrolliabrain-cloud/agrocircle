# 021 · Arrendamiento regenerativo — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** recuperar fincas yermas con arrendamientos a 15 años y participación contractual en resultados.
**Arquetipo:** servicios jurídico-rurales · **Mercado:** propietarios y operadores · **Veredicto:** COMPILABLE CON EXTENSIÓN.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-021` |
| operationKey | `op-2026-021-u21` |
| nombre | Arrendamiento Regenerativo |
| dominio | `arrendamientos.agntiapro.com` |
| zona | `ES-CN` |
| owner | `owner+021@agntiapro.com` |

## 2. Bundle V1

- **Personas:** dirección de contratos (`contratos+021@`) y operaciones agrícolas (`operaciones+021@`).
- **Membresías:** owner, admin y member; tercera cuenta de seguimiento.
- **Automatización:** `cron` mensual → hitos de contrato y mejoras ejecutadas.
- **Conexiones:** `google-maps` (api_key), `stripe` (api_key), `dataset-catastro` (dataset).

## 3. Perfil comercial

- **Oferta:** acuerdo de 15 años con plan de recuperación, reparto de resultados y reversión de mejoras.
- **ICP:** propietarios de fincas yermas y operadores sin capital.
- **Precios (hipótesis):** diagnóstico 500 €; contrato y plan 2.000 €; seguimiento 120 €/mes.
- **Tono:** contractual y transparente; sin prometer rentabilidad.
- **Límites:** no confundir participación con propiedad; no firmar sin abogado.

## 4. Modelo de negocio

Entidades: `finca`, `arrendador`, `arrendatario`, `mejora`, `hito`, `reparto`.
Estados: negociación → firmado → recuperación → producción → reversión.
**Desvío:** el schema fijo no cubre contrato largo ni mejora; se modela con documentos y `client`.

## 5. Operación

1. `sop-negociacion` (manual): titularidad, agua, duración y reparto.
2. `sop-plan-mejora` (manual): inversión, hitos y reversión.
3. `sop-seguimiento` (manual): evidencia, coste y resultado.

Automatización: aviso mensual de hito y documentación pendiente.

## 6. Conocimiento y agentes

- Docs: modelo de contrato, checklist registral y plan de mejora.
- Memorias: oferta, ICP, precios y límites.
- Skill: `hito-contrato`.
- Agentes: agente contractual y agente de operaciones.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. La firma y la inversión son actos jurídicos externos al bundle.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | contrato/mejora fuera |
| SOPs | OK | — |
| Legal | RIESGO | arrendamiento, inversión y reversión |

## 9. Riesgos y decisión

1. **Contrato de 15 años:** un error de reversión o renta hipoteca la finca y la relación.
2. **Inversión:** mejorar sin titularidad clara puede perderse; hay que registrar el derecho.
3. **Reparto:** sin contabilidad separada, el porcentaje es una discusión permanente.

**Criterio de parada:** sin nota registral, contrato revisado y seguro, no se invierte.
**Decisión:** compilar para negociación y seguimiento; firmar solo con abogado y contabilidad separada.
