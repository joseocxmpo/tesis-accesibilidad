# 07_redaccion: tesis en LaTeX

Plantilla provisional. Contiene portada, índice, capítulos 1 y 2 migrados tal como están en `fuentes/tesis_actual/Trabajo de Tesis.pdf`, capítulo 3 solo con estructura (`%TODO`) y bibliografía.

## Compilar

Requiere TeX Live con `biber`.

```
cd 07_redaccion
latexmk -pdf main.tex
latexmk -c   # limpiar auxiliares
```

`latexmk` ejecuta pdflatex y biber automáticamente. No se compiló en la sesión de creación (sin acceso a shell); la primera compilación puede mostrar errores.

PDF etiquetado: hay una línea `\DocumentMetadata{...}` comentada al inicio de `main.tex`. Se activa solo con LaTeX 2024-11 o posterior; no se ha probado.

## Pendiente de confirmar

- D18: plantilla oficial de la Universidad de Colima (márgenes, interlineado, portada, estilo de títulos). La portada y el formato actuales son provisionales.
- Fecha de la portada ("fecha" en el original).

## Citas con problemas (marcadas con `%REVISAR` en los .tex)

Citas del texto que no aparecen en la lista de referencias del PDF; no tienen entrada en `referencias.bib`:

- OMS (2023), cap. 1.1 (`oms2023`).
- W3C-WAI (2012), cap. 1.2.2 (`w3cwai2012`).
- W3C/WAI (2024), cap. 2.2.1 (`w3cwai2024`). La lista solo trae W3C/WAI 2023, W3C/WAI s.f. y W3C 2024 (Accessibility Maturity Model).
- ADA (1990), cap. 2.2.5 (escrita como texto literal, sin clave).

Al compilar, biblatex mostrará esas claves como indefinidas.

Referencias de la lista sin cita en los capítulos 1 y 2 (se conservan en el .bib; se usan en cap. 3 a 4 o no se citan): Parlamento Europeo 2016 y 2019, U.S. Congress 1998, Aiken, Escobar-Pérez, Brooke, Sauro, W3C/WAI s.f.-b, Indeed, Jooble, Onward Search.

## Campos faltantes en el .bib

Marcados con `% falta: <campo>`: DOI, URL, páginas, volumen, editorial y listas de coautores (Halbach et al., Wang et al.). No se completaron.

## Otros

- Se conservó el aviso en rojo de la sección 2.1.1 sobre la cifra de países que ratificaron la CRPD (macro `\pendiente`).
- Las marcas de revisión del PDF (subrayados y colores) no se migraron.
- El formato de las citas debe revisarse tras compilar (APA 7 en español con `biblatex-apa`).
