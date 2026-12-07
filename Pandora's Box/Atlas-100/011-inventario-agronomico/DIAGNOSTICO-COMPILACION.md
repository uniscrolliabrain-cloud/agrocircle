# 011 · Inventario agronómico — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** base de datos de rendimientos por especie y condiciones de cultivo, con procedencia e incertidumbre.
**Arquetipo:** datos/software agro · **Mercado:** técnicos de campo y agrónomos · **Veredicto:** COMPILABLE HOY.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-011` |
| operationKey | `op-2026-011-k11` |
| nombre | AgroInventario |
| dominio | `agroinventario.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+011@agntiapro.com` |

## 2. Bundle V1 (2/3/1)

- **Personas:** curaduría de datos (`datos+011@`) y soporte analítico (`soporte+011@`).
- **Membresías:** owner, admin y member; tercera cuenta de auditoría de fuentes.
- **Automatización:** `cron` mensual → actualización de series y aviso de fuente caducada.
- **Conexiones:** `dataset-clima` (dataset), `dataset-precios` (dataset), `stripe` (api_key).

## 3. Perfil comercial

- **Oferta:** consulta de rendimientos con rango, procedencia y nivel de confianza; API e informes.
- **ICP:** agrónomos, promotores y cooperativas que necesitan una referencia antes de invertir.
- **Precios (hipótesis):** consulta básica gratis; Pro 39 €/mes; API 199 €/mes.
- **Tono:** estadístico y escéptico; cada cifra con n y fuente.
- **Límites:** no prometer rendimiento futuro; no usar datos de clientes sin consentimiento.

## 4. Modelo de negocio

Entidades: `especie`, `condición`, `registro-cosecha`, `fuente`, `informe`, `suscripción`.
Estados: cargado → validado → publicado → obsoleto.
Relaciones: especie 1-N registro; condición 1-N registro; fuente 1-N registro; registro 1-N informe.
**Desvío:** el schema fijo no cubre registro ni fuente; se resuelve con documento + RAG.

## 5. Operación

1. `sop-fuente` (manual): origen, licencia, fecha y cobertura.
2. `sop-normalizacion` (manual): unidades, n, outliers y versión.
3. `sop-informe` (manual): consulta, rango y revisión humana.

Automatización: actualización mensual con marca de obsolescencia a los 90 días.

## 6. Conocimiento y agentes

- Docs: diccionario de variables, política de fuentes y límites del dato.
- Memorias: oferta, ICP, precios y límites.
- Skill: `consulta-rendimiento`.
- Agentes: curador de datos y analista.

## 7. Simulación

`plan` 2/3/1 con tres conexiones; `apply` crea tenant y SOPs; `check` completo. La base se indexa como documentos versionados; no hay migración de datos propia.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | registro/fuente fuera |
| SOPs | OK | — |
| Canales | OK | Stripe por referencia |
| Legal | RIESGO | licencias de datos y sesgo |

## 9. Riesgos y decisión

1. **Licencias:** un dataset comprado no siempre permite redistribuir; hay que separar uso interno y venta.
2. **Sesgo:** los registros disponibles sobrerrepresentan fincas grandes y tecnificadas.
3. **Obsolescencia:** un rendimiento sin fecha es un pasivo; la marca de caducidad es obligatoria.

**Criterio de parada:** si una serie no tiene fuente y n verificables, no se publica.
**Decisión:** compilar ya; es un negocio de datos puro, sin operación física.
