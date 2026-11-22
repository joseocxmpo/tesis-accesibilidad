# Consultas al asesor de IA

## D01 — Tema y tipo de tesis

**Fecha:** 21/11/2026
**Herramienta:** Claude
**Modelo:** Claude Sonnet 5.5
**Fase:** 1 — Exploración
**Estado:** Pendiente de discusión con asesoras

### Prompt utilizado

Actúa como tercer asesor de mi tesis de maestría en Tecnologías de Internet.
Decisión a tomar: D01 — Tema y tipo de tesis.
Quiero evaluar cómo delimitar mi tema general de accesibilidad en el desarrollo de software y qué tipo de tesis podría ser más adecuado, considerando las opciones de tesis aplicada (probar algo en un contexto real), tesis de desarrollo (construir algo), tesis de revisión (trabajo centrado en literatura) u otras opciones que acepte mi programa.
Estado actual: Estoy en la fase de exploración. He recopilado literatura académica sobre accesibilidad en el desarrollo de software y estoy construyendo una comprensión del campo. Aún no he definido el alcance, el problema específico, la pregunta de investigación, la contribución ni el tipo de tesis. No quiero que se asuma ni se decida ninguno de estos elementos prematuramente.
Fuentes disponibles: Utiliza la literatura adjunta, el mapa del campo generado durante la exploración y los documentos disponibles sobre mi contexto académico. Considera también que la decisión debe ser compatible con los requisitos de mi programa de maestría.

1. Propón de 3 a 5 opciones de enfoque temático y tipo de tesis que podrían ser viables, explicando sus diferencias y los criterios para compararlas.
2. Para cada opción, explica qué problema potencial podría abordar, qué tipo de contribución implicaría y qué evidencia necesitaría para desarrollarla, sin asumir que ya existe un problema confirmado.
3. Para la opción que consideres más prometedora, presenta los mejores argumentos en contra y sus riesgos.
4. Indica qué evidencia falta para tomar la decisión y qué supuestos estoy dando por ciertos.
5. Distingue claramente lo respaldado por las fuentes, tus interpretaciones y tus hipótesis.
6. No inventes referencias, resultados ni evidencia. Si la literatura adjunta no permite responder algo, indícalo explícitamente.

No decidas por mí. Quiero comprender las alternativas y poder discutirlas con mis asesoras antes de cerrar D01.

### Respuesta del asesor IA

Voy a leer primero los documentos del proyecto (mapa del campo, notas de lectura, nota de exploración) y buscar los requisitos de tu programa y el archivo `decisiones.md`.

# D01 — Alternativas de tema y tipo de tesis (material para discutir con las asesoras)

## 1. Criterios para compararlas

1. Respaldo del vacío en el corpus.
2. Dependencia de acceso a terceros (equipos, empresas, participantes).
3. Riesgo de traslape con trabajo existente.
4. Calidad de la evidencia que la tesis podría producir.
5. Compatibilidad con el programa (desconocida).
6. Tiempo y carga de trabajo (desconocidos).

## 2. Opciones

### Opción 1. Tesis aplicada: probar en un contexto real un enfoque que ya existe
- **Problema potencial:** que los enfoques propuestos funcionen o no cuando equipos reales los usan.
  - [F] Silva 2019 y Miranda 2024 no tienen validación empírica.
  - [F] Campoverde-Molina evaluó un solo portal y Quintal una sola empresa.
  - [F] Vinadé 2025 usó 5 participantes en un entorno simulado, y su trabajo futuro propone "múltiples estudios de caso en equipos reales".
- **Contribución:** evidencia empírica (estudio de caso, investigación-acción o cuasi-experimento) sobre aplicabilidad y efectos de un enfoque existente. La contribución es validar, no inventar.
- **Evidencia necesaria:**
  - Un equipo u organización dispuesto a participar.
  - Un enfoque operativo y disponible para probar. Los materiales de Vinadé 2025 están en figshare [F]. Miranda 2024 solo planea sus artefactos [F].
  - Una línea base.
  - Una medida de resultado defendible.

