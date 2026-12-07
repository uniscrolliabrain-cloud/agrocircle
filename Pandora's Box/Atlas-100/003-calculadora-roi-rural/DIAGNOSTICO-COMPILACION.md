# 003 · Calculadora ROI rural — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** proyección económica a 10–15 años con modelo auditable, flujos anuales y escenarios de sensibilidad.
**Arquetipo:** software financiero-agro · **Mercado:** promotores rurales · **Veredicto:** COMPILABLE HOY (con límite de asesoramiento).

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-003` |
| operationKey | `op-2026-003-c3` |
| nombre | ROI Rural |
| dominio | `roirural.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+003@agntiapro.com` |

## 2. Bundle V1

- **Personas:** analista de modelos (`analista+003@`) y revisor de informes (`revisor+003@`).
- **Membresías:** owner, admin y member (revisor independiente).
- **Automatización:** `cron` trimestral → recálculo de precios y costes de los modelos activos.
- **Conexiones:** `stripe` (api_key), `dataset-precios` (dataset), `google-sheets` (oauth).

## 3. Perfil comercial

- **Oferta:** informe de ROI rural con supuestos explícitos, sensibilidad y escenarios de pérdida.
- **ICP:** promotores rurales, family offices y cooperativas que evalúan una inversión.
- **Precios (hipótesis):** informe puntual 390 €; suscripción 79 €/mes; due diligence 1.500 €.
- **Tono:** sobrio y auditable; cada número con fuente y fecha.
- **Límites:** no es asesoramiento financiero ni fiscal; no prometer subvenciones ni rentabilidad.

## 4. Modelo de negocio

Entidades: `modelo`, `supuesto`, `escenario`, `informe`, `cliente`.
Estados: borrador → revisado → entregado → actualizado.
Relaciones: modelo 1-N supuesto; modelo 1-N escenario; modelo 1-1 informe; cliente 1-N modelo.
**Desvío:** el schema fijo solo tiene `client` e `invoice`; los supuestos viven en el RAG y en documentos, no en tablas.

## 5. Operación

1. `sop-intake` (manual): recogida de superficie, costes, precios y horizonte.
2. `sop-modelo` (manual): flujos anuales, sensibilidad y escenario de pérdida.
3. `sop-entrega` (manual): revisión humana, export y registro de fuentes.

Automatización: recálculo trimestral con aviso si un supuesto queda obsoleto.

## 6. Conocimiento y agentes

- Docs: metodología, fuentes de precios, plantilla de informe y limitaciones.
- Memorias: oferta, ICP, precios, límites.
- Skill: `calcular-roi`.
- Agentes: analista y revisor; el revisor no puede publicar sin aprobación humana.

## 7. Simulación

`plan` limpio (2/3/1, 3 conexiones). `apply` crea tenant y SOPs; `check` completo. El informe se genera como documento y se indexa; no requiere entidades nuevas si se acepta que el modelo es un artefacto.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | precio y límites definidos |
| Ontología | HUECO | igual que el resto |
| Business schema | PARCIAL | modelo/supuesto fuera de tabla |
| SOPs | OK | proceso digital puro |
| Canales | OK | Stripe y Sheets por referencia |
| Legal | RIESGO | frontera con asesoramiento financiero |

## 9. Riesgos y decisión

1. **Asesoramiento no autorizado:** presentar un ROI como recomendación de inversión puede exigir registro; el texto debe decir «modelo», no «consejo».
2. **Datos de precios:** sin fuente viva, el informe envejece; el recálculo trimestral es obligatorio.
3. **Sesgo del supuesto:** el cliente confunde precisión con certeza; hay que mostrar rangos, no un número único.

**Criterio de parada:** si aparece una promesa de rentabilidad en el material comercial, se retira.
**Decisión:** compilar y vender informes; no operar como gestor de inversiones.
