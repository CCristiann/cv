# CV

My CV, written in LaTeX. The latest version is [CV-Cristian-Cirje.pdf](CV-Cristian-Cirje.pdf).

## Build

It needs a TeX distribution with `pdflatex` and `latexmk` (for example MacTeX or BasicTeX):

```sh
latexmk -pdf CV-Cristian-Cirje.tex
```

Remove the auxiliary files with `latexmk -c`.

## Credits

Based on [Jake's Resume](https://github.com/jakegut/resume) by Jake Gutierrez, MIT License.
