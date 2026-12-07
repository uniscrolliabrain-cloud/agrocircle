# Diagnósticos de compilación — Atlas-100

**Fecha:** 2026-12-07 · **Rama:** `diagnosticos-pandora` · **Alcance:** 100 ideas de `Pandora's Box/Atlas-100` (se excluye el repo vacío `agro-circle`, sin documentación).

## Qué es este trabajo

Cada idea se somete a una **simulación de compilación como tenant de Agntia Pro**: se traduce su documentación (concepto, fundación, onepager y prompt de construcción) a una ficha de alta, se prueba contra el contrato real `VERTICAL_SLICE_BUNDLE_V1` descrito en `ALTA-TENANT-AGNTIAPRO.md` y se emite un veredicto con huecos, riesgos y decisión.

No se ha ejecutado `provision:slice`, no se ha creado ningún tenant real y no se ha contactado con clientes. Es un diagnóstico documental y de contrato.

## Escala de veredicto

- **COMPILABLE HOY** — la idea es digital o de servicio; encaja en 2 personas, 3 membresías y 1 automatización; las entidades caben en `lead/client/invoice/call` o se resuelven con SOPs.
- **COMPILABLE CON EXTENSIÓN** — el tenant se crea, pero la operación real exige entidades, permisos o canales que el contrato V1 no cubre (físico, hardware, sanidad, residuos, certificación).
- **NO COMPILABLE AÚN** — existe un bloqueo jurídico, financiero o de licencia que impide operar aunque el tenant se cree.

## Estructura de cada ficha

1. Ficha de tenant (slug, operationKey, dominio, zona, owner).
2. Encaje en el bundle V1 (2/3/1) y desvíos.
3. Perfil comercial (oferta, ICP, precios, tono, límites).
4. Modelo de negocio (entidades, estados, relaciones).
5. Operación (3 SOPs + 1 automatización).
6. Conocimiento y agentes.
7. Simulación `plan → apply → check`.
8. Diagnóstico por aspecto.
9. Riesgos, criterio de parada y decisión.

## Reglas

- Los precios son **hipótesis de simulación**, no tarifas aprobadas; se derivan de la monetización fundacional de cada `FUNDACION.md`.
- Los emails con `+NNN` son marcadores de posición; el alta real exige cuentas verificadas.
- Los secretos nunca entran en el bundle: las conexiones son referencias (`oauth`, `api_key`, `dataset`).
- Si una ficha y el contrato discrepan, manda el contrato y se anota el hueco.
- Los diagnósticos se commitean en lotes de cinco.