### Opción 2. Tesis de desarrollo: construir un artefacto que operacionalice WCAG
- **Problema potencial:** la brecha entre el estándar y la práctica, sobre todo en la especificación temprana.
  - [F] Vinadé 2025 reporta que WCAG fue el componente más difícil de aplicar.
  - [F] Miranda 2022 y 2024 señalan la falta de apoyo operativo en agile.
  - [F] Miranda 2022: 13 participantes, y los criterios de aceptación son el artefacto más usado (53,8 %).
- **Contribución:** un artefacto (guía, plantilla, catálogo, herramienta o método) con evaluación.
- **Evidencia necesaria:**
  - Requisitos del artefacto obtenidos de practicantes.
  - Una comparación con lo existente. Vinadé 2025 describe a Oliveira (catálogo con OmnesWeb), el framework de Miranda y su propio Path4All [F].
  - Un plan de evaluación con usuarios.

### Opción 3. Tesis de revisión: síntesis focalizada de un subtema
- **Problema potencial:** evidencia dispersa o contradictoria en un recorte específico.
  - [F] Cruz-Portilla y Fernández-Castillo proponen agrupar las prácticas por tipo de discapacidad como trabajo futuro (Fernández-Castillo lo dice en sus conclusiones).
  - [F, vía mapa] Las revisiones discrepan sobre la fase de construcción, que es la menos tratada para Cruz-Portilla y la segunda más tratada para Fernández-Castillo.
- **Contribución:** una síntesis (SLR o mapeo) con un recorte nuevo.
- **Evidencia necesaria:**
  - Un protocolo y una búsqueda sistemática propios. Tus 15 fuentes son un corpus de exploración, no una búsqueda.
  - Como referencia de esfuerzo, Fernández-Castillo partió de más de 50 000 resultados (suma mía de sus cuatro bases) para llegar a 29 estudios [F, cálculo mío].
  - Un argumento de por qué otra revisión aporta algo nuevo. Ya existen cuatro en el corpus [F, vía mapa].

### Opción 4. Estudio empírico diagnóstico: encuesta, entrevistas o caso en un contexto poco cubierto
- **Problema potencial:** por qué se descuida la accesibilidad y qué factores operan en contextos no estudiados.
  - [F, vía mapa] Azenkot solo incluyó empresas grandes y Vinadé 2023 una sola empresa.
  - [F, vía mapa] Bi reporta descuido en organizaciones pequeñas.
  - [F, vía mapa] Vinadé 2024 plantea como pendiente el efecto de leyes y de pedidos de clientes.
- **Contribución:** evidencia descriptiva o explicativa sobre barreras y práctica.
- **Evidencia necesaria:**
  - Acceso a una muestra.
  - Un instrumento. El de Vinadé 2024 es un preprint con nota de no citar y una inconsistencia numérica detectada en el mapa (36/59 no es 52,54 %).
  - Un recorte de contexto cuyo vacío tendrías que demostrar.

### Opción 5. Híbrida (desarrollo + validación acotada, p. ej. con Design Science Research)
- **Problema potencial:** combina el de las opciones 1 y 2.
- **Contribución:** artefacto más evidencia inicial de uso.
- **Evidencia necesaria:** la suma de las opciones 1 y 2.
- **Respaldo:** Campoverde-Molina siguió DSR [notas_lectura]. Sus resultados muestran las limitaciones de evaluar con poco alcance: un portal, 32 problemas y 24 KPIs resueltos [F].

### Comparación (valoración mía, provisional [I])

| Opción | Respaldo del vacío | Acceso a terceros | Riesgo de traslape | Riesgo principal |
|---|---|---|---|---|
| 1. Aplicada | Alto | Alto | Medio | Medir el resultado con validez |
| 2. Desarrollo | Medio-alto | Medio | Alto | Evaluación débil o artefacto redundante |
| 3. Revisión | Medio | Bajo | Alto, salvo recorte estrecho | Que el programa la acepte o parezca solo un resumen |
| 4. Diagnóstico | Medio | Alto | Medio-alto | Novedad baja y muestra pequeña |
| 5. Híbrida | Medio-alto | Alto | Alto | Alcance excesivo |

