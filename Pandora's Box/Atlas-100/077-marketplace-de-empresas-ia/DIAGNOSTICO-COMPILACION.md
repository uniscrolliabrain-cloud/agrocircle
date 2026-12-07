# 077 · Marketplace de empresas IA — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** comprar, vender o licenciar empresas digitales ya empaquetadas y operativas.
**Arquetipo:** marketplace de activos digitales · **Mercado:** compradores y propietarios · **Veredicto:** COMPILABLE CON EXTENSIÓN.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-077` |
| operationKey | `op-2026-077-y77` |
| nombre | Marketplace de Empresas |
| dominio | `empresas.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+077@agntiapro.com` |

## 2. Bundle V1

- **Personas:** marketplace (`marketplace+077@`) y due diligence (`diligencia+077@`).
- **Membresías:** owner, admin y member; tercera cuenta de custodia.
- **Automatización:** `cron` diario → anuncios, documentación y caducidad.
- **Conexiones:** `stripe` (api_key), `dataset-empresas` (dataset), `llm-provider` (api_key).

## 3. Perfil comercial

- **Oferta:** listado de empresas digitales con métricas verificadas, activos, pasivos y proceso de transferencia.
- **ICP:** compradores de activos digitales y fundadores que venden.
- **Precios (hipótesis):** alta 99 €; comisión 5 %; due diligence 490 €.
- **Tono:** financiero y sobrio; sin prometer retorno.
- **Límites:** no vender datos de clientes sin base legal; no ocultar pasivos.

## 4. Modelo de negocio

Entidades: `empresa`, `anuncio`, `métrica`, `comprador`, `operación`, `custodia`.
Estados: borrador → verificado → publicado → reservado → transferido.
**Desvío:** el schema fijo no cubre anuncio ni operación.

## 5. Operación

1. `sop-anuncio` (manual): métricas, activos y pasivos.
2. `sop-diligencia` (manual): verificación y alertas.
3. `sop-transferencia` (manual): contrato, datos y custodia.

Automatización: aviso diario de anuncio incompleto.

## 6. Conocimiento y agentes

- Docs: guía de anuncio, checklist de diligencia y contrato tipo.
- Memorias: oferta, ICP, precios y límites.
- Skill: `verificar-metricas`.
- Agentes: agente de marketplace y agente de diligencia.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. La transferencia societaria y la custodia quedan fuera.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | anuncio/operación |
| SOPs | OK | — |
| Legal | RIESGO | datos, pasivos y fraude |

## 9. Riesgos y decisión

1. **Métricas falsas:** sin verificación, el marketplace es un vector de fraude.
2. **Datos:** transferir una empresa con datos personales exige base legal y consentimiento.
3. **Pasivos:** una deuda oculta recae en el comprador y en la reputación.

**Criterio de parada:** sin métricas verificadas y contrato, no se publica.
**Decisión:** compilar para listado y diligencia; no custodiar dinero.
