# Mapa del campo — Exploración con IA

- Fecha: 19/11/2026
- Herramienta: Claude
- Modelo: Claude Sonnet 5.5
- Fase: 1 — Exploración
- Prompt: C — Mapa del campo

Voy a revisar primero el proyecto y luego leer las fuentes.

Ya leí las 16 fuentes y consolido. La lectura fue parcial en tres de ellas: Mäkipää (secciones 1–7, tablas 3–4 solo en parte), Quintal (hasta las conclusiones) y W3C WCAG 2.2 (resumen, comparación con 2.1 y conformidad).

**Avisos previos**
- `decisiones.md` no está en el proyecto, así que el alcance vigente es "No especificado en la fuente". No asumí ninguno.
- Por la regla de no escribir tus temas, lo que sigue son **agrupaciones candidatas** que salen de las fuentes. La decisión final de qué es un tema es tuya.
- "(H)" marca una hipótesis mía que ninguna fuente respalda.

## 1. Resultados

### 1.1 Agrupaciones candidatas

| Agrupación | Qué reportan las fuentes | Fuentes |
|---|---|---|
| A. Fases del ciclo de vida donde se concentra la evidencia | Pruebas y diseño dominan. Construcción/implementación es la menos o de las menos tratadas en tres de cuatro revisiones. ✔| Paiva 2021; Cruz-Portilla 2021; Fernández-Castillo 2024; Teixeira 2024 |
| B. Requisitos de accesibilidad en agile | Criterios de aceptación, historias de usuario, DoD, personas, BDD y catálogos. Falta apoyo operativo para la especificación temprana. ✔ | Miranda 2022; Miranda 2024; Vinadé 2025; Pellegrini (citado en Paiva) |
| C. Evaluación y pruebas | Combinar herramientas automáticas con evaluación manual o con usuarios. ✔ | Mäkipää 2022; Bi 2022; Azenkot 2021; Fernández-Castillo 2024; Campoverde-Molina 2021 |
| D. WCAG y estándares | Se usa como referencia dominante, pero se reporta como difícil de aplicar o insuficiente. ✔ | Paiva 2021; Azenkot 2021; Mäkipää 2022; Vinadé 2025; Silva 2019 |
| E. Factores organizacionales | Tiempo, conocimiento, especialistas, interés del cliente, cultura, tamaño de empresa y roles (central, embebido, champion). ✔ | Azenkot 2021; Bi 2022; Vinadé 2023; Vinadé 2024; Mäkipää 2022 |
| F. Conocimiento, formación y educación | Currículos insuficientes y alto interés en capacitación. ✔ | Silva 2019; Vinadé 2024; Mäkipää 2022 |
| G. Propuestas de proceso, modelo y madurez | Modelos conceptuales, métodos, modelos de madurez y autoevaluación. ✔ | Silva 2019; Miranda 2024; Quintal 2021; Campoverde-Molina 2021; Vinadé 2023; Vinadé 2025; Paiva 2021 |
| H. Tipos de discapacidad cubiertos | Predomina la visual. Teixeira difiere (ver sección 4). ✔ | Paiva 2021; Mäkipää 2022;✔ Teixeira 2024; Vinadé 2024 |
| I. Participación de usuarios | Se involucra a usuarios con discapacidad, expertos y cuidadores. ✔ | Teixeira 2024; Mäkipää 2022; Vinadé 2023 |

**Evidencia numérica sobre fases.** Los conteos no son excluyentes, porque un estudio puede abarcar varias fases.

| Revisión | Muestra | Resultado |
|---|---|---|
| Paiva 2021 | 94 estudios, 2011–2019 | Pruebas 29, diseño 27, requisitos 23, implementación 14, establecimiento de proceso 9, mantenimiento 3 |
| Cruz-Portilla 2021 | 40 estudios | Diseño 21, requisitos 17, pruebas 17, construcción 7 |
| Fernández-Castillo 2024 | 29 estudios | Pruebas 26, desarrollo 20, diseño 16, requisitos 13 |
| Teixeira 2024 | 34 estudios | Pruebas 23 (68 %), requisitos 18 (53 %), diseño 13, codificación 7, integración 6 |

**Evidencia de práctica.**
- Vinadé 2024 (59 respuestas válidas, Brasil): la falta de conocimiento fue el obstáculo más citado (74,58 %), seguida de falta de especialistas y de tiempo (52,54 % cada una). El 84,74 % mostró interés en capacitación.
- Vinadé 2023 (23 autoevaluaciones en Visma): las razones de incumplimiento fueron falta de tiempo, conocimiento, especialistas y poca conciencia del PO/PM.
- Miranda 2022: la razón principal para no priorizar la accesibilidad fue que el cliente no expresa la necesidad (61,5 %).
- Mäkipää 2022: con un método de recorrido de barreras, un experto detecta 70 % de los problemas, dos 94 % y tres 100 % (citando PS34 y PS62).

