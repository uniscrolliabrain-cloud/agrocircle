# 055 · Gemelo digital de España — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md` y dossier `002-INTELBESTIAL-WESTPAIN-DOSSIER.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** representación navegable del territorio, la economía y las empresas de España como mundo digital.
**Arquetipo:** datos/visualización · **Mercado:** creadores · **Veredicto:** COMPILABLE HOY (con licencias de datos).

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-055` |
| operationKey | `op-2026-055-c55` |
| nombre | Gemelo de España |
| dominio | `espana.agntiapro.com` |
| zona | `ES` |
| owner | `owner+055@agntiapro.com` |

## 2. Bundle V1

- **Personas:** datos (`datos+055@`) y producto (`producto+055@`).
- **Membresías:** owner, admin y member; tercera cuenta de fuentes.
- **Automatización:** `cron` mensual → actualización de capas y fuentes.
- **Conexiones:** `dataset-ine` (dataset), `google-maps` (api_key), `stripe` (api_key).

## 3. Perfil comercial

- **Oferta:** mapa navegable con capas de población, empresa, infraestructura y proyectos; API y visualizaciones.
- **ICP:** creadores, medios, consultoras y administraciones.
- **Precios (hipótesis):** visor gratis; API 149 €/mes; licencia de capa a medida.
- **Tono:** documental y verificable; cada capa con fuente y fecha.
- **Límites:** no inventar datos; no usar información personal sin base legal.

## 4. Modelo de negocio

Entidades: `capa`, `fuente`, `municipio`, `indicador`, `visualización`, `licencia`.
Estados: importada → validada → publicada → obsoleta.
**Desvío:** el schema fijo no cubre capa ni indicador.

## 5. Operación

1. `sop-fuente` (manual): origen, licencia y cobertura.
2. `sop-capa` (manual): normalización, geometría y fecha.
3. `sop-publicacion` (manual): revisión, créditos y API.

Automatización: aviso mensual de capa obsoleta o fuente caída.

## 6. Conocimiento y agentes

- Docs: catálogo de capas, política de fuentes y guía de créditos.
- Memorias: oferta, ICP, precios y límites.
- Skill: `validar-capa`.
- Agentes: agente de datos y agente de producto.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. Las capas se indexan como documentos; la API se sirve fuera.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | capa/indicador |
| SOPs | OK | — |
| Legal | RIESGO | licencias y datos personales |

## 9. Riesgos y decisión

1. **Licencias:** las capas oficiales tienen condiciones; revenderlas sin permiso es infracción.
2. **Privacidad:** agregar a nivel municipal es seguro; a nivel de hogar, no.
3. **Obsolescencia:** un gemelo desactualizado es peor que un mapa honesto.

**Criterio de parada:** si una capa no tiene licencia comercial, no se publica.
**Decisión:** compilar ya con capas abiertas y créditos; ampliar solo con permiso.
