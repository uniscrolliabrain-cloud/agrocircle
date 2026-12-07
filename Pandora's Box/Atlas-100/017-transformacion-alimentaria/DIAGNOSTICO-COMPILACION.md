# 017 · Transformación alimentaria — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** valorización de excedentes en conservas y elaborados con obrador autorizado.
**Arquetipo:** agroalimentario · **Mercado:** productores y comercios · **Veredicto:** COMPILABLE CON EXTENSIÓN.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-017` |
| operationKey | `op-2026-017-q17` |
| nombre | Transformación Alimentaria |
| dominio | `alimentos.agntiapro.com` |
| zona | `ES-CN` |
| owner | `owner+017@agntiapro.com` |

## 2. Bundle V1

- **Personas:** dirección de producto (`producto+017@`) y calidad alimentaria (`calidad+017@`).
- **Membresías:** owner, admin y member; tercera cuenta de trazabilidad.
- **Automatización:** `cron` semanal → lote, caducidad y stock.
- **Conexiones:** `stripe` (api_key), `whatsapp` (api_key), `dataset-proveedores` (dataset).

## 3. Perfil comercial

- **Oferta:** conservas y elaborados de temporada con ficha de producto, lote y vida útil.
- **ICP:** productores con excedente y comercios gourmet.
- **Precios (hipótesis):** tarro 6,50 €; caja 36 €; servicio de transformación 3 €/kg.
- **Tono:** artesanal y riguroso; sin claims de salud.
- **Límites:** no producir sin obrador autorizado; no vender sin etiqueta y análisis.

## 4. Modelo de negocio

Entidades: `materia-prima`, `receta`, `lote`, `producto`, `pedido`, `análisis`.
Estados: recepción → elaboración → envasado → etiquetado → vendido.
**Desvío:** el schema fijo no cubre lote ni análisis; la trazabilidad vive en documento.

## 5. Operación

1. `sop-materia` (manual): origen, cantidad, calidad y precio.
2. `sop-elaboracion` (manual): receta, temperatura, merma y lote.
3. `sop-etiquetado` (manual): ingredientes, alérgenos, caducidad y registro.

Automatización: alerta semanal de caducidad y stock por lote.

## 6. Conocimiento y agentes

- Docs: fichas de producto, manual APPCC y guía de etiquetado.
- Memorias: oferta, ICP, precios y límites.
- Skill: `ficha-producto`.
- Agentes: agente de producción y agente de calidad.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. La producción real exige obrador y registro sanitario, fuera del bundle.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | lote/análisis fuera |
| SOPs | OK | — |
| Legal | BLOQUEO | obrador y registro sanitario |

## 9. Riesgos y decisión

1. **Seguridad alimentaria:** una conserva mal esterilizada es un riesgo grave; APPCC no es opcional.
2. **Etiquetado:** alérgenos y caducidad mal puestos obligan a retirada.
3. **Capacidad:** un obrador compartido impone calendario y coste fijo; el margen por tarro debe cubrirlo.

**Criterio de parada:** sin obrador autorizado y APPCC, no se produce ni se vende.
**Decisión:** compilar para recetas, preventa y trazabilidad; la elaboración queda externalizada hasta autorización.
