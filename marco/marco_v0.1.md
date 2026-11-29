# Marco metodológico para integrar accesibilidad (WCAG 2.2 AA) en Scrum. Versión 0.1

Fecha: 2026-11-29. Autor: arquitecto-marco. Estado: aprobado por el revisor en la vuelta 2 (revisiones/2026-11-29_marco_v0.1.md); pendiente de las decisiones de la autora. Ninguna decisión de esta versión está registrada en registro/decisiones.md.

## Cambios en esta versión

- Primera versión. No existe una versión anterior; no se sobrescribió ningún archivo. Este texto corrige la v0.1 en el mismo archivo, por indicación del jefe.
- Se definen 19 prácticas (P01 a P19) organizadas en tres agentes (PO, Developers, SM) y distribuidas en las cinco partes del marco.
- Tipos de respaldo tras la vuelta 1: (a) 3 (P13, P14, P16); mixta 9 (P03, P05, P06, P07, P08, P11, P12, P17, P19); (b) 4 (P01, P02, P09, P18); (c) 3 (P04, P10, P15). Se añadió el tipo "mixta".
- Roll (2025) es literatura gris y D03 (registro/decisiones.md) la limita a contexto. Ninguna práctica la usa como respaldo; donde aparece se rotula "Contexto (D03)". Ocho prácticas la citan (P01, P04, P05, P08, P12, P14, P15, P16) y llevan la alerta "Roll = contexto (D03)". Por eso P01 pasó a (b) y P04 y P15 a (c). La antigua decisión D2 se cerró.
- Desacuerdos con la propuesta del revisor (una línea cada uno): P01 queda en (b), no mixta, porque Roll era su único respaldo de contenido. P08 queda mixta, no (c), porque Ortiz et al. (p. 356) lista "Manual and automated testing". P05 queda mixta porque combina dos fichas (Scrum Guide p. 8 y Ortiz p. 356); es una inferencia y está marcada.
- Parte 4: nueva columna "Estado" para cada criterio (nombre, nivel y "nuevo en 2.2"). P02, P03 y P13 citan solo criterios con ficha hasta que se apruebe WCAG 2.2.
- Agentes por rol, no por fase. P14 pasó al agente Developers. P13 y P19 se ubican antes del primer Sprint o en la Planning.
- Se retiraron las marcas † de Roll pp. 34 y 36 (el revisor verificó esas páginas) y el contenido de la candidata W3C en P18. Se corrigieron las inconsistencias menores (ancla SG de P18 y P19, conteo de D7, notas de "Respaldo correcto").
- Insumos usados: las 7 fichas de investigacion/fichas/, investigacion/matriz_cobertura.md, 02_literatura/protocolo.md (RQ1 a RQ5), registro/decisiones.md (D03) y, solo como contexto, 07_redaccion/capitulos/cap2_estado_arte.tex. Las fuentes de investigacion/fuentes_propuestas.md se nombran únicamente como candidatas "pendiente de aprobación"; investigacion/fuentes_aprobadas.md está vacío.

---

## Convenciones

**Tipos de respaldo.**
- (a) Ficha con cita literal y página que respalda el contenido de accesibilidad y el lugar o responsable en Scrum.
- Mixta. El contenido de accesibilidad tiene ficha, pero el lugar o el responsable en Scrum son diseño (o el contenido sale de combinar dos fichas, y entonces se dice). Cada práctica mixta indica qué parte tiene ficha y cuál es diseño.
- (b) HUECO DE EVIDENCIA: se indica qué fuente haría falta y, si existe, la candidata de fuentes_propuestas.md como "pendiente de aprobación". Una candidata no es respaldo.
- (c) PROPUESTA DE DISEÑO (sin respaldo en fuentes). Equivale a "PROPUESTA SIN RESPALDO" de la skill practica-marco.
- Nunca se presenta (b), (c) o mixta como si fuera (a).

**Roll (2025) = contexto (D03).** Es una tesis de maestría (literatura gris). D03 la limita a contexto. Se rotula "Contexto (D03)" y no cuenta como respaldo. Una excepción tendría que pedirse a las asesoras.

**Fuerza del respaldo (en (a) y mixta).** "Directa" cuando la cita describe la práctica; "indirecta" cuando describe un problema, una práctica actual de otro equipo, una etiqueta de figura o una propuesta no aplicada. Ninguna cita de las fichas mide el efecto de una práctica sobre la conformidad WCAG en un equipo Scrum.

**Ancla SG.** Indica si la Scrum Guide 2020 (ficha schwaber-2020-scrum-guide) respalda el lugar donde se inserta la práctica. "Sí (lugar)": hay cita sobre ese evento, artefacto o rol y la práctica se apoya en ella. "Parcial": la cita define el elemento, pero no obliga a la práctica. "No": la ubicación es decisión de diseño. Ninguna ancla respalda contenido de accesibilidad, porque la Scrum Guide no lo trata. Las fichas de accesibilidad no nombran eventos, artefactos o roles de Scrum, salvo la etapa "Evaluation - DoD" de Ortiz.

**Citas.** Se toman de las fichas, que el revisor verificó contra los PDF (revisiones/2026-11-29_fichas_v1.md).

**Reglas del marco.**
1. La conformidad WCAG 2.2 AA la determinan herramientas automatizadas y auditoría manual. Ningún agente de IA decide si un ítem cumple. Los agentes proponen borradores y listas; el rol humano decide.
2. Se usa solo lo definido en la Scrum Guide 2020: no se crean roles ni eventos. Checklists y registros son apoyos dentro de eventos existentes.
3. Los registros viven en Jira como campos, etiquetas o enlaces que el equipo llena. El marco no exige sincronización automática.
4. Fuera de alcance: SAFe, Kanban, móvil, modelo de madurez propio, personas con discapacidad como participantes. Los modelos de madurez solo sirven como contexto o como instrumento de diagnóstico (C7).

---

## Las cinco partes

### Parte 1. Componentes

| ID | Componente | Contenido mínimo | Prácticas que lo usan |
| --- | --- | --- | --- |
| C1 | DoD accesible | Ítems de accesibilidad añadidos a la DoD del equipo (ver P13) | P13, P14, P16 |
| C2 | Plantilla de historia con criterios POUR | Ver abajo | P01, P02 |
| C3 | Checklists por evento | Una lista corta por evento (ver abajo) | P04, P10, P15, P16, P17, P18 |
| C4 | Registro de verificación por ítem | Herramienta y fecha, criterios WCAG revisados, resultado, revisor humano, propuesta de IA aceptada, modificada o rechazada | P07, P08, P11, P12, P14 |
| C5 | Etiqueta de Jira "accesibilidad" | Para hallazgos, ítems y tareas; permite filtrar y calcular indicadores | P03, P10, P17 |
| C6 | Regla "el agente propone, el rol decide" | Los agentes redactan; una persona aprueba; la conformidad no la decide un agente | P11 y todos los agentes |
| C7 | Línea base de diagnóstico (opcional, ver D9) | Una medición inicial y otra final con herramienta automatizada sobre una muestra más revisión manual. No es un modelo de madurez propio | Instrumento de la investigación, no práctica de Scrum |

Respaldo de los componentes: el de las prácticas que los usan, salvo C7. C7 se apoya en Nacheva (2025), que usa Google Lighthouse sobre 5 sitios ("Statistical representativeness of results is not met, but approbation of the approach.", p. 233), y en Ortiz et al. (2024), que midió el nivel con el W3C Accessibility Maturity Model, Dimensión 4 (p. 355, §3). Ambas son fuentes de contexto, no de método validado.

