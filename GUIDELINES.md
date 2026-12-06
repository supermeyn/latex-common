# Guidelines for Sean Meyn's papers and notes

These rules apply to every paper, report, note and review of mathematical text
written for Sean Meyn, in any project. A project's own instructions win where
they are more specific (for example a journal's format or a paper's terminology).

## 1. Shared LaTeX files: always use latex-common

- The shared macros and bibliography live in https://github.com/supermeyn/latex-common
  (public). At the start of any LaTeX work, clone it (or `git pull` an existing
  clone) and read its `README.md`, which says which file to use. Never use an
  older macro or `.bib` file found in a project folder in place of the
  repository copy without saying so.
- Macros: choose ONE file per paper, never two.
  - `macros/bookmacrosRL_IEEE.tex`: IEEE journals and conferences (TAC, CDC).
  - `macros/bookmacrosRL.tex`: the book and general `article` papers (arXiv).
  - `macros/bookmacrosRL_jmlr.tex`: JMLR-style papers.
  Read the definitions before writing LaTeX, and use the shared commands for
  their established meanings (for example `\Expect`, `\eqdef`, `\barf`). Keep new
  definitions local to the paper unless they belong in the shared file. If a
  paper inlines some shared definitions, reconcile overlaps before loading the file.
- Bibliography: BibTeX only, with Sean's keys. No hand-written `thebibliography`.
  - `\bibliography{strings,markov,q,...}`: `strings` first, `markov` before `q`,
    then topic files (`QSA`, `SimAnnealing`, `ESC`, `bandits`, ...) as needed,
    then the paper's own local file (for example `extras.bib`).
  - Do not load `Sean2023.bib` together with `markov.bib`/`q.bib` (duplicate keys).
  - Style by venue: `IEEEtran` for IEEE, otherwise as the venue requires.
  - A reference missing from Sean's files goes in the paper's local `.bib`, after
    checking the cited source. Key in Sean's style (author initials + two-digit
    year + letter, e.g. `laumey24a`), not colliding with an existing key; protect
    capitals such as `{Markov}`, `{SPSA}`.
  - Edit Sean's shared files only when he asks. Make the change in the
    latex-common repository (commit with a clear message) so the copies do not
    drift. If an entry is outdated (e.g. an arXiv paper since published), list it
    for Sean rather than overriding it.
- Class files: `classes/ieeecolor.cls` is the IEEE TAC class
  (`\documentclass[journal,twoside,web]{ieeecolor}`).
- Submissions (arXiv, journals): copy the macro file and the `.bib` files used
  into the submission folder, and include the `.bbl`.

## 2. Mathematical writing

- Define specialized terms, symbols and quantities at first use. Introduce the
  problem and the main recursion or model early.
- Keep assumptions and qualifications next to each claim. State results
  directly, with enough intermediate steps for the reader to check them. Proofs
  should be concise and clear, not short and mysterious; move long derivations
  to appendices when that helps the main argument.
- Label what each statement is: assumption, proved conclusion, approximation
  (with its error term or range of validity when known), heuristic, or numerical
  observation. Describe tuning choices and observed behavior with their evidence.
- Prefer explicit or global bounds and explicit thresholds. When a restriction
  depends on a parameter, name the parameter by its symbol and state the
  dependence, e.g. "assume $\alpha_0\le c_0\varepsilon^2$, where $c_0>0$ is
  independent of $\varepsilon$". Say which parameters are fixed or vanishing,
  in which order limits are taken, and what the constants depend on.
- Distinguish boundedness from convergence, and say which point is the target of
  a bound or limit (e.g. a minimizer $\theta^{\rm opt}$ versus a root $\theta^*$).
- Keep a qualifier only if it states a condition, specifies a dependency, or
  prevents a misreading. Reread the sentence without it; if the meaning is
  equally clear, delete it.
- When revising, first identify the exact claim. Preserve its hypotheses,
  quantifiers and mode of convergence. Flag ambiguities, hidden assumptions and
  suspected errors rather than silently fixing them. Before changing the scope
  of a result, state the change and its consequence for the proof.
- When Sean types exact text in a markup, use his text verbatim.

## 3. Notation

- Derivatives with `\partial`, never `D`: $\partial_\theta f$, $\partial_x$.
- Write a Jacobian applied to a vector with explicit arguments,
  $\partial_\theta f(\theta,z)\,f(\theta,z)$, never "$Df\, f$".
- Never omit random variables: write $\mathsf{E}[F(\Phi)]$, not $\mathsf{E}[F]$, and
  $\mathsf{E}_\pi[\partial_\theta f(\theta^*,\Phi)\, f(\theta^*,\Phi)]$, not
  $\mathsf{E}_\pi[\partial f\, f]$. Do not write "arguments are suppressed".
- One meaning per symbol in a document. Check new symbols against existing ones
  (including those in the macro file) before introducing them.
- Use LaTeX commands for symbols; no invisible Unicode characters or pasted
  typographic minus signs in `.tex` files.

## 4. LaTeX conventions

