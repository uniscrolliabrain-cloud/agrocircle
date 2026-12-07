# 036 · Mercado de materias secundarias — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** mercado digital para comprar y vender materias secundarias con ficha y trazabilidad.
**Arquetipo:** marketplace B2B · **Mercado:** fabricantes y gestores · **Veredicto:** COMPILABLE HOY.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-036` |
| operationKey | `op-2026-036-j36` |
| nombre | Mercado Secundario |
| dominio | `secundarias.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+036@agntiapro.com` |

## 2. Bundle V1

- **Personas:** dirección de marketplace (`marketplace+036@`) y verificación de ofertas (`verificacion+036@`).
- **Membresías:** owner, admin y member; tercera cuenta de moderación.
- **Automatización:** `cron` diario → ofertas sin ficha y caducidad.
- **Conexiones:** `stripe` (api_key), `dataset-materiales` (dataset), `whatsapp` (api_key).

## 3. Perfil comercial

- **Oferta:** listado de materias con ficha, cantidad, ubicación y estado; contacto y comisión por operación.
- **ICP:** fabricantes que buscan materia prima barata y gestores con excedente.
- **Precios (hipótesis):** alta gratis; destacado 29 €; comisión 3 % de la operación.
- **Tono:** industrial y transparente; sin garantizar calidad.
- **Límites:** no intermediar residuos peligrosos; no cobrar sin operación cerrada.

## 4. Modelo de negocio

Entidades: `oferta`, `material`, `vendedor`, `comprador`, `operación`, `ficha`.
Estados: borrador → publicada → reservada → cerrada → cancelada.
**Desvío:** el schema fijo no cubre oferta ni operación; se modela con `client` y documentos.

## 5. Operación

1. `sop-alta-oferta` (manual): material, cantidad, ubicación y ficha.
2. `sop-verificacion` (manual): coherencia y exclusión de peligrosos.
3. `sop-cierre` (manual): contacto, condiciones y comisión.

Automatización: revisión diaria de ofertas incompletas y caducadas.

## 6. Conocimiento y agentes

- Docs: catálogo de materiales, política de exclusión y guía de ficha.
- Memorias: oferta, ICP, precios y límites.
- Skill: `validar-oferta`.
- Agentes: agente de marketplace y agente de verificación.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. El pago y la logística son externos; el tenant solo media.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | oferta/operación |
| SOPs | OK | — |
| Legal | RIESGO | residuos peligrosos y fraude |

## 9. Riesgos y decisión

1. **Residuo peligroso:** una oferta mal clasificada convierte el marketplace en traficante.
2. **Calidad:** la foto no es el material; la ficha y la inspección deben ser obligatorias.
3. **Fraude:** sin pago retenido, el comprador paga y no recibe.

**Criterio de parada:** si una oferta no tiene ficha y ubicación verificables, se retira.
**Decisión:** compilar ya como directorio con comisión; no custodiar mercancía.
