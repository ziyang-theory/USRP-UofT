# LaTeX handouts

| Document | PDF | Source |
| :-- | :-- | :-- |
| Mathematical notes | [Hamming weight example](previews/mathematical-notes.pdf) | [LaTeX](mathematical-notes.tex) |
| Proof investigation | [Notebook template](previews/proof-investigation.pdf) | [LaTeX](proof-investigation.tex) |
| Research proposal | [Proposal template](previews/research-proposal.pdf) | [LaTeX](research-proposal.tex) |

The handout layout uses Latin Modern, red § headings, and tinted
theorem, definition, example, and conjecture boxes. Tables use Booktabs
rules, and ordinary proofs use the standard QED mark. The style draws
on Evan Chen's [handouts](https://web.evanchen.cc/olympiad.html).

## Build

From this directory, with MacTeX or TeX Live on the PATH:

~~~sh
BIBINPUTS="$PWD/..:" latexmk -pdf -interaction=nonstopmode -halt-on-error -outdir=build \
  mathematical-notes.tex proof-investigation.tex research-proposal.tex

latexmk -lualatex -interaction=nonstopmode -halt-on-error -outdir=build \
  ../notes/Week1-print.tex
~~~

The template PDFs in `previews/` are exports from the corresponding
sources. The Week 1 PDF is built directly from the original Markdown.
Build products and auxiliary files go in `build/`.

For an Overleaf template, the main `.tex` file, `usrp-math.sty`, and
[references.bib](../references.bib) belong at the project root.
The template compiler is pdfLaTeX. Week 1 uses LuaLaTeX for Markdown.

## Style package

| Feature | Source |
| :-- | :-- |
| Shared section numbering | theorem, lemma, proposition, corollary, definition, claim, example, and exercise |
| Open work | `conjecture`, `openquestion`, and `proofattempt` |
| Proofs | proof with automatic QED and `qedhere` for a final display |
| Tables | tabular with booktabs and an optional `\usrptablehead` row |
| Pseudocode | `algorithmic` with optional line numbers and Input, Output, Precondition, and Postcondition |
| Cross-references | `label` and `cref` or `Cref` |
| Notation | N, R, bits, Oh, class, problemname, Prob, E, Var, poly, argmin, abs, and norm |

The proposal layout targets one page, with a two-page maximum including
references. [November 13 meeting notes](../../../meetings/2026-11-13.md)
