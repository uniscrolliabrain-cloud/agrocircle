# 081 · Intelbestial — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md` y dossier `002-INTELBESTIAL-WESTPAIN-DOSSIER.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** laboratorio artístico de animalidad, ultrainteligencia, lenguaje y algoritmos.
**Arquetipo:** arte/cultura digital · **Mercado:** artistas · **Veredicto:** COMPILABLE HOY.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-081` |
| operationKey | `op-2026-081-c81` |
| nombre | Intelbestial |
| dominio | `intelbestial.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+081@agntiapro.com` |

## 2. Bundle V1

- **Personas:** dirección artística (`arte+081@`) y archivo (`archivo+081@`).
- **Membresías:** owner, admin y member; tercera cuenta editorial.
- **Automatización:** `cron` mensual → archivo, fuentes y publicación.
- **Conexiones:** `llm-provider` (api_key), `stripe` (api_key), `dataset-fuentes` (dataset).

## 3. Perfil comercial

- **Oferta:** tres experiencias que conectan cuerpo, imaginación y algoritmos; obra y taller opcionales.
- **ICP:** creadores, público cultural y programadores de espacios.
- **Precios (hipótesis):** experiencia 12 €; taller 60 €; licencia 490 €.
- **Tono:** poético y crítico; sin doctrina ni promesas terapéuticas.
- **Límites:** no publicar material personal sin permiso; no presentar metáfora como hecho.

## 4. Modelo de negocio

Entidades: `obra`, `experiencia`, `fuente`, `sesión`, `licencia`, `crédito`.
Estados: concepto → prototipo → exhibición → archivo.
**Desvío:** el schema fijo no cubre obra ni sesión; se modela con documentos.

## 5. Operación

1. `sop-obra` (manual): concepto, material y límites.
2. `sop-experiencia` (manual): recorrido, salida y accesibilidad.
3. `sop-archivo` (manual): fuente, versión y crédito.

Automatización: revisión mensual de fuentes y derechos.

## 6. Conocimiento y agentes

- Docs: dossier, guía de experiencia y política de fuentes.
- Memorias: oferta, ICP, precios y límites.
- Skill: `ficha-obra`.
- Agentes: agente artístico y agente de archivo.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. La obra se produce con herramientas externas.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | obra/sesión |
| SOPs | OK | — |
| Legal | OK | con derechos y consentimiento |

## 9. Riesgos y decisión

1. **Metáfora:** el público puede tomarla como ciencia; el marco debe ser explícito.
2. **Derechos:** material de terceros y voces exigen licencia.
3. **Accesibilidad:** una experiencia inmersiva puede excluir; debe haber salida y alternativa.

**Criterio de parada:** sin derechos y aviso de ficción, no se exhibe.
**Decisión:** compilar ya; es un tenant cultural de bajo riesgo operativo.
