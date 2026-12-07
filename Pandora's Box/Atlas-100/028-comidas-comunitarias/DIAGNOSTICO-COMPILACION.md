# 028 · Comidas comunitarias — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** comidas comunitarias con productores locales, logística de evento y trazabilidad alimentaria.
**Arquetipo:** eventos alimentarios · **Mercado:** asociaciones y comercios · **Veredicto:** COMPILABLE CON EXTENSIÓN.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-028` |
| operationKey | `op-2026-028-b28` |
| nombre | Comidas Comunitarias |
| dominio | `comidas.agntiapro.com` |
| zona | `ES` |
| owner | `owner+028@agntiapro.com` |

## 2. Bundle V1

- **Personas:** producción de evento (`produccion+028@`) y seguridad alimentaria (`calidad+028@`).
- **Membresías:** owner, admin y member; tercera cuenta de asociación.
- **Automatización:** `cron` semanal → menú, pedidos y alérgenos.
- **Conexiones:** `stripe` (api_key), `whatsapp` (api_key), `dataset-proveedores` (dataset).

## 3. Perfil comercial

- **Oferta:** comida de temporada para grupos, con menú cerrado, alérgenos y proveedores locales.
- **ICP:** asociaciones, empresas pequeñas y celebraciones comunitarias.
- **Precios (hipótesis):** 18 €/persona; mínimo 20; evento 450 €.
- **Tono:** cercano y riguroso con alérgenos.
- **Límites:** no cocinar sin cocina autorizada; no servir sin ficha de alérgenos.

## 4. Modelo de negocio

Entidades: `evento`, `menú`, `proveedor`, `lote`, `asistente`, `alérgeno`.
Estados: propuesto → confirmado → producido → servido → cerrado.
**Desvío:** el schema fijo no cubre evento ni menú; se modela con `client` y documentos.

## 5. Operación

1. `sop-menú` (manual): temporada, coste y alérgenos.
2. `sop-producción` (manual): cocina, lote, temperatura y merma.
3. `sop-evento` (manual): montaje, servicio y cierre.

Automatización: recordatorio semanal de confirmaciones y alérgenos.

## 6. Conocimiento y agentes

- Docs: recetario, matriz de alérgenos y protocolo de evento.
- Memorias: oferta, ICP, precios y límites.
- Skill: `ficha-menú`.
- Agentes: agente de evento y agente de calidad.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. La cocina y el carné de manipulador quedan fuera.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | evento/menú |
| SOPs | OK | — |
| Legal | BLOQUEO | cocina autorizada y alérgenos |

## 9. Riesgos y decisión

1. **Alérgenos:** un error puede causar una reacción grave; la ficha es obligatoria y verificable.
2. **Cocina:** producir en casa para venta no es legal; hace falta espacio autorizado.
3. **Merma:** un evento cancelado deja comida pagada; la señal debe cubrir el coste.

**Criterio de parada:** sin cocina autorizada, manipulador y matriz de alérgenos, no se sirve.
**Decisión:** compilar para menús y reservas; la producción se externaliza a cocina autorizada.
