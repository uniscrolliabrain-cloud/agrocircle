# Pensamiento Postcuántico — Visual identity & generative art system
Pasada creativa 2 · 2026-12-06 · Especificación propuesta v0.1
Dependencias: PENSAMIENTO-POSTCUANTICO.md (§14–15), 02-ACADEMIA-Y-TENANT-AGNTIAPRO.md, 03-BRAND-STRATEGY-Y-DIRECCION-CREATIVA.md. Leídos los documentos fundacional y de marca en esta iteración. Referencia operativa heredada: plan maestro dogfooding de agente, commit 554652e3c95ecb25d0f56011c1ac535c84621295. No se ha revisado íntegramente esa rama ni localizado un documento específico de creatividad mediante búsqueda de commits.

## 1. Creative territory: The living diagram
La marca es un diagrama que respira. El signo mínimo es el diábolo: dos campos que se encuentran en un foco, sin principio ni final narrativo obligatorio. Su expansión fractal constituye una familia de composiciones, no un logo distinto para cada lección. El contraste entre diseño editorial silencioso y arte óptico dinámico comunica complejidad sin saturar. Referentes conceptuales: museo de arte generativo, editorial científica, estudio de diseño contemporáneo de California. No copiar marcas ni artistas.
Principios: silencio tipográfico; un protagonista geométrico por pieza; complejidad que emerge al acercarse; blanco y negro como polaridades no morales; luz como acontecimiento; precisión en diagramas científicos, libertad explícita en imágenes poéticas.

## 2. Arquitectura del signo
A. Micro: dos curvas o conos enfrentados con cintura central; silueta monocroma, sin gradiente, legible a 16 px.
B. Primario: diábolo de contorno continuo con apertura superior e inferior y foco central opcional; relación alto/ancho propuesta 1.35:1; espacio libre de 1/4 del ancho.
C. Expandido: campos de espirales, intersecciones, órbitas, haces y recursividad; para portadas y motion.
D. Wordmark: pensamiento postcuántico. en minúscula, espaciado natural, una o dos líneas; respetar tilde. Variante formal con mayúsculas en texto corrido. El punto final es opción editorial, no parte obligatoria del nombre legal.
E. Lockups: símbolo + wordmark horizontal; vertical para portadas; símbolo aislado para favicon; monocromo positivo y negativo.
No usar la versión expandida como icono pequeño. No deformar, aplicar sombras arbitrarias, colocar sobre fondos ruidosos ni apropiarse del amplituedro como marca. Antes de registrar, buscar similitudes y disponibilidad de marca.

## 3. Gramática geométrica
| Operador | Forma | Transformación |
|---|---|---|
| foco | punto o cintura | selección, desplazamiento |
| frontera | círculo, curva cerrada | expansión, recorte |
| reflejo | pares de formas | inversión |
| espiral | curva de radio variable | recurrencia y rotación |
| fractal | formas recursivas | cambio de escala |
| acoplamiento | dos campos superpuestos | cruce, fase relativa |
| instantánea | marco o fotograma | congelar, guardar |
| fuego | partículas que se dispersan | disolver y reconfigurar |
| perspectiva | proyección y plano | cambiar punto de vista |
| geometría compositiva | retícula, mandala, teselación | ensamblar, simetrizar |
Estos significados son convenciones artísticas revisables. No corresponden a diagnósticos ni fuerzas físicas nuevas. En el Atlas matemático, figuras y ecuaciones deben ser correctas, citadas y diferenciadas de las piezas libres.

## 4. Sistema paramétrico de arte
Especificación para implementación futura en SVG/Canvas/WebGL según complejidad. Parámetros: seed reproducible; aperture [0.2,1]; waist [0.02,0.3]; twist [-4,4] vueltas; depth entero 0–3; density 4–64; symmetry 1–12; focusX/focusY [-1,1]; phase [0,2π]; paletteId; polarity; time; mode static/motion; reducedMotion.
Superficie visual orientativa: radio r(z)=w+a*abs(z)^p, z en [-1,1], p>0; x=r*cos(theta+twist*pi*z), y=r*sin(theta+twist*pi*z); proyectar a 2D con cámara configurable. Es una parametrización de diseño, no simulación astrofísica. Usar muestras discretas y evitar singularidades. Para recursión aplicar transformación de escala, traslación y rotación a copias con presupuesto máximo de primitivas. Seed y parámetros forman parte del manifiesto del asset. No interpretar cambios de parámetros como mediciones humanas.
Reglas: el micro-logo permanece fijo; los key visuals pueden variar. El sistema debe generar monocromo, espectral, papel, diagrama y partículas. Separar parámetros semánticos elegidos por el usuario de datos reales. Limitar FPS y densidad; congelar fuera de viewport; fallback estático; exportar SVG o PNG, vídeo únicamente cuando se requiera.
Contrato de asset: id, version, kind, seed, params, width, height, palette, motion, alt, origin, sourceRefs, license, author, reviewer, approvalStatus, exportPath. Prohibir publicación de materiales no aprobados.

