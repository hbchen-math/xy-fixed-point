# Compiling the manuscripts

Each paper is a standalone LaTeX document. The source contains the diagrams, bibliography and reference numbers for the companion papers. A full TeX Live installation with pdfLaTeX suffices.

To compile a single paper, download its source and run the following command from the directory containing it. Replace `XY_I` with `XY_II` or `XY_III` for the other papers.

```sh
latexmk -pdf -halt-on-error XY_I.tex
```

To rebuild all three PDFs from the repository root using Bash or Zsh, run

```sh
(
  set -e
  cd tex
  for paper in XY_I XY_II XY_III; do
    latexmk -pdf -halt-on-error "$paper.tex"
    cp "$paper.pdf" "../pdf/$paper.pdf"
  done
)
```

Without `latexmk`, run `pdflatex` on the selected source until the references and contents have stabilized. No BibTeX run is needed.

If you renumber a theorem, equation or section cited by another paper, update the corresponding `\newlabel` entry near the beginning of the paper that cites it.
