# 056 · Avatares de plastilina — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** avatares maleables para enseñanza y juego, con identidad visual propia y edición sencilla.
**Arquetipo:** edutainment digital · **Mercado:** educadores · **Veredicto:** COMPILABLE HOY.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-056` |
| operationKey | `op-2026-056-d56` |
| nombre | Avatares de Plastilina |
| dominio | `avatares.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+056@agntiapro.com` |

## 2. Bundle V1

- **Personas:** dirección creativa (`creativa+056@`) y soporte docente (`docente+056@`).
- **Membresías:** owner, admin y member; tercera cuenta de centro educativo.
- **Automatización:** `cron` semanal → biblioteca, licencias y uso.
- **Conexiones:** `stripe` (api_key), `llm-provider` (api_key), `dataset-avatares` (dataset).

## 3. Perfil comercial

- **Oferta:** biblioteca de avatares editables con guion, voz y licencia para aula.
- **ICP:** docentes, centros y creadores de contenido educativo.
- **Precios (hipótesis):** pack 25 €; licencia aula 120 €/año; estudio 490 €/año.
- **Tono:** lúdico y claro; sin sustituir al docente.
- **Límites:** no clonar la imagen de una persona sin permiso; no usar voces reales sin licencia.

## 4. Modelo de negocio

Entidades: `avatar`, `pack`, `licencia`, `aula`, `guion`, `uso`.
Estados: borrador → revisado → publicado → licenciado.
**Desvío:** el schema fijo no cubre avatar ni licencia.

## 5. Operación

1. `sop-avatar` (manual): estilo, voz y límites.
2. `sop-pack` (manual): selección, guion y revisión.
3. `sop-licencia` (manual): alcance, precio y renovación.

Automatización: aviso semanal de licencias por vencer.

## 6. Conocimiento y agentes

- Docs: guía de estilo, licencia y política de imagen.
- Memorias: oferta, ICP, precios y límites.
- Skill: `ficha-avatar`.
- Agentes: agente creativo y agente docente.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. La generación de voz e imagen es un proveedor externo.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | avatar/licencia |
| SOPs | OK | — |
| Legal | RIESGO | derechos de imagen y voz |

## 9. Riesgos y decisión

1. **Derecho de imagen:** un avatar que se parece a alguien real exige consentimiento.
2. **Menores:** si se usa en aula, la protección de datos es más estricta.
3. **Coste:** generar voz y vídeo por alumno puede superar el precio del pack.

**Criterio de parada:** sin licencia de imagen y política de menores, no se vende a centros.
**Decisión:** compilar ya con avatares originales y licencia clara.
