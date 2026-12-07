# 085 · Akasha — iniciación narrativa — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md` y dossier Intelbestial. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** aventura opcional de iniciación ficticia en el templo Delfos, con progresión y salida.
**Arquetipo:** narrativa interactiva · **Mercado:** jugadores · **Veredicto:** COMPILABLE HOY.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-085` |
| operationKey | `op-2026-085-g85` |
| nombre | Akasha |
| dominio | `akasha.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+085@agntiapro.com` |

## 2. Bundle V1

- **Personas:** narrativa (`narrativa+085@`) y comunidad (`comunidad+085@`).
- **Membresías:** owner, admin y member; tercera cuenta de moderación.
- **Automatización:** `cron` semanal → progreso, eventos y reportes.
- **Conexiones:** `llm-provider` (api_key), `stripe` (api_key), `dataset-contenido` (dataset).

## 3. Perfil comercial

- **Oferta:** misión narrativa breve que desbloquea herramientas de archivo sin restringir acceso real.
- **ICP:** jugadores y creadores que exploran el universo Intelbestial.
- **Precios (hipótesis):** gratis; pase 4 €; pack narrativo 12 €.
- **Tono:** mítico y lúdico; la iniciación es ficción, no estatus real.
- **Límites:** no bloquear funciones reales tras el juego; no usar datos personales.

## 4. Modelo de negocio

Entidades: `misión`, `capítulo`, `personaje`, `jugador`, `progreso`, `recompensa`.
Estados: disponible → en curso → completado → archivado.
**Desvío:** el schema fijo no cubre misión ni progreso.

## 5. Operación

1. `sop-capítulo` (manual): guion, duración y salida.
2. `sop-progreso` (manual): requisito, desbloqueo y registro.
3. `sop-comunidad` (manual): moderación y reporte.

Automatización: resumen semanal de finalización y reportes.

## 6. Conocimiento y agentes

- Docs: biblia narrativa, guía de moderación y política de datos.
- Memorias: oferta, ICP, precios y límites.
- Skill: `brief-capitulo`.
- Agentes: agente narrativo y agente de comunidad.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. El motor narrativo se distribuye aparte.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | misión/progreso |
| SOPs | OK | — |
| Legal | OK | ficción y datos mínimos |

## 9. Riesgos y decisión

1. **Exclusión:** si el juego desbloquea funciones reales, quien no juega queda fuera; debe ser cosmético.
2. **Menores:** la narrativa puede atraer público joven; moderación obligatoria.
3. **Continuidad:** un final sin cierre deja al jugador; el capítulo debe cerrar.

**Criterio de parada:** si la narrativa bloquea una función de pago, se rediseña.
**Decisión:** compilar ya como contenido opcional.
