# Evaluación parcial de las Unidades I y II

Aplicaciones Distribuidas (ISR-701) · Universidad Técnica Estatal de Quevedo

El informe de la pregunta 1 analiza las decisiones de arquitectura distribuida para CacaoTrack. El proyecto se elaboró en Overleaf.

## Archivos necesarios

Coloca estos dos archivos en la raíz del proyecto.

- `informe.tex` es el documento principal.
- `Diagrama de componentes y comunicación.png` es la imagen del apartado b. Conserva las mayúsculas, los espacios y la tilde del nombre.

## Compilación en Overleaf

1. Abre el proyecto original o crea un proyecto en blanco y sube los dos archivos anteriores.
2. En la configuración del proyecto, selecciona `informe.tex` como documento principal y **pdfLaTeX** como compilador.
3. Pulsa **Recompilar**. Overleaf gestiona las pasadas necesarias para actualizar las referencias y el número total de páginas.
4. Comprueba que el diagrama aparece en el apartado b y que el pie de página muestra el total. Descarga el PDF desde el visor.

## Compilación local

Instala TeX Live completo o MiKTeX con los paquetes necesarios. Desde la carpeta que contiene ambos archivos, ejecuta en orden los siguientes comandos.

```sh
pdflatex -interaction=nonstopmode -halt-on-error informe.tex
pdflatex -interaction=nonstopmode -halt-on-error informe.tex
```

La primera pasada genera los archivos auxiliares y la segunda resuelve las referencias de página. El resultado es `informe.pdf`. No se requiere BibTeX ni Biber.

El documento usa la clase `article` y los paquetes babel (español), inputenc, fontenc, lmodern, microtype, geometry, xcolor, graphicx, booktabs, array, tabularx, enumitem, fancyhdr, lastpage, needspace, tcolorbox (most), tikz e hyperref.

Si aparece el error `File ... not found` para el diagrama, verifica que el PNG esté junto a `informe.tex` y que su nombre coincida exactamente con el indicado arriba.
