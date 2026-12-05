# Guidelines for Sean Meyn's papers and notes

These rules apply to every paper, report, note and review of mathematical text
written for Sean Meyn, in any project. A project's own instructions win where
they are more specific (for example a journal's format or a paper's terminology).

**This repository is public**, so that students and colleagues can use it. Never
commit unpublished drafts, review copies, referee reports, responses to
reviewers, or notes about unpublished results here. Examples must come from
papers that are already posted or published.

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
- **Verify what you cite, including Sean's own papers.** Before relying on a
  result from another paper, read its statement and check that its hypotheses
  hold where it is applied. When the argument depends on the result, check its
  proof as well: a posted or even published result can be wrong. If it cannot
  be checked, say so in a `CHECK (Claude)` note and rely only on what has been verified. Cite results
  by location: `\cite[Thm.~2.2]{laumey24a}`, `\cite[Sec.~7.5]{spa03}`.
- Say why each result, remark or observation matters, where it appears. If its
  significance is weak, delete it.
- Prefer the simplest assumption that covers the cases of interest. A
  complicated condition needs a reason the reader can see.
- A formula that is used repeatedly gets a displayed, labeled equation, and the
  text cites it rather than restating it. When a symbol or formula is used far
  from its definition, remind the reader what it is.
- Every reference must explain itself: "consistent with the equivalent form of
  (A4) noted in Section II" leaves the reader asking which form. State it or
  cite its equation.
- A new topic starts a new paragraph.
- Paper structure: the introduction has bold run-in paragraphs (`\wham{...}`)
  such as *Contributions*, where each item names the results behind it
  ("(Prop. 1 and Thm. 1)"), *Literature review* and *Organization*. Each
  result says where its proof is, and the appendices open with a *Proof map*.
  A run-in title has no colon of its own: "Example: a quadratic
  objective:" has two.

## 3. Notation

- Derivatives with `\partial`, never `D`: $\partial_\theta f$, $\partial_x$.
- Write a Jacobian applied to a vector with explicit arguments,
  $\partial_\theta f(\theta,z)\,f(\theta,z)$, never "$Df\, f$".
- Never omit random variables: write $\mathsf{E}[F(\Phi)]$, not $\mathsf{E}[F]$.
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

## 5. Versions, review copies and markup

- Never overwrite a delivered version: write a new version (folder or file
  suffix `vN`) and keep the old one.
- Keep all variants of a paper (e.g. arXiv and journal) in one marked source
  where practical, and apply every change to all of them.
- One source gives three copies, by switching definitions in the preamble:
  - the **review version** for a journal's reviewers: significant changes in
    blue, no notes;
  - the **internal review copy** for Sean and coauthors: the same blue, plus
    notes;
  - the **clean copy** (final, arXiv, camera-ready): no color and no notes.

### Sean's macros: `\bl`, `\rd`, `\notes`

These are Sean's, with fixed meanings. `\bl` and `\rd` are in
`bookmacrosRL.tex` and `bookmacrosRL_jmlr.tex`; `\notes` is defined in each
paper's preamble, as are `\bl` and `\rd` when the paper uses
`bookmacrosRL_IEEE.tex`, which does not define them.

| Macro | Prints | Use |
|---|---|---|
| `\bl{...}` | blue text | Significant new or rewritten text in this version (abstract, introduction, contributions, new results and proofs), so reviewers and coauthors can find it. |
| `\rd{...}` | red text | Sean's own red mark. Claude does not use it unless asked. |
| `\notes{...}` | tiny note in the margin (inline inside a box) | Comments between authors: questions, to-dos, doubts. Begin with the writer: `sm2ac:` (Sean to Austin), `AC:`, `Claude:`, and `CHECK (Claude):` for a claim Claude could not verify. |
| `\sfb{...}` | a note marked `sfb:` | Material to save for the book (`bookmacrosRL.tex`). |

The preamble block from Sean's papers:

```latex
\long\def\bl#1{{\color{blue}#1}}  % \long: may span paragraphs (after \input of the macro file)
\def\rd#1{{\color{red}#1}}
\newlength{\noteWidth}\setlength{\noteWidth}{.75in}
\long\def\notes#1{\ifinner{\tiny #1}\else
  \marginpar{\parbox[t]{\noteWidth}{\raggedright\tiny #1}}\fi}
%%% Journal review version and FINAL version: hide the notes
%%% (comment out for the internal review copy)
\long\def\notes#1{}
%%% FINAL version only: remove the blue
% \long\def\bl#1{#1}
```

### Claude's macros: `\rev`, `\cn` (SPSA papers only)

Claude created these in the SPSA project. They exist only in a paper whose
preamble defines them:

