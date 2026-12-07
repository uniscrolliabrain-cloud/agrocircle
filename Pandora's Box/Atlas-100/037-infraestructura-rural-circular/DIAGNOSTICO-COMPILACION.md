# 037 · Infraestructura rural circular — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** pequeñas obras rurales con materiales recuperados: caminos, cubiertas y almacenes.
**Arquetipo:** construcción rural · **Mercado:** municipios y propietarios · **Veredicto:** COMPILABLE CON EXTENSIÓN.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-037` |
| operationKey | `op-2026-037-k37` |
| nombre | Infraestructura Circular |
| dominio | `infraestructura.agntiapro.com` |
| zona | `ES` |
| owner | `owner+037@agntiapro.com` |

## 2. Bundle V1

- **Personas:** dirección de obra (`obra+037@`) y producción de material (`material+037@`).
- **Membresías:** owner, admin y member; tercera cuenta de municipio.
- **Automatización:** `cron` semanal → avance de tajo y material.
- **Conexiones:** `google-maps` (api_key), `dataset-materiales` (dataset), `stripe` (api_key).

## 3. Perfil comercial

- **Oferta:** obra pequeña con material recuperado, presupuesto cerrado y seguimiento.
- **ICP:** municipios rurales y propietarios con caminos o cubiertas deterioradas.
- **Precios (hipótesis):** diagnóstico 600 €; obra piloto 6.000 €; mantenimiento 200 €/mes.
- **Tono:** constructivo y prudente; sin prometer resistencia no ensayada.
- **Límites:** no ejecutar sin licencia; no usar material sin ficha técnica.

## 4. Modelo de negocio

Entidades: `obra`, `tramo`, `material`, `presupuesto`, `parte`, `certificado`.
Estados: diagnóstico → presupuesto → licencia → ejecución → recepción.
**Desvío:** el schema fijo no cubre obra ni parte; se modela con documentos.

## 5. Operación

1. `sop-diagnostico` (manual): estado, acceso y necesidad.
2. `sop-presupuesto` (manual): material, mano de obra y plazo.
3. `sop-obra` (manual): parte, seguridad y recepción.

Automatización: parte semanal de avance y desviación de coste.

## 6. Conocimiento y agentes

- Docs: catálogo de soluciones, fichas de material y protocolo de obra.
- Memorias: oferta, ICP, precios y límites.
- Skill: `parte-obra`.
- Agentes: agente de obra y agente de material.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. La licencia y la dirección facultativa quedan fuera.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | obra/parte |
| SOPs | OK | — |
| Legal | BLOQUEO | licencia, dirección y seguridad |

## 9. Riesgos y decisión

1. **Licencia:** una obra sin permiso puede ser demolida y sancionada.
2. **Material:** lo recuperado no tiene garantía; sin ensayo no se usa en elemento portante.
3. **Seguridad:** zanjas y cubiertas exigen plan y seguro.

**Criterio de parada:** sin licencia, dirección facultativa y seguro, no se moviliza obra.
**Decisión:** compilar para presupuesto y seguimiento; ejecutar solo con contratista habilitado.
