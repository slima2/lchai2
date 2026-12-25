# LCHAI thesis, revised edition (rev 11 copy)

Servio Fernando Lima Reina, University of Fribourg (Human-IST Institute), 2026.

This repository holds the **revised** sources of the PhD thesis and of its
Springer Thesis Book edition, kept separate from the accepted thesis
published in [slima2/lchai](https://github.com/slima2/lchai)
(`oncology-xai/thesis_edits/`).

| Directory | Content | Root file |
|---|---|---|
| `BOOK_Springer/` | Springer monograph edition (`svmono` class), 8 chapters, front matter, appendices, figures, per-chapter references | `BOOK_Springer/book.tex` |
| `chapters/`, `frontmatter/`, `appendix/` | PhD thesis chapters (University of Fribourg layout) | `main.tex` |

Build the book from `BOOK_Springer/`:

```
python _tools/build_pdf.py        # pdflatex, bibtex per chapter (chapterbib), makeindex, pdflatex x2
```

or upload `BOOK_Springer/` to Overleaf with `book.tex` as main document (pdfLaTeX).

Change logs: `CHANGELOG_2026-12-18_correcciones_tesis_y_libro.md`,
`CHANGELOG_2026-12-19_auditoria_capitulo_por_capitulo.md`,
`CHANGELOG_2026-12-25_observaciones_libro.md`.