**C2. Plantilla de historia (borrador).** Los criterios WCAG se eligen de la Parte 4 (mientras WCAG 2.2 no esté aprobada, solo los de Estado "ficha").

```
Como <rol>, quiero <acción>, para <beneficio>.
Necesidad de accesibilidad: <barreras posibles de usuarios finales con discapacidad en este ítem> (P01)
Criterios de aceptación de accesibilidad (WCAG 2.2 AA) (P02):
- Perceptible: <criterio verificable> [WCAG n.n.n]
- Operable:    <criterio verificable> [WCAG n.n.n]
- Comprensible:<criterio verificable> [WCAG n.n.n]
- Robusto:     <criterio verificable> [WCAG n.n.n]
```

**C3. Checklists por evento (borrador).**
- Planning: ¿el ítem trae criterios de P02? ¿hay tareas de verificación en el Sprint Backlog (P05)? ¿el diseño trae anotaciones (P06)?
- Daily: ¿hay ítems con hallazgo abierto que bloquean el avance? (P10)
- Review: ¿cada ítem a presentar tiene la evidencia de la DoD? ¿se muestra el estado de verificación? (P16)
- Retrospectiva: ¿se revisaron los indicadores? ¿se revisó la acción anterior? ¿hay una acción nueva con dueño? (P17, P18)

### Parte 2. Puntos de inserción

| Elemento de Scrum | Ancla en la Scrum Guide 2020 (ficha) | Prácticas |
| --- | --- | --- |
| Sprint | Sin cita en la ficha (ver H9) | Ninguna |
| Sprint Planning | "Sprint Planning initiates the Sprint by laying out the work to be performed for the Sprint." (p. 8) | P04, P19 |
| Daily Scrum | "...inspect progress toward the Sprint Goal and adapt the Sprint Backlog as necessary..." (p. 9) | P10 |
| Sprint Review | "The purpose of the Sprint Review is to inspect the outcome of the Sprint and determine future adaptations." (p. 9) | P16 |
| Retrospectiva | "The purpose of the Sprint Retrospective is to plan ways to increase quality and effectiveness." (p. 10) | P17, P18 |
| Product Backlog | "The Product Backlog is an emergent, ordered list of what is needed to improve the product." (p. 10) | P01, P02, P03 |
| Sprint Backlog | "...an actionable plan for delivering the Increment (how)." (p. 11) | P05, P06, P07, P08, P11 |
| Incremento | "Each Increment is additive to all prior Increments and thoroughly verified..." (p. 11) | P09, P12 |
| Definition of Done | "The Definition of Done is a formal description of the state of the Increment when it meets the quality measures required for the product." (p. 12) | P13, P14 |
| Todos los eventos (apoyo) | No aplica | P15 |

La matriz de cobertura deja vacías las filas de Sprint Planning, Daily, Review, Retrospectiva, Product Backlog, Sprint Backlog e Incremento: ninguna ficha de accesibilidad las trata. Las anclas de arriba salen solo de la Scrum Guide. La fila Definition of Done es la única con ficha de accesibilidad (Ortiz et al., 2024).

### Parte 3. Responsabilidades

Cada práctica tiene un solo responsable. Los agentes de la herramienta acompañan al rol, pero no lo sustituyen.

| Rol | Ancla en la Scrum Guide 2020 | Prácticas | Total |
| --- | --- | --- | --- |
| Product Owner | "The Product Owner is accountable for maximizing the value of the product resulting from the work of the Scrum Team." (p. 5) | P01, P02, P03, P04 | 4 |
| Scrum Master | "Helping the Scrum Team focus on creating high-value Increments that meet the Definition of Done;" y "Causing the removal of impediments to the Scrum Team's progress;" (p. 6) | P13, P15, P16, P17, P18, P19 | 6 |
| Developers | "Instilling quality by adhering to a Definition of Done;" (p. 5) | P05, P06, P07, P08, P09, P10, P11, P12, P14 | 9 |

Ninguna ficha asigna responsabilidades de accesibilidad a estos tres roles. Ortiz et al. (2024, p. 357) las asigna a "Accessibility Team" y "Product Team". Toda la tabla es decisión de diseño (ver H1 y D5). Nota: la Scrum Guide asigna la DoD al Scrum Team y su cumplimiento a los Developers (p. 12); que el SM facilite P13 y compruebe P16 es diseño (D5).

### Parte 4. Criterios de verificación (WCAG 2.2 AA)

Lista inicial de 15 criterios. La autora decide cuántos entran al piloto (D7). La conformidad se determina con herramientas y revisión manual. Ninguna ficha reporta datos empíricos sobre los criterios nuevos de WCAG 2.2.

Estado: "ficha" significa que el número, el nombre y el nivel están en una ficha. "Pendiente de verificar contra WCAG 2.2" significa que el dato lo escribió el arquitecto de memoria y no está en ninguna ficha ni en fuentes aprobadas. Mientras WCAG 2.2 no esté aprobada, P02, P03 y P13 remiten solo a los criterios con Estado "ficha".

| Criterio | Nivel | Estado | Respaldo y verificación |
| --- | --- | --- | --- |
| 1.1.1 Contenido no textual | A | Ficha (número, nombre y nivel) | fuglerud-2024-ai-testing, p. 456; los verificadores tradicionales no lo prueban de forma confiable (p. 455, §3). Herramienta más revisión humana |
| 1.4.5 Imágenes de texto | AA | Ficha (número, nombre y nivel) | fuglerud-2024-ai-testing, p. 456. Igual que 1.1.1 |
| 3.1.1 Idioma de la página | A | Ficha (número, nombre y nivel) | fuglerud-2024-ai-testing, p. 456; el atributo lang figura entre los problemas frecuentes de Lighthouse (nacheva-2025-maturity-models, p. 235). Herramienta; revisión humana recomendable (p. 459) |
| 3.1.2 Idioma de las partes | AA | Ficha (número, nombre y nivel) | fuglerud-2024-ai-testing, p. 456. Igual que 3.1.1 |
| 1.3.1 Información y relaciones | A | Ficha (número y nombre); nivel pendiente de verificar contra WCAG 2.2 | ortiz-2024-adoption-plan, p. 356, §5.1: el audit de 2023 reporta fallos en este criterio. Verificación por definir según la herramienta |
| 4.1.2 Nombre, función, valor | A | Ficha (número y nombre); nivel pendiente de verificar contra WCAG 2.2 | ortiz-2024-adoption-plan, p. 356, §5.1. Verificación por definir según la herramienta |
| 1.4.3 Contraste (mínimo) | AA | Pendiente de verificar contra WCAG 2.2 (número, nombre y nivel) | La ficha solo respalda el problema: nacheva-2025-maturity-models, p. 235, "Background and foreground colors do not have a sufficient contrast ratio". Herramienta |
| 2.1.1 Teclado; 2.4.7 Foco visible | A; AA | Pendiente de verificar contra WCAG 2.2 | (b) HUECO: texto normativo de WCAG 2.2. Revisión manual con teclado (P08) |
| 2.4.11 Foco no oculto (mínimo); 2.5.7 Movimientos de arrastre; 2.5.8 Tamaño del objetivo (mínimo); 3.3.8 Autenticación accesible (mínimo) | AA; nuevos en 2.2 | Pendiente de verificar contra WCAG 2.2 (número, nombre, nivel y "nuevo en 2.2") | (b) HUECO: texto normativo de WCAG 2.2. Verificación por definir |
| 3.2.6 Ayuda consistente; 3.3.7 Entrada redundante | A; nuevos en 2.2 | Pendiente de verificar contra WCAG 2.2 (número, nombre, nivel y "nuevo en 2.2") | (b) HUECO: texto normativo de WCAG 2.2. Verificación por definir |

