# 063 · Escape rooms educativos — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** escape rooms digitales o presenciales para enseñar contenidos curriculares.
**Arquetipo:** edutainment · **Mercado:** equipos educativos · **Veredicto:** COMPILABLE CON EXTENSIÓN (si es presencial).

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-063` |
| operationKey | `op-2026-063-k63` |
| nombre | Escape Rooms Educativos |
| dominio | `escape.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+063@agntiapro.com` |

## 2. Bundle V1

- **Personas:** diseño de juego (`juego+063@`) y didáctica (`didactica+063@`).
- **Membresías:** owner, admin y member; tercera cuenta de centro.
- **Automatización:** `cron` semanal → sesiones, materiales y feedback.
- **Conexiones:** `stripe` (api_key), `google-calendar` (oauth), `dataset-contenido` (dataset).

## 3. Perfil comercial

- **Oferta:** escape room de 45–90 min con retos, pistas, guía docente y evaluación.
- **ICP:** colegios, institutos y formación corporativa.
- **Precios (hipótesis):** digital 190 €; presencial 450 €; licencia centro 890 €/año.
- **Tono:** lúdico y curricular; sin premiar solo la velocidad.
- **Límites:** no usar espacios sin permiso; no encerrar a menores sin supervisión.

## 4. Modelo de negocio

Entidades: `sala`, `reto`, `pista`, `sesión`, `grupo`, `licencia`.
Estados: diseñada → pilotada → publicada → licenciada.
**Desvío:** el schema fijo no cubre sala ni sesión.

## 5. Operación

1. `sop-sala` (manual): retos, pistas y tiempo.
2. `sop-piloto` (manual): grupo, accesibilidad y feedback.
3. `sop-sesión` (manual): montaje, reglas y cierre.

Automatización: resumen semanal de sesiones y satisfacción.

## 6. Conocimiento y agentes

- Docs: guía docente, materiales y protocolo de seguridad.
- Memorias: oferta, ICP, precios y límites.
- Skill: `brief-sala`.
- Agentes: agente de juego y agente didáctico.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. La sala física y el seguro quedan fuera.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | sala/sesión |
| SOPs | OK | — |
| Legal | RIESGO | menores, espacio y seguro |

## 9. Riesgos y decisión

1. **Menores:** una sala presencial exige ratios y supervisión; el encierro puede ser un problema.
2. **Espacio:** usar un aula o local exige permiso y salida accesible.
3. **Currículo:** si el reto no enseña, es solo entretenimiento; la evaluación debe existir.

**Criterio de parada:** si es presencial y no hay seguro y supervisión, no se vende.
**Decisión:** compilar para la versión digital; la presencial se opera con centro aliado.
