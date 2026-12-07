# 033 · Reciclaje de cartón — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** recuperar y transformar cartón en envases y piezas con trazabilidad de lote.
**Arquetipo:** circular industrial · **Mercado:** comercios · **Veredicto:** COMPILABLE CON EXTENSIÓN.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-033` |
| operationKey | `op-2026-033-g33` |
| nombre | Reciclaje de Cartón |
| dominio | `carton.agntiapro.com` |
| zona | `ES` |
| owner | `owner+033@agntiapro.com` |

## 2. Bundle V1

- **Personas:** dirección de planta (`planta+033@`) y logística inversa (`logistica+033@`).
- **Membresías:** owner, admin y member; tercera cuenta de comercio.
- **Automatización:** `cron` semanal → recogida, lote y stock.
- **Conexiones:** `google-maps` (api_key), `dataset-residuos` (dataset), `stripe` (api_key).

## 3. Perfil comercial

- **Oferta:** recogida de cartón y fabricación de envases o protectores a medida.
- **ICP:** comercios de barrio, ecommerce pequeño y eventos.
- **Precios (hipótesis):** recogida 25 €/visita; envase 0,60 €; lote 120 €.
- **Tono:** práctico y local; sin prometer precio de residuo.
- **Límites:** no recoger cartón contaminado; no vender envase en contacto alimentario sin certificado.

## 4. Modelo de negocio

Entidades: `comercio`, `recogida`, `lote`, `envase`, `pedido`, `merma`.
Estados: solicitado → recogido → clasificado → transformado → entregado.
**Desvío:** el schema fijo no cubre recogida ni lote.

## 5. Operación

1. `sop-recogida` (manual): ruta, cantidad y contaminación.
2. `sop-clasificacion` (manual): tipo, humedad y rechazo.
3. `sop-envase` (manual): corte, montaje y pedido.

Automatización: ruta semanal y aviso de lote sin transformar.

## 6. Conocimiento y agentes

- Docs: catálogo de envases, protocolo de recogida y límites de uso.
- Memorias: oferta, ICP, precios y límites.
- Skill: `ficha-envase`.
- Agentes: agente de planta y agente de ruta.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. La nave y la autorización de residuos quedan fuera.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | recogida/lote |
| SOPs | OK | — |
| Legal | RIESGO | residuos y contacto alimentario |

## 9. Riesgos y decisión

1. **Contaminación:** cartón con grasa o plástico arruina el lote y obliga a rechazar el origen.
2. **Ruta:** recoger poco por km no paga la visita; hay que agrupar comercios.
3. **Alimentario:** un envase reciclado en contacto con comida exige migración controlada.

**Criterio de parada:** si el lote supera el 10 % de rechazo, se cambia de proveedor.
**Decisión:** compilar para rutas y catálogo; transformar solo con nave y control de calidad.
