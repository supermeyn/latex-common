# latex-common

Shared LaTeX macros and BibTeX files for Sean Meyn's papers, so every paper
(and every coauthor) uses the same copies.

The rules for writing these papers (shared files, style, notation,
cross-references with `cleveref`, figures, versions, review copies with the
markup macros `\bl`, `\rd`, `\notes`, and responses to reviewers) are in
[`GUIDELINES.md`](GUIDELINES.md). Claude follows them in every project.

This repository is public. Keep unpublished drafts, review copies, referee
reports and responses to reviewers out of it.

## What is here

| Folder | File | Use it for |
|---|---|---|
| `macros/` | `bookmacrosRL.tex` | The book and general `article`-class papers (arXiv versions). Loads extra fonts (bbold), colors and theorem styles. |
| `macros/` | `bookmacrosRL_IEEE.tex` | IEEE journals and conferences (TAC, CDC, `ieeecolor` / `IEEEtran` classes), and the QCD papers. A leaner set without the book's fonts, colors and theorem styles. |
| `macros/` | `bookmacrosRL_jmlr.tex` | JMLR-style papers. The IEEE set plus theorem environments and notation from the stochastic approximation / SGD papers. |
| `classes/` | `ieeecolor.cls` | IEEE TAC class (`\documentclass[journal,twoside,web]{ieeecolor}`). The TAC template's `generic.sty` is not here yet. |
| `bib/` | `strings.bib` | `@string` journal abbreviations. Load it first. |
| `bib/` | `markov.bib`, `q.bib` | The main library. Load both, `markov` before `q`. |
| `bib/` | `Sean2023.bib` | A publication list with Google Scholar style keys. It repeats about 30 keys from `markov.bib` / `q.bib`, so do not load it together with them. |
| `bib/` | `QSA.bib`, `SimAnnealing.bib`, `bandits.bib`, `BCG.bib`, `SGDML.bib`, `ARO2022.bib`, `ESC.bib`, `SmartFridge.bib` | Topic files from particular projects. `QSA.bib` and `SimAnnealing.bib` each repeat one key from `markov.bib`. |

Use one macro file per paper, never two.

## Using it in a paper

In the preamble, and at the end:

```latex
\input{bookmacrosRL_IEEE.tex}   % or bookmacrosRL.tex / bookmacrosRL_jmlr.tex
...
\bibliographystyle{abbrv}       % or IEEEtran, etc.
\bibliography{strings,markov,q} % add a paper's own extras.bib if it has one
```

There are three ways to make the files visible to LaTeX:

1. **Copy (simplest, needed for arXiv and journals).** Copy the macro file,
   any class file, and the `.bib` files you need into the paper's folder. arXiv and publishers
   need every file inside the submission anyway (arXiv also wants the `.bbl`).
2. **Once per computer (recommended on a Mac).** Clone this repository, then
   link its folders into your personal TeX tree. After this, every paper on
   the machine finds the files with no copying:

   ```sh
   git clone https://github.com/supermeyn/latex-common.git ~/latex-common
   mkdir -p ~/Library/texmf/tex/latex ~/Library/texmf/bibtex/bib
   ln -s ~/latex-common/macros ~/Library/texmf/tex/latex/latex-common
   ln -s ~/latex-common/classes ~/Library/texmf/tex/latex/latex-common-classes
   ln -s ~/latex-common/bib    ~/Library/texmf/bibtex/bib/latex-common
   ```

   (On Linux use `~/texmf` in place of `~/Library/texmf`.) To get the newest
   versions later: `cd ~/latex-common && git pull`.
3. **Git submodule (for papers that live in their own Git repository).**
   `git submodule add https://github.com/supermeyn/latex-common.git common`,
   then `\input{common/macros/bookmacrosRL_IEEE.tex}` and
   `\bibliography{common/bib/strings,common/bib/markov,common/bib/q}`.

## Changing a file

Edit the copy in this repository (for example open `bib/markov.bib` in
BibDesk from `~/latex-common`), then commit and push, so coauthors and Claude
see the change. If you edit a copy elsewhere, send it back here so the
copies do not drift apart.

## Changes made when the repository was set up (2026-12-05)

- Five entries were in both `markov.bib` and `q.bib` (`baqaljmeybre22`,
  `aidfedphavil15`, `blaglymey13`, `jiashamey13`, `meyguo90c`). The `q.bib`
  copies were removed. BibTeX already used the `markov.bib` copies, so output
  does not change.
- `ger93` named two different books. `\cite{ger93}` is still Gérard and
  Leichtnam (Duke Math. J.); Gershwin's *Manufacturing Systems Engineering*
  in `q.bib` is now `gers93`.
- The title of `blaglymey13` had lost "{M/M/1}" in `markov.bib` and
  `Sean2023.bib` and printed "an queue". Fixed.
- Not included: `markov2.bib` (an August 2026 copy of `markov.bib`; its one
  extra key `goptho25` is `goptho26` in `markov.bib`), `mark.diff`, and the
  QCD paper's own `extras.bib`, which stays with that paper.
