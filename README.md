# Slides: OpenAI–Rockefeller / Cities Deliver

Presentación Beamer en inglés para un video de aproximadamente cuatro minutos. Siete diapositivas, un narrador visible y un ejemplo ilustrativo de una panadería. El archivo principal de Overleaf es `main.tex`.

- [`main.pdf`](main.pdf): presentación para mostrar durante la grabación.
- [`main.tex`](main.tex): código editable en LaTeX.
- [`narration-en.md`](narration-en.md): guion completo, dividido por diapositiva.
- [`SOURCES.md`](SOURCES.md): fuentes y límites de las afirmaciones.

## Grabar

1. Abrir `main.pdf` a pantalla completa.
2. En Loom, seleccionar pantalla, cámara y micrófono. Para mostrar un PDF, usar la aplicación de escritorio: la extensión de Chrome tiene restricciones para la cámara sobre PDFs.
3. Colocar la cámara en la esquina inferior derecha. Todas las diapositivas reservan esa zona sin contenido. Usar una burbuja pequeña o mediana, dentro de aproximadamente el 19 % derecho y el 35 % inferior de la pantalla.
4. Hacer una prueba breve de sonido y comprobar que la cámara aparece en la grabación. Grabar sentado, en un lugar silencioso y con iluminación frontal.
5. Narrar el guion con pausas naturales. La introducción del problema y la solución debe durar como máximo 30 segundos. El video completo no puede superar cinco minutos.
6. Revisar el video y el acceso al enlace antes de enviarlo.

No se necesitan los videos anteriores ni intervenciones adicionales. Una intervención de la decana es opcional y tendría que sustituir parte del cierre, manteniendo la duración total. No mostrar el guion ni notificaciones en la pantalla grabada.

## Compilar

En Overleaf: mantener `main.tex` como documento principal y compilar con **pdfLaTeX**. También es compatible con XeLaTeX y Tectonic.

```sh
pdflatex -interaction=nonstopmode -halt-on-error main.tex
pdflatex -interaction=nonstopmode -halt-on-error main.tex
```

Alternativa:

```sh
tectonic main.tex
```

El PDF está en formato 16:9. El código usa TeX Gyre Heros, diagramas vectoriales de TikZ y cuatro logos institucionales ya utilizados en los materiales del proyecto. No requiere fuentes particulares de Windows ni conexión a servicios externos para el contenido.

## Alcance

Los números de la panadería son ficticios y el flujo es un diseño conceptual, no una demostración de software ya desplegado. El promedio de participantes por empresa sirve para estimar alcance; no constituye un cupo obligatorio por empresa. La versión concreta del modelo y los controles de retención del proveedor se seleccionarán y verificarán antes del uso con datos reales. Las mejoras antes/después, por sí solas, no prueban impacto causal.
