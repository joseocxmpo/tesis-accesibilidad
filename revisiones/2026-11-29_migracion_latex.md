# Revisión: migración a LaTeX de 07_redaccion/ (cap. 1 y 2, estructura del cap. 3)

Fecha: 2026-11-29. Revisor. Fuente de comparación: `fuentes/tesis_actual/Trabajo de Tesis.pdf`.

## Veredicto: CORREGIR

La migración de los capítulos 1 y 2 es fiel al PDF y la sintaxis LaTeX no muestra errores evidentes. El veredicto es CORREGIR por tres razones: el capítulo 3 no cumple lo pedido (solo tiene títulos), el texto migrado contradice el alcance de CLAUDE.md, y hay citas sin entrada en el .bib.

No se compiló (LaTeX no está instalado). No se abrieron DOI ni URL con WebFetch porque cada dato del .bib coincide con la lista de referencias del PDF. Esa lista es del propio autor y no se verificó contra las fuentes originales.

## Problemas, por gravedad

### 1. Citas

1.1 Citas sin clave en el .bib (compilarán como indefinidas).
- `cap1_introduccion.tex` línea 12: `\parencite{oms2023}` (OMS, 2023).
- `cap1_introduccion.tex` línea 33: `\parencite{w3cwai2012}` (W3C-WAI, 2012).
- `cap2_estado_arte.tex` línea 56: `\parencite{w3cwai2024}` (W3C/WAI, 2024).
- `cap2_estado_arte.tex` línea 90: "(ADA, 1990)" escrita como texto, sin clave.
- Las cuatro están bien detectadas y marcadas con `%REVISAR`; el PDF tampoco las trae en su lista de referencias. Sugerencia: la autora decide si agrega la referencia o corrige la cita. Para w3cwai2024 probablemente se trata de w3cwai2023.
- No encontré otras citas sin respaldo en la lista del PDF. Todas las demás claves usadas existen en el .bib: 41 claves en cap1 y cap2 más `\citeyear`. Verificado una por una.

1.2 No hay fichas ni fuentes aprobadas.
- `investigacion/fichas/` solo tiene `.gitkeep`.
- `investigacion/fuentes_aprobadas.md` está vacío.
- Ninguna cita de los capítulos migrados cumple "existe en una ficha con cita literal".
- Fuentes web citadas sin aprobación registrada: `webaim2026`, `anthropic2026`, `zhang2025`, `overlayfactsheet2024`, `w3cwai_intro`, `w3c2024`, `indeed2026`, `jooble2026`, `onward2026`.
- Es texto previo de la autora, no producido por agentes. Sugerencia: la autora decide si lo da por aprobado, y se anota en `registro/decisiones.md`. Ese archivo también está vacío y no registra "D18", que `main.tex` línea 1 menciona.

1.3 Datos del .bib contra la lista del PDF.
- Sin datos agregados: DOI, páginas, años, autores, volumen y fechas coinciden con el PDF. Los campos que faltan quedaron marcados con `% falta:`.
- `referencias.bib` entradas `w3cwai_intro` (línea 164) y `w3cwai_apg` (línea 380): no tienen `date`. En `@online` biblatex puede avisar o imprimir mal el "s.f.". Sugerencia: probar tras compilar.
- `referencias.bib` entrada `wang2025` (línea 157): `others` imita "et al.". Es fiel al PDF y no inventa datos.

1.4 Referencias solo en cap. 3 a 4 del PDF.
- `ue2016_2102`, `ue2019_882`, `congress1998`, `aiken1985`, `escobar2008`, `brooke1996`, `sauro2011`, `w3cwai_apg`, `indeed2026`, `jooble2026`, `onward2026` no se citan en los capítulos migrados.
- biblatex no las imprimirá en `\printbibliography`. La lista de salida quedará más corta que la del PDF hasta migrar el cap. 3 y el 4. Conviene avisarlo en el README (ya lo menciona parcialmente).

### 2. Alcance (el texto migrado contradice CLAUDE.md)

El texto es fiel al PDF, pero el PDF no respeta el alcance de CLAUDE.md. Esto debe decidirlo la autora antes de seguir migrando.

2.1 Personas con discapacidad como participantes (fuera de alcance según CLAUDE.md).
- `cap1_introduccion.tex` línea 77: "pruebas con personas con discapacidad... su alcance se ajustará a lo que apruebe el comité de ética".
- `cap2_estado_arte.tex` línea 164 (Sprint Review con "usuarios con discapacidad como stakeholders") y línea 78.

2.2 Más de un equipo piloto y plataforma propia.
- `cap1_introduccion.tex` línea 75: "al menos dos equipos... cuatro a seis sprints". CLAUDE.md dice un equipo piloto.
- Línea 51 (objetivo específico 3): plataforma con tablero, canales y "equipo de cinco agentes... integrada con las herramientas que el equipo ya utiliza". CLAUDE.md dice prototipo de hasta tres funciones.
- Línea 73: "cinco roles... Líder de accesibilidad". CLAUDE.md fija tres roles de Scrum (Product Owner, Scrum Master, Developers).
- Línea 44 (objetivo general) y la pregunta principal (línea 60) incluyen "agentes de inteligencia artificial" y costo frente a un especialista. Eso no aparece en el objetivo general de CLAUDE.md.