### 1.2 Términos y sinónimos

| Concepto | Variantes en las fuentes |
|---|---|
| Accesibilidad | web accessibility, e-accessibility, digital accessibility, software accessibility (Silva 2019); universal accessibility (Mäkipää; Akoumianakis, citado en Vinadé 2025). Silva cita a Persson et al. sobre "universal design, inclusive design, accessible design, design for all: different concepts—one goal?". |
| Objeto desarrollado | software (Paiva); IT artifact (Mäkipää); information system (Teixeira); web-based system (Miranda 2024) |
| Fase de codificación | implementation (Paiva), construction (Cruz-Portilla), development (Fernández-Castillo), coding (Silva; Teixeira) |
| Verificación | testing (Paiva), evaluation (Mäkipää), self-assessment (Vinadé 2023), audit (Quintal; Horton y Sloan en Paiva) |
| Lo que producen las propuestas | assets (Paiva), practices/artifacts/tools (Cruz-Portilla; Fernández-Castillo), method/framework/model/process (varios) |
| Tipo de revisión | SLR (Paiva; Cruz-Portilla; Teixeira, con PRISMA; Mäkipää); systematic mapping, MSL (Fernández-Castillo; Quintal, como SMS) |
| Categoría del requisito | NFR/quality attribute (Miranda 2024; Vinadé 2024); "accessible story" como tipo de backlog item (Miranda 2024) |
| Personas usuarias | PwD (Teixeira); "accessible market" (Teixeira); ICF-based functional abilities (Mäkipää) |
| Roles en organizaciones | central, embedded, champion (Azenkot) |
| Madurez | capability maturity (Quintal); maturity vía autoevaluación (Vinadé 2023) |

**Versiones de WCAG usadas.** Teixeira usa 2.0 y Paiva y Vinadé 2023 usan 2.1. El documento W3C del proyecto es la 2.2, que elimina el criterio 4.1.1 Parsing.

## 2. Vacíos aparentes

Cada vacío está reportado por las fuentes indicadas.

1. **Discapacidades no visuales (cognitiva, auditiva, de comunicación).**
   - Paiva: pocos trabajos fuera de la visual.
   - Mäkipää: las personas con discapacidad de comunicación son un grupo poco estudiado.
   - Azenkot: WCAG es débil en discapacidad cognitiva.
   - Vinadé 2024: 54 % no conoce las adaptaciones cognitivas.
   - Cruz-Portilla y Fernández-Castillo: proponen como trabajo futuro agrupar las prácticas por tipo de discapacidad.
2. **Validación en contextos reales.**
   - Silva: el modelo no ha sido probado.
   - Miranda 2024: el modelo no está validado.
   - Vinadé 2025: cinco participantes en un entorno simulado.
   - Campoverde-Molina: un solo caso, sin usuarios finales.
   - Quintal: una empresa.
   - Teixeira: solo evidencia de literatura.
3. **Fase de construcción.** Es la menos tratada según Cruz-Portilla, y Teixeira la sitúa entre las menos tratadas.
4. **Mantenimiento, arquitectura de referencia, agile y open source.** Los reporta Paiva.
5. **Especificación temprana y operacionalización de WCAG.** Los reportan Vinadé 2025, Miranda 2022 y Miranda 2024. Miranda 2024 indica además que faltan enfoques que adapten artefactos agile sin especialista.
6. **Medición de accesibilidad.** Paiva encuentra un solo estudio y advierte que las métricas basadas solo en herramientas automáticas pueden comprometer la validez.
7. **Madurez y mejora de procesos.**
   - Quintal: la búsqueda combinada de usabilidad, accesibilidad y madurez no arrojó resultados.
   - Paiva: un solo estudio.
8. **Empresas pequeñas y medianas.**
   - Azenkot: solo empresas grandes.
   - Vinadé 2023: una sola empresa.
   - Bi: reporta descuido en organizaciones pequeñas.
9. **Integración accesibilidad–usabilidad–UX.** Mäkipää: pocos estudios.
10. **Dominios fuera de gobierno, educación y salud.** Paiva y Teixeira.
11. **Por qué se descuida la accesibilidad y qué efecto tienen leyes y pedidos de clientes.** Lo plantea Vinadé 2024 como investigación pendiente.
12. **Impacto de la fase de integración en el éxito.** Teixeira lo señala como pendiente.
13. **(H)** Casi todo el corpus es de Brasil, Portugal y España, más Bi y Azenkot, sobre todo para práctica industrial. Se puede verificar con la distribución geográfica de las muestras.

## 3. Desacuerdos entre fuentes

