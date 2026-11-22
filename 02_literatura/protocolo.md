1. Objetivo de la revisión (una frase)
Analizar cómo se incorpora la accesibilidad digital en el desarrollo de software a partir de la literatura científica, identificando las prácticas implementadas, las etapas y metodologías en las que se integra, las barreras y factores facilitadores, el uso de inteligencia artificial, así como los costos y beneficios reportados.

2. Tipo de revisión y justificación (D02)
Se realizará una revisión narrativa de la literatura sobre accesibilidad en el desarrollo de software. Este tipo de revisión permitirá analizar, comprender y relacionar la literatura existente, integrar diferentes enfoques, identificar tendencias, discutir hallazgos y reconocer vacíos de investigación, manteniendo flexibilidad para profundizar en los aspectos relevantes para delimitar el tema de tesis.

3. Preguntas de la revisión
**RQ1. Prácticas de accesibilidad**  
¿Qué prácticas de accesibilidad digital se utilizan durante el desarrollo de software y en qué etapas del proceso se aplican?
**RQ2. Integración en procesos**  
¿Cómo se integra la accesibilidad digital en los procesos y metodologías de desarrollo de software?
**RQ3. Barreras y facilitadores**  
¿Qué barreras y factores facilitadores se reportan para la incorporación de accesibilidad digital durante el desarrollo de software?
**RQ4. Inteligencia artificial**  
¿Cómo se utiliza la inteligencia artificial para apoyar la accesibilidad digital en las distintas etapas del desarrollo de software y qué efectividad reportan estas aplicaciones?  
**RQ5. Costos y beneficios**  
¿Qué costos y beneficios se reportan al incorporar prácticas de accesibilidad digital durante el desarrollo de software?

4. Criterios de inclusión y de exclusión
### Criterios de inclusión
- **Periodo de publicación:** Estudios publicados entre 2016 y 2026 (últimos 10 años). La fecha de corte superior será la fecha de la búsqueda formal, que se registrará en `registro_busquedas.md`. Aprobado por las asesoras el 22/11/2026.
- **Idioma:** Publicaciones en inglés o español.
- **Tipo de documento:** Artículos científicos publicados en revistas, artículos de conferencias y otros documentos académicos.
- **Relevancia temática:** Estudios que aborden directamente la accesibilidad digital dentro del proceso de desarrollo de software.
### Criterios de exclusión
- Estudios publicados fuera del periodo establecido.
- Documentos publicados en idiomas distintos del inglés o español.
- Documentos que no correspondan a los tipos de publicaciones académicas considerados.
- Estudios sobre accesibilidad digital que no tengan relación directa con el proceso de desarrollo de software.

5. Bases de datos 
La búsqueda de literatura se realizará en las siguientes fuentes académicas:
- ACM Digital Library
- IEEE Xplore
- ScienceDirect
- SAGE Journals
- SpringerLink
- Wiley Online Library
- Google Scholar (Google Académico), solo como apoyo (no forma parte de la búsqueda formal)

Las siete bases fueron aprobadas verbalmente por las asesoras el 22/11/2026. Ese mismo día las asesoras decidieron que Google Académico se use solo como apoyo (validar semillas y buscar artículos puntuales), por su volumen (≈ 11,700 resultados con A3), su búsqueda en texto completo, su orden no reproducible y la falta de exportación masiva. La búsqueda formal se hace en las seis bases de editorial. Las cadenas adaptadas a cada base se documentan en la sección 6.

6. Cadena de búsqueda por base, y fecha en que la probé
### Decisión sobre el volumen (22/11/2026)

Las cadenas de las bases de editorial dan volúmenes altos (por ejemplo, ACM ≈ 1,456 y SpringerLink ≈ 1,366 con A3). Se probó estrecharlas: las frases completas ("web accessibility", etc.) dieron casi nada (ScienceDirect 15, Wiley 3) y perdían semillas; exigir "accessibility" en el título bajó ScienceDirect a 18, pero en ACM casi no redujo el volumen (1,424). Por eso las asesoras aprobaron **mantener las cadenas validadas de esta sección**, sin tope de registros por base, y que el cribado por título y resumen lo haga el pipeline de la Ruta 2 del taller. El tesista revisa todos los registros marcados "unsure" y una muestra de los "exclude". Google Académico se usa solo como apoyo. Ver Búsqueda 011 en `registro_busquedas.md`.

