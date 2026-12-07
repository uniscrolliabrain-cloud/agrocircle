# 002 · Planificador agroforestal — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** software de diseño de bosques comestibles con editor de parcelas y simulación de estratos.
**Arquetipo:** software agro · **Mercado:** técnicos agrícolas y fincas · **Veredicto:** COMPILABLE HOY.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-002` |
| operationKey | `op-2026-002-b2` |
| nombre | AgroPlan |
| dominio | `agroplan.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+002@agntiapro.com` |

## 2. Bundle V1

- **Personas:** producto agronómico (`producto+002@`) y soporte técnico (`soporte+002@`).
- **Membresías:** owner, admin y member; la tercera es la cuenta de soporte de plataforma.
- **Automatización:** `cron` mensual → informe de escenarios por cliente.
- **Conexiones:** `stripe` (api_key), `google-maps` (api_key), `dataset-clima` (dataset).

## 3. Perfil comercial

- **Oferta:** editor de parcelas con capas, simulación de estratos y exportación de plan.
- **ICP:** técnicos agrícolas, cooperativas y fincas que ya pagan cartografía.
- **Precios (hipótesis):** 1 parcela gratis; Pro 29 €/mes; Estudio 149 €/mes con export y API.
- **Tono:** preciso, sin jargon, orientado a decisiones de diseño.
- **Límites:** no emitir recomendaciones legales ni certificar rendimientos; marcar datos sintéticos.

## 4. Modelo de negocio

Entidades: `finca`, `parcela`, `capa`, `escenario`, `informe`, `suscripción`.
Estados: borrador → simulado → exportado → archivado.
Relaciones: finca 1-N parcela; parcela 1-N capa; parcela 1-N escenario; escenario 1-1 informe.
**Desvío:** `suscripción` no existe en el schema fijo; se modela como `client` + estado.

## 5. Operación

1. `sop-onboarding` (manual): alta de finca, importación de capas y validación de unidades.
2. `sop-simulacion` (manual): escenarios, supuestos y exportación revisada.
3. `sop-soporte` (email_subject): incidencias de datos y límites de plan.

Automatización: informe mensual con parcelas activas, escenarios usados y avisos de límite.

## 6. Conocimiento y agentes

- Docs: guía de capas, catálogo de especies, límites del modelo y política de datos.
- Memorias: oferta, ICP, precios y límites.
- Skill: `validar-capas`.
- Agentes: agente de producto y agente de soporte; sin acceso a datos de otras fincas.

## 7. Simulación

`plan` → 2 personas, 3 membresías, 1 automatización y 3 conexiones, todas referencias. `apply` crea tenant, actores y SOPs. `check` completo; el RAG debe cargar las guías con `POST /api/files` + `POST /api/rag`, porque `provision-client` no sube `docs/`.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | dominio y slug libres |
| Perfil | OK | propuesta y precios claros |
| Ontología | HUECO | no se carga por tenant |
| Business schema | PARCIAL | cabe como client/invoice, no como suscripción |
| SOPs | OK | digital, sin permisos físicos |
| RAG | PARCIAL | carga manual por API |
| Datos | RIESGO | clima y cartografía tienen licencia |

## 9. Riesgos y decisión

1. **Licencias de datos:** cartografía y clima no siempre permiten uso comercial; hay que verificar la fuente antes de vender.
2. **Responsabilidad:** una simulación de rendimiento puede tomarse como garantía; el límite debe estar en la UI y en el contrato.
3. **Competencia:** existen planificadores gratuitos; el diferencial debe ser el balance hídrico y la trazabilidad, no el editor.

**Criterio de parada:** si no se asegura una fuente de datos licenciada, no se publica el plan de pago.
**Decisión:** compilar ya; es el tenant más limpio del primer bloque.
