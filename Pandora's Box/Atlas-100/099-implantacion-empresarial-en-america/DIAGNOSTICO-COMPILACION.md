# 099 · Implantación empresarial en América — diagnóstico de compilación

> Fuente: `01-CONCEPTO.md`, `FUNDACION.md`, `ONEPAGER.md`, `02-PROMPT-CONSTRUCCION.md`. Simulación sobre `VERTICAL_SLICE_BUNDLE_V1`.

**Idea:** ayudar a empresas europeas a evaluar su implantación en América con plan, costes y socios. tratos.
**Arquetipo:** consultoría internacional · **Mercado:** empresas europeas · **Veredicto:** COMPILABLE CON EXTENSIÓN.

## 1. Ficha de tenant

| Campo | Valor |
|---|---|
| tenantId | `atlas-099` |
| operationKey | `op-2026-099-u99` |
| nombre | Implantación América |
| dominio | `america.agntiapro.com` |
| zona | `global-digital` |
| owner | `owner+099@agntiapro.com` |

## 2. Bundle V1

- **Personas:** estrategia (`estrategia+099@`) y legal (`legal+099@`).
- **Membresías:** owner, admin y member; tercera cuenta de cliente.
- **Automatización:** `cron` mensual → hitos, permisos y presupuesto.
- **Conexiones:** `google-sheets` (oauth), `stripe` (api_key), `dataset-mercados` (dataset).

## 3. Perfil comercial

- **Oferta:** plan de entrada en dos países con estructura, fiscalidad, socios y criterios de parada.
- **ICP:** pymes europeas con producto validado y ambición americana.
- **Precios (hipótesis):** diagnóstico 1.500 €; plan 4.900 €; acompañamiento 890 €/mes.
- **Tono:** riguroso y local; sin prometer éxito.
- **Límites:** no sustituir abogado local; no firmar por el cliente.

## 4. Modelo de negocio

Entidades: `mercado`, `estructura`, `requisito`, `socio`, `hito`, `riesgo`.
Estados: evaluación → plan → piloto → decisión.
**Desvío:** el schema fijo no cubre mercado ni estructura.

## 5. Operación

1. `sop-mercado` (manual): demanda, canal y competencia.
2. `sop-estructura` (manual): fiscal, laboral y datos.
3. `sop-plan` (manual): coste, hito y parada.

Automatización: revisión mensual de supuestos y permisos.

## 6. Conocimiento y agentes

- Docs: guía por país, checklist legal y plantilla de plan.
- Memorias: oferta, ICP, precios y límites.
- Skill: `ficha-pais`.
- Agentes: agente de estrategia y agente legal.

## 7. Simulación

`plan` 2/3/1; `apply` crea tenant y SOPs; `check` completo. La constitución y los contratos locales quedan fuera.

## 8. Diagnóstico

| Aspecto | Estado | Nota |
|---|---|---|
| Identidad | OK | — |
| Perfil | OK | — |
| Ontología | HUECO | — |
| Business schema | HUECO | mercado/estructura |
| SOPs | OK | — |
| Legal | BLOQUEO | fiscal, laboral y datos por país |

## 9. Riesgos y decisión

1. **Estructura:** una sucursal mal elegida duplica impuestos; se necesita asesor local.
2. **Datos:** transferir datos a América exige garantías y contratos.
3. **Promesa:** el plan no sustituye la ejecución ni el socio.

**Criterio de parada:** sin asesor local y cliente financiando el piloto, no se ejecuta.
**Decisión:** compilar para diagnóstico y plan; ejecutar con socios locales.