## 5. Color y design tokens
Propuesta base:
- surface.paper #F5F2EC; surface.ink #141418; neutral.boundary #73747D.
- accent.diffraction #7866E8; accent.coupling #4ECBC1; accent.transform #F2A65A.
- text.onPaper #141418; text.onInk #F5F2EC; estados funcionales accesibles separados del espectro artístico.
Paleta espectral expandible para ilustraciones, no para texto principal. Fondos neutros ocupan la mayor parte del producto; usar un acento por interacción, reservar gradiente para eventos visuales. Comprobar contraste real de texto, botones, foco y diagramas; objetivo WCAG 2.2 AA sujeto a verificación técnica. No depender únicamente del color para transmitir categorías. No afirmar cumplimiento antes de pruebas.
Tokens de espaciado: 4,8,12,16,24,32,48,64,96 px. Radios: 4 para pequeños controles, 12 para paneles, 24 para piezas editoriales; evitar exceso de tarjetas. Líneas 1 px, márgenes generosos, sombras discretas o ninguna. Layout de 12 columnas desktop, 8 tablet, 4 móvil; contenido de lectura 60–75 caracteres aproximados.

## 6. Tipografía y sistema editorial
Propuesta: sans contemporánea (Manrope o Inter, previa revisión de licencia y disponibilidad) para interfaz; serif editorial (Source Serif 4 o equivalente) para ensayos; monoespaciada (IBM Plex Mono o equivalente) para ecuaciones, parámetros y metadatos. No fijar familias hasta pruebas visuales y verificación de licencias. Títulos fluidos 32–64 px desktop, 28–40 móvil; H2 24–32; cuerpo 16–18; caption 12–14; interlineado 1.5–1.7 en lectura. Mantener tildes, símbolos matemáticos y fallback. Las ecuaciones deben disponer de representación textual accesible.
Composición: grandes títulos cortos, bloques de lectura tranquilos, figura protagonista y numeración de lecciones como metadato discreto. No meter todo en cajas ni abusar de degradados.

## 7. Motion language
Secuencia canónica: aparición del foco → apertura de dos embudos → circulación bidireccional de espirales → instantánea → dispersión → nueva composición. No hay ascenso espiritual ni victoria moral. Propuesta de pieza de apertura 8 segundos: 0–1 foco; 1–3 expansión; 3–5 intercambio; 5–5.5 congelación; 5.5–7 dispersión; 7–8 retorno suave. Transiciones UI 150–250 ms, animaciones de estudio 1–4 s controlables. No autoplay de audio; evitar destellos rápidos; pausa disponible y reduced-motion con imagen fija. No animar cada elemento simultáneamente.
Sonido opcional: textura original ambiental discreta y pulsos suaves, sin afirmaciones de frecuencias terapéuticas; silencio predeterminado en campus. Verificar derechos y volumen.

## 8. Aplicaciones por territorio
Academy: fondo papel, retratos naturales de avatares, tipografía editorial, diagrama central por lección.
Lab: fondo carbón, herramientas neutrales, geometría activa, parámetros en mono; vista clara alternativa.
Atlas: papel, índices, láminas numeradas, etiquetas de procedencia y estatus epistémico.
Studio: lienzo amplio, editor mínimo, exportación de obra y variantes.
Journal: portada editorial de arte generativo y textos cortos, sin promesas metafísicas.
Las áreas comparten el mismo sistema, no identidades inconexas. No desarrollar cinco aplicaciones independientes para el piloto.

## 9. Dirección de avatares
Profesores de apariencia adulta y cotidiana, con carácter propio, vestuario contemporáneo sin uniformes de gurú; escenarios de estudio sobrios con objetos y geometrías ligados a la disciplina. Encuadre medio, mirada natural, iluminación lateral suave, voz conversacional. Consistencia de rostro, edad aparente, vestuario base y espacio por personaje; variantes de emoción vinculadas al contenido, no al perfil psicológico del alumno. Declarar avatar IA en ficha y primera interacción. No clonar personas reales sin autorización. Diversidad y accesibilidad sin estereotipos. Producir subtítulos y transcripción revisada. La pasada 4 definirá casting y guiones.

