# Accesibilidad para Developers

Basado en: marco/marco_v0.1.md (aprobado por el revisor, Vuelta 2: revisiones/2026-11-29_marco_v0.1.md; las decisiones de la autora aún no están registradas en registro/decisiones.md)

Leyenda de respaldo: (a) ficha para contenido y lugar en Scrum; mixta = parte con ficha y parte de diseño; (b) hueco de evidencia; (c) propuesta de diseño sin respaldo. Ninguna práctica mide todavía su efecto sobre la conformidad WCAG en un equipo Scrum; P14 (a) se apoya en un plan de Ortiz et al. (2024) que no se ha aplicado.

## Tu responsabilidad en una frase

Construir cada ítem de modo que se pueda comprobar que es accesible, y no marcar nada como Done sin la evidencia que exige la DoD: informe de herramienta automática, revisión manual hecha por otra persona y, si un agente de IA propuso algo, revisión humana de esa propuesta.

Una herramienta automática (por ejemplo axe-core o pa11y) detecta solo una parte de los problemas, y distintas herramientas dan resultados distintos (Fuglerud et al., 2024, p. 455). Por eso hacen falta ambas: herramienta y revisión humana. Ningún agente de IA declara conformidad.

## Qué haces en cada momento del sprint

| Momento | Qué haces | Cómo sabes que quedó bien |
| --- | --- | --- |
| Sprint Planning | **P05 (mixta; inferencia de dos fichas).** Por cada ítem seleccionado, creas tareas de implementación y de verificación (automática y manual) enlazadas a los criterios de accesibilidad del ítem. | Cada ítem con interfaz tiene al menos una subtarea de verificación con el criterio WCAG enlazado, en Jira. |
| Durante el Sprint: diseño | **P06 (mixta; supone que quien diseña es Developer, decisión D6 abierta).** Si diseñas, entregas el diseño con anotaciones: orden de foco, nombre accesible de los controles, contraste, mensajes de error. Otra persona las revisa antes de implementar. | El archivo de diseño tiene una capa de anotaciones, enlazada al ítem. |
| Durante el Sprint: construcción | **P07 (mixta).** Antes de pasar el ítem a revisión, ejecutas la herramienta automática que eligió el equipo sobre las páginas o componentes del ítem. Corriges cada hallazgo o lo registras como ítem (P03). **P09 (b).** Si el equipo lo adopta, la misma herramienta corre en cada integración al repositorio. | Informe adjunto al ítem, sin errores abiertos o con cada hallazgo registrado. |
| Durante el Sprint: verificación | **P08 (mixta).** Una persona distinta de quien implementó prueba el ítem solo con teclado y con un lector de pantalla, contra los criterios de aceptación (el uso de teclado y lector de pantalla es práctica de revisión manual; los criterios de teclado, 2.1.1 y 2.4.7, están pendientes de verificar contra WCAG 2.2). **P11 (mixta).** Todo texto alternativo, etiqueta, código o resultado propuesto por un agente de IA lo revisa y aprueba una persona antes de Done. | Registro de verificación con revisor, herramienta, resultado y, para lo propuesto por IA, "aceptada, modificada o rechazada". |
| Daily | **P10 (c).** Mencionas solo los hallazgos de accesibilidad abiertos que bloquean un ítem y los ajustes al Sprint Backlog. | Cada bloqueo declarado tiene una tarea nueva o actualizada. El tablero muestra la etiqueta "accesibilidad". |
| Antes del Review | **P12 (mixta).** Verificas el Incremento ya integrado, no solo lo nuevo, sobre una muestra definida de páginas y flujos críticos. **P14 (a).** Ningún ítem pasa a Done sin enlace a su evidencia. | Lista de la muestra con resultado por página. Todos los ítems Done con interfaz tienen sus enlaces. |
| Sprint Review | El marco v0.1 no te asigna una práctica propia; la checklist de Review la usa el Scrum Master (P16). Aportas los registros de verificación; el SM muestra el estado en el Review (P16). | Sin evidencia, el ítem no se presenta. |
| Retrospectiva | El marco v0.1 no te asigna una práctica propia (P17 y P18 son del Scrum Master). Participas con los indicadores. | No aplica. |
| Refinamiento del backlog | El marco v0.1 no te asigna una práctica aquí. | No aplica. |

## Checklist rápida

- [ ] Hay subtarea de verificación por ítem con interfaz (P05).
- [ ] El diseño trae anotaciones y alguien más las revisó (P06).
- [ ] Corrí la herramienta automática y adjunté el informe (P07).
- [ ] Otra persona revisó con teclado y lector de pantalla (P08).
- [ ] Todo lo que propuso un agente de IA lo aprobó una persona y quedó registrado (P11).
- [ ] Los bloqueos de accesibilidad se dijeron en el Daily y tienen tarea (P10).
- [ ] Verifiqué la muestra del Incremento antes del Review (P12).
- [ ] El ítem Done enlaza su evidencia (P14).

## Ejemplo real

Ítem: formulario de contacto con campo "Correo" y botón "Enviar".

Antes: el campo tiene solo un texto gris dentro ("Correo"); el botón es un ícono de sobre sin texto. La herramienta automática no se ejecutó; se marcó Done porque "se ve bien".

Después:
- P05: subtareas "Ejecutar herramienta automática" y "Revisión manual con teclado y lector de pantalla".
- P07: el informe señala el ícono sin nombre (criterio 4.1.2, número y nombre con ficha; nivel pendiente de verificar contra WCAG 2.2). Se corrige.
- P08: otra persona navega con Tab, y comprueba que el lector anuncia "Correo" y "Enviar". Registra el resultado.
- P11: si un agente sugirió la etiqueta, la persona la aprueba y se anota "aceptada".
- P14: el ítem Done enlaza informe y registro.

## Errores comunes

- Creer que un informe limpio significa que cumple WCAG: las herramientas no cubren todo (P07).
- Que quien implementa también haga la revisión manual (P08 pide otra persona).
- Aprobar sin leer lo que propuso el agente de IA (P11). Ejemplo típico: texto alternativo genérico como "imagen".
- Dejar la verificación para el día antes del Review.
- Convertir la accesibilidad en el tema fijo del Daily y apartarse del Sprint Goal (P10).

## Para saber más

Fichas del repositorio (investigacion/fichas/): fuglerud-2024-ai-testing (pp. 455 y 459); ortiz-2024-adoption-plan (p. 356, punto de control "Manual and automated testing"; Tabla 1, p. 358); nacheva-2025-maturity-models (p. 237); schwaber-2020-scrum-guide (Definition of Done, p. 12). Sin fuentes web aprobadas.