Candidatas pendientes de aprobación para cerrar el hueco: W3C, WCAG 2.2; W3C, Understanding WCAG 2.2.

### Parte 5. Mecanismo de mejora (Retrospectiva)

El ciclo es: medir (indicadores del Sprint, P17), inspeccionar y decidir (Retrospectiva, P18), cambiar (DoD y checklists, P13 y P15) y volver a medir en el Sprint siguiente. Los dos pasos que ocurren en la Retrospectiva son P17 y P18.

La Retrospectiva no tiene respaldo en ninguna ficha como mecanismo de mejora de accesibilidad (matriz_cobertura.md). Las tres fichas de modelos de madurez (nacheva-2025-maturity-models, halbach-2024-udmm, quintal-2018-modecua) declaran que no respaldan este mecanismo. Solo aportan contexto y, con C7, un instrumento de diagnóstico. La Scrum Guide respalda el propósito del evento ("...plan ways to increase quality and effectiveness.", p. 10) y que la Retrospectiva inspecciona la DoD (p. 10), pero no trata accesibilidad.

---

## Prácticas por agente de la herramienta

Los tres agentes son por rol (PO, Developers, SM). Cada agente acompaña a su rol durante todo el Sprint. El énfasis del agente PO es temprano (Product Backlog, historias, criterios de aceptación y Planning). El énfasis del agente Developers es la construcción y la verificación. El énfasis del agente SM es la DoD y la mejora. El agente prepara borradores y listas; el responsable de cada práctica es el rol humano indicado.

Shift left. Llevar la accesibilidad a todo el ciclo y no dejarla para el final es un principio de diseño de esta tesis. Como contexto, Roll (2025, p. ii, Abstract) investiga "incorporating accessibility from the onset" (Contexto (D03), no respaldo). Aplicación en el marco: 15 de las 19 prácticas (todas salvo P15 a P18) ocurren antes del Review, y P13, P15 y P19 se preparan antes del primer Sprint.

---

## Agente PO (énfasis temprano: Product Backlog, historias, criterios de aceptación, Planning)

### P01 Necesidad de accesibilidad en la historia

- Punto de inserción: Product Backlog (refinamiento)
- Responsable: Product Owner
- Qué se hace: Al refinar un ítem que cambia la interfaz, el PO completa la línea "Necesidad de accesibilidad" de la plantilla C2. Describe las barreras posibles para los usuarios finales con discapacidad a quienes está dirigido el ítem. Son destinatarios descritos en la historia (descripción o persona ficticia), no participantes de la evaluación. No se recluta a nadie.
- Criterio de verificación: Evidencia observable: el campo está completo antes de la Planning. No aplica un criterio WCAG; es insumo de P02.
- Evidencia que queda: Campo "Necesidad de accesibilidad" en el ítem de Jira.
- Respaldo: (b) HUECO DE EVIDENCIA: falta una fuente arbitrada sobre considerar necesidades de usuarios con discapacidad al redactar historias. Contexto (D03): roll-2025-beyond-compliance, p. 63, §4.2.3: "When planning, users with disabilities have to be considered in user stories or personas." Candidata pendiente de aprobación: Vinadé, Goelzer y Marczak (2026). Ancla SG: Parcial (el refinamiento existe, p. 10, pero la Scrum Guide no pide esto). Alerta: Roll = contexto (D03).
- Alternativa: No tener campo propio y derivar la necesidad solo de los criterios WCAG de P02.
- Contraargumento: Sin participantes con discapacidad (fuera de alcance), la descripción refleja supuestos del equipo y puede volverse un trámite.
- Notas finales (1 a 5): Observable 4, Sin ambigüedad 4, Compatible con Scrum 5, Un solo responsable 5, Respaldo correcto 5.

### P02 Criterios de aceptación de accesibilidad por ítem

- Punto de inserción: Product Backlog (refinamiento)
- Responsable: Product Owner
- Qué se hace: Cada ítem con interfaz lleva criterios de aceptación de accesibilidad, redactados de forma verificable y agrupados por Perceptible, Operable, Comprensible y Robusto (plantilla C2). Cada criterio cita un criterio WCAG de la Parte 4 con Estado "ficha", hasta que se apruebe WCAG 2.2.
- Criterio de verificación: Evidencia observable: al menos un criterio de aceptación de accesibilidad por ítem, con el número del criterio WCAG.
- Evidencia que queda: Plantilla C2 completa en el ítem de Jira.
- Respaldo: (b) HUECO DE EVIDENCIA: falta una fuente que respalde criterios de aceptación de accesibilidad por ítem, agrupados por POUR y ligados a WCAG 2.2. Lo que hay es contexto: ortiz-2024-adoption-plan, p. 356, §4.1, documenta como brecha "the absence of defined accessibility acceptance criteria", y la Figura 3 (p. 359) lista "Acceptance criteria" entre los puntos de control; el plan no está aplicado (p. 355, §3) y ligarlo al Product Backlog es inferencia (matriz). quintal-2018-modecua (p. 6, Tabla 2) lista solo tres principios, tomados de WCAG 2.0. Candidatas pendientes de aprobación: W3C, Understanding WCAG 2.2; Vinadé, Goelzer y Marczak (2026). Ancla SG: No.
- Alternativa: Poner criterios genéricos solo en la DoD (P13), sin criterios por ítem.
- Contraargumento: Aumenta la carga del refinamiento y los criterios pueden copiarse sin pensar. Ninguna ficha cuantifica el costo.
- Notas finales (1 a 5): Observable 5, Sin ambigüedad 4, Compatible con Scrum 5, Un solo responsable 5, Respaldo correcto 5.

### P03 Hallazgos de accesibilidad como ítems ordenados

- Punto de inserción: Product Backlog
- Responsable: Product Owner
- Qué se hace: Cada hallazgo de accesibilidad que no se resuelve dentro del Sprint (de herramienta, revisión manual o auditoría externa) se registra como ítem del Product Backlog con la etiqueta C5 y el criterio WCAG fallado. El PO lo ordena junto con el resto.
- Criterio de verificación: Evidencia observable: ningún hallazgo conocido sin ítem; cada ítem indica el criterio WCAG fallado. Si el criterio no tiene Estado "ficha" en la Parte 4, se describe el problema y se marca "por verificar".
- Evidencia que queda: Filtro "accesibilidad" del tablero de Jira, con orden visible.
- Respaldo: Mixta. Parte con ficha: ortiz-2024-adoption-plan, p. 356, §4.1: punto de control actual del equipo de accesibilidad "Management, prioritization, and response to incidents reported by clients."; schwaber-2020-scrum-guide, p. 10: lista "emergent, ordered". Fuerza: indirecta (Ortiz habla de incidentes de clientes, no de hallazgos del Sprint). Parte de diseño: que el PO ordene los hallazgos (la Scrum Guide no dice quién ordena en la ficha), la etiqueta C5 y el registro de cada hallazgo. Ancla SG: Sí (lugar).
- Alternativa: Llevar los hallazgos en la herramienta de defectos del equipo, sin pasar por el Backlog.
- Contraargumento: Si el PO prioriza funcionalidades, el Backlog acumula deuda de accesibilidad que nunca se ordena arriba.
- Notas finales (1 a 5): Observable 5, Sin ambigüedad 4, Compatible con Scrum 5, Un solo responsable 5, Respaldo correcto 4.

