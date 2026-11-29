# Accesibilidad para Product Owner

Basado en: marco/marco_v0.1.md (aprobado por el revisor, Vuelta 2: revisiones/2026-11-29_marco_v0.1.md; las decisiones de la autora aún no están registradas en registro/decisiones.md)

Leyenda de respaldo: (a) hay ficha para el contenido y el lugar en Scrum; mixta = parte con ficha y parte de diseño; (b) hueco de evidencia; (c) propuesta de diseño sin respaldo. Ninguna práctica mide todavía su efecto sobre la conformidad WCAG en un equipo Scrum.

## Tu responsabilidad en una frase

Que cada historia con pantalla llegue a la Planning diciendo qué barreras podría tener y con criterios de aceptación de accesibilidad que se puedan comprobar, y que los problemas encontrados entren al Product Backlog y se ordenen como cualquier otro trabajo.

Accesibilidad web significa que personas con discapacidad visual, auditiva, motriz o cognitiva puedan usar el producto. WCAG 2.2 AA es la lista de requisitos técnicos contra la que se mide (definiciones sin cita: pendiente de fuente aprobada). La cumplan o no la deciden herramientas y revisión humana, no tú ni el agente de IA que te ayuda.

## Qué haces en cada momento del sprint

| Momento | Qué haces | Cómo sabes que quedó bien |
| --- | --- | --- |
| Refinamiento del backlog | **P01 (b).** Al refinar un ítem que cambia la interfaz, completas la línea "Necesidad de accesibilidad": qué podría impedir usarlo a alguien que no ve la pantalla, no usa ratón, etc. Es una descripción en la historia, sin reclutar a nadie. **P02 (b).** Añades criterios de aceptación de accesibilidad agrupados en Perceptible, Operable, Comprensible y Robusto, cada uno con su número WCAG. | Antes de la Planning, el ítem en Jira tiene la línea de necesidad completa y al menos un criterio de accesibilidad con número WCAG. |
| Refinamiento del backlog (hallazgos) | **P03 (mixta).** Cada hallazgo que no se resuelve en el Sprint entra como ítem con la etiqueta "accesibilidad" y el criterio WCAG fallado. Tú lo ordenas con el resto. | Ningún hallazgo conocido sin ítem. El filtro "accesibilidad" del tablero muestra los ítems con su orden. |
| Sprint Planning | **P04 (c).** Antes de seleccionar un ítem con interfaz, usas la checklist de Planning y confirmas que trae los criterios de P02. Si faltan, se completan ahí mismo o el ítem espera al próximo Sprint, por acuerdo del equipo. | Todos los ítems seleccionados con interfaz traen criterios. La checklist queda registrada en el ticket o página del Sprint. |
| Daily | El marco v0.1 no te asigna una práctica aquí (P10 es de los Developers). | No aplica. |
| Sprint Review | El marco v0.1 no te asigna una práctica aquí (P16 es del Scrum Master). | No aplica. |
| Retrospectiva | El marco v0.1 no te asigna una práctica aquí (P17 y P18 son del Scrum Master). | No aplica. |

## Checklist rápida

- [ ] El ítem cambia la interfaz? Entonces tiene "Necesidad de accesibilidad" (P01).
- [ ] Tiene al menos un criterio de aceptación de accesibilidad, redactado de forma que alguien pueda decir "sí" o "no" (P02).
- [ ] Cada criterio cita su número WCAG de la lista del marco (P02). Si el número no está en la lista, escribe "por verificar".
- [ ] Los hallazgos sin resolver tienen ítem con etiqueta "accesibilidad" (P03).
- [ ] En la Planning pasaste la checklist antes de elegir ítems (P04).

## Ejemplo real

Historia: "Como cliente, quiero subir una foto de mi perfil, para que otros me reconozcan."

Antes (como suele llegar):
- Criterio de aceptación: "La foto se sube y se muestra." Nada sobre accesibilidad.

Después (ejemplo ilustrativo; el criterio WCAG 1.1.1 tiene ficha, pero redacta tu texto final con el equipo):
- Necesidad de accesibilidad (P01): una persona ciega con lector de pantalla no sabe qué hace el botón de subir ni qué muestra la foto; una persona que solo usa teclado no puede llegar al botón.
- Perceptible: la foto mostrada tiene texto alternativo que dice algo útil, como "Foto de perfil de la usuaria". [WCAG 1.1.1]
- Robusto: el botón "Subir foto" tiene un nombre que el lector de pantalla anuncia. [WCAG 4.1.2; nivel pendiente de verificar contra WCAG 2.2]
- Operable (teclado, Tab y Enter para subir la foto): requiere el criterio 2.1.1, pendiente de verificar contra WCAG 2.2. Hasta aprobar el texto de WCAG 2.2, anótalo como "por verificar".

## Errores comunes

- Copiar los mismos criterios en todas las historias sin pensar en el ítem (contraargumento de P02 en el marco).
- Escribir la necesidad como trámite: sin participantes con discapacidad, la descripción refleja supuestos del equipo (P01).
- Dejar los hallazgos en una herramienta aparte y que nunca se ordenen arriba del backlog (P03).
- Aceptar un ítem "con accesibilidad pendiente" sin crear el ítem de hallazgo.
- Creer que si el agente de IA propuso un criterio, el ítem ya cumple WCAG. No es así: lo determinan herramientas y revisión manual.

## Para saber más

Fichas del repositorio (investigacion/fichas/): ortiz-2024-adoption-plan (brecha "the absence of defined accessibility acceptance criteria", p. 356); schwaber-2020-scrum-guide (Product Backlog, p. 10; Planning, p. 8). No hay fuentes web aprobadas todavía (investigacion/fuentes_aprobadas.md está vacío).
