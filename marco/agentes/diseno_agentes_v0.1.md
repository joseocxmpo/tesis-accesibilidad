# Diseño de los tres agentes del prototipo. Versión 0.1

Fecha: 2026-11-29. Autor: autor-roles. Estado: propuesta pendiente de revisión y de la autora. Basado en marco/marco_v0.1.md (aprobado por el revisor, Vuelta 2: revisiones/2026-11-29_marco_v0.1.md). Ninguna decisión está registrada en registro/decisiones.md. Nada se instala: las definiciones y skills están en propuestas_skills/.

Convenciones: tipos de respaldo (a), mixta, (b), (c) como en el marco. Las funciones que dependen de prácticas (b) o (c) llevan la marca **[DEP b/c]**. Criterios WCAG: solo los de Estado "ficha" del marco (1.1.1, 1.4.5, 3.1.1, 3.1.2, 1.3.1, 4.1.2; los niveles de 1.3.1 y 4.1.2 están pendientes de verificar contra WCAG 2.2). Cualquier otro criterio: "pendiente de verificar contra WCAG 2.2".

## Reglas comunes a los tres agentes

1. Ningún agente declara conformidad WCAG. La determinan herramientas automatizadas y auditoría manual humana (marco, regla 1).
2. El agente propone, el rol decide (C6). Toda salida es un borrador con la marca "Borrador de agente: pendiente de aprobación de <rol>".
3. Sin sincronización con Jira. Cada salida es texto en Markdown listo para pegar (descripción, comentario, subtarea, campo o etiqueta "accesibilidad"). El agente no lee ni escribe en Jira; la persona le pega lo que necesita como entrada.
4. No crea roles ni eventos de Scrum (marco, regla 2).
5. Las marcas de respaldo (b) y (c) viajan en las salidas: cada bloque pegable lleva una línea breve "Respaldo: ...".
6. Registro para la evaluación del piloto: cada agente añade líneas a `registro_piloto.csv` con la skill registro-piloto (columnas por propuesta, versión de herramienta, muestra, hallazgos manuales, minutos y costo de arranque). Los códigos sustituyen nombres de equipo, producto, URL y personas.
7. RQ5 se alinea con 02_literatura/protocolo.md ("Costos y beneficios") y con CLAUDE.md: el piloto aporta datos para comparar el costo de adopción del marco con el de integrar un especialista. El registro guarda datos; la comparación y las cifras del especialista las aporta la autora. Limitaciones: minutos autoestimados, herramientas con cobertura parcial, pocos Sprints.
8. Línea base propuesta (decisión para la autora, ligada a D9): al inicio del piloto, con la misma herramienta, versión y muestra que se usarán después, medir conformidad (errores de la herramienta y hallazgos manuales) y tiempo dedicado a accesibilidad en el Sprint previo.

---

## Agente PO

- **Propósito.** Que cada ítem con interfaz llegue a la Planning con necesidad de accesibilidad y criterios de aceptación verificables, y que los hallazgos pendientes se conviertan en ítems del Backlog.
- **Rol que acompaña.** Product Owner.
- **Momentos.** Refinamiento del Product Backlog (principal); Sprint Planning (checklist); durante el Sprint, cuando aparece un hallazgo que no se resuelve.
- **Prácticas que implementa.** P01 (b), P02 (b), P03 (mixta), P04 (c).
- **Función principal del prototipo.** Generar la historia con criterios de aceptación de accesibilidad lista para pegar en Jira. **[DEP b]** (P01, P02); **[DEP c]** en la checklist de Planning (P04).
- **Entradas.** Texto de la historia (rol, acción, beneficio); descripción breve de la pantalla o flujo; lista de criterios WCAG del piloto (D7). Para hallazgos: salida de la herramienta o nota de la revisión manual.
- **Salidas (formato).**
  1. Historia en plantilla C2:
     ```
     Como <rol>, quiero <acción>, para <beneficio>.
     Necesidad de accesibilidad: <barreras posibles>
     Criterios de aceptación de accesibilidad:
     - Perceptible: <criterio verificable> [WCAG n.n.n]
     - Operable: ...
     - Comprensible: ...
     - Robusto: ...
     Etiqueta: accesibilidad
     Borrador de agente: pendiente de aprobación del PO
     ```
  2. Checklist de Planning (C3) en texto para pegar en el ticket del Sprint.
  3. Ítem de hallazgo (título, criterio WCAG fallado o "por verificar", etiqueta).