### P04 Verificación de preparación en Sprint Planning

- Punto de inserción: Sprint Planning
- Responsable: Product Owner
- Qué se hace: Antes de seleccionar un ítem con interfaz, el PO usa la checklist de Planning (C3) para confirmar que el ítem trae criterios de P02. Si faltan, se completan en la propia Planning o el ítem queda para otro Sprint por acuerdo del equipo.
- Criterio de verificación: Evidencia observable: todos los ítems seleccionados con interfaz tienen criterios de aceptación de accesibilidad.
- Evidencia que queda: Checklist de Planning (C3) registrada en el ticket o página del Sprint.
- Respaldo: (c) PROPUESTA DE DISEÑO (sin respaldo en fuentes). Contexto (D03): roll-2025-beyond-compliance, p. 62: "However, due to accessibility being neglected throughout the entire planning stage, no accessibility testing was planned, leading to no accessibility feedback and thus no maintenance on the application's accessibility." (describe una causa en un SDLC sin Scrum). schwaber-2020-scrum-guide, p. 8, solo define la Planning. Ancla SG: Parcial. Alerta: Roll = contexto (D03).
- Alternativa: Hacer esta verificación en el refinamiento y no en la Planning.
- Contraargumento: Una checklist adicional alarga la Planning; el equipo puede marcarla sin revisarla.
- Notas finales (1 a 5): Observable 4, Sin ambigüedad 4, Compatible con Scrum 4, Un solo responsable 4, Respaldo correcto 5.

---

## Agente Developers (énfasis en construcción y verificación: Sprint Backlog, Daily, Incremento, DoD)

### P05 Tareas de accesibilidad en el Sprint Backlog

- Punto de inserción: Sprint Backlog (generado en Sprint Planning)
- Responsable: Developers
- Qué se hace: Para cada ítem seleccionado, los Developers crean tareas de implementación y de verificación de accesibilidad (P07 y P08) enlazadas a los criterios de P02.
- Criterio de verificación: Evidencia observable: cada ítem con interfaz tiene al menos una subtarea de verificación con el criterio WCAG enlazado.
- Evidencia que queda: Subtareas en Jira.
- Respaldo: Mixta (el contenido sale de combinar dos fichas; es inferencia). Parte con ficha: schwaber-2020-scrum-guide, p. 8 (tema tres): "For each selected Product Backlog item, the Developers plan the work necessary to create an Increment that meets the Definition of Done." y p. 11 ("an actionable plan for delivering the Increment (how)"); ortiz-2024-adoption-plan, p. 356, §4.1 y Figura 1: la DoD incluye "Verification WCAG". Si la DoD incluye verificación WCAG, el plan de los Developers debe incluirla. Fuerza: indirecta. Parte de diseño: crear subtareas explícitas. Contexto (D03): roll-2025-beyond-compliance, p. 62 (cita de P04). Ancla SG: Sí (lugar). Alerta: Roll = contexto (D03).
- Alternativa: No crear tareas y verificar con la DoD (P14).
- Contraargumento: Las tareas duplican lo que ya dice la DoD y recargan el tablero.
- Notas finales (1 a 5): Observable 5, Sin ambigüedad 4, Compatible con Scrum 5, Un solo responsable 5, Respaldo correcto 4.

### P06 Anotaciones de accesibilidad en el diseño

- Punto de inserción: Sprint Backlog (trabajo de diseño dentro del Sprint)
- Responsable: Developers
- Qué se hace: Quien diseña un ítem entrega el diseño con anotaciones de accesibilidad (orden de foco, nombre accesible de controles, contraste, mensajes de error). Otra persona del equipo las revisa antes de implementar. Los diseñadores se consideran Developers (ver D6).
- Criterio de verificación: Evidencia observable: el diseño tiene capa de anotaciones. Indicador: porcentaje de prototipos con anotaciones (Ortiz et al., Tabla 1, p. 358).
- Evidencia que queda: Archivo de diseño con anotaciones, enlazado al ítem.
- Respaldo: Mixta. Parte con ficha: ortiz-2024-adoption-plan, p. 356, §4.1: "Accessibility review and annotations in the design stage for new features."; Tabla 1, p. 358: "Percentage of prototypes that include Accessibility annotations". Fuerza: directa para el contenido. Parte de diseño: que los diseñadores sean Developers (la ficha de la Scrum Guide no trae la definición, H9; Ortiz asigna estas tareas al equipo de accesibilidad) y que el responsable sea ese rol. Ancla SG: No.
- Alternativa: Una checklist de accesibilidad para diseñadores en lugar de anotaciones por ítem.
- Contraargumento: Si el equipo no tiene diseñador, la práctica no aplica; las anotaciones se desactualizan.
- Notas finales (1 a 5): Observable 5, Sin ambigüedad 4, Compatible con Scrum 4, Un solo responsable 4, Respaldo correcto 4.

### P07 Verificación automatizada por ítem

- Punto de inserción: Sprint Backlog (construcción)
- Responsable: Developers
- Qué se hace: Antes de pasar un ítem a revisión, quien lo implementó ejecuta la herramienta automática de análisis WCAG que eligió el equipo sobre las páginas o componentes del ítem. Corrige o registra cada hallazgo (P03).
- Criterio de verificación: Informe de la herramienta sin errores abiertos o con cada hallazgo registrado. Criterios de la Parte 4 que la herramienta cubra. La herramienta cubre solo un subconjunto de criterios.
- Evidencia que queda: Informe adjunto al ítem (C4).
- Respaldo: Mixta. Parte con ficha: nacheva-2025-maturity-models, p. 237, §4: "Automated evaluations provide actionable insights, allowing developers to make necessary adjustments to enhance website accessibility over time;" (habla de auditorías regulares, no de una corrida por ítem); ortiz-2024-adoption-plan, p. 356, §4.1: punto de control "Manual and automated testing". Límite: fuglerud-2024-ai-testing, p. 455, §2.1: "The results of existing WCAG checkers differ from one tool to another, and they often cover different subsets of the guidelines." Fuerza: indirecta; la prueba de Nacheva no es representativa (p. 233). Parte de diseño: la corrida por ítem y el responsable. Ancla SG: No.
- Alternativa: Ejecutar la herramienta solo antes del Review, contra el principio de shift left.
- Contraargumento: Un informe limpio puede dar falsa seguridad, porque las herramientas difieren y no cubren todo.
- Notas finales (1 a 5): Observable 5, Sin ambigüedad 4, Compatible con Scrum 5, Un solo responsable 5, Respaldo correcto 4.

### P08 Revisión manual por ítem

