# 049 · Audio personal modular — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** altavoces y módulos de audio portátiles intercambiables entre soportes.
**Arquetipo:** hardware/audio · **Mercado:** usuarios de audio · **Veredicto:** COMPILABLE CON EXTENSIÓN.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-049` |
| operationKey | `op-2026-049-w49` |
| nombre | Audio Modular |
| dominio | `audio.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+049@agntiapro.com` |

## 2. Bundle V1

- **Personas:** acústica (`acustica+049@`) y producto (`producto+049@`).
- **Membresías:** owner, admin y member; tercera cuenta de calidad.
- **Automatización:** `cron` semanal → BOM, pedidos y garantía.
- **Conexiones:** `stripe` (api_key), `dataset-proveedores` (dataset), `whatsapp` (api_key).

## 3. Perfil comercial

- **Oferta:** módulo de audio con soporte intercambiable (mochila, bici, mesa) y batería común.
- **ICP:** usuarios de audio portátil y regalo.
- **Precios (hipótesis):** módulo 59 €; pack 99 €; soporte 19 €.
- **Tono:** sonoro y claro; sin prometer hi-fi de estudio.
- **Límites:** no superar límites de volumen; no vender sin certificación.

## 4. Modelo de negocio

Entidades: `módulo`, `soporte`, `bom`, `pedido`, `garantía`, `devolución`.
Estados: diseño → prototipo → validación → venta → soporte.
**Desvío:** el schema fijo no cubre módulo ni soporte.

## 5. Operación

1. `sop-acustica` (manual): driver, caja y respuesta.
2. `sop-piloto` (manual): volumen, distorsión y caída.
3. `sop-pedido` (manual): producción, envío y garantía.

Automatización: aviso semanal de devoluciones por distorsión.

## 6. Conocimiento y agentes

- Docs: BOM, curva de respuesta y guía de uso.
- Memorias: oferta, ICP, precios y límites.
- Skill: `ficha-audio`.
- Agentes: agente acústico y agente de producto.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. La fabricación y el ensayo quedan fuera.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | módulo/BOM |
| SOPs | OK | — |
| Legal | RIESGO | CE, radio y volumen |

## 9. Riesgos y decisión

1. **Calidad:** un altavoz barato distorsiona y devuelve; la curva debe publicarse.
2. **Soporte:** el anclaje debe resistir vibración; si falla, cae el módulo.
3. **Certificación:** bluetooth y batería exigen CE/RED.

**Criterio de parada:** sin ensayo de distorsión y caída, no se vende.
**Decisión:** compilar para preventa; producir tras certificación.
