# Mathematical typesetting

| Template | Use |
| --- | --- |
| [Mathematical notes](mathematical-notes.tex) | Lecture notes and concise observations. Choose the optional sections that fit the material. |
| [Research proposal](research-proposal.tex) | A proposal with a one-page target and a two-page limit, including references. |
| [Proof investigation](proof-investigation.tex) | Conjectures, supporting claims, proof gaps, and open questions. |

The notes and proof templates use the package's handout option. It pairs
11-point Latin Modern body text with a centered title, colored section signs,
running headers, and soft statement boxes: blue for results, green for
definitions, rust for examples, and violet for conjectures. The proposal
keeps the compact title and quieter page layout. All use US Letter.

The handout design takes cues from Evan Chen's
[Orders Modulo a Prime](https://web.evanchen.cc/handouts/ORPR/ORPR.pdf) and
[Introduction to Functional Equations](https://web.evanchen.cc/handouts/FuncEq-Intro/FuncEq-Intro.pdf).
The numbered pseudocode follows the CSC265 visual reference.


## Build on macOS

Use MacTeX or another TeX Live distribution. From this directory run:

~~~sh
BIBINPUTS="$PWD/..:" latexmk -pdf -interaction=nonstopmode -halt-on-error -outdir=build \
  mathematical-notes.tex research-proposal.tex proof-investigation.tex
~~~

If Terminal cannot find MacTeX, add `/Library/TeX/texbin` to your PATH.
Find the PDFs in the ignored `build/` directory.

## Start a document

Copy a template and `usrp-math.sty` into your document folder. Replace the
sample content and metadata. For Overleaf, upload both to the project root,
select the template as your main document, and use pdfLaTeX. Upload `references.bib` next to it when you use citations.

Use BibTeX with the `plain` style. Add verified entries to the
[shared bibliography](../references.bib) and cite them with `\cite{key}`.
For a proposal or proof investigation, enable the commented bibliography
commands when adding the first citation. The local build command adds the parent
folder to the BibTeX search path. Adjust that path when building from another folder.

## Statements and algorithms

Use `definition`, `theorem`, `lemma`, `proposition`, `corollary`, `claim`,
`conjecture`, `example`, `counterexample`, `remark`, `exercise`, `problem`,
and `openquestion` in numbered sections. They share a section-based counter.
Put `\label` immediately after the opening environment and refer to it with
`\cref` or `\Cref`. Theorems and definitions have breakable backgrounds. The handout option also frames propositions, examples, conjectures, and remarks.

Use `proof` for completed arguments, `proofattempt` for incomplete arguments,
and `solution` for exercise solutions. Use `\qedhere` for a proof ending with
a displayed equation. Use `algorithmic` with `[1]` for line numbers.
`\Input`, `\Output`, `\Precondition`, and `\Postcondition` add unnumbered
specifications. Put short algorithms in an `algorithm` float for captions and
cross-references. Use `algorithmic` directly in the text for pseudocode that
needs to continue across pages.

## Notation

| Commands | Use |
| --- | --- |
| `\N`, `\R`, `\bits` | Naturals, reals, and the Boolean alphabet. |
| `\Oh`, `\poly`, `\class{NP}`, `\problemname{SAT}` | Asymptotic bounds, polynomial terms, complexity classes, and named problems. |
| `\Prob`, `\E`, `\Var` | Probability, expectation, and variance. |
| `\abs{x}`, `\norm{x}`, `\argmin` | Magnitudes, norms, and optimization. Starred delimiters size to their contents. |

Use standard LaTeX for binomial coefficients, recurrences, graph notation,
reduction arrows, matrices, and model-specific notation. Define notation
specific to one investigation in its own source.