- Punto de inserción: Sprint Backlog (verificación)
- Responsable: Developers
- Qué se hace: Una persona distinta de quien implementó el ítem lo revisa con teclado y un lector de pantalla, contra los criterios de aceptación (P02) y los criterios manuales de la Parte 4. Registra aprobado o hallazgos.
- Criterio de verificación: Criterios de la Parte 4 marcados para revisión manual. Evidencia observable: registro con revisor, herramienta usada y resultado.
- Evidencia que queda: Registro de verificación C4.
- Respaldo: Mixta. Parte con ficha: ortiz-2024-adoption-plan, p. 356, §4.1: punto de control actual del equipo de accesibilidad "Manual and automated testing."; fuglerud-2024-ai-testing, p. 459: "human verification of the algorithm results is still advisable." Fuerza: indirecta. Parte de diseño: el uso de teclado y lector de pantalla, que sea otra persona y que el responsable sean los Developers. Contexto (D03): roll-2025-beyond-compliance, p. 36, describe su propia auditoría con la extensión Web Developer y NVDA. Ancla SG: No. Alerta: Roll = contexto (D03).
- Alternativa: Auditoría manual externa periódica en lugar de revisión por ítem.
- Contraargumento: Exige conocimiento que el equipo puede no tener (Ortiz, p. 356: el Product Team depende del equipo de accesibilidad por "insufficient knowledge"), y consume tiempo del Sprint.
- Notas finales (1 a 5): Observable 5, Sin ambigüedad 4, Compatible con Scrum 5, Un solo responsable 5, Respaldo correcto 4.

### P09 Verificación automatizada continua

- Punto de inserción: Incremento (integración)
- Responsable: Developers
- Qué se hace: La verificación automática de P07 se ejecuta en cada integración al repositorio principal y avisa si aparecen errores nuevos.
- Criterio de verificación: Evidencia observable: ejecución registrada en cada integración. Criterios de la Parte 4 que la herramienta cubra.
- Evidencia que queda: Registro de ejecuciones del pipeline.
- Respaldo: (b) HUECO DE EVIDENCIA: falta una fuente empírica sobre pruebas de accesibilidad continuas en equipos ágiles. Candidatas pendientes de aprobación: Campoverde-Molina et al. (2021), "Process model for continuous testing of web accessibility" (semilla 8, sin ficha); Stray et al. (2019), estudio de caso de herramientas de prueba en equipos ágiles. Nota: el capítulo 2 (línea 217) atribuye a Roll el argumento de integrar herramientas en CI/CD, pero la ficha de Roll no lo contiene.
- Alternativa: Ejecutar P07 a mano, una vez por Sprint, antes del Review.
- Contraargumento: Hipótesis del arquitecto: configurar el pipeline puede exceder la capacidad técnica del equipo piloto, y las alertas ruidosas pueden ser ignoradas.
- Notas finales (1 a 5): Observable 5, Sin ambigüedad 4, Compatible con Scrum 5, Un solo responsable 5, Respaldo correcto 5.

### P10 Estado de accesibilidad en el Daily Scrum

- Punto de inserción: Daily Scrum
- Responsable: Developers
- Qué se hace: En el Daily, los Developers mencionan solo los hallazgos de accesibilidad abiertos que bloquean un ítem y los ajustes necesarios al Sprint Backlog. El tablero muestra con la etiqueta C5 los ítems con hallazgo abierto.
- Criterio de verificación: Evidencia observable: cada bloqueo declarado tiene una tarea nueva o actualizada en el Sprint Backlog.
- Evidencia que queda: Tablero de Jira con etiquetas y tareas.
- Respaldo: (c) PROPUESTA DE DISEÑO (sin respaldo en fuentes). schwaber-2020-scrum-guide, p. 9, solo respalda el propósito del evento: "The purpose of the Daily Scrum is to inspect progress toward the Sprint Goal and adapt the Sprint Backlog as necessary, adjusting the upcoming planned work." Ancla SG: Parcial. La fila Daily Scrum de la matriz está vacía.
- Alternativa: No agregar nada al Daily; los hallazgos se gestionan en P07, P08 y P03.
- Contraargumento: Convertir la accesibilidad en tema fijo del Daily lo aparta del Sprint Goal.
- Notas finales (1 a 5): Observable 4, Sin ambigüedad 4, Compatible con Scrum 5, Un solo responsable 5, Respaldo correcto 5.

### P11 Revisión humana de lo producido por un agente de IA

- Punto de inserción: Sprint Backlog (construcción y verificación)
- Responsable: Developers
- Qué se hace: Todo texto alternativo, etiqueta, código o resultado de verificación propuesto por un agente de IA lo revisa y aprueba una persona antes de marcar el ítem como Done. La conformidad se decide con herramientas y revisión manual, no con el agente.
- Criterio de verificación: Evidencia observable: en C4, campos "revisado por" y "propuesta del agente: aceptada, modificada o rechazada". Caso típico: 1.1.1 (descriptividad del texto alternativo).
- Evidencia que queda: Registro de verificación C4.
- Respaldo: Mixta. Parte con ficha: fuglerud-2024-ai-testing, p. 459, §5: "Despite the significant improvement in automation, human verification of the algorithm results is still advisable."; p. 459, §6: los prototipos "require further fine-tuning to reduce false positives and negatives." Fuerza: directa para esos prototipos de aprendizaje automático, probados en pocos sitios (p. 459). Parte de diseño: extender la regla a cualquier agente de IA, ubicarla antes de Done y asignarla a los Developers (extrapolación). Ancla SG: No.
- Alternativa: Limitar los agentes a redactar borradores y no permitirles proponer código ni resultados de verificación.
- Contraargumento: Hipótesis del arquitecto: la revisión puede volverse aprobación mecánica; ninguna ficha mide ese riesgo.
- Notas finales (1 a 5): Observable 5, Sin ambigüedad 4, Compatible con Scrum 5, Un solo responsable 5, Respaldo correcto 4.

### P12 Verificación del Incremento sobre una muestra de flujos

- Punto de inserción: Incremento
- Responsable: Developers
- Qué se hace: Antes del Review, los Developers verifican el Incremento integrado, no solo los ítems nuevos, sobre una muestra definida de páginas y flujos críticos. Usan herramienta y revisión manual y registran el resultado.
- Criterio de verificación: Criterios de la Parte 4 sobre la muestra. Evidencia observable: lista de la muestra y resultado por página.
- Evidencia que queda: Registro C4 del Incremento.
- Respaldo: Mixta. Parte con ficha: schwaber-2020-scrum-guide, p. 11: "Each Increment is additive to all prior Increments and thoroughly verified, ensuring that all Increments work together."; ortiz-2024-adoption-plan, p. 356, §4.1: punto de control actual del equipo de accesibilidad "Evaluation according to normative criteria." Fuerza: indirecta. Parte de diseño: la muestra por Sprint, el momento (antes del Review) y el responsable. Contexto (D03): roll-2025-beyond-compliance, pp. 34 y 36, auditó una vez toda la aplicación con WCAG-EM, no cada Incremento. Ancla SG: Sí (lugar). Alerta: Roll = contexto (D03).
- Alternativa: Muestra rotativa, distinta en cada Sprint.
- Contraargumento: Definir la muestra cuesta tiempo; una muestra pequeña puede no detectar regresiones.
- Notas finales (1 a 5): Observable 4, Sin ambigüedad 4, Compatible con Scrum 5, Un solo responsable 5, Respaldo correcto 4.

### P14 Cumplir la DoD accesible

