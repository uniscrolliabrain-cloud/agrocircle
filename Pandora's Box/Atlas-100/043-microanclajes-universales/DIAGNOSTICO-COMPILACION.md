# 043 · Microanclajes universales — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** sistema de correas y anclajes para trasladar módulos entre accesorios, con patrón abierto.
**Arquetipo:** hardware/componente · **Mercado:** fabricantes y consumidores · **Veredicto:** COMPILABLE CON EXTENSIÓN.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-043` |
| operationKey | `op-2026-043-q43` |
| nombre | Microanclajes |
| dominio | `anclajes.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+043@agntiapro.com` |

## 2. Bundle V1

- **Personas:** ingeniería mecánica (`mecanica+043@`) y licencias (`licencias+043@`).
- **Membresías:** owner, admin y member; tercera cuenta de calidad.
- **Automatización:** `cron` mensual → patentes, licencias y pedidos.
- **Conexiones:** `stripe` (api_key), `dataset-proveedores` (dataset), `google-sheets` (oauth).

## 3. Perfil comercial

- **Oferta:** kit de anclajes con tolerancia publicada y licencia del patrón para fabricantes.
- **ICP:** fabricantes de accesorios y makers.
- **Precios (hipótesis):** kit 19 €; licencia 2.500 €/año; prototipo 400 €.
- **Tono:** mecánico y abierto; sin prometer compatibilidad universal real.
- **Límites:** no licenciar sin revisar patentes; no vender tolerancia sin ensayo.

## 4. Modelo de negocio

Entidades: `patrón`, `kit`, `licencia`, `fabricante`, `pedido`, `ensayo`.
Estados: diseño → prototipo → patente → licencia → producción.
**Desvío:** el schema fijo no cubre patrón ni licencia.

## 5. Operación

1. `sop-patron` (manual): geometría, tolerancia y material.
2. `sop-ensayo` (manual): ciclos, carga y desgaste.
3. `sop-licencia` (manual): alcance, precio y contrato.

Automatización: revisión mensual de licencias y pedidos de kit.

## 6. Conocimiento y agentes

- Docs: plano del patrón, guía de ensayo y contrato de licencia.
- Memorias: oferta, ICP, precios y límites.
- Skill: `ficha-patron`.
- Agentes: agente mecánico y agente de licencias.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. La patente y la fabricación quedan fuera.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | patrón/licencia |
| SOPs | OK | — |
| Legal | RIESGO | patentes y tolerancias |

## 9. Riesgos y decisión

1. **Patente:** publicar el patrón sin protección permite copia; hay que decidir abierto o registrado.
2. **Tolerancia:** un anclaje que falla rompe el módulo y la confianza.
3. **Compatibilidad:** «universal» es una promesa fuerte; debe limitarse a medidas publicadas.

**Criterio de parada:** sin ensayo de ciclos y revisión de patentes, no se licencia.
**Decisión:** compilar para licencias y pedidos; fabricar tras validar tolerancia.
