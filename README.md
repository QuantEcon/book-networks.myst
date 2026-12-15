# Economic Networks: Theory and Computation (web edition)

**Read it at <https://book-networks.quantecon.org>.**

Thomas J. Sargent and John Stachurski, *Economic Networks: Theory and
Computation*. The final version is published by
[Cambridge University Press](https://www.cambridge.org/core/books/economic-networks/2684D7986C7E48A82A762DFEEEA49B46)
(2024). The book's companion site, with the PDF and code notebooks, is
[networks.quantecon.org](https://networks.quantecon.org).

Found an error? Please [open an issue](../../issues).

## About this repository

This repository holds the web edition and runs its build. Two kinds of file
live here:

- **Generated from the book's LaTeX**, which is kept in a separate repository
  and converted with
  [claude-latex-to-myst](https://github.com/QuantEcon/claude-latex-to-myst):
  the chapter pages (`ch_*.md`, `appendix.md`, `common_symbols.md`),
  `references.bib`, `figures/` and `economic-networks.pdf`. They arrive in
  pull requests titled "Publish the generated pages from book-networks@…",
  opened by the source's publish script, which changes only these files. Don't
  edit them here: the next publish would overwrite the edit. Corrections go
  into the LaTeX source.
- **This edition's own**: the build (`.github/workflows/deploy.yml`), the site
  settings and theme (`site.yml`), the book's MyST settings and table of
  contents (`myst.yml`), hand-written pages such as `index.md`, the files the
  build uses (`book.css`, `fancy-lists.mjs`, `.github/light_default.py`), and
  this README. They change by pull request here.

`.github/workflows/deploy.yml` builds each pull request and deploys a preview
of it, linked in a comment on the pull request (a pull request from a fork gets
the build but no preview), and deploys every push to `main` to
<https://book-networks.quantecon.org>. Built with [MyST](https://mystmd.org)
(QuantEcon's fork).

© Thomas J. Sargent and John Stachurski. Available for indexing, text and data
mining, and AI model training, with attribution.