- Punto de inserción: Definition of Done
- Responsable: Developers
- Qué se hace: Ningún ítem se marca como Done sin enlace a la evidencia que exige la DoD (informe automático, registro manual y, si aplica, revisión de la salida de IA).
- Criterio de verificación: Evidencia observable: todos los ítems Done con interfaz tienen los enlaces.
- Evidencia que queda: Enlaces a C4 en el ítem de Jira.
- Respaldo: (a) schwaber-2020-scrum-guide, p. 12: "The Developers are required to conform to the Definition of Done." y "Work cannot be considered part of an Increment unless it meets the Definition of Done."; ortiz-2024-adoption-plan, p. 356, §4.1 y Figura 1: la etapa "Evaluation - DoD" incluye "Verification WCAG". Contexto (D03): roll-2025-beyond-compliance, p. 63: "Accessibility must become a product release gate." Fuerza: directa (el plan de Ortiz no está aplicado). Ancla SG: Sí (lugar). Alerta: Roll = contexto (D03).
- Alternativa: Que el PO valide la evidencia antes de aceptar el ítem.
- Contraargumento: El enlace puede ponerse sin contenido útil; el requisito se vuelve papeleo.
- Notas finales (1 a 5): Observable 5, Sin ambigüedad 5, Compatible con Scrum 5, Un solo responsable 5, Respaldo correcto 5.

---

## Agente SM (énfasis en DoD y mejora: preparación antes del primer Sprint, Review, Retrospectiva)

### P13 Criterios de accesibilidad en la DoD

- Punto de inserción: Definition of Done (se acuerda antes del primer Sprint y se revisa en la Sprint Planning)
- Responsable: Scrum Master
- Qué se hace: El SM facilita que el equipo Scrum agregue a su DoD, como mínimo: los criterios WCAG aplicables (Parte 4; mientras WCAG 2.2 no esté aprobada, los de Estado "ficha"), la verificación automatizada sin errores abiertos (P07), la revisión manual registrada (P08) y la revisión humana de las salidas de IA (P11). Si la organización ya tiene una DoD, estos ítems se suman.
- Criterio de verificación: Evidencia observable: DoD publicada y versionada con esos ítems. Criterios WCAG de la Parte 4 con Estado "ficha".
- Evidencia que queda: DoD versionada (C1).
- Respaldo: (a) ortiz-2024-adoption-plan, p. 356, §4.1: "...the team verifies completion through the Definition of Done, including code finalization, unit testing, integration, quality review, and documentation."; la Figura 1 rotula la etapa "Evaluation - DoD" con el punto de control "Verification WCAG". schwaber-2020-scrum-guide, p. 12: "If the Definition of Done for an increment is part of the standards of the organization, all Scrum Teams must follow it as a minimum. If it is not an organizational standard, the Scrum Team must create a Definition of Done appropriate for the product." Fuerza: directa para la ubicación; el plan de Ortiz no está aplicado y su arbitraje no está verificado. Alerta: la Scrum Guide asigna la DoD al Scrum Team; que la facilite el SM es diseño (D5). Ancla SG: Sí (lugar).
- Alternativa: Dejar la DoD sin cambios y exigir los criterios solo por ítem (P02).
- Contraargumento: Una DoD con muchos criterios puede dejar casi ningún ítem terminado y empujar al equipo a relajarla.
- Notas finales (1 a 5): Observable 5, Sin ambigüedad 4, Compatible con Scrum 5, Un solo responsable 4, Respaldo correcto 4.

### P15 Checklists por evento

- Punto de inserción: Todos los eventos del Sprint (apoyo; se preparan antes del primer Sprint)
- Responsable: Scrum Master
- Qué se hace: El SM mantiene una checklist corta por evento (C3) y la revisa tras cada Retrospectiva. No es un evento nuevo: la lista se usa dentro de Planning, Daily, Review y Retrospectiva.
- Criterio de verificación: Evidencia observable: versiones fechadas de la checklist y marca de uso en cada evento.
- Evidencia que queda: Checklists versionadas (C3).
- Respaldo: (c) PROPUESTA DE DISEÑO (sin respaldo en fuentes). Contexto (D03): roll-2025-beyond-compliance, p. 63: "Accessibility checklists and guidelines for designers have to be created."; p. 77, §5.1: "...supporting mechanisms like checklists, annotations, testing protocols, accessibility-related bug tracking and best practice guides are put in place." Ancla SG: No. Alerta: Roll = contexto (D03).
- Alternativa: Una sola checklist dentro de la DoD, sin listas por evento.
- Contraargumento: Cuatro checklists pueden burocratizar los eventos y recortar su tiempo útil.
- Notas finales (1 a 5): Observable 4, Sin ambigüedad 4, Compatible con Scrum 5, Un solo responsable 5, Respaldo correcto 5.

### P19 Capacitación breve e impedimentos de accesibilidad

- Punto de inserción: Sprint Planning (la capacitación se planea antes del primer Sprint y al inicio de cada Sprint; los impedimentos se atienden durante el Sprint)
- Responsable: Scrum Master
- Qué se hace: El SM detecta en la Planning las brechas de conocimiento o de herramienta que afectan a los ítems seleccionados y organiza una capacitación breve antes de que el Sprint avance. Durante el Sprint registra como impedimento cada bloqueo de accesibilidad y gestiona su remoción. Lo resuelto se informa en la Retrospectiva.
- Criterio de verificación: Evidencia observable: lista de impedimentos con estado; capacitaciones con fecha y tema.
- Evidencia que queda: Lista de impedimentos y registro de capacitaciones.
- Respaldo: Mixta. Parte con ficha: schwaber-2020-scrum-guide, p. 6: "Causing the removal of impediments to the Scrum Team's progress; and,"; ortiz-2024-adoption-plan, p. 356, §4.1: el Product Team "heavily relies on the Accessibility Team due to insufficient knowledge and inconsistent practices". Fuerza: indirecta; la ficha documenta la barrera, no mide el efecto de capacitar. Parte de diseño: la capacitación como respuesta, su ubicación en la Planning y que la haga el SM. Ancla SG: Parcial (la Scrum Guide respalda remover impedimentos, no hacerlo en la Planning).
- Alternativa: Capacitación formal organizada por la empresa, fuera de la gestión del Sprint.
- Contraargumento: Un SM sin conocimiento de accesibilidad puede no saber qué impedimentos detectar; la capacitación consume tiempo del Sprint.
- Notas finales (1 a 5): Observable 4, Sin ambigüedad 4, Compatible con Scrum 5, Un solo responsable 5, Respaldo correcto 4.

### P16 Review solo con ítems con evidencia de la DoD

- Punto de inserción: Sprint Review
- Responsable: Scrum Master
- Qué se hace: Antes del Review, el SM usa la checklist de Review (C3) para confirmar que cada ítem a presentar tiene la evidencia de P14. Los que no la tienen no se presentan y vuelven al Product Backlog. En el Review se muestra el estado de verificación: criterios verificados con herramientas automatizadas y revisión manual, y hallazgos pendientes. El SM no juzga la conformidad; solo comprueba que exista la evidencia.
- Criterio de verificación: Evidencia observable: cero ítems presentados sin evidencia; checklist de Review completa.
- Evidencia que queda: Checklist de Review (C3) y lista de ítems devueltos al Backlog.
- Respaldo: (a) schwaber-2020-scrum-guide, p. 12: "If a Product Backlog item does not meet the Definition of Done, it cannot be released or even presented at the Sprint Review. Instead, it returns to the Product Backlog for future consideration."; ortiz-2024-adoption-plan, p. 356 y Figura 1: la DoD incluye "Verification WCAG". Contexto (D03): roll-2025-beyond-compliance, p. 63 (release gate). Fuerza: directa para la regla. Alerta: que la compruebe el SM es diseño, porque la Scrum Guide asigna el cumplimiento a los Developers (D5). Ancla SG: Sí (lugar). Alerta: Roll = contexto (D03).
- Alternativa: Que el PO acepte o rechace cada ítem como responsable.
- Contraargumento: Convertir al SM en filtro choca con su papel de facilitador ("Helping the Scrum Team focus...", p. 6).
- Notas finales (1 a 5): Observable 5, Sin ambigüedad 4, Compatible con Scrum 5, Un solo responsable 4, Respaldo correcto 4.

