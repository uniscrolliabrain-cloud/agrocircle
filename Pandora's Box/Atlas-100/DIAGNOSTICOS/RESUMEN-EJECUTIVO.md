# Resumen ejecutivo — simulación de compilación de las 100 ideas

**Fecha:** 2026-12-07 · **Rama:** `diagnosticos-pandora` · **Alcance:** 100 ideas de `Pandora's Box/Atlas-100`, excluido el repo vacío `agro-circle`.

## Resultado en una frase

Las 100 ideas caben en el contrato `VERTICAL_SLICE_BUNDLE_V1` (2 personas, 3 membresías, 1 automatización), pero solo 49 pueden operar ya sin tocar el producto; 49 necesitan extensión de schema u operación externa; 2 están bloqueadas por regulación financiera.

## Distribución

| Veredicto | Nº | Qué significa |
|---|---|---|
| **HOY** | 49 | Digital o servicio; el tenant se crea y opera con SOPs y documentos. |
| **EXT** | 49 | El tenant se crea, pero la operación real exige entidades, permisos, hardware o certificación. |
| **BLOQ** | 2 | 022 inversión rural y 096 participación comunitaria: captación de dinero de terceros sin vehículo ni licencia. |

## Los cinco huecos que se repiten en las 100 fichas

1. **Business schema fijo** (`lead/client/invoice/call`): no representa parcela, lote, activo, obra, licencia ni sesión. Es el límite nº 1 del catálogo.
2. **Ontología no cargada por tenant:** el runtime lee `clientes/default/ontology.json`; cada idea declara su modelo y no se usa.
3. **RAG manual:** `provision-client` no sube `docs/`; cada tenant necesita `POST /api/files` + `POST /api/rag`.
4. **Sin branding ni dominio por tenant:** el nombre sale del registro; colores, logo y `Host` no enrutan.
5. **Backup incompleto:** copia ficheros, no filas de la base; un tenant real no está protegido.

## Clústeres

- **Agro y territorio (001-030):** 30 ideas; 7 HOY, 22 EXT, 1 BLOQ. El valor está en datos y planificación; el riesgo, en permisos de agua, sanidad y suelo.
- **Circular e industrial (031-040):** 10 ideas; 2 HOY, 8 EXT. Sin autorización de gestor, nave y ensayo no hay operación.
- **Hardware y wearable (041-053):** 13 ideas; 2 HOY, 11 EXT. Certificación CE/RED, batería, moldes y capital antes de la primera venta.
- **Juego, educación y simulación (054-070):** 17 ideas; 16 HOY, 1 EXT. El clúster más compilable; el riesgo es coste de IA, menores y derechos.
- **Empresa agéntica (071-080):** 10 ideas; 7 HOY, 3 EXT. Es el núcleo del producto; el límite es la aprobación humana y el aislamiento de datos.
- **Cultura y conocimiento (081-095):** 15 ideas; 14 HOY, 1 EXT. Bajo riesgo operativo; derechos, consentimiento y fuentes son la obligación.
- **Internacional y financiero (096-100):** 5 ideas; 3 HOY, 1 EXT, 1 BLOQ. La regulación financiera es el único bloqueo duro del catálogo.

## Diez para compilar primero

002 Planificador agroforestal · 011 Inventario agronómico · 018 Formación permacultura · 040 Orquestador renovable · 052 Wearable OS · 060 Puente de materialización · 072 Empresas descargables · 075 Gestión agéntica · 083 Biblios IA · 092 Documentación viva.

Criterio: digital, sin permiso físico, con demanda identificable y obligaciones legales manejables.

## Cinco que no deben lanzarse sin cerrar algo

- **022 y 096:** captación de aportaciones; requieren vehículo y revisión regulatoria.
- **015 cría animal:** licencia ganadera, veterinario y bienestar; solo simulación.
- **034 materiales constructivos:** marcado CE y ensayo acreditado antes de obra.
- **050 cámara personal:** privacidad y grabación; evaluación de impacto antes de vender.

## Recomendación de producto

1. Ampliar el bundle con **packs de schema por sector** (agro, circular, hardware, cultura) sin romper el 2/3/1.
2. Cargar **ontología por tenant** y **branding** desde el registro.
3. Convertir la carga de `docs/` en un paso del compilador, no en un script aparte.
4. Añadir un **gate legal** al `check`: si la idea toca dinero de terceros, sanidad, obra o hardware, el tenant no pasa a `complete` sin checklist firmado.
5. Medir coste de IA por tenant desde el primer día; en 16 ideas de juego y 5 de agentes es el riesgo de margen.

## Límites del estudio

- No se ejecutó `provision:slice` ni se creó ningún tenant real.
- Los precios son hipótesis derivadas de cada `FUNDACION.md`; no son tarifas aprobadas.
- Los diagnósticos son documentales: no se contactó con clientes ni se verificó demanda.
- La numeración y los títulos son los del repositorio; las erratas de los documentos fuente se conservan.
