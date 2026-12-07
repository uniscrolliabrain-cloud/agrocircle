# 093 · Producción audiovisual agéntica — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** transformar evidencias de trabajo en episodios audiovisuales revisados por humanos.
**Arquetipo:** producción de contenido · **Mercado:** creadores · **Veredicto:** COMPILABLE HOY.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-093` |
| operationKey | `op-2026-093-o93` |
| nombre | Producción Audiovisual |
| dominio | `audiovisual.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+093@agntiapro.com` |

## 2. Bundle V1

- **Personas:** dirección (`direccion+093@`) y postproducción (`post+093@`).
- **Membresías:** owner, admin y member; tercera cuenta de cliente.
- **Automatización:** `cron` semanal → guion, material y revisión.
- **Conexiones:** `llm-provider` (api_key), `dataset-material` (dataset), `stripe` (api_key).

## 3. Perfil comercial

- **Oferta:** episodio de 3–8 min a partir de material autorizado, con guion, subtítulos y revisión.
- **ICP:** proyectos, empresas y creadores con archivo pero sin tiempo de edición.
- **Precios (hipótesis):** episodio 450 €; pack 3 1.200 €; suscripción 690 €/mes.
- **Tono:** documental y honesto; sin dramatizar datos.
- **Límites:** no usar material sin derechos; no falsear testimonios con IA.

## 4. Modelo de negocio

Entidades: `episodio`, `guion`, `material`, `derecho`, `revisión`, `entrega`.
Estados: brief → guion → edición → revisión → publicado.
**Desvío:** el schema fijo no cubre episodio ni derecho.

## 5. Operación

1. `sop-brief` (manual): historia, material y límites.
2. `sop-guion` (manual): estructura, fuentes y voz.
3. `sop-post` (manual): edición, subtítulos y revisión.

Automatización: aviso semanal de material sin derechos.

## 6. Conocimiento y agentes

- Docs: guía de guion, derechos y estándar de subtítulos.
- Memorias: oferta, ICP, precios y límites.
- Skill: `brief-episodio`.
- Agentes: agente de guion y agente de postproducción.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. La edición y publicación son externas.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | episodio/derecho |
| SOPs | OK | — |
| Legal | RIESGO | derechos, imagen y voz |

## 9. Riesgos y decisión

1. **Deepfake:** clonar voz o imagen sin permiso es ilegal y destruye la confianza.
2. **Derechos:** música y archivo son la causa principal de bloqueo.
3. **Coste:** la postproducción humana es el coste real; la IA no la elimina.

**Criterio de parada:** si un material no tiene cesión, no entra en el episodio.
**Decisión:** compilar ya con revisión humana obligatoria.