### Google Académico

**Estado general:** Cadenas aprobadas verbalmente por las asesoras el 22 de noviembre de 2026.  
**Fecha de validación:** 22 de noviembre de 2026  
**Nota técnica:** Google Académico ignora lo que excede ~350 caracteres, por lo que cada cadena se midió antes de usarse.

#### Versión A3 (núcleo, RQ1 a RQ3)

**Resultados aproximados:** 11,700  
**Longitud:** ~274 caracteres

**Cadena de búsqueda:**

("digital accessibility" OR "web accessibility" OR "software accessibility" OR "accessible software")
AND
("software development" OR "software engineering" OR "software process")
AND
(practices OR "development process" OR "life cycle" OR agile OR "model-driven development")

**Validación:**

La cadena se evaluó con 15 fuentes de la Fase 1 (exploración): se agregó a A3 una frase distintiva del título de cada una. Las 15 fuentes fueron recuperadas (15/15).

Limitaciones: la prueba demuestra que los artículos cumplen la cadena, no su posición entre los ~11,700 resultados. Las fuentes de la Fase 1 se encontraron con búsquedas parecidas a A3, por lo que no es una validación independiente. Según la guía, miles de resultados indican una cadena amplia; se consultará a las asesoras si se acepta o se estrecha.

**Estado:** Cadena probada y aprobada verbalmente por las asesoras (22/11/2026).

#### Versión A4 (inteligencia artificial, RQ4)

**Resultados aproximados:** 8,100 (conteo de prueba previa)  
**Longitud:** ~296 caracteres

**Cadena de búsqueda:**

("digital accessibility" OR "web accessibility" OR "software accessibility" OR "accessible software")
AND
("software development" OR "software engineering" OR "software process")
AND
("artificial intelligence" OR "generative AI" OR "large language model" OR LLM OR "machine learning" OR "AI-assisted")

**Validación:** No se validó con la semilla de la Fase 1, porque ninguna fuente de esa fase trata inteligencia artificial. Se validó con tres semillas de IA recomendadas por las asesoras: He et al. (2025) en ACM, López-Gil y Pereira (2026) en ScienceDirect y Fuglerud et al. (2024) en Google Académico (Búsquedas 008 y 009).

**Estado:** Cadena probada y aprobada verbalmente por las asesoras (22/11/2026).

#### Versión A5' (costos y beneficios, RQ5)

**Resultados aproximados:** 1,670 (conteo de prueba previa)  
**Longitud:** 339 caracteres

**Cadena de búsqueda:**

("digital accessibility" OR "web accessibility" OR "software accessibility" OR "accessible software")
AND
("software development" OR "software engineering" OR "software process")
AND
("cost-benefit" OR "cost benefit" OR "return on investment" OR ROI OR "business value" OR "business case" OR "economic benefits" OR "cost of accessibility")

**Validación:** No validada con la semilla de la Fase 1, porque ninguna fuente de esa fase trata costos y beneficios. Se validó con dos semillas de costos recomendadas por las asesoras: da Silveira et al. (2024) y Eler y da Silveira (2026) fueron recuperadas en Google Académico (Búsqueda 009). La versión original A5 (~399 caracteres) fue truncada por Google Académico y no se utiliza.

**Estado:** Cadena probada y aprobada verbalmente por las asesoras (22/11/2026). Pendiente de validación con semillas.

### IEEE Xplore

**Fecha de prueba:** 22 de noviembre de 2026  
**Filtros:** 2016–2026  
**Campo:** búsqueda por metadatos (título, resumen, palabras clave)

**Versión A3 literal:** 27 resultados. Demasiado estrecha: no recuperó Campoverde-Molina et al. (2021), semilla publicada en IEEE.

**Versión adaptada (bloques 1 y 2 de A3, con términos de proceso ampliados):**