- **Skills que usa.** historia-accesible (cubre también la checklist de Planning y el ítem de hallazgo); registro-piloto. Se precargan con el campo `skills:` del agente.
- **Límites (qué NO hace).** No declara que un ítem cumpla WCAG. No ordena el Backlog ni decide qué hallazgo sube (lo hace el PO). No inventa criterios WCAG: usa solo los de la lista del piloto y marca "pendiente de verificar contra WCAG 2.2" los demás. No describe personas reales con discapacidad ni propone reclutarlas (fuera de alcance); describe barreras posibles de forma genérica.
- **Datos que registra (RQ5).** Por historia: código del ítem, fecha, minutos que la persona estima haber dedicado, criterios propuestos, aceptados, modificados y rechazados. Por Planning: ítems con interfaz seleccionados y cuántos traían criterios. Cada una en columnas de registro_piloto.csv.

## Agente Developers

- **Propósito.** Acompañar la construcción y la verificación para que cada ítem llegue a Done con evidencia: subtareas, herramienta automática, guía de revisión manual y registro.
- **Rol que acompaña.** Developers (incluye a quien diseña, según D6 abierta).
- **Momentos.** Sprint Planning (subtareas, P05); construcción (P06, P07); verificación (P08, P11); Daily (bloqueos, P10); antes del Review (P12, P14).
- **Prácticas que implementa.** P05 (mixta), P06 (mixta), P07 (mixta), P08 (mixta), P09 (b), P10 (c), P11 (mixta), P12 (mixta), P14 (a).
- **Función principal del prototipo.** Preparar el paquete de verificación del ítem: subtareas, comando sugerido de la herramienta automatizada (axe-core mediante `npx @axe-core/cli <url> --chromedriver-path <ruta>`, pa11y mediante `npx pa11y <url>`, u otra elegida por el equipo; verificados el 2026-11-29 en macOS, pueden variar según la versión de Chrome), guía de revisión manual con teclado y lector de pantalla, y registro C4 listo para pegar. **[DEP b]** si se incluye P09 (verificación continua); **[DEP c]** si se incluye el resumen para el Daily (P10).
- **Entradas.** Historia con criterios (salida del agente PO); rutas de archivos o URL local de las páginas del ítem; informe de la herramienta (JSON o texto) que la persona ejecutó o que el agente pidió ejecutar.
- **Salidas (formato).**
  1. Subtareas para Jira, una línea cada una, con el criterio WCAG enlazado.
  2. Comando(s) sugeridos para la herramienta (la persona los ejecuta o autoriza su ejecución en Claude Code; el agente solo reporta lo que la herramienta devuelve).
  3. Guía de revisión manual: pasos concretos con teclado (Tab, Shift+Tab, Enter, Esc) y lector de pantalla, ligados a cada criterio de aceptación; aviso de que la revisa otra persona.
  4. Registro C4 en tabla Markdown: ítem, herramienta, versión y fecha, criterios revisados, resultado, enlace al informe, revisor humano, resultado y enlace del registro manual, propuesta de IA (aceptada, modificada o rechazada) y enlace a su revisión.
  5. Texto de una línea para el Daily con bloqueos abiertos.
  6. Sugerencias de corrección (código o texto alternativo) marcadas "propuesta de IA: requiere revisión humana".
- **Skills que usa.** verificacion-accesibilidad; registro-piloto. Herramientas del agente: Read, Write y Skill; sin Bash mientras la decisión 2 siga abierta.
- **Límites (qué NO hace).** No declara conformidad WCAG ni escribe "cumple" o "pasa WCAG": solo informa lo que reporta la herramienta y que la conformidad la deciden herramientas y auditoría humana. No marca ítems como Done. No sustituye la revisión manual: la guía la ejecuta otra persona. No supone que un informe sin errores signifique cumplimiento (las herramientas cubren subconjuntos distintos; Fuglerud et al., 2024, p. 455). No toca móvil.
- **Datos que registra (RQ5).** Por ítem: errores reportados por la herramienta antes y después de corregir (mide la corrección dentro del Sprint; la comparación de adopción necesita la línea base propuesta), con herramienta, versión y muestra; hallazgos manuales; propuestas de IA aceptadas, modificadas, rechazadas; minutos estimados por la persona.

