# Accesibilidad para Scrum Master

Basado en: marco/marco_v0.1.md (aprobado por el revisor, Vuelta 2: revisiones/2026-11-29_marco_v0.1.md; las decisiones de la autora aún no están registradas en registro/decisiones.md)

Leyenda de respaldo: (a) ficha para contenido y lugar en Scrum; mixta = parte con ficha y parte de diseño; (b) hueco de evidencia; (c) propuesta de diseño sin respaldo. Ninguna práctica mide todavía su efecto sobre la conformidad WCAG en un equipo Scrum; P13 y P16 (a) se apoyan en parte en un plan de Ortiz et al. (2024) que no se ha aplicado.

## Tu responsabilidad en una frase

Que la accesibilidad quede escrita en la Definition of Done (la DoD, la lista de lo que significa "terminado"), que los eventos tengan un recordatorio corto, que se retiren los impedimentos y que cada Retrospectiva use datos para decidir una mejora.

Aviso de diseño del marco (D5): la Scrum Guide asigna la DoD al Scrum Team y su cumplimiento a los Developers. Que tú facilites P13 y compruebes P16 es una decisión de diseño, aún no confirmada por la autora.

## Qué haces en cada momento del sprint

| Momento | Qué haces | Cómo sabes que quedó bien |
| --- | --- | --- |
| Antes del primer Sprint | **P13 (a).** Facilitas que el equipo agregue a su DoD, como mínimo: los criterios WCAG aplicables, verificación automática sin errores abiertos, revisión manual registrada y revisión humana de lo que proponga un agente de IA. **P15 (c).** Preparas una checklist corta por evento. | DoD publicada y versionada con esos ítems. Checklists versionadas con fecha. |
| Sprint Planning | **P19 (mixta).** Detectas qué conocimiento o herramienta les falta para los ítems elegidos y organizas una capacitación breve antes de que el Sprint avance. Revisas la DoD. (La checklist de Planning la usa el PO, P04.) | Capacitaciones con fecha y tema. DoD revisada. |
| Daily | Sin práctica propia en v0.1. Durante el Sprint registras como impedimento cada bloqueo de accesibilidad y gestionas su remoción (P19). | Lista de impedimentos con estado. |
| Sprint Review | **P16 (a).** Antes del Review confirmas con la checklist que cada ítem a presentar trae la evidencia de la DoD. Los que no la tienen no se presentan y vuelven al Product Backlog. En el Review se muestra qué criterios se verificaron con herramientas y revisión manual, sin hallazgos pendientes, y qué hallazgos siguen abiertos (lo determinan las herramientas y la auditoría humana, no el agente). | Cero ítems presentados sin evidencia. Lista de ítems devueltos al Backlog. |
| Retrospectiva | **P17 (mixta).** Presentas cuatro indicadores del Sprint tomados de Jira: hallazgos resueltos, puntos de historia asignados a hallazgos, hallazgos por criterio WCAG y porcentaje de prototipos con anotaciones. **P18 (b).** Cierras con una sola acción de mejora, con dueño y criterio de éxito, que entra al Sprint Backlog y se revisa en la siguiente Retrospectiva. | Minuta con los cuatro indicadores. Acción registrada con dueño y criterio; la siguiente minuta dice si se cumplió y por qué. |
| Refinamiento del backlog | Sin práctica propia en v0.1. | No aplica. |

## Checklist rápida

- [ ] La DoD incluye los ítems de accesibilidad y está versionada (P13).
- [ ] Hay una checklist por evento y se revisa tras cada Retrospectiva (P15).
- [ ] Detecté brechas de conocimiento y planeé capacitación breve (P19).
- [ ] Los bloqueos de accesibilidad son impedimentos con estado (P19).
- [ ] Todo ítem presentado en el Review tiene evidencia (P16).
- [ ] La Retrospectiva revisó los cuatro indicadores y la acción anterior (P17, P18).
- [ ] Hay una acción nueva con dueño y criterio de éxito (P18).

## Ejemplo real

Situación: en el Review, el equipo quiere mostrar la pantalla de pago. Nadie ejecutó pruebas de accesibilidad; "el diseño se ve bien".

Antes: se presenta igual; el Incremento sale con problemas que luego nadie ordena.

Después (P16): con la checklist ves que el ítem no tiene enlace a informe ni registro manual. Vuelve al Product Backlog y se presenta el ítem siguiente. En la Retrospectiva (P17) el indicador "hallazgos por criterio WCAG" muestra que el criterio 1.1.1 concentra los fallos. La acción única (P18): "Revisar el texto alternativo en pareja antes de pasar a revisión; dueño: una persona Developer; éxito: cero hallazgos 1.1.1 en el próximo Sprint".

## Errores comunes

- Convertirte en filtro y no en facilitador: el marco lo señala como contraargumento de P16.
- Una DoD con demasiados criterios que deja casi todo sin terminar y empuja a relajarla (P13).
- Llenar las checklists sin mirarlas, o que alarguen los eventos (P15).
- Sacar conclusiones de los indicadores con pocos Sprints: serán ruidosos (P17).
- Acumular acciones de mejora sin cumplirlas; el marco pide una por Retrospectiva (P18).

## Para saber más

Fichas del repositorio (investigacion/fichas/): schwaber-2020-scrum-guide (impedimentos, p. 6; Retrospectiva, p. 10; DoD y Review, p. 12); ortiz-2024-adoption-plan (Tabla 1, p. 358; DoD, p. 356). Sin fuentes web aprobadas.