### P17 Retrospectiva: inspección de indicadores de accesibilidad

- Punto de inserción: Retrospectiva
- Responsable: Scrum Master
- Qué se hace: En cada Retrospectiva, el SM presenta cuatro indicadores del Sprint tomados del tablero de Jira (con la etiqueta C5) y el equipo los usa para inspeccionar el proceso y la DoD. Indicadores: hallazgos resueltos por Sprint, puntos de historia asignados a hallazgos de accesibilidad, hallazgos por criterio WCAG y porcentaje de prototipos con anotaciones.
- Criterio de verificación: Evidencia observable: los cuatro indicadores están en la minuta de la Retrospectiva. Los hallazgos se agrupan por criterio WCAG.
- Evidencia que queda: Minuta de la Retrospectiva con indicadores.
- Respaldo: Mixta. Parte con ficha: ortiz-2024-adoption-plan, p. 357, §5.2: el Product Team debe "begin generating metrics to manage and evaluate the adoption process of accessibility"; Tabla 1 (p. 358): "Number of issues resolved by Sprint", "Total number of story points assigned to accessibility issues", "Number of issues reported by WCAG criterion" y "Percentage of prototypes that include Accessibility annotations". schwaber-2020-scrum-guide, p. 10: "The Scrum Team inspects how the last Sprint went with regards to individuals, interactions, processes, tools, and their Definition of Done." Fuerza: indirecta; el plan de Ortiz no está aplicado y no ata los indicadores a la Retrospectiva. Parte de diseño: usar esos indicadores en la Retrospectiva y que los presente el SM. Ancla SG: Sí (lugar).
- Alternativa: Medir los indicadores cada trimestre, fuera del ritmo del Sprint.
- Contraargumento: En un piloto de pocos Sprints los indicadores serán ruidosos y no sirven para concluir sobre efectividad.
- Notas finales (1 a 5): Observable 5, Sin ambigüedad 4, Compatible con Scrum 5, Un solo responsable 4, Respaldo correcto 4.

### P18 Retrospectiva: una acción de mejora con seguimiento

- Punto de inserción: Retrospectiva
- Responsable: Scrum Master
- Qué se hace: Cada Retrospectiva termina con una acción de mejora de accesibilidad como máximo, con dueño y criterio de éxito. La acción entra al Sprint Backlog y se revisa en la siguiente Retrospectiva (cumplida, no cumplida y por qué).
- Criterio de verificación: Evidencia observable: acción registrada con dueño y criterio; su estado aparece en la minuta de la Retrospectiva siguiente.
- Evidencia que queda: Minuta e ítem de Jira enlazado.
- Respaldo: (b) HUECO DE EVIDENCIA: falta una fuente empírica o una guía sobre cómo cerrar el ciclo de mejora de accesibilidad en equipos ágiles. Candidata pendiente de aprobación: W3C WAI, Planning and Managing Web Accessibility. Lo que hay: schwaber-2020-scrum-guide, p. 10, respalda el propósito del evento, no el efecto de esta práctica. Las fichas de modelos de madurez no respaldan el mecanismo (ver Parte 5). Ancla SG: Sí (lugar).
- Alternativa: Repetir cada pocos Sprints el diagnóstico C7 y decidir acciones a partir de la diferencia.
- Contraargumento: Las acciones se acumulan sin cumplirse y la accesibilidad compite con otros temas de la Retrospectiva.
- Notas finales (1 a 5): Observable 5, Sin ambigüedad 4, Compatible con Scrum 5, Un solo responsable 4, Respaldo correcto 5.

---

## Tabla resumen: prácticas por respaldo

| ID | Práctica | Responsable | Agente | Tipo | Fichas | Fuerza | Ancla SG | Alerta |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P01 | Necesidad de accesibilidad en la historia | PO | PO | (b) | ninguna | Sin ficha | Parcial | Roll = contexto (D03); candidata pendiente: Vinadé 2026 |
| P02 | Criterios de aceptación por ítem | PO | PO | (b) | ortiz (contexto de la brecha) | Sin ficha | No | Plan no aplicado; POUR y WCAG 2.2 son hueco |
| P03 | Hallazgos como ítems ordenados | PO | PO | Mixta | ortiz, schwaber | indirecta | Sí (lugar) | Quién ordena es diseño |
| P04 | Verificación en Sprint Planning | PO | PO | (c) | schwaber (solo definición) | Sin ficha | Parcial | Roll = contexto (D03) |
| P05 | Tareas en el Sprint Backlog | Developers | Developers | Mixta | schwaber, ortiz | indirecta | Sí (lugar) | Combina dos fichas (inferencia); Roll = contexto (D03) |
| P06 | Anotaciones en el diseño | Developers | Developers | Mixta | ortiz | directa | No | Supone diseñadores como Developers (D6) |
| P07 | Verificación automatizada por ítem | Developers | Developers | Mixta | nacheva, ortiz, fuglerud | indirecta | No | Muestra no representativa (Nacheva) |
| P08 | Revisión manual por ítem | Developers | Developers | Mixta | ortiz, fuglerud | indirecta | No | Roll = contexto (D03) |
| P09 | Verificación continua | Developers | Developers | (b) | ninguna | Sin ficha | No | Candidatas pendientes: Campoverde-Molina, Stray |
| P10 | Estado en el Daily | Developers | Developers | (c) | schwaber (solo propósito) | Sin ficha | Parcial | |
| P11 | Revisión humana de salidas de IA | Developers | Developers | Mixta | fuglerud | directa | No | Extrapola de prototipos a cualquier agente |
| P12 | Verificación del Incremento | Developers | Developers | Mixta | schwaber, ortiz | indirecta | Sí (lugar) | Roll = contexto (D03) |
| P13 | Criterios en la DoD | SM | SM | (a) | ortiz, schwaber | directa | Sí (lugar) | Ortiz: plan no aplicado; responsable SM es diseño (D5) |
| P14 | Cumplir la DoD | Developers | Developers | (a) | schwaber, ortiz | directa | Sí (lugar) | Roll = contexto (D03) |
| P15 | Checklists por evento | SM | SM | (c) | ninguna | Sin ficha | No | Roll = contexto (D03) |
| P16 | Review solo con ítems con evidencia de la DoD | SM | SM | (a) | schwaber, ortiz | directa | Sí (lugar) | Roll = contexto (D03); responsable SM es diseño (D5) |
| P17 | Retrospectiva: indicadores | SM | SM | Mixta | schwaber, ortiz | indirecta | Sí (lugar) | Ortiz no menciona la Retrospectiva |
| P18 | Retrospectiva: acción de mejora | SM | SM | (b) | ninguna | Sin ficha | Sí (lugar) | Candidata pendiente: W3C Planning and Managing |
| P19 | Capacitación e impedimentos | SM | SM | Mixta | schwaber, ortiz | indirecta | Parcial | Capacitar como respuesta es diseño |