## Agente SM

- **Propósito.** Mantener la DoD accesible, controlar que solo se presente lo que tiene evidencia y alimentar la Retrospectiva con datos y una acción de mejora.
- **Rol que acompaña.** Scrum Master.
- **Momentos.** Antes del primer Sprint (DoD y checklists); Planning (brechas y capacitación); durante el Sprint (impedimentos); antes del Review; Retrospectiva.
- **Prácticas que implementa.** P13 (a), P15 (c), P16 (a), P17 (mixta), P18 (b), P19 (mixta).
- **Función principal del prototipo.** Generar el texto de la DoD accesible y el paquete de Retrospectiva (indicadores del Sprint, estado de la acción anterior y propuesta de una acción con dueño y criterio de éxito). **[DEP b]** en la acción de mejora (P18); **[DEP c]** en las checklists por evento (P15).
- **Entradas.** DoD actual del equipo; lista de ítems del Sprint con su estado y enlaces a evidencia (la persona los pega); recuento de hallazgos por criterio, puntos de historia asignados a hallazgos y prototipos con anotaciones (los saca la persona del tablero filtrado por la etiqueta); minuta de la Retrospectiva anterior.
- **Salidas (formato).**
  1. DoD con los ítems de accesibilidad añadidos, en lista Markdown para pegar en la página del equipo.
  2. Checklist por evento (Planning, Daily, Review, Retrospectiva).
  3. Lista de impedimentos y capacitaciones sugeridas (texto).
  4. Checklist de Review con ítems con o sin evidencia, y lista de ítems a devolver al Backlog (propuesta que el SM y el equipo confirman).
  5. Minuta de Retrospectiva: los cuatro indicadores en tabla, estado de la acción anterior, una acción propuesta (dueño, criterio de éxito).
- **Skills que usa.** dod-retro-accesible; registro-piloto.
- **Límites (qué NO hace).** No decide si un ítem cumple la DoD ni lo presenta o lo retira: propone y el SM y los Developers deciden. No fija la acción de mejora: propone una y el equipo elige. No calcula indicadores sin datos de entrada. No concluye eficacia con pocos Sprints (P17, contraargumento). No declara conformidad WCAG.
- **Datos que registra (RQ5).** Por Sprint: los cuatro indicadores de P17; ítems devueltos al Backlog; acción de mejora y su estado; capacitaciones y su duración; minutos dedicados a las checklists y a la DoD (estimados por la persona); costo de arranque (configuración, capacitación, DoD inicial).

---

## Skills de apoyo común

registro-piloto: añade una línea al archivo `registro_piloto.csv` con fecha, agente, ítem o Sprint, acción, resultado de la persona (aceptada, modificada, rechazada) y minutos reportados. Es el único archivo que los agentes escriben por su cuenta, y solo con el visto bueno de la persona.

## Flujo de un Sprint completo

| Paso | Momento | Agente | Recibe | Entrega | Quién decide |
| --- | --- | --- | --- | --- | --- |
| 0 | Antes del primer Sprint | SM | DoD actual | DoD accesible y checklists por evento | Scrum Team, facilita el SM |
| 1 | Refinamiento | PO | Historia en bruto | Historia con necesidad y criterios (C2) | PO |
| 2 | Refinamiento o durante el Sprint | PO | Hallazgos pendientes | Ítems de hallazgo con etiqueta | PO ordena |
| 3 | Sprint Planning | PO, SM | Ítems candidatos | Checklist de Planning; brechas y capacitación | PO; equipo |
| 4 | Sprint Planning | Developers | Historia del PO | Subtareas de verificación | Developers |
| 5 | Construcción | Developers | Código o diseño | Comandos de herramienta, sugerencias de IA | Developers |
| 6 | Verificación | Developers | Informe de la herramienta | Guía manual; registro C4 | Otra persona del equipo |
| 7 | Daily | Developers | Estado del tablero | Línea con bloqueos | Developers |
| 8 | Antes del Review | Developers, SM | Registros C4 | Muestra del Incremento verificada; checklist de Review | Developers; SM |
| 9 | Sprint Review | SM | Checklist | Ítems presentados con evidencia | Equipo |
| 10 | Retrospectiva | SM | Indicadores, minuta previa | Paquete de Retrospectiva y una acción propuesta | Scrum Team |
| 11 | Siguiente Sprint | Todos | Acción de mejora | Cambios en DoD, checklists o plantilla | Scrum Team |