2.3 Jira.
- El PDF (cap. 4.4.3, que aún no se migró) habla de sincronización en ambas direcciones con Jira. CLAUDE.md la excluye. Hay que vigilarlo al migrar el cap. 4.

2.4 SAFe y Kanban: no aparecen. Móvil: solo en definiciones (WCAG 2.1, WAD, ADA) y es fiel a las fuentes. Sin problema.

### 3. Coherencia: capítulo 3

`cap3_metodologia_marco.tex`, todo el archivo: solo tiene títulos y `%TODO`, tal como declara su cabecera y el README. No cumple el punto 4 de la solicitud:
- No menciona Design Science Research. Tampoco el PDF, que dice "tipo desarrollo con validación acotada" (sección 3.1.2).
- La revisión narrativa existe en el PDF, en un apartado sin número dentro de la fase 1 de la sección 3.2. El .tex no lo tiene. Línea 17: la sección 3.2 está vacía.
- Las cinco partes del marco (componentes, puntos de inserción, responsabilidades, criterios de verificación, mecanismo de mejora) no aparecen. La sección "Arquitectura del marco" (línea 24) está vacía. El PDF describe otra estructura: tres reglas R1 a R3 más plataforma, no las cinco partes.
- "Tres agentes por rol" no aparece en CLAUDE.md ni en el PDF. El PDF tiene cinco agentes (Requisitos, Diseño, Desarrollo, Pruebas, Líder de accesibilidad) y una configuración mínima de tres agentes. Diseño UX/UI y QA no son roles de la Scrum Guide 2020. Hay que aclarar con la autora qué significa esa condición.
- La estructura de secciones sí coincide con el índice y los encabezados del PDF (3.1 a 3.6, con sus subsecciones). Las etiquetas existen y resuelven las referencias de los capítulos 1 y 2: `sec:delimitacion`, `sec:poblacion`, `sec:metricas`, `sec:etica`.
- Desajuste menor: el PDF tiene "Fase 1" a "Fase 5" como encabezados dentro de 3.2. El .tex no los reserva.

### 4. Fidelidad (muestreo)

Cap. 1: comparé 1.1 (todos los párrafos), 1.2.2, 1.2.3, 1.3, 1.4 y 1.5. Cap. 2: comparé 2.1.1, 2.1.4, 2.2.1, 2.2.3, 2.2.5, 2.3.2, 2.4.2, 2.5.3, 2.5.4, 2.6.2, 2.8.1, 2.9 (tabla), 2.10 y 2.11. No encontré omisiones, agregados ni reescrituras de texto. Las diferencias son todas de formato:
- Los subrayados y colores de revisión no se migraron. El README lo declara.
- La cifra de la CRPD sigue en rojo con `\pendiente` (`cap2_estado_arte.tex` línea 16). Es fiel.
- Los números de sección del PDF se sustituyeron por `\ref` y coinciden. Por ejemplo, 2.8 es `sec:overlays`, 2.10 es `sec:estatica-dinamica`, 2.3.2 es `sec:iso25010` y 3.4 es `sec:poblacion`.
- Primera mención de autores: el PDF escribe "Bai, Mork y Stray (2017)", "Makati, Tigwell y Shinohara (2024)" y "Strzelecki, Adamiec y Skublewska-Paszkowska (2025)". `\textcite` con APA 7 imprimirá "et al.". Es un cambio de forma por el estilo APA 7, no un error del texto. Conviene que la autora lo sepa.
- `\cite{...}` de ISO/IEC (cap1 línea 31, cap2 línea 26) va entre paréntesis manuales. Revisar el resultado tras compilar.

### 5. LaTeX (revisión estática)

Sin errores evidentes:
- Los `%` del texto están escapados (`16\%`, `95,9~\%`, `27\%`, `63.83\%`, `50~\%`, `14~\%`, `38~\%`, `100\%`).
- Las llaves cierran. `\pendiente{[...]}` es válido.
- Los entornos `enumerate`, `table`, `tabular` y `titlepage` abren y cierran. Los anchos de la tabla suman 0.92 y caben.
- `&` solo aparece como separador de columnas de la tabla y escapado como `\&` en el .bib. No hay `_` ni `#` sueltos en el texto. Las claves con guion bajo (`w3cwai_intro`, `isoiec25010_2011`) son válidas.
- Las etiquetas definidas coinciden con las referencias. Ninguna `\ref` queda sin definir.