("digital accessibility" OR "web accessibility" OR "software accessibility" OR "accessible software")
AND
("software development" OR "software engineering" OR "software process" OR agile OR "life cycle" OR "development process" OR testing)

**Resultados aproximados:** 178  
**Validación:** recuperó Campoverde-Molina et al. (1 de 1 semilla de IEEE).  
**Estado:** Probada. Aprobada verbalmente por las asesoras (22/11/2026).

### ACM Digital Library

**Fecha de prueba:** 22 de noviembre de 2026  
**Filtros:** 2016–2026

**Versión con la cadena de IEEE adaptada, campo "Abstract":** 67 resultados. Recuperó 1 de 3 semillas de ACM (Miranda y Araújo, 2022). Demasiado estrecha.

**Versión adaptada (título, resumen o palabras clave):**

accessibility
AND
("software development" OR "software engineering" OR "software process" OR agile)

**Resultados aproximados:** 1,456  
**Validación:** recuperó 2 de 3 semillas de ACM entre los primeros 300 resultados (Bi et al., 2022 y Miranda y Araújo, 2022). Azenkot et al. (2021) no apareció en esos 300; no se revisó el resto.  
**Nota:** el campo "All" incluye texto completo (≈ 1,625 resultados con la cadena de IEEE adaptada) y no es comparable con las demás bases.  
**Estado:** Probada. Aprobada verbalmente por las asesoras (22/11/2026). El volumen es amplio y se depura en el cribado.

### ScienceDirect

**Fecha de prueba:** 22 de noviembre de 2026  
**Filtros:** 2016–2026  
**Campo:** título, resumen y palabras clave. ScienceDirect limita a 8 conectores booleanos por campo, por lo que A3 no cabe completa.

**Versión recortada de A3:** 12 resultados. Demasiado estrecha: no recuperó Paiva et al. (2021).

**Versión adaptada:**

accessibility
AND
("software development" OR "software engineering" OR "software process" OR agile)

**Resultados aproximados:** 311  
**Validación:** recuperó Paiva et al. (1 de 1 semilla de ScienceDirect).  
**Estado:** Probada. Aprobada verbalmente por las asesoras (22/11/2026).

### SAGE Journals

**Fecha de prueba:** 22 de noviembre de 2026  
**Filtros:** 2016–2026  
**Campo:** resumen

**Cadena:**

accessibility
AND
("software development" OR "software engineering" OR "software process" OR agile)

**Resultados aproximados:** 93  
**Validación:** sin semillas publicadas en SAGE.  
**Estado:** Probada. Aprobada verbalmente por las asesoras (22/11/2026).

### Wiley Online Library

**Fecha de prueba:** 22 de noviembre de 2026  
**Filtros:** 2016–2026  
**Campo:** resumen

**Cadena:**

accessibility
AND
("software development" OR "software engineering" OR "software process" OR agile)

**Resultados aproximados:** 326  
**Validación:** sin semillas publicadas en Wiley.  
**Estado:** Probada. Aprobada verbalmente por las asesoras (22/11/2026).

### SpringerLink

**Fecha de prueba:** 22 de noviembre de 2026  
**Filtros:** 2016–2026  
**Campos (búsqueda avanzada):** título y palabras clave. El campo "Keywords" de Springer parece buscar en texto completo, por lo que hay resultados ajenos al tema.

**Cadena en texto completo (búsqueda simple):** ≈ 192,428 resultados. No utilizable.

**Versión adaptada:**

Título: accessibility OR accessible
Keywords: "software development" OR "software engineering" OR "software process" OR agile

**Resultados aproximados:** 1,366  
**Validación:** entre los primeros ~80 resultados aparecieron 2 de 3 semillas de Springer (Quintal y Macías, 2021; Silva et al., 2019). Teixeira et al. (2024) no apareció y no se confirmó si cumple la cadena. No se revisó el resto de los resultados.  
**Estado:** Probada. Aprobada verbalmente por las asesoras (22/11/2026). Volumen amplio y con ruido; se depura en el cribado.

### Cadenas A4 (IA) y A5' (costos y beneficios) en las bases de editorial

