# 040 · Orquestador de cómputo renovable — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** software que mueve cargas de cómputo hacia momentos y lugares con energía renovable disponible.
**Arquetipo:** software de infraestructura · **Mercado:** operadores de infraestructura · **Veredicto:** COMPILABLE HOY.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-040` |
| operationKey | `op-2026-040-n40` |
| nombre | Orquestador Renovable |
| dominio | `orquestador.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+040@agntiapro.com` |

## 2. Bundle V1

- **Personas:** producto (`producto+040@`) y fiabilidad (`sre+040@`).
- **Membresías:** owner, admin y member; tercera cuenta de cliente.
- **Automatización:** `cron` horario → ventana de energía y cola de trabajos.
- **Conexiones:** `dataset-energia` (dataset), `cloud-provider` (api_key), `stripe` (api_key).

## 3. Perfil comercial

- **Oferta:** planificador de cargas por precio y huella, con API y panel de ahorro.
- **ICP:** operadores de cómputo, labs y empresas con cargas diferibles.
- **Precios (hipótesis):** 99 €/mes hasta 10 nodos; 399 €/mes; enterprise.
- **Tono:** técnico y cuantificado; sin prometer ahorro sin datos.
- **Límites:** no mover cargas críticas sin aprobación; no exponer credenciales del cliente.

## 4. Modelo de negocio

Entidades: `carga`, `ventana`, `nodo`, `política`, `ejecución`, `ahorro`.
Estados: encolada → planificada → ejecutando → completada → fallida.
**Desvío:** el schema fijo no cubre carga ni ventana; se modela con documentos y configuración.

## 5. Operación

1. `sop-onboarding` (manual): nodos, credenciales y políticas.
2. `sop-planificacion` (manual): ventana, coste y riesgo.
3. `sop-incidencia` (manual): fallo, reintento y aviso.

Automatización: reevaluación horaria de la cola según energía y precio.

## 6. Conocimiento y agentes

- Docs: API, política de seguridad y guía de cargas diferibles.
- Memorias: oferta, ICP, precios y límites.
- Skill: `planificar-carga`.
- Agentes: agente de producto y agente SRE.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. El acceso a nubes y energía se referencia; los secretos los pone el operador.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | carga/ventana |
| SOPs | OK | — |
| Legal | OK | software, sin operación física |

## 9. Riesgos y decisión

1. **Credenciales:** el cliente entrega acceso a su nube; el diseño debe usar roles mínimos y rotación.
2. **Fallo:** mover una carga crítica puede romper un SLA; la política debe excluirlas.
3. **Ahorro:** sin medición base, el cliente no puede verificar el resultado.

**Criterio de parada:** si no hay línea base de consumo, no se promete porcentaje de ahorro.
**Decisión:** compilar ya; es software puro y el más cercano al kernel de Agntia.