**Transversal: IA.** Tu nota de exploración muestra interés en IA y en costos y beneficios. El mapa no registra ninguna fuente centrada en esos temas [F, no exhaustivo]. Cualquier opción que los incluya requiere una búsqueda de literatura nueva y no puedo evaluarla con lo que hay.

## 3. La opción que me parece más prometedora y sus argumentos en contra

**Opción 1.** Esto es una interpretación mía y está condicionada a dos cosas que no sé: que tengas acceso a un equipo real y que tu programa acepte una tesis empírica.
- **A favor [F/I]:** es la brecha que más fuentes reportan de forma independiente (Silva, Miranda 2024, Vinadé 2025, Campoverde-Molina, Quintal). Además, Vinadé 2025 dice que los enfoques existentes son "a menudo complejos de adoptar" en agile, lo que hace relevante probarlos en la práctica.
- **Cercanía con tu pregunta preliminar [I]:** tu pregunta (Scrum + WCAG 2.2) encaja en este tipo. No la adopto, y sus supuestos están en la sección 4.

**Mejores argumentos en contra**
1. **Acceso y calendario [I].** Necesitas un equipo dispuesto, varios sprints y tiempo para negociar confidencialidad. Los estudios del corpus son pequeños: 13 participantes en Miranda 2022 y 5 en Vinadé 2025 [F]. Que a otros les costara reclutar es una hipótesis mía [H].
2. **La medida de resultado es el punto más débil.** Una medida como "conformidad con WCAG" tiene tres problemas.
   - [F, vía mapa] Paiva advierte que las métricas basadas solo en herramientas automáticas comprometen la validez.
   - [F, vía mapa] Azenkot estima que solo cerca del 30 % del checklist es automatizable.
   - [F, vía mapa] Mäkipää considera WCAG necesario pero insuficiente.
   - [F] Campoverde-Molina reporta un 94,17 % de errores corregidos con Axe, pero sin usuarios y con pocas herramientas.
3. **Confusión entre método y capacitación [I/F].** Si falta conocimiento es la barrera más citada (74,58 % en Vinadé 2024, vía mapa), cualquier mejora podría deberse a la formación que acompaña al método y no al método.
4. **Lo que se prueba puede no existir todavía en forma operativa [F].** Miranda 2024 es un modelo conceptual y ejemplificado con prácticas hipotéticas. Sus artefactos están por producirse. Quedaría Path4All, que sí tiene materiales, pero ya tiene su propia línea de validación planeada por sus autores.
5. **Originalidad [I].** Validar el método de otros puede percibirse como menos novedoso. Depende de lo que tu programa y tus asesoras valoren.
6. **Atribución débil [I].** Sin grupo comparativo ni línea base, los efectos son difíciles de atribuir (aprendizaje del equipo, efecto de ser observado).

## 4. Evidencia que falta y supuestos

**Evidencia que falta**
- Requisitos del programa, tipos de tesis admitidos, duración y ética. **No especificado en la fuente.**
- `decisiones.md` y el alcance vigente.
- Líneas de las asesoras y acceso real a organizaciones o participantes. **No especificado en la fuente.**
- Una búsqueda de novedad por opción. El corpus es de exploración y no sistemático.
- Lectura completa de todas las fuentes. Solo 6 de las 15 tienen notas de lectura tuyas, y Mäkipää, Quintal y W3C se leyeron en parte [mapa].
- Cobertura geográfica. [H] Casi todo el corpus es de Brasil, Portugal y España.
- Si los vacíos reportados (2019–2025) siguen vigentes hoy. **No especificado en la fuente.**

**Supuestos que parecen estar dados por ciertos**
1. Que el problema está en cómo integrar prácticas al proceso. Tu pregunta preliminar lo presupone, y las fuentes también apuntan a barreras de conocimiento, tiempo y cliente [F].
2. Que Scrum es el proceso relevante. El corpus lo menciona (Miranda 2024, Fernández-Castillo) pero no demuestra que sea el dominante.
3. Que WCAG 2.2 es el objetivo. Las fuentes usan sobre todo 2.0 y 2.1 [F, vía mapa], y 2.2 elimina el criterio 4.1.1 [mapa].
4. Que conformidad con WCAG equivale a accesibilidad (ver argumento 2).
5. Que "mejorar" es medible en el plazo de la tesis.
6. Que tendrás acceso a un equipo real.
7. Que tu programa admite tesis empíricas, de desarrollo o de revisión por igual.
8. Que la acumulación de herramientas debería haber resuelto el problema, como te preguntas en tus notas. Las fuentes ofrecen barreras, pero ninguna prueba causal [I].