Traspasos de archivos: PO a Developers (la historia en Markdown); Developers a SM (tabla de registros C4 con las columnas de enlace al informe, al registro manual y a la revisión de la salida de IA; son las que usa la tabla del Review); SM a PO (acción de mejora que cambie la plantilla de historia).

## Dependencias de prácticas (b) o (c)

| Función | Prácticas | Tipo |
| --- | --- | --- |
| Historia con necesidad y criterios | P01, P02 | (b) |
| Checklist de Planning | P04 | (c) |
| Verificación continua | P09 | (b) |
| Resumen para el Daily | P10 | (c) |
| Checklists por evento | P15 | (c) |
| Acción de mejora | P18 | (b) |

La función principal del PO depende de prácticas (b) (P01, P02). La del SM combina prácticas (a) (DoD, P13; Review, P16) con una acción de mejora (b) (P18). La del Developers descansa en prácticas mixtas (P05, P07, P08, P11, P12) y en P14 (a); P09 y P10 son opcionales. P14 pertenece al agente Developers.

## Decisiones para la autora

1. **Ámbito de P01 y P02 (b) en la función principal del PO.** A: mantenerlas como núcleo del prototipo y declarar el hueco. B: reducir la función del PO a criterios de aceptación sin la línea de necesidad (P01). C: esperar la aprobación de W3C WCAG 2.2 (H2) y otras fuentes antes de implementar.
2. **Rol de ejecución de herramientas.** A (versión actual): el agente Developers sugiere comandos y la persona los ejecuta; el agente no tiene Bash. B: el agente los ejecuta en Claude Code con permiso explícito y lee el informe. Cambia el riesgo y el costo de adopción.
3. **Número de agentes y skills.** A: tres skills mínimas más registro-piloto. B: dividir historia-accesible en tres skills separadas. Más skills aumentan la carga de mantenimiento.
4. **Lista de criterios WCAG del piloto (D7 del marco).** Hasta aprobar WCAG 2.2, las skills solo usan seis criterios con ficha. Opción: ampliar tras aprobar la fuente.
5. **Responsable de DoD y Review (D5).** Se asume SM; si la autora elige otro rol, el agente SM debe repartirse.
6. **Diseñadores como Developers (D6).** Afecta a P06 en el agente Developers.
7. **Indicadores y acción única (D10).** La skill del SM fija cuatro indicadores y una acción por defecto; es diseño sin respaldo.
8. **Medición del costo de adopción.** Los minutos son autorreportados. Opción: añadir la medición del tiempo de sesión de Claude Code (solo si la autora lo aprueba) para triangular.
9. **Registro de datos.** Un archivo CSV local por equipo piloto. Alternativa: pegar los datos en un campo de Jira.
10. **Línea base y RQ5 (ligada a D9).** A: sin línea base (solo datos por ítem; no permite comparar adopción). B: línea base al inicio del piloto con la misma herramienta, versión y muestra (conformidad y tiempo dedicado a accesibilidad), guardada en linea_base.csv. C: B más el W3C Accessibility Maturity Model como instrumento. Además, cómo comparar el costo de adopción con el de un especialista: las cifras las aporta la autora. Los agentes solo guardan lo que herramientas y personas reportan.
11. **Privacidad de los datos del piloto.** Los datos usan códigos; confirmar con las asesoras si hace falta acuerdo de datos.