- **Cross-references: always use the `cleveref` package.** Load it in every
  document, after `amsthm` and `hyperref` (it must be loaded last):
  `\usepackage[nameinlink,noabbrev]{cleveref}`.
  - Refer to theorems, propositions, lemmas, corollaries, assumptions,
    definitions, remarks, sections, appendices, figures and tables with
    `\Cref{...}` (or `\cref{...}` within a sentence where the paper uses
    lower case), never by typing the name, as in `Theorem~\ref{...}` or
    `Table~\ref{...}`. Cite several at once with `\Cref{t:a,t:b}`, which
    prints "Thms. 1 and 2"; ranges with `\Crefrange`.
  - Equations: `\eqref{...}`.
  - Set the printed names once in the preamble with `\Crefname`, matching
    the paper's style (e.g. `\Crefname{theorem}{Thm.}{Thms.}`,
    `\Crefname{proposition}{Prop.}{Props.}`, `\Crefname{figure}{Fig.}{Figs.}`,
    `\Crefname{table}{Tab.}{Tabs.}`). Every theorem-like environment the
    paper defines needs a `\Crefname` entry.
- Preserve existing labels. New labels follow the paper's prefixes (`e:`, `t:`,
  `s:`, `fig:`, `tab:`), so the label says what it points to.
- Side annotations in a display go in an `&&\text{...}` column of the `align`
  row, not inside the mathematics.
- A display in the middle of a paragraph: no blank line before or after, and
  close the environment where it does not start a new paragraph, so the text
  after it is not indented.
- Compile every revision. Check undefined references and citations, overfull
  boxes, and the affected pages of the PDF. The shared `\widebar` needs the
  `mathx10` font.
- Standalone note preamble (article class): amsmath, amsthm, amssymb, mathtools,
  graphicx, textgreek, upgreek, bm, bbm, bbold, enumitem, microtype, booktabs,
  xcolor[dvipsnames], hyperref[hidelinks], and cleveref[nameinlink,noabbrev]
  last; then `\input` the one macro file; theorem environments; `\Crefname`
  for every theorem-like environment, Fig. and Tab.

## 5. Versions and review copies

- Never overwrite a delivered version: write a new version (folder or file
  suffix `vN`) and keep the old one.
- With each new version, also build a review copy in which new or changed text
  is blue (`\rev{...}`) and notes or questions for the authors are red
  (`\cn{...}`), switched by a flag (e.g. `\reviewtrue`). Strip the previous
  version's blue marks and resolved notes, so blue always means "new in this
  version". Keep the clean copy free of both.
- Keep all variants of a paper (e.g. arXiv and journal) in one marked source
  where practical, and apply every change to all of them.

## 6. Figures

1. All text in a figure is typeset by LaTeX in the paper's fonts and macros.
   Use the matplotlib PGF backend with pdflatex and the paper's preamble, make
   the figure at its final printed size (column width 3.4 in, two-column 7.0 in
   for IEEE), and include it with no width option. Vector PDF.
2. No excess white space around the plot: `savefig.bbox="tight"`,
   `savefig.pad_inches=0.01`.
3. Small gap between tick labels and axis labels: `axes.labelpad=1.5`,
   `xtick.major.pad=ytick.major.pad=2`.
4. Also provide an outlined-fonts copy (`gs -dNoOutputFonts ...`, or SVG with
   glyphs as paths) when Sean may open the figure in Illustrator.
5. Captions are concise: the statistic shown, the comparison, the main point,
   and the settings needed to interpret or reproduce it (in the caption or
   nearby text). Add a figure only when the argument needs it.
6. Histograms: light blue fill (`#9ecae1`), each centered at its own sample
   mean, with the bias(es) reported in the panel.

Starting point for the matplotlib settings (IEEE, Times text):

```python
import matplotlib; matplotlib.use("pgf")
import matplotlib.pyplot as plt
plt.rcParams.update({
    "text.usetex": True, "pgf.texsystem": "pdflatex", "pgf.rcfonts": False,
    "font.family": "serif", "font.size": 8, "axes.labelsize": 9,
    "legend.fontsize": 7.5, "xtick.labelsize": 8, "ytick.labelsize": 8,
    "xtick.major.pad": 2.0, "ytick.major.pad": 2.0, "axes.labelpad": 1.5,
    "savefig.bbox": "tight", "savefig.pad_inches": 0.01,
    "pgf.preamble": r"\usepackage{times}\usepackage{amsmath,amssymb,upgreek}",
    # add the paper's own macros used in labels to pgf.preamble
})
```
7. Axis frame. In line plots, histograms and scatter plots, draw only the left
   and bottom axes and remove the upper and right boundaries
   (`ax.spines[["top", "right"]].set_visible(False)`). Keep the full frame when
   the plot region is itself the object shown, as in a contour plot, heat map
   or map of a parameter plane, where the frame marks the edge of the region.
   Panels of one figure use the same choice: if one panel needs the frame, all
   panels keep it.
   
## 7. Numerical experiments

- Rows or curves being compared use independent random seeds.
- For tuning or optimization examples, report the cost of the estimates (not only
  the parameters), relative to the optimal cost, and check sensitivity (e.g. the
  Hessian) before guessing which parameter matters.
- Give every setting needed to reproduce a result, and keep the scripts and
  saved results next to the figures they produce.
- When several numpy jobs run at once, set `OMP_NUM_THREADS=1`.