## 5. Preguntas para llevar a las asesoras
- ¿Qué tipos de tesis admite el programa, y cuáles son los criterios de aceptación de cada uno?
- ¿Hay acceso a un equipo u organización para el estudio, o conviene descartar las opciones 1, 4 y 5?
- ¿Qué se espera como contribución mínima en una tesis de maestría en este programa?
- ¿Cuántos meses y qué tamaño de trabajo son realistas?
- ¿El interés en IA es parte del tema o solo una curiosidad de exploración?


## D03 — Preguntas, criterios, bases de datos y cadena de búsqueda de la revisión de literatura

**Fecha:** 22/11/2026
**Herramienta:** ChatGPT (asesor IA) y Claude (verificación y pruebas en Google Académico)
**Modelo:** ChatGPT: [completar versión exacta] · Claude: Claude Sonnet 5.5
**Fase:** 2 — Protocolo de revisión de literatura
**Estado:** Pendiente de discusión con asesoras

### Prompt utilizado

Resumen de lo consultado (los prompts completos están en los chats de cada herramienta):

1. A Claude (como tercer asesor): revisión crítica de `protocolo.md` para D03. Se pidió identificar las decisiones metodológicas, proponer 3 a 5 alternativas con criterios, presentar los mejores argumentos en contra, indicar la evidencia faltante y los supuestos, evaluar si las preguntas de investigación se pueden responder y señalar inconsistencias, vacíos y sesgos, sin modificar el protocolo ni decidir por mí.
2. A ChatGPT: se le comunicó la corrección de la semilla (artículos de la Fase 1 en lugar de artículos hallados con la propia cadena) y el resultado de la prueba de recuperación de A3 (10/10 con semilla de la Fase 1). Se le pidió, explícitamente, los 3 mejores argumentos en contra del enfoque, qué le parecía más débil y qué preguntas llevar a las asesoras.

### Respuesta del asesor IA

- **Claude:** identificó que el protocolo tenía rigor propio de una revisión sistemática dentro de una revisión narrativa; que la validación 7/7 era circular; que solo había cadena para una de siete bases; que RQ4 (IA) y RQ5 (costos) no podían responderse con la cadena y la semilla de entonces; y que faltaban criterios operativos y regla para literatura gris.
- **ChatGPT:** señaló que la semilla de la Fase 1 tampoco es un benchmark independiente; que "miles de resultados" no es por sí solo criterio de rechazo y debe medirse la pertinencia; y que A4 y A5' necesitan una forma de validación propia. Propuso siete preguntas para las asesoras.

### Verificación y correcciones

- Conteos y recuperación en Google Académico verificados por mi cuenta (22/11/2026). Pruebas posteriores se detuvieron por CAPTCHA.
- La semilla inicial incluía artículos propuestos por ChatGPT o hallados con la propia cadena. Se reemplazó por 10 artículos de la Fase 1.
- El asesor IA tendió a coincidir con mis planteamientos; se le pidió el contraargumento de forma explícita.
- Decisiones propias tomadas tras la consulta: semilla de 10 artículos; alcance solo de proceso de desarrollo (sin estudios educativos ni auditoría de sitios ya terminados); periodo 2016–2026 con justificación pendiente.

### Preguntas para llevar a las asesoras

1. ¿Sirven las 10 fuentes de la Fase 1 como semilla, o recomiendan otras?
2. ¿Qué artículos de IA y de costos y beneficios recomiendan para validar A4 y A5'?
3. ¿Son aceptables cadenas de miles de resultados en una revisión narrativa, o hay que estrechar?
4. ¿Se acepta el alcance (solo proceso de desarrollo) y el periodo 2016–2026?
5. ¿Con qué criterio se mantienen las siete bases y cómo se adaptan las cadenas?