```latex
\newif\ifreview
\newcommand{\rev}[1]{\ifreview{\color{blue}#1}\else#1\fi}  % revised text
\newcommand{\cn}[1]{\ifreview{\color{red}\sffamily\footnotesize\upshape [Claude: #1]}\fi}  % note from Claude
\reviewtrue   % internal review copy; delete for the clean copy
```

`\rev{...}` means the same as `\bl` (blue in the review copy, black in the
clean copy). `\cn{...}` is a note from Claude, printed inline in red as
"[Claude: ...]" and only in the review copy. For a journal review version
(blue but no notes) add `\renewcommand{\cn}[1]{}`.

### Which macros to use

- Follow the paper. A paper that already uses `\rev`/`\cn` (the SPSA papers)
  keeps them. Every other paper, including every new one, uses Sean's macros:
  Claude marks its changes with `\bl{...}` and writes its notes as
  `\notes{Claude: ...}` or `\notes{CHECK (Claude): ...}`.
- One convention per paper: never add `\rev`/`\cn` to a paper that uses
  `\bl`/`\notes`, or the reverse. Never change what Sean's macros mean or print.

### What blue means

- Blue always means "new or rewritten in this version". Before starting version
  N+1, keep the marked version N, then remove its blue (`\bl{X}` becomes `X`)
  and its resolved notes.
- Minor fixes (typos, labels, punctuation) stay black. Text that was only moved
  stays black, and a note says it moved. A wholly new section may stay black,
  with one note at its start saying that all of it is new.

### Notes, and answering Sean's markup

- Sean marks up the PDF by hand, in red ink, sometimes on inserted blank pages.
  Read every page. Each mark gets an answer in the next version: the change
  itself, a note at that place, or both. A mark that states a rule for all
  papers ("new rule to add globally") goes into this file.
- A note sits where the change is and says, in full sentences, what changed and
  why. When it answers Sean, quote him: "You asked ``Why not a global
  bound?''. Part (ii) is now global." Say what was verified and
  against which source, and say plainly when an earlier version was wrong.
- For a claim that is not proved, say so and give the options: "Either weaken
  the claim to this bound or add a proof." Name who owns each to-do ("To-do:
  Sean to review this paragraph"). For a missing reference, name
  candidates and ask Sean for the key.
- Material kept for later (e.g. for a conference paper) may go in a temporary
  section of the review copy, with a note saying where it is headed.

### Clean copies and arXiv

- Clean copy: `\long\def\notes#1{}`, `\long\def\bl#1{#1}` (or no `\reviewtrue`),
  and no `\rd` left in the text.
- arXiv serves the `.tex` source, so notes hidden by `\def\notes#1{}` and `%`
  comments can be read there. Remove them before uploading, e.g.
  `arxiv_latex_cleaner <folder> --commands_to_delete notes sfb cn`, which
  writes `<folder>_arXiv/` without comments or those commands. Compile the
  result and search it for leftover notes.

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
   nearby text). Add a figure only when the argument needs it. In a figure with
   several panels, label them (a), (b), ... and say in the caption what each
   shows.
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

## 7. Numerical experiments

- Rows or curves being compared use independent random seeds.
- For tuning or optimization examples, report the cost of the estimates (not only
  the parameters), relative to the optimal cost, and check sensitivity (e.g. the
  Hessian) before guessing which parameter matters.
- Give every setting needed to reproduce a result, and keep the scripts and
  saved results next to the figures they produce.
- Show the sampling error (number of independent runs, e.g. two-standard-error
  bars) and, where the theory predicts a value, plot it and say whether the
  data agree with it.
- When several numpy jobs run at once, set `OMP_NUM_THREADS=1`.

## 8. Responses to reviewers

- Write the response as a LaTeX document that loads the paper's macro file, so
  the mathematics reads as in the paper. Like the review copies, it is
  unpublished: keep it out of this repository.
- Open with a short summary of the main changes, and say that significant
  changes are in blue in the review version. Thank the reviewers once, here.
- Number the comments by reviewer and item (R1.1, R1.2, ..., R2.1, ...). Quote
  each comment in full, then reply to it, point by point. Every comment gets a
  reply, including minor ones (typos may be answered as a group).
- Each reply says what was changed and where: the section, result or equation
  number, and the page of the review version. Quote the new text when it is
  short. To keep the numbers in step with the paper, load the `xr` package and
  use `\externaldocument{<paper>}`, so that `\ref` and `\eqref` in the response
  print the paper's numbers (compile the paper first, and check that `\Cref`
  does the same).
- When we do not make a requested change, or disagree, say so and give the
  reason, courteously. When a reviewer finds an error, acknowledge it and say
  how it was fixed.
- Before sending, check that every change the response promises is in the paper.
