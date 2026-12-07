# 052 · Sistema operativo wearable — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** capa de sistema operativo para wearables modulares: módulos, permisos y continuidad.
**Arquetipo:** software embebido · **Mercado:** fabricantes · **Veredicto:** COMPILABLE HOY.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-052` |
| operationKey | `op-2026-052-z52` |
| nombre | Wearable OS |
| dominio | `wearableos.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+052@agntiapro.com` |

## 2. Bundle V1

- **Personas:** arquitectura (`arquitectura+052@`) y developer relations (`devrel+052@`).
- **Membresías:** owner, admin y member; tercera cuenta de licencia.
- **Automatización:** `cron` semanal → versiones, SDK y soporte.
- **Conexiones:** `stripe` (api_key), `github` (oauth), `dataset-fabricantes` (dataset).

## 3. Perfil comercial

- **Oferta:** SDK y runtime para que un fabricante conecte módulos con permisos y actualizaciones.
- **ICP:** fabricantes de wearables y estudios de hardware.
- **Precios (hipótesis):** licencia 4.900 €/año; soporte 900 €/mes; piloto 1.500 €.
- **Tono:** técnico y abierto; sin prometer compatibilidad total.
- **Límites:** no acceder a datos sin permiso; no bloquear la salida del usuario.

## 4. Modelo de negocio

Entidades: `fabricante`, `dispositivo`, `módulo`, `sdk`, `licencia`, `incidencia`.
Estados: evaluación → piloto → licencia → producción → soporte.
**Desvío:** el schema fijo no cubre licencia ni dispositivo.

## 5. Operación

1. `sop-piloto` (manual): hardware, SDK y casos.
2. `sop-licencia` (manual): alcance, precio y soporte.
3. `sop-incidencia` (manual): bug, parche y comunicación.

Automatización: seguimiento semanal de versiones y tickets.

## 6. Conocimiento y agentes

- Docs: SDK, modelo de permisos y guía de integración.
- Memorias: oferta, ICP, precios y límites.
- Skill: `integracion-sdk`.
- Agentes: agente de arquitectura y agente de soporte.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. El repo y la licencia se referencian; no hay secretos en el bundle.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | licencia/dispositivo |
| SOPs | OK | — |
| Legal | OK | software, con contratos de licencia |

## 9. Riesgos y decisión

1. **Fragmentación:** cada fabricante tiene hardware distinto; el SDK debe abstraer sin prometer milagros.
2. **Seguridad:** un wearable comprometido expone datos de salud; el modelo de permisos es crítico.
3. **Soporte:** un fabricante pequeño no paga soporte; la licencia debe incluir un mínimo.

**Criterio de parada:** sin un piloto con hardware real y contrato, no se publica el SDK.
**Decisión:** compilar ya; es software puro con un piloto de fabricante.