| Tema | Posición A | Posición B |
|---|---|---|
| Fase con más evidencia | Cruz-Portilla: construcción es la menos tratada. | Fernández-Castillo: desarrollo es la segunda más tratada (20 de 29). |
| Grupo de discapacidad más estudiado | Paiva, Mäkipää y Azenkot: predomina la visual. | Teixeira: la cognitiva es la más estudiada (38 %) y la visual va en segundo lugar (32 %). **(H)** Puede deberse a que su muestra es de sistemas de información en salud y educación. |
| Suficiencia de WCAG | Teixeira: seguir WCAG 2.0 puede asegurar que se atiendan los requisitos. Silva: WCAG es el estándar recomendado. | Mäkipää: WCAG es necesario pero insuficiente, y cubre cerca de la mitad de los problemas de personas ciegas (citando a Petrie y a Vigo y Harper). Azenkot: WCAG es el mínimo. |
| Madurez de la investigación | Silva (2.1): la investigación está "very advanced" y más esfuerzo no aportaría. Silva (2.2) también afirma que el tema aún no recibe la atención científica debida. | Paiva, Mäkipää y Vinadé 2025 identifican vacíos abiertos. |
| Barrera de aceptación | Silva: "se ha eliminado globalmente". | Vinadé 2024: 16,95 % dice que nunca se considera, y 50,85 % cita falta de interés del cliente. Miranda 2022: la necesidad no se expresa. |
| Accesibilidad y usabilidad | Silva y Quintal las tratan juntas o con solapamiento. | Mäkipää recomienda tratarlas como atributos distintos. |
| Tipo de requisito | Miranda 2024 y Vinadé 2024: típicamente NFR. | Bi (resumen previo): recomienda tratarla como requisito de primera clase, incluso funcional. |
| Papel de la automatización | Campoverde-Molina: 94,17 % de errores corregidos con Axe, pero sin usuarios y con dos herramientas. | Azenkot: solo cerca de 30 % del checklist es automatizable. Bi y Fernández-Castillo: las herramientas no sustituyen a las pruebas manuales o con usuarios. |
| Novedad | Teixeira: no hay revisiones sobre cómo integrar accesibilidad en SI. Campoverde-Molina: no hay trabajo similar. Mäkipää: sin SLR equivalente en su conjunto de revistas. | Paiva (94 estudios), Cruz-Portilla y Fernández-Castillo existen. No hallé a Paiva en las referencias de Teixeira. |
| Fases del modelo de Silva | Silva dice "six major phases" en 5.1. | Silva dice "five phases" en 5.2. Miranda 2024 cita cinco y las nombra distinto (analysis, design, coding, development, maintenance). Silva muestra deployment en su figura. |

## 4. Incoherencias de citación detectadas

- **Vinadé 2024:** el PDF es un preprint con la nota "refrain from sharing or citing this version".
- **Vinadé 2024:** se reporta "legal obligations 36/59 = 52,54 %", pero 36/59 ≈ 61,0 % (cálculo mío). Los otros porcentajes con 31/59 y 30/59 sí cuadran.
- **Vinadé 2025** cita a Teixeira como *Universal Access in the Information Society*, pero la fuente es *Requirements Engineering* 29:143–176.
- **Teixeira:** la conclusión habla de "two distinct academic databases", pero el método usa cuatro.
- **Quintal:** el archivo se llama 2021, pero el PDF indica © 2020 y DOI s10209-020-00726-7. Paiva cita "Quintal y Macías 2018" (versión de congreso). Volumen y año de la versión journal: "No especificado en la fuente".
- **Vinadé 2023:** menciona "Use of Color (1.1.1)", pero Use of Color es 1.4.1 en el propio listado de la fuente.
- **Bi 2022 (de lecturas previas):** reporta 42 y 44 afirmaciones y 26 o 28 países.

## 5. Interpretación y limitaciones

**Interpretación.** Tres líneas parecen sostenerse en varias fuentes. La primera es una brecha entre estándar y práctica (D, E, F). La segunda es que la evidencia de proceso está concentrada en pruebas y diseño (A). La tercera es que las propuestas de modelo tienen validación empírica débil (G). Esto es una lectura mía de patrones, no una conclusión de las fuentes.

**Limitaciones.**
- **Lectura parcial:** Mäkipää, Quintal y W3C WCAG se leyeron solo en parte.
- **Fuentes releídas desde el resumen:** los datos de Azenkot, Cruz-Portilla, Bi, Campoverde-Molina, Fernández-Castillo y Miranda 2022 vienen de lecturas previas. Verifica las cifras antes de citarlas.
- **Conteos no comparables:** las revisiones difieren en periodo, bases y definición de fase.
- **No hay síntesis temática final:** la dejé como agrupaciones candidatas.

Si quieres, lo guardo como documento en el proyecto, por ejemplo como `sintesis_extraccion_fuentes.md`.