Riesgos a revisar al compilar (no son errores confirmados):
- `main.tex` línea 6: `\DocumentMetadata` comentada (correcto). No activar sin LaTeX 2024-11 o posterior.
- `referencias.bib`: comentarios `% falta:` dentro de entradas. Biber suele tolerarlos, pero si falla, moverlos fuera de la entrada.
- `main.tex` línea 33: `hyperref` se carga después de `biblatex`. Funciona; si hay avisos de orden, reubicar.
- `\DeclareLanguageMapping{spanish}{spanish-apa}` requiere biblatex-apa instalado.

### 6. Redacción

Se conserva el texto original. Dos señales para la autora, sin tocarlas:
- Cap. 2 aparece "SCRUM" y "Scrum" mezclados (secciones 2.5 y 2.5.1), igual que en el PDF.
- Cap. 2, 2.3.3: faltan comas en "existentes incluyendo la definición de criterios... y la Definition of Done y no tratarse" (línea 110), igual que el PDF.

## Cierre

Pasos para pasar a APROBADO:
1. Resolver las cuatro citas sin clave.
2. Decidir si el alcance del PDF (agentes, dos equipos, personas con discapacidad) se mantiene o se alinea con CLAUDE.md. Registrarlo en `registro/decisiones.md`.
3. Redactar el cap. 3 con DSR, revisión narrativa, las cinco partes del marco y aclarar "tres agentes por rol".
4. Compilar con `latexmk -pdf main.tex` y revisar el formato de las citas.

## Vuelta 2: ajustes de alcance

Fecha: 2026-11-29. Se revisaron solo los párrafos marcados `% CAMBIO 2026-11-29` en `cap1_introduccion.tex` y `cap2_estado_arte.tex`. Los números de línea de la sección anterior son de antes de los cambios.

### Veredicto: CORREGIR (por un punto de alcance y dos menores)

### (a) Correspondencia con CLAUDE.md
- Tres agentes por rol (Product Owner, Developers, Scrum Master) y página en GitHub Pages: correcto en cap1 líneas 45, 53 y 77. El objetivo general (línea 45) dice "una página web" sin "GitHub Pages"; es coherente, no contradice.
- Sin personas con discapacidad como participantes: correcto en cap1 línea 82 (declarada como limitación) y cap2 líneas 165 y 237.
- Comparación de costo: se mantiene (cap1 líneas 45, 56, 63, 71, 77).
- Nota: la instrucción de esta vuelta dice "dos o más equipos piloto", pero `CLAUDE.md` dice "un equipo piloto". Los cambios siguen la instrucción, no `CLAUDE.md`. Ver problema 1.

### Problemas, por gravedad

1. Alcance, `cap1_introduccion.tex` línea 79: "al menos dos equipos de desarrollo... plan de contingencia escalonado en caso de no concretarse ambos sitios". Contradice "un equipo piloto" de `CLAUDE.md` (sección "La tesis"). No tiene marca CAMBIO, por lo que no se tocó. Sugerencia: la autora decide si cambia `CLAUDE.md` a "dos o más equipos" y lo anota en `registro/decisiones.md`; si no, corregir línea 79. Relacionado: `cap2_estado_arte.tex` línea 199 dice "equipo piloto" en singular.
2. Coherencia, `cap2_estado_arte.tex` línea 234 (sin marca): "La prueba manual con usuarios reales, particularmente con personas con discapacidad, se reconoce como el estándar de verificación definitivo." Se atribuye a \textcite{pereira2025}, así que es reporte de literatura, pero queda en tensión con la línea 237 y con el alcance. Igual en línea 130 ("la prueba con usuarios con discapacidad") y en la tabla, línea 264 (Lujan, pruebas con usuarios con discapacidad). Sugerencia: añadir una frase que diga que esta investigación no incluye esa verificación (ya está en cap1 línea 82) o dejarlo como literatura revisada.
3. Redacción, `cap1_introduccion.tex` línea 76: el comentario CAMBIO menciona "se elimina el rol Líder de accesibilidad y la reducción de cinco a tres agentes", pero el texto ya no los menciona. Está bien; los comentarios son del traductor y no se imprimen.

### (b) Cambios fuera de lo marcado
No encuentro cambios no marcados en cap1 ni cap2. Sin copia previa del .tex no se pudo hacer diff; la comprobación se hizo por lectura de los pasajes vecinos, que coinciden con lo reportado en la sección 4.

### (c) Menciones contradictorias
Sin coincidencias de "cinco agentes", "Líder de accesibilidad", "plataforma", "tablero" ni "canales" (salvo "canales digitales" en cap1 línea 13, sentido distinto) fuera de los comentarios `%`. Los comentarios de cap1 líneas 52, 54 y 76 mencionan "plataforma", "tablero" y "Líder"; no se imprimen. Pruebas con usuarios: ver problema 2.

### (d) Sintaxis LaTeX
Sin errores evidentes: `enumerate` cierra, `\parencite` y `\ref` válidos, `%` de comentarios al inicio de línea, `\item` correctos, `---` en cap2 línea 237 balanceados. No se compiló.
