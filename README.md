# From Linear Algebra to Fourier Series

Preparation material for a lecture on Fourier series, approached from linear algebra
and anchored in Oppenheim & Willsky, *Signals and Systems*, Chapter 3.

**Central thread:** orthogonal projection → Fourier coordinates → diagonal action of LTI systems.

## Contents

| Path | What it is |
| --- | --- |
| `Fourier_Series_Preparation_Tracker.xlsx` | Study plan: timeline, tasks, resources, lecture run of show, readiness checklist |
| `docs/slides/slides.tex` | Beamer presentation (metropolis theme, 16:9) |
| `docs/notes/notes.tex` | Companion notes: definitions, proofs, examples |
| `docs/exercises/exercises.tex` | Exercise sheet with solutions, one section per notes section (`\solutionsfalse` hides solutions) |
| `docs/shared/article-preamble.tex` | Packages, environments and colour boxes shared by notes and exercises |
| `docs/shared/notation.tex` | Notation macros shared by slides and notes |
| `docs/shared/references.bib` | Bibliography (comments map entries to the tracker's resource IDs) |

## Building

Requires `pdflatex` and `bibtex`.

```sh
cd docs
make            # slides + notes + exercises
make slides     # slides/slides.pdf
make notes      # notes/notes.pdf
make exercises  # exercises/exercises.pdf (builds notes first for cross-references)
make clean    # remove auxiliary files
```

## Conventions

- Imaginary unit: $\mathrm{j}$.
- Inner product is linear in the first argument: $\langle x, y\rangle = \sum_i x_i \overline{y_i}$,
  so Fourier coefficients are $a_k = \langle x, \phi_k\rangle$.
- $Q^*$ denotes the conjugate transpose / adjoint.
