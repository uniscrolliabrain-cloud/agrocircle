# 044 · Gafas inteligentes modulares — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** adaptar gafas existentes con módulos extraíbles de interacción y audio.
**Arquetipo:** hardware wearable · **Mercado:** usuarios y ópticas · **Veredicto:** COMPILABLE CON EXTENSIÓN.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-044` |
| operationKey | `op-2026-044-r44` |
| nombre | Gafas Modulares |
| dominio | `gafas.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+044@agntiapro.com` |

## 2. Bundle V1

- **Personas:** producto (`producto+044@`) y óptica (`optica+044@`).
- **Membresías:** owner, admin y member; tercera cuenta de calidad.
- **Automatización:** `cron` semanal → compatibilidad, pedidos y garantía.
- **Conexiones:** `stripe` (api_key), `dataset-monturas` (dataset), `whatsapp` (api_key).

## 3. Perfil comercial

- **Oferta:** kit de módulos de audio e interacción para monturas compatibles, con lista verificada.
- **ICP:** usuarios de gafas y ópticas que quieren añadir función sin comprar gafas nuevas.
- **Precios (hipótesis):** kit 79 €; módulo audio 49 €; instalación 15 €.
- **Tono:** claro con la compatibilidad; sin prometer visión aumentada.
- **Límites:** no interferir con la prescripción óptica; no vender sin certificación.

## 4. Modelo de negocio

Entidades: `montura`, `módulo`, `compatibilidad`, `pedido`, `instalación`, `garantía`.
Estados: diseño → prototipo → compatibilidad → venta → soporte.
**Desvío:** el schema fijo no cubre montura ni módulo.

## 5. Operación

1. `sop-compatibilidad` (manual): medidas, anclaje y peso.
2. `sop-piloto` (manual): uso, audio y fatiga.
3. `sop-venta` (manual): pedido, instalación y garantía.

Automatización: aviso semanal de monturas no verificadas.

## 6. Conocimiento y agentes

- Docs: lista de monturas, BOM y guía de instalación.
- Memorias: oferta, ICP, precios y límites.
- Skill: `verificar-montura`.
- Agentes: agente de producto y agente óptico.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. La fabricación y el ensayo quedan fuera.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | montura/módulo |
| SOPs | OK | — |
| Legal | RIESGO | CE, radio y responsabilidad óptica |

## 9. Riesgos y decisión

1. **Óptica:** un módulo mal montado puede dañar la lente o la montura; la instalación debe ser profesional.
2. **Peso:** añadir audio desequilibra las gafas y reduce su uso.
3. **Certificación:** radio y batería exigen CE; sin ello no hay venta.

**Criterio de parada:** sin lista de compatibilidad y ensayo de fatiga, no se vende.
**Decisión:** compilar para compatibilidad y preventa; producir tras certificación.
