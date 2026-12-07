# 087 · Autopoetización — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** transformar experiencias y conversaciones en material artístico con revisión y consentimiento.
**Arquetipo:** herramienta creativa · **Mercado:** autores · **Veredicto:** COMPILABLE HOY.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-087` |
| operationKey | `op-2026-087-i87` |
| nombre | Autopoetización |
| dominio | `autopoetica.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+087@agntiapro.com` |

## 2. Bundle V1

- **Personas:** producto (`producto+087@`) y edición (`edicion+087@`).
- **Membresías:** owner, admin y member; tercera cuenta de autor.
- **Automatización:** `cron` semanal → material sin revisar y permisos.
- **Conexiones:** `llm-provider` (api_key), `stripe` (api_key), `dataset-fuentes` (dataset).

## 3. Perfil comercial

- **Oferta:** flujo que convierte una conversación autorizada en pieza editable, con trazabilidad y aprobación.
- **ICP:** autores, comunidades creativas y archivos personales.
- **Precios (hipótesis):** 9 €/mes; 29 €/mes; edición 120 €.
- **Tono:** íntimo y respetuoso; el autor decide qué se publica.
- **Límites:** no usar conversaciones de terceros sin permiso; no publicar automáticamente.

## 4. Modelo de negocio

Entidades: `conversación`, `pieza`, `permiso`, `autor`, `versión`, `publicación`.
Estados: captura → propuesta → edición → aprobación → archivo.
**Desvío:** el schema fijo no cubre pieza ni permiso.

## 5. Operación

1. `sop-captura` (manual): fuente, consentimiento y contexto.
2. `sop-pieza` (manual): selección, forma y voz.
3. `sop-aprobación` (manual): revisión, permiso y publicación.

Automatización: aviso semanal de pieza sin aprobar.

## 6. Conocimiento y agentes

- Docs: guía de consentimiento, estilo y archivo.
- Memorias: oferta, ICP, precios y límites.
- Skill: `propuesta-pieza`.
- Agentes: agente creativo y agente de edición.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. El material vive en el tenant del autor; no se comparte.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | pieza/permiso |
| SOPs | OK | — |
| Legal | RIESGO | consentimiento y datos íntimos |

## 9. Riesgos y decisión

1. **Consentimiento:** una conversación incluye a otra persona; sin permiso, no se usa.
2. **Privacidad:** el material puede ser sensible; el cifrado y el borrado son obligatorios.
3. **Voz:** la IA puede imitar al autor; la edición humana debe prevalecer.

**Criterio de parada:** si falta consentimiento verificable, la pieza no se genera.
**Decisión:** compilar ya con permisos y revisión humana.
