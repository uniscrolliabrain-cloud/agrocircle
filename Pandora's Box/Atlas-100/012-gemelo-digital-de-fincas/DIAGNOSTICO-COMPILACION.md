# 012 · Gemelo digital de fincas — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** representación geográfica de parcelas y recursos productivos con capas editables y exportación.
**Arquetipo:** software geoespacial · **Mercado:** propietarios y técnicos · **Veredicto:** COMPILABLE HOY.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-012` |
| operationKey | `op-2026-012-l12` |
| nombre | Gemelo de Fincas |
| dominio | `fincas.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+012@agntiapro.com` |

## 2. Bundle V1

- **Personas:** producto geoespacial (`producto+012@`) y soporte de datos (`soporte+012@`).
- **Membresías:** owner, admin y member; tercera cuenta de validación.
- **Automatización:** `cron` semanal → copia y verificación de capas.
- **Conexiones:** `google-maps` (api_key), `stripe` (api_key), `dataset-catastro` (dataset).

## 3. Perfil comercial

- **Oferta:** mapa editable de una parcela con capas de suelo, agua, pendiente y activos; export GeoJSON/PDF.
- **ICP:** propietarios rurales y técnicos que preparan un proyecto.
- **Precios (hipótesis):** 1 finca 49 €/mes; 10 fincas 199 €/mes; plan estudio a medida.
- **Tono:** visual y verificable; sin precisión que no exista.
- **Límites:** no certificar linderos ni sustituir catastro; declarar resolución y fuente.

## 4. Modelo de negocio

Entidades: `finca`, `parcela`, `capa`, `recinto`, `activo`, `export`.
Estados: borrador → digitalizado → validado → exportado.
Relaciones: finca 1-N parcela; parcela 1-N capa; capa 1-N recinto; parcela 1-N activo.
**Desvío:** el schema fijo no cubre geografía; se usa documento + almacenamiento de ficheros.

## 5. Operación

1. `sop-levantamiento` (manual): fuentes, límites y resolución.
2. `sop-capas` (manual): suelo, agua, pendiente y activos.
3. `sop-export` (manual): revisión, formato y entrega.

Automatización: copia semanal y aviso de capa sin actualizar.

## 6. Conocimiento y agentes

- Docs: guía de capas, fuentes cartográficas y política de precisión.
- Memorias: oferta, ICP, precios y límites.
- Skill: `validar-geometria`.
- Agentes: agente de producto y agente de soporte.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. Los ficheros geoespaciales van a `dataDir/tenants/<slug>/files`; no hay entidad geoespacial en el schema.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | capa/recinto fuera |
| SOPs | OK | — |
| Canales | OK | mapas por API |
| Legal | RIESGO | catastro y datos de terceros |

## 9. Riesgos y decisión

1. **Precisión:** un mapa bonito no es un levantamiento topográfico; la UI debe declarar resolución.
2. **Catastro:** superponer datos oficiales exige respetar condiciones de uso.
3. **Propiedad:** las capas del cliente son suyas; exportar y borrar deben estar garantizados.

**Criterio de parada:** si el cliente exige validez legal de linderos, se deriva a topógrafo.
**Decisión:** compilar ya, con la precisión como límite explícito.