## 10. Promptbook de producción (propuestas, no imágenes generadas)
P01 Hero: "Contemporary experimental design school, solitary sculptural double funnel of translucent optical filaments, recursive spiral reflections converging at a precise central point, restrained spectral iridescence, warm ivory negative space, museum editorial art direction, clean composition, no typography, no zodiac, no guru, no generic galaxy." 16:9 desktop, adaptación 4:5 móvil; área libre de texto.
P02 Diábolo oscuro: "Two opposed funnels of fine luminous curved lines, fractal echoes and counter-rotating swirls, one white pole and one dark aperture, muted violet and teal accents, carbon-black background, mathematical precision as visual metaphor, sparse contemporary generative art, no text." 1:1.
P03 Fotografía que arde: "A suspended translucent rectangular photographic frame disintegrates into branching fine particles in all directions, delicate amber optical traces, restrained editorial installation, quiet background, no literal human combustion, no text." 4:5.
P04 Atlas: "Original geometrical study sheet, clean ivory paper, circles, tessellations and intersecting curves, precise black thin strokes, empty margins, subtle spectral accents, no invented labels, no text." 3:2; para diagramas matemáticos reales usar vectores calculados, no generación libre.
P05 Profesor: "Original fictional adult educator, natural contemporary clothing, relaxed seated posture, modern creative research studio, soft window light, subtle geometric sculpture in background, editorial portrait, direct warm expression, no costume, no text." 4:5; conservar referencia autorizada por personaje.
P06 Lab: "Minimal optical generative art, a single transparent spiral structure with overlapping fields, dark graphite space, fine spectral linework, ample negative space, no UI, no lettering." 16:9.
P07 Journal: "Editorial still life of a glass prism, folded paper and carbon-black geometric sculpture, indirect California daylight, tactile warm ivory surface, thoughtful understated composition, no text." 4:5.
P08 Studio: "Contemporary gallery installation of layered transparent geometric sheets, projected lines and color reflections, playful physical composition, calm museum light, no text." 16:9.
Composición tipográfica posterior en herramienta de diseño. Mantener prompts y seed, revisar artefactos, atribución y derechos. No reutilizar imágenes externas sin licencia.

## 11. Inventario de entregables para producción
B01 logo SVG mono positivo/negativo; B02 wordmark y lockups; B03 favicon 16/32/48 y app icon; B04 tokens JSON/CSS; B05 generador paramétrico con presets; B06 hero estático responsive; B07 motion loop y fallback; B08 6 portadas de territorios/lecciones; B09 plantilla avatar y lower-third; B10 plantilla social 1:1, 4:5, 9:16; B11 plantilla de diapositiva 16:9; B12 lámina de Atlas con etiquetas verificables; B13 certificado propio sin apariencia oficial; B14 guía de accesibilidad y usos incorrectos; B15 manifiesto de assets.
Rutas propuestas dentro de futura carpeta assets/: brand/, tokens/, generative/, editorial/, avatars/, motion/, social/, manifests/. No crear placeholders vacíos. Exportables con nombre estable y versión, sin datos personales. Este documento es especificación, no entrega de esos binarios.

## 12. Flujo de producción en AgntiaPro
Owner aprueba dirección y presupuesto; agente de branding propone variantes; agente de diseño prepara assets; agente de contenidos contextualiza; revisor humano verifica licencias, ciencia y accesibilidad; gestor registra manifiesto y aprueba publicación; agente de marketing consume sólo versiones aprobadas. Estados draft → review → approved → published → retired; cambios requieren nueva versión. Cada ejecución registra tenant_id, actor, versión de prompt, input, output, coste, reviewer y aprobación. Kernel valida permisos y límites, runtime ejecuta, comunicación informa. No presupone disponibilidad actual de todas las integraciones.
SOP visual: recibir brief → elegir preset → producir variantes → comprobar consistencia → revisar → exportar → registrar → publicar con autorización. No usar credenciales de otro tenant.

## 13. Gates
G1 legibilidad monocroma a 16 px y 32 px; G2 reconocimiento de familia entre 5 composiciones; G3 contraste y navegación por teclado en prototipo; G4 ausencia de destellos peligrosos y fallback reduced-motion; G5 determinismo del seed; G6 exportación sin recortes en formatos objetivo; G7 procedencia y licencias completas; G8 diferenciación clara entre geometría formal y metáfora; G9 no presentar docentes IA como personas reales; G10 revisión de fundador. Pruebas pendientes: no hay assets finales ni renderizador implementado.

## 14. Handoff a pasada 3
Diseñar campus con interfaz mínima, experiencia tradicional y conversacional, área de aprendizaje y laboratorio sin saturación, mapas de navegación, estados y recorridos completos. Reutilizar tokens y gramática de este documento. Mantener la gamificación opcional y centrada en competencias. El proyecto sigue fuera de Pandora's Box y el tenant aún no está provisionado.
