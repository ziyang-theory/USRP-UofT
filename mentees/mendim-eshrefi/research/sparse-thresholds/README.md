# Structural Properties of Littlestone Dimension in Sparse Threshold Classes

Thresholds on disjoint groups can be treated separately when every combination of local cutoffs is allowed. A shared activity budget couples the groups. This project asks how that constraint changes the effect of refining an individual group.

## Proposal and presentation

| Document | Files |
| --- | --- |
| Research proposal | [PDF](proposal/proposal.pdf) · [LaTeX](proposal/proposal.tex) |
| December 11 presentation | [PDF](meetings/2026-12-11/slides.pdf) · [LaTeX](meetings/2026-12-11/slides.tex) |

The presentation has six main slides and four backups. The backups give the one-group baseline, the distinction between uniform and local refinement, and what would certify a finite rank.

## Model and question

Let $\mathbf u=(u_1,\ldots,u_m)$ give the nonnegative integer lengths of the named groups. A target fixes integer cutoffs $0\le c_i\le u_i$ subject to $|\{i:c_i>0\}|\le s$, where $0\le s\le m$. A legal query gives a group $1\le i\le m$ and a level $1\le t\le u_i$. The target's label at that query is

$$
f_{\mathbf c}(i,t)=\mathbf 1\{t\le c_i\}.
$$

Write $D_s(\mathbf u)$ for the Littlestone dimension of this class, equivalently the optimal deterministic worst-case mistake bound when one target realizes the whole sequence. The initial question is which positive integers $n$ satisfy

$$
\Delta(n)=D_2(3,n,n)-D_2(1,n,n)=1.
$$

The change from length one to length three doubles the cutoff choices in the first group while the other lengths and the activity budget stay fixed. More generally, what properties of the remaining groups determine the effect of a prescribed local refinement?

## December 11 research discussion

Start with the [December 4 threshold exercise](../../notes/exercises/threshold-functions.pdf) ([source](../../notes/exercises/threshold-functions.tex)), especially the split at level five and the attempted adversarial continuation. Then consider how a shared activity budget affects the hypotheses that can witness the leaves of a mistake tree.

- When can a prescribed group supply one more level at the leaves of a mistake tree?
- Which family of lengths would give a useful first test for a structural criterion?
- Which existing models capture shared cardinality constraints in online learning?

[Regular Friday meeting information](../../../../meetings/README.md) · [Research proposal requirements](../../../../mentor/roadmap.md#week-6)

## Literature

- **Littlestone (1988)**, Theorem 3, on deterministic mistake bounds and mistake trees. [Journal article](https://link.springer.com/article/10.1007/BF00116827)
- **Maass and Turán (1992)**, Proposition 4.2 and the following remark, on the threshold baseline. [Journal article](https://link.springer.com/article/10.1007/BF00992674)
- **Daga and Ramu (2026)**, Fact 7 and Lemmas 8–9 on the root rule, thresholds, and products. Lemmas 20 and 21(e) give refinement techniques for their interval models. [Preprint, v1](https://arxiv.org/abs/2611.28727v1)
- **Alon et al. (2020)**, Appendix A.1, and **Ghazi et al. (2021)**, Proposition 3, for related closure bounds. [COLT paper](https://proceedings.mlr.press/v125/alon20a.html) · [ALT paper](https://proceedings.mlr.press/v132/ghazi21a.html)
- **Shalev-Shwartz and Ben-David (2014)**, §21.1, for realizable online learning and mistake bounds. [Online Learning chapter](https://doi.org/10.1017/CBO9781107298019.022)

[BibTeX bibliography](../../references.bib) · [Research index](../README.md)

## Build from this directory

Use pdfLaTeX via `latexmk`, with the packages used by the [USRP handout template](../../templates/README.md), plus Beamer and TikZ for the slides.

```sh
(cd proposal && TEXINPUTS="../../../templates//:" BIBINPUTS="../../../:" \
  latexmk -pdf -interaction=nonstopmode -halt-on-error proposal.tex)
(cd meetings/2026-12-11 && \
  latexmk -pdf -interaction=nonstopmode -halt-on-error slides.tex)
```

The proposal uses the personal bibliography and the shared USRP style. The slide directory contains its theme, palette, and [mistake-tree figure](meetings/2026-12-11/figures/mistake-tree.tex).
