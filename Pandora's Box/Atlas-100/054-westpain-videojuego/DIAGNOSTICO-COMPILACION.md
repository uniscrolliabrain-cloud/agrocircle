# 054 · Westpain videojuego — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md` y dossier `002-INTELBESTIAL-WESTPAIN-DOSSIER.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** videojuego/mundo digital de Westpain que conecta humor, arte, empresas y aprendizaje.
**Arquetipo:** videojuego/edutainment · **Mercado:** jugadores y clientes · **Veredicto:** COMPILABLE HOY.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-054` |
| operationKey | `op-2026-054-b54` |
| nombre | Westpain |
| dominio | `westpain.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+054@agntiapro.com` |

## 2. Bundle V1

- **Personas:** dirección creativa (`creativa+054@`) y live ops (`liveops+054@`).
- **Membresías:** owner, admin y member; tercera cuenta de comunidad.
- **Automatización:** `cron` semanal → evento, contenido y métricas.
- **Conexiones:** `stripe` (api_key), `llm-provider` (api_key), `dataset-contenido` (dataset).

## 3. Perfil comercial

- **Oferta:** mundo jugable con misiones, empresas simuladas y capa educativa; acceso gratuito y cosméticos.
- **ICP:** jugadores curiosos, estudiantes y empresas que quieren un escaparate.
- **Precios (hipótesis):** gratis; pase 5 €/mes; empresa 250 €/mes.
- **Tono:** lúdico y crítico; sin confundir simulación con realidad.
- **Límites:** no prometer ingresos reales; no usar datos de jugadores sin consentimiento.

## 4. Modelo de negocio

Entidades: `mundo`, `misión`, `personaje`, `empresa-simulada`, `suscripción`, `evento`.
Estados: borrador → publicado → activo → archivado.
**Desvío:** el schema fijo no cubre mundo ni misión; se modela con contenido y documentos.

## 5. Operación

1. `sop-contenido` (manual): misión, narrativa y límites.
2. `sop-evento` (manual): calendario, recompensa y comunicación.
3. `sop-comunidad` (manual): moderación, reporte y sanción.

Automatización: resumen semanal de retención, eventos y reportes.

## 6. Conocimiento y agentes

- Docs: biblia del mundo, guía de moderación y política de datos.
- Memorias: oferta, ICP, precios y límites.
- Skill: `brief-mision`.
- Agentes: agente creativo y agente de comunidad.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. El motor del juego y la tienda quedan fuera; el tenant gestiona operación y contenido.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | mundo/misión |
| SOPs | OK | — |
| Legal | RIESGO | menores, pagos y propiedad intelectual |

## 9. Riesgos y decisión

1. **Menores:** si hay acceso infantil, la verificación de edad y la publicidad cambian por completo.
2. **Simulación vs realidad:** un jugador puede creer que la empresa simulada genera ingresos; hay que rotularlo.
3. **Coste IA:** un mundo con NPC conversacionales puede arruinar el margen por jugador.

**Criterio de parada:** si el coste de IA por sesión supera el ingreso medio, se limita el uso.
**Decisión:** compilar ya como operación de contenido; el motor se desarrolla aparte.