**Fecha de prueba:** 22 de noviembre de 2026  
**Filtros:** 2016–2026  
**Campos:** título, resumen y palabras clave (SpringerLink: título y keywords)

**A4 adaptada:**

accessibility
AND
("artificial intelligence" OR "generative AI" OR "large language model" OR LLM OR "machine learning")
AND
("software development" OR "software engineering" OR agile)

**A5' adaptada (ensanchada):**

accessibility
AND
("cost-benefit" OR "return on investment" OR "business case" OR cost OR effort OR benefits)
AND
("software development" OR "software engineering" OR agile)

| Base | A4 (resultados) | A5' ensanchada (resultados) |
|---|---|---|
| IEEE Xplore | 303 | 280 |
| ACM Digital Library | 245 | 385 |
| ScienceDirect | 52 | 73 |
| SAGE Journals | 6 | 33 |
| Wiley Online Library | 33 | 125 |
| SpringerLink | 303 | 1,015 (con ruido) |

**Notas:** en ScienceDirect se omiten "effort" y "ROI" por el límite de 8 conectores por campo. En SAGE y Wiley se busca en el resumen. La A5' original (con "ROI" y "economic benefits") daba 0 a 4 resultados en cinco de las seis bases (Springer: 88), por lo que se ensanchó (Búsqueda 007). El término "cost" suelto y la derivación de palabras de Springer ("access") introducen ruido que se depura en el cribado.

**Validación de A4:** dos semillas de IA recomendadas por las asesoras fueron recuperadas: He et al. (2025, GenA11y) en ACM y López-Gil y Pereira (2026) en ScienceDirect (Búsqueda 008). Fuglerud et al. (2024) no está en ninguna base de editorial; pendiente en Google Académico.

**Validación de A5':** pendiente en Google Académico con las semillas de costos (da Silveira et al., 2024; Eler y da Silveira, 2026), que no se publican en las bases de editorial (Búsqueda 009).

### Nota general

Las cadenas de las bases de editorial difieren de A3 de Google Académico: en campos de título y resumen, las frases del primer bloque ("web accessibility", "digital accessibility") resultan demasiado estrictas, por lo que se usa "accessibility" sola. Cada cadena se documenta por separado. El recall por base se evaluó con pocas semillas (1 a 3), por lo que es una prueba limitada.

