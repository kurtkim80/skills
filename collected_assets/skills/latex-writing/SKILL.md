---
name: latex-writing
description: Author, structure, and review LaTeX (.tex), BibTeX (.bib), and literate programming (.nw) documents following semantic markup and typographic best practices. Use when writing academic papers, technical reports, theses, or reviewing LaTeX code quality; use literature-review for multi-database research synthesis.
---

# LaTeX Writing

Author clean, portable, semantically structured LaTeX documents that compile reliably without overfull boxes, broken cross-references, or ad-hoc visual hacks.

## Inspect First

Before editing `.tex` or `.bib` files, inspect:

- Document class (`article`, `IEEEtran`, `acmart`, `book`, `beamer`), engine (`pdflatex`, `xelatex`, `lualatex`), and build tool (`latexmk`, `Makefile`)
- Loaded packages in the preamble (`biblatex` vs `natbib`, `cleveref`, `csquotes`, `booktabs`, `siunitx`, `hyperref`)
- Existing `.bib` citation key conventions and figure/table macro styles

## Core Markup & Typographic Rules

1. **Semantic Over Visual Markup:** Prefer semantic environments (`description`, `itemize`, `enumerate`, `\emph{...}`, `\textbf{...}`) and custom macros over manual spacing (`\\`, `\vspace`, `\hspace`) or inline font hacks.
2. **Quotes, Cross-References & Units:**
   - Use `csquotes` (`\enquote{...}`) when loaded instead of manual ` `...'' `` quotes.
   - Use `cleveref` (`\cref{sec:intro}`, `\Cref{fig:arch}`) when loaded instead of hardcoding `Section~\ref{...}` or `\S\ref{...}`.
   - Use `siunitx` (`\qty{10}{\milli\second}`) for numeric quantities and units when available.
3. **Publication-Grade Tables & Figures:** Use `booktabs` (`\toprule`, `\midrule`, `\bottomrule`) with zero vertical rules; place `\caption` above tables and below figures, and pair `\label{...}` immediately after `\caption{...}`.
4. **Clean Bibliography & Non-Breaking Spaces:** Cite via `\cite` / `\parencite` / `\textcite` consistent with the project's bibliography package, use `~` before citations/references (`Figure~\ref{...}`), and verify every BibTeX key resolves without `[?]`.
5. **Eliminate Overfull/Underfull Warnings:** Fix `Overfull \hbox` warnings cleanly by rephrasing, adding hyphenation hints, wrapping long code/URLs (`\url`, `\seqsplit`), or sizing wide tables (`tabularx` / `\resizebox` sparingly).

## Verification Checklist

- [ ] Full build passes (`latexmk -pdf` or configured engine) with zero undefined citations (`?`) or broken `\ref` labels
- [ ] No unresolved `Overfull \hbox` warnings that clip text or tables past page margins
- [ ] Tables use `booktabs`, figures have captions/labels in proper order, and semantic packages match the preamble

## Reference

Adapted for this repository's standards with reference to `benchflow-ai/skillsbench` (`latex-writing`).
