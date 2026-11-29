# Cómo empezar

1. Copia esta carpeta (tesis-agentes) donde quieras en tu computadora.
2. Pon tus artículos en PDF en fuentes/pdfs/.
3. Exporta tu tesis desde Google Docs (Archivo > Descargar > Microsoft Word
   o Markdown) y guárdala en fuentes/tesis_actual/.
4. Si ya tienes una versión del marco, guárdala como marco/marco_v0.1.md.
5. Abre la carpeta en Claude Code (app de escritorio o terminal: `claude`).
   La sesión arranca en Opus: ese es el jefe.
6. Revisa que los agentes estén cargados: escribe `/agents`.
7. Primera prueba (chica):
   "Lee mis PDFs y la tesis actual. Pídele al investigador fichas de 3 artículos
   clave y que el revisor las revise. Dame el resumen."

Archivos que solo editas tú:
- registro/decisiones.md
- investigacion/fuentes_aprobadas.md (mueve aquí las fuentes web que apruebes)
- .claude/ (agentes, skills y reglas)

Para aprobar una skill que propuso autor-roles: mueve la carpeta de
propuestas_skills/<nombre>/ a .claude/skills/<nombre>/.