Las cadenas adaptadas por base (A3, A4 y A5') fueron aprobadas verbalmente por las asesoras el 22/11/2026. A5' se ensanchó y se probó en las seis bases de editorial (Búsqueda 007).

7. Conjunto semilla (5 a 10 artículos)

**Estado general:** Aprobado verbalmente por las asesoras el 22/11/2026 (las 10 semillas de la Fase 1 más las que ellas recomiendan).

**Criterio de construcción:** artículos ya conocidos de la Fase 1 (exploración, registrados el 19 de noviembre de 2026). El conjunto no se construyó con resultados de las cadenas de búsqueda, para evitar circularidad. Se excluyó W3C WCAG 2.2 por ser un estándar y no un estudio; se tratará como literatura gris.

**Tamaño:** 10 fuentes, dentro del rango de la guía (5 a 10). Criterio de selección: tener DOI, no ser preprint y combinar revisiones de literatura con estudios primarios.

**Prueba de recuperación:** el 22 de noviembre de 2026 se agregó a la cadena A3 una frase distintiva del título de cada artículo. Los 10 fueron recuperados (10/10). En el ranking normal de A3, los primeros 40 resultados contienen solo 4 de las 10 semillas.

#### 1. Accessibility and software engineering processes: A systematic literature review
- **Autores:** Paiva, D. M. B., Freire, A. P., & Fortes, R. P. M.
- **Año:** 2021
- **DOI:** https://doi.org/10.1016/j.jss.2020.110819
- **Validación:** Recuperado mediante la cadena A3 en Google Académico (22/11/2026).
- **Estado bibliográfico:** Registrado en la Fase 1. Volumen y páginas por completar.

#### 2. Accessibility in Software Practice: A Practitioner's Perspective
- **Autores:** Bi, T., Xia, X., Lo, D., Grundy, J., Zimmermann, T., & Ford, D.
- **Año:** 2022
- **Revista:** ACM Transactions on Software Engineering and Methodology
- **Volumen:** 31
- **Número:** 4
- **Artículo:** 66
- **DOI:** https://doi.org/10.1145/3503508
- **Tipo de publicación:** Artículo de revista científica
- **Validación:** Recuperado mediante la cadena A3 en Google Académico (22/11/2026).
- **Estado bibliográfico:** Verificado.

#### 3. Understanding the integration of accessibility requirements in the development process of information systems: a systematic literature review
- **Autores:** Teixeira, Eusébio, & Teixeira
- **Año:** 2024
- **DOI:** https://doi.org/10.1007/s00766-023-00409-8
- **Validación:** Recuperado mediante la cadena A3 en Google Académico (22/11/2026).
- **Estado bibliográfico:** Registrado en la Fase 1. Volumen y páginas por completar.

#### 4. Prácticas de accesibilidad en el desarrollo de software: mapeo sistemático de la literatura
- **Autores:** Fernández-Castillo, Pérez-Arriaga, Cortés-Verdín, & Ocharán-Hernández
- **Año:** 2024
- **DOI:** https://doi.org/10.22395/rium.v23n44a4
- **Validación:** Recuperado mediante la cadena A3 en Google Académico (22/11/2026).
- **Estado bibliográfico:** Registrado en la Fase 1. Volumen y páginas por completar.

#### 5. Measuring and improving the quality of development processes based on usability and accessibility
- **Autores:** Quintal, & Macías
- **Año:** 2021
- **DOI:** https://doi.org/10.1007/s10209-020-00726-7
- **Validación:** Recuperado mediante la cadena A3 en Google Académico (22/11/2026).
- **Estado bibliográfico:** Registrado en la Fase 1. Volumen y páginas por completar.

#### 6. Factors affecting the accessibility of IT artifacts: A systematic review
- **Autores:** Mäkipää, Norrgård, & Vartiainen
- **Año:** 2022
- **DOI:** https://doi.org/10.17705/1CAIS.05129
- **Validación:** Recuperado mediante la cadena A3 en Google Académico (22/11/2026).
- **Estado bibliográfico:** Registrado en la Fase 1. Volumen y páginas por completar.

#### 7. Accessible Software Development: A Conceptual Model Proposal
- **Autores:** Silva, J. S. e., Gonçalves, R., Branco, F., Pereira, A., Au-Yong-Oliveira, M., & Martins, J.
- **Año:** 2019
- **Revista:** Universal Access in the Information Society
- **DOI:** https://doi.org/10.1007/s10209-019-00688-5
- **Validación:** Recuperado mediante la cadena A3 en Google Académico (22/11/2026).
- **Estado bibliográfico:** Verificado.

#### 8. Process model for continuous testing of web accessibility
- **Autores:** Campoverde-Molina, Luján-Mora, & Valverde
- **Año:** 2021
- **DOI:** https://doi.org/10.1109/ACCESS.2021.3116100
- **Validación:** Recuperado mediante la cadena A3 en Google Académico (22/11/2026).
- **Estado bibliográfico:** Registrado en la Fase 1. Volumen y páginas por completar.

#### 9. How accessibility practitioners promote the creation of accessible products in large companies
- **Autores:** Azenkot, Hanley, & Baker
- **Año:** 2021
- **DOI:** https://doi.org/10.1145/3449222
- **Validación:** Recuperado mediante la cadena A3 en Google Académico (22/11/2026).
- **Estado bibliográfico:** Registrado en la Fase 1. Volumen y páginas por completar.

#### 10. Studying industry practices of accessibility requirements in agile development
- **Autores:** Miranda, & Araújo
- **Año:** 2022
- **DOI:** https://doi.org/10.1145/3477314.3507041
- **Validación:** Recuperado mediante la cadena A3 en Google Académico (22/11/2026).
- **Estado bibliográfico:** Registrado en la Fase 1. Datos del evento por completar.

**Semillas complementarias (recomendadas por las asesoras, 22/11/2026):** no forman parte de las 10 semillas de la Fase 1; se usan solo para validar A4 y A5'.
- **IA (validan A4):** He, Huq y Malek (2025), GenA11y, DOI 10.1145/3729371; López-Gil y Pereira (2026), DOI 10.1016/j.infsof.2026.108215; Fuglerud et al. (2024), DOI 10.3233/SHTI241041.
- **Costos y beneficios (validan A5'):** da Silveira et al. (2024), IHC 2024; Eler y da Silveira (2026), DOI 10.5753/jbcs.2026.5744.
- Sylyvonchyk (2025) se descartó porque no es un artículo científico. Se propone a Bai, Mork y Stray (2017) como reemplazo (pendiente de visto bueno).

**Limitaciones:**
- La prueba demuestra que los artículos cumplen A3, no su posición entre los ~11,700 resultados.
- Las fuentes de la Fase 1 se encontraron con búsquedas parecidas a A3; no es una validación independiente.
- La semilla de la Fase 1 no incluye literatura de IA ni de costos y beneficios. A4 se validó de forma limitada con 2 semillas complementarias; A5' sigue pendiente de validación (Búsquedas 008 y 009).
- Dos semillas de la Fase 1 no están en ninguna de las seis bases de editorial (Mäkipää et al., 2022, en AIS; Fernández-Castillo et al., 2024, en una revista de la Universidad de Medellín). La búsqueda formal no las recuperaría; solo se hallan con Google Académico (apoyo).
- Agregar un bloque extra con AND a A3 casi no reduce los resultados (de ~11,700 a ~11,100 en una prueba del 22/11/2026). Por eso la búsqueda formal se hace en las bases de editorial, con cadenas adaptadas por base (sección 6), y Google Académico queda como apoyo.

**Artículos fuera de la semilla:** de las 15 fuentes de la Fase 1 quedaron fuera Cruz-Portilla et al. (2021), Miranda et al. (2024), Vinadé et al. (2025), Vinadé y Marczak (2024, preprint) y Vinadé et al. (2023), por no cumplir el criterio de selección. También se retiraron cinco artículos de la semilla anterior que no provenían de la Fase 1 (entre ellos Patel et al. 2020 y AlMeraj et al. 2024).

8. Qué datos voy a sacar de cada artículo y en qué categorías lo voy a clasificar
La extracción de información se realizará en dos niveles: (1) datos y hallazgos reportados explícitamente por los autores de cada estudio y (2) clasificación y análisis realizados por el investigador utilizando categorías definidas previamente. Ambos niveles se mantendrán separados para distinguir la evidencia original de la interpretación.

### 8.1 Datos de extracción
Por cada publicación se registrarán los siguientes campos:
| Campo | Descripción |
|---|---|
| ID | Identificador único del estudio |
| Referencia bibliográfica | Autores, año, título, publicación y DOI |
| País / contexto | Contexto geográfico, sector o entorno del estudio |
| Tipo de publicación | Revista, conferencia u otro tipo de publicación académica |
| Tipo de estudio | Encuesta, entrevistas, experimento, caso de estudio, revisión, propuesta conceptual, entre otros |
| Objetivo | Objetivo declarado por los autores |
| Participantes | Perfil, cantidad y características de los participantes, cuando aplique |
| Prácticas de accesibilidad | Prácticas reportadas para incorporar o evaluar accesibilidad |
| Etapas del desarrollo | Etapas en las que se aborda la accesibilidad |
| Proceso o metodología | Procesos, metodologías o enfoques de desarrollo mencionados |
| Herramientas y tecnologías | Herramientas, tecnologías o recursos utilizados o evaluados |
| Uso de IA | Aplicaciones de inteligencia artificial reportadas, cuando aplique |
| Barreras | Obstáculos identificados por los autores |
| Facilitadores | Factores que favorecen la incorporación de accesibilidad |
| Costos | Costos o recursos requeridos reportados |
| Beneficios | Beneficios reportados |
| Resultados principales | Principales hallazgos del estudio |
| Limitaciones | Limitaciones declaradas por los autores |
| Evidencia textual | Fragmentos del documento original que respaldan los datos extraídos |

### 8.2 Categorías de clasificación y análisis
Los hallazgos extraídos se clasificarán utilizando las siguientes categorías iniciales:
| Dimensión | Categorías |
|---|---|
| Etapa de desarrollo | Requisitos, diseño, desarrollo, pruebas, despliegue, mantenimiento, transversal, otra |
| Prácticas de accesibilidad | Diseño accesible, evaluación, pruebas, revisión, capacitación, automatización, otra |
| Integración en el proceso | Puntual, integrada en una etapa, integrada en múltiples etapas, transversal, no especificada |
| Metodología o enfoque | Ágil, tradicional, DevOps, model-driven, híbrido, otro, no especificado |
| Barreras | Conocimiento, tiempo, recursos, herramientas, organización, cultura, otras |
| Facilitadores | Capacitación, herramientas, políticas, apoyo organizacional, colaboración, otros |
| Beneficios | Inclusión, usabilidad, calidad, cumplimiento, eficiencia, otros |
| Uso de IA | IA generativa, machine learning, visión computacional, automatización inteligente, otro, no reportado |
| Tipo de evidencia | Empírica, conceptual, propuesta, revisión de literatura |

Las categorías podrán ajustarse durante una prueba inicial de extracción, siempre que los cambios se documenten.
### 8.3 Relación con las preguntas de investigación
Cada estudio se relacionará con las preguntas de investigación que contribuya a responder:
- RQ1: Prácticas de accesibilidad utilizadas durante el desarrollo de software y etapas en las que se aplican.
- RQ2: Integración de accesibilidad en procesos y metodologías de desarrollo.
- RQ3: Barreras y factores facilitadores para incorporar accesibilidad.
- RQ4: Uso de inteligencia artificial para apoyar la accesibilidad y efectividad reportada.
- RQ5: Costos y beneficios reportados de incorporar prácticas de accesibilidad.

Un estudio podrá relacionarse con más de una pregunta de investigación, siempre que exista evidencia que lo respalde.
### 8.4 Manejo de información no reportada
Cuando un artículo no proporcione información para un campo específico, se registrará como "No reportado". No se inferirán datos que no estén respaldados por el documento original.
La clasificación y las interpretaciones del investigador se mantendrán separadas de los datos explícitamente reportados por los autores.

9. Cómo trato la literatura gris (registro aparte)
- Literatura gris: se usa solo como contexto (por ejemplo, la norma WCAG 2.2). No se incluye en el conjunto de estudios ni en la síntesis. Aprobado por las asesoras el 22/11/2026.

10. Quién revisa qué (yo, mis asesoras, un segundo revisor)
- **Investigador:** realizará las búsquedas bibliográficas, aplicará los criterios de inclusión y exclusión, llevará a cabo la selección de estudios, extraerá la información y elaborará la síntesis de los resultados.
- **Cribado por título y resumen:** se apoya en el pipeline de la Ruta 2 del taller (primero una corrida de prueba con 10 a 15 registros para revisar el costo). El investigador revisa todos los registros marcados "unsure" y una muestra de los "exclude".
- **Asesoras:** revisarán el protocolo metodológico, orientarán las decisiones relevantes durante la revisión y retroalimentarán la interpretación y los resultados obtenidos.
- Segundo revisor: la coasesora revisa de forma independiente el 20 % de los registros cribados por título y resumen. Los desacuerdos se resuelven por consenso; si persisten, deciden las asesoras. Aprobado el 22/11/2026.

---

## Estado al cierre de la Fase 2 (D03)

Estado del protocolo al 22 de noviembre de 2026. Las asesoras aprobaron de forma verbal el alcance, el periodo, la semilla, las bases de datos, el tipo de revisión, las cadenas, la literatura gris y el segundo revisor. También decidieron usar Google Académico solo como apoyo, mantener las cadenas validadas sin tope por base y cribar con el pipeline (sección 6). A4 y A5' se validaron con semillas recomendadas por las asesoras. Fase 2 cerrada.

Al inicio de la Fase 3: registrar el conteo de cada cadena en cada base el día de la búsqueda formal y correr el pipeline primero con 10 a 15 artículos para revisar el costo.