Conteo: 19 prácticas. Tipo (a): 3 (P13, P14, P16). Mixta: 9 (P03, P05, P06, P07, P08, P11, P12, P17, P19). Tipo (b): 4 (P01, P02, P09, P18). Tipo (c): 3 (P04, P10, P15). Ancla SG: Sí (lugar) en 8, Parcial en 4, No en 7. Por agente: PO 4, Developers 9, SM 6. Ocho prácticas llevan la alerta "Roll = contexto (D03)" (P01, P04, P05, P08, P12, P14, P15, P16); ninguna tiene a Roll como respaldo.

---

## Huecos de evidencia, priorizados por impacto en el marco

| N.º | Hueco | Afecta | Candidata (pendiente de aprobación) |
| --- | --- | --- | --- |
| H1 | Ninguna ficha liga una práctica de accesibilidad a un evento, artefacto o rol de Scrum (10 filas vacías en la matriz). | Partes 2 y 3 completas; 11 de 19 prácticas con ancla Parcial o No | Miranda, Araújo y Liebel (2024); Stray et al. (2019); Vinadé et al. (2026). Hakimi et al. (2026) solo si la autora acepta su relación con Scrum (aviso: "large-scale agile" puede arrastrar SAFe). W3C ARRM es borrador y no usa roles de Scrum: no sirve como respaldo normativo. Semillas sin ficha: Miranda y Araújo (2022); Azenkot et al. (2021) |
| H2 | Texto normativo de WCAG 2.2: los criterios de la Parte 4 con Estado "pendiente" no tienen ficha. | Parte 4; P02, P03, P07, P08, P13 | W3C, WCAG 2.2; W3C, Understanding WCAG 2.2 |
| H3 | La Retrospectiva no tiene respaldo como mecanismo de mejora de accesibilidad. | Parte 5; P17, P18 | W3C WAI, Planning and Managing Web Accessibility |
| H4 | Ninguna ficha mide el efecto de una práctica sobre la conformidad WCAG en un equipo Scrum. El plan de Ortiz no se aplicó. | Las 12 prácticas (a) y mixtas | Stray et al. (2019); Miranda et al. (2024) |
| H5 | Pruebas de accesibilidad continuas (integración continua). | P09 | Campoverde-Molina et al. (2021); Stray et al. (2019) |
| H6 | Historias con necesidades de usuarios, criterios de aceptación, POUR y BDD. | P01, P02, C2 | Vinadé et al. (2026); Miranda y Araújo (2022), semilla sin ficha |
| H7 | IA: una sola ficha (cuatro criterios, pocos sitios). | P11; cobertura mínima de RQ4 | He et al. (2025); López-Gil y Pereira (2026) |
| H8 | Costos: ninguna ficha cuantifica el costo de las prácticas. Los contraargumentos sobre tiempo del Sprint quedan sin dato. | RQ5; todos los contraargumentos | Eler et al. (2026); da Silveira et al. (2024) |
| H9 | Fichas por ampliar (solicitud al investigador): la ficha de la Scrum Guide no trae la definición del Sprint ni de Developers, ni las frases del Scrum Master sobre los eventos ni las de la Retrospectiva sobre cómo se actúa sobre las mejoras. | P06, P18, P19 | No aplica |

Nota sobre el capítulo 2: tres afirmaciones no están en ninguna ficha y no se usaron como evidencia. Línea 122: que Roll "evaluó el costo diferencial" de corregir tarde (su ficha dice que los costos no se cuantificaron, pp. 78-79). Línea 154: que Miranda y Araújo (2022) documentan historias y criterios de aceptación en el Product Backlog (no hay ficha). Línea 217: el argumento de CI/CD atribuido a Roll. Se recomienda que la autora revise esas tres líneas.

---

## Decisiones para la autora

Ninguna decisión se registró en registro/decisiones.md. Las opciones son propuestas.

- **D1. Qué prácticas entran a v0.2.**
  - A: las 19.
  - B: solo las (a) y mixtas (12); las (b) y (c) (7) como "exploratorias".
  - C: las (a), mixtas y (c) (15); las (b) quedan fuera hasta cerrar sus huecos.
- **D2. Cerrada.** La literatura gris es solo contexto (D03). No es una opción abierta. Una excepción tendría que pedirse a las asesoras.
- **D3. Peso de Ortiz et al. (2024).** Es un plan no aplicado y con arbitraje no verificado; sostiene el contenido de P13, P14 y P16 y de las mixtas P03, P05, P06, P07, P08, P12, P17 y P19.
  - A: mantenerlo como respaldo con alerta.
  - B: tratarlo como contexto; varias prácticas bajarían a (b) o (c).
- **D4. Historias con usuarios con discapacidad (P01).** Se trata de usuarios finales como destinatarios descritos en la historia, no de participantes de la evaluación.
  - A: descripción de la necesidad, sin personas.
  - B: personas ficticias.
  - C: eliminar P01. Cualquier opción debe mantener el alcance (sin participantes con discapacidad).
- **D5. Responsable de P13 y de P16 (relación entre agente y rol).** La Scrum Guide asigna la DoD al Scrum Team y su cumplimiento a los Developers (p. 12).
  - A: Scrum Master (versión actual).
  - B: Product Owner.
  - C: Developers.
- **D6. Diseñadores como Developers (P06).**
  - A: sí, el piloto trata el diseño como parte de los Developers.
  - B: asignar las anotaciones al PO.
  - C: quitar P06 si el equipo piloto no tiene diseñador.
- **D7. Conjunto de criterios WCAG del piloto (Parte 4).**
  - A: todo WCAG 2.2 AA.
  - B: los 15 criterios de la tabla.
  - C: los seis criterios con ficha (1.1.1, 1.3.1, 1.4.5, 3.1.1, 3.1.2, 4.1.2).
  - En cualquier caso, hay que aprobar el texto de WCAG 2.2 antes de citar los de Estado "pendiente".
- **D8. Fuentes pendientes por aprobar.** Prioridad según los huecos que cierran:
  - W3C, WCAG 2.2 (H2).
  - Stray et al. (2019) y Campoverde-Molina et al. (2021) (H1, H4, H5).
  - W3C WAI, Planning and Managing Web Accessibility (H3).
  - Vinadé et al. (2026) (H6).
  - He et al. (2025) y López-Gil y Pereira (2026) (H7).
  - Eler et al. (2026) y da Silveira et al. (2024) (H8).
  - Hakimi et al. (2026): solo si se acepta como contexto, por el riesgo SAFe.
  - Pendiente también: registrar en fuentes_aprobadas.md y decisiones.md la aprobación de las semillas (observación del revisor).
- **D9. Línea base de diagnóstico (C7).**
  - A: no usar.
  - B: medición inicial y final solo con herramienta automatizada y revisión manual sobre una muestra.
  - C: añadir el W3C Accessibility Maturity Model, Dimensión 4, como instrumento de diagnóstico (como en Ortiz et al., p. 355), nunca como modelo propio.
- **D10. Número de acciones y de indicadores en la Retrospectiva (P17 y P18).** La v0.1 fija cuatro indicadores y una acción por Retrospectiva por diseño, sin respaldo. Opciones: mantener, ampliar o dejarlo libre al equipo.
