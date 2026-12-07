# 095 · Canal documental de empresas — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** publicar series sobre la evolución de empresas reales, con archivo y consentimiento.
**Arquetipo:** medio documental · **Mercado:** audiencias · **Veredicto:** COMPILABLE CON EXTENSIÓN.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-095` |
| operationKey | `op-2026-095-q95` |
| nombre | Canal Documental |
| dominio | `canal.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+095@agntiapro.com` |

## 2. Bundle V1

- **Personas:** dirección editorial (`editorial+095@`) y producción (`produccion+095@`).
- **Membresías:** owner, admin y member; tercera cuenta de empresa.
- **Automatización:** `cron` mensual → episodios, permisos y archivo.
- **Conexiones:** `stripe` (api_key), `dataset-empresas` (dataset), `llm-provider` (api_key).

## 3. Perfil comercial

- **Oferta:** serie documental por empresa, con acceso a archivo, entrevistas y revisión previa.
- **ICP:** audiencias de negocios y empresas que quieren contar su historia.
- **Precios (hipótesis):** episodio 1.900 €; serie 6.900 €; suscripción 6 €/mes.
- **Tono:** documental y crítico; no es publirreportaje.
- **Límites:** no editar para ocultar riesgos; no publicar sin consentimiento y derechos.

## 4. Modelo de negocio

Entidades: `serie`, `episodio`, `empresa`, `fuente`, `consentimiento`, `archivo`.
Estados: acuerdo → rodaje → edición → revisión → emisión.
**Desvío:** el schema fijo no cubre serie ni consentimiento.

## 5. Operación

1. `sop-acuerdo` (manual): alcance, acceso y límites editoriales.
2. `sop-episodio` (manual): guion, fuentes y contraste.
3. `sop-emisión` (manual): revisión, derechos y publicación.

Automatización: aviso mensual de permiso y episodio pendiente.

## 6. Conocimiento y agentes

- Docs: manual editorial, guía de derechos y checklist de contraste.
- Memorias: oferta, ICP, precios y límites.
- Skill: `brief-episodio`.
- Agentes: agente editorial y agente de producción.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. El rodaje y la emisión son externos.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | serie/consentimiento |
| SOPs | OK | — |
| Legal | RIESGO | derechos, imagen y editorial |

## 9. Riesgos y decisión

1. **Publirreportaje:** si la empresa paga y controla el guion, no es documental; hay que separar.
2. **Derechos:** archivo, música y entrevistas requieren cesión.
3. **Confidencialidad:** el acceso a la empresa expone datos; el acuerdo debe limitarlo.

**Criterio de parada:** sin acuerdo editorial y derechos, no se rueda.
**Decisión:** compilar para producción; emitir solo con revisión independiente.
