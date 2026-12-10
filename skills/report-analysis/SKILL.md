---
name: report-analysis
description: Run an analysis or evaluation of a question end to end and deliver it as a reproducible, plain-language write-up (numbered script, figures, tables, a conversational paper-style report.md, a text-to-speech read-aloud summary, and a methods-guide update). Use when asked to investigate, analyse, compare, test, evaluate or explain a relationship, hypothesis, method, model or result, frequentist, Bayesian or descriptive, or to run a robustness or sensitivity check. Also use for a teaching walk-through of a method on real numbers.
argument-hint: "[the question to analyse, or the method or claim to evaluate]"
---

# Report analysis

Run an analysis or evaluation end to end and deliver it as a reproducible, plain-language write-up.

**Request:** $ARGUMENTS

The skill is method-agnostic. It works for a relationship between variables, a comparison of groups, a hypothesis, a robustness or sensitivity check, the evaluation of a method or model, or a teaching walk-through, whether the maths is descriptive, frequentist or Bayesian. The thread through all of it: state what you expect before looking, choose measures that fit the data, say how sure you are, check your own claims against the numbers, and write it so a reader can follow it and a script can reproduce it.

## 0. Orient first
- Read, if they exist: `CLAUDE.md`, `outputs/README.md`, `outputs/methods-guide.md`, the data README, and the numbered scripts. **Standing rules in `CLAUDE.md` win over this skill** (virtual environment, project phase, chart library, privacy).
- Reuse earlier tables and scripts instead of recomputing; read their saved outputs, not memory.
- Pick the size of the deliverable:
  - **Quick check** (a single comparison, a spot number): answer in chat with the honest sample-size caveat, still add any new method to the methods guide, and do not quote numbers from a tiny sample.
  - **Small analysis**: about 500 words of report.
  - **Main analysis**: about 1,300 to 1,500 words.
  - **Teaching walk-through**: longer, every calculation shown with real numbers (see section 8).

## 1. Frame it before running anything
- Restate the question, the variables, and the grain (what one row is).
- If the user gave a hypothesis, write it down **before** results and split any chain (A → B → C) into links to test separately. Treat each as a claim that can fail.
- For an evaluation (a method, rating, model, rule): say what it should do, what it is compared against (a baseline or benchmark), and what result would count as good or bad **before** computing.
- If terms came from speech or are ambiguous, state your reading and flag it. Ask only when a wrong reading would change the result.
- If the user's request mixes concepts (for example a filter that selects on the outcome), name the problem before doing it, and show what goes wrong if useful.

## 2. Choose measures that fit, and say why
Never apply a method by habit. In the report, say why each measure fits.

| Question about | Use |
|---|---|
| Two numeric variables | Pearson (straight line), Spearman (consistent direction, robust to skew), Kendall (few points, many ties), with bootstrap intervals |
| A label (many levels) against a number | Correlation ratio (eta squared, adjusted for number of groups); Kruskal–Wallis and epsilon squared; one-vs-rest point-biserial per level |
| A 0/1 flag against a number | Point-biserial, plus the difference in means or medians with an interval |
| Two labels | Cramér's V with the contingency table; chi-square test |
| A rate or proportion (win rate, conversion rate, share) | Wilson interval; binomial test against a stated value |
| A small hypothesis group | Permutation test against random groups with the same mix |
| Many items ranked or tested at once | A luck baseline: simulate the same items under no effect and compare the extremes; report how many pass against how many would by chance |
| Beliefs updated by data | Prior, likelihood, posterior with the prior justified, a credible interval, and a prior-sensitivity check |
| A method or model against a benchmark | Out-of-time split, a proper score plus calibration, comparison to a simple baseline, intervals on the difference |

Always also do these:
- **Confounders:** compare against the obvious ones with the same measure and report the increment beyond them.
- **Levels:** say whether a result is row level or aggregated (an aggregated correlation is ecological).
- **Scale check:** count how many items have enough data to read individually (margin of error about ±5 points needs about 400 games or observations of a rate), and only read individual items above that. Say where the data is too thin.
- **Splits of a numeric variable:** use quantiles (quartiles by default) so groups are the same size.
- **Stability:** where possible, check that a result repeats on a held-out period, half or fold.
- **Null centre:** for any test, state the value the luck-only curve sits on and the width. Do not leave it implicit.
- **Selection:** never filter or drop items by the outcome being tested. Filtering by sample size is fine.
- **Intervals and effect sizes** beside every p-value. Say plainly when a result is null or too weak to detect.
- **Multiple comparisons:** if many items are tested, say so, and compare against what luck alone would produce.

## 3. Write the script
- A numbered script in `scripts/` (next free number), run with the project's virtual environment, rebuilding everything from raw or processed data. Fixed random seed. Reads earlier saved tables where sensible.
- Writes to `outputs/<topic>/<question>/figures/` and `tables/` (lowercase, hyphenated folder names; topic examples: `eda`, `bayesian`). One question per folder.
- Prints the key numbers and the exclusions with counts (rows dropped and why).
- Save every number you will quote in a table.

## 4. Charts
- Use the project's chart library and style (see `CLAUDE.md`). One chart per claim; the title says what it shows. Direct labels where few items; facet instead of adding colours; emphasise the items of interest in colour against grey; include a control if one exists.
- **Render and look at every figure** before reporting. Typical faults to fix: duplicate or clipped titles, labels over lines or bars, literal `\n` text, legends covering data, text running off the canvas, axes that hide the pattern, an uninformative scale.
- A chart that would mislead (dual axes, truncated bars, rainbow scales) is wrong even if it looks good.

## 5. Check your own claims
Before writing, go back through the numbers:
- Does every statement you plan to make follow from a saved number? If you compared two groups, did you test the **difference**, not just report two separate results?
- Try to break the conclusion: sanity totals, an independent calculation route, a subset, a stricter threshold.
- If a check shows an earlier statement (yours, in this session) overreached, correct it explicitly and update any file that carried it. Do not leave the stronger claim standing.

## 6. Write `report.md`
Conversational scientific paper, plain language, short. Use `templates/report-template.md`.
Structure: title with topic, question, date, reproduce command and a link to the read-aloud file; **Abstract** (one paragraph: what was asked, the data, the headline numbers, the hypothesis verdict, one sentence of caution); Introduction (question and hypotheses); Data and methods (why each measure fits, exclusions); Results (figures embedded with relative paths, a short caption and a compact table where it helps); Discussion and limitations; Reproducibility.
- Association is not cause. Say what selection, confounding or choice could explain the result.
- Do not over-claim. Label exploratory comparisons. If nothing is confirmed, say that.
- Limitations to consider every time: selection, the single window, region and rank band, summary data only, small groups, no correction for many comparisons, and anything the method assumes.
- Do not repeat tables that already sit in `tables/`.

## 7. Write `read-aloud.txt`
Plain text for text-to-speech, covering the abstract's ground. Use `templates/read-aloud-template.txt`. Rules: no markdown, tables, symbols (percent signs, Greek letters, squared) or parentheses; short sentences; round numbers and write them as words; spell out abbreviations; open with the title; close with "That is the end of the summary."

## 8. Teaching walk-through mode
When the user is learning a method:
- Start from what they already said they understand; confirm what is right and correct what is slightly off, in a short table.
- Go one step at a time and show every calculation with the real numbers, including intermediate values, so they can follow it by hand. Give the formula, then the number, then what it means.
- Show the same answer by a second route where one exists (for example a weighted average versus a precision-weighted blend), and a brute-force numerical check.
- Name the one idea that is easiest to mix up, and say it twice.
- Close by pointing to the quickest places to revise (the read-aloud, the calculation section, the methods guide).

## 9. Keep the shared records current
- **Methods guide** (`outputs/methods-guide.md`): add any method not yet listed (plain-words explanation, formula, where used, caution; `templates/methods-guide-entry.md`), add it to the "where each method was used" table, and update the "Last updated" line. This includes methods used only in conversation.
- **Index** (`outputs/README.md`): add the new question with links to the report and the read-aloud file.
- Update any earlier report that this analysis corrects.

## 10. Finish
Run the checklist in `templates/quality-checklist.md`, then reply briefly:
- the headline findings in plain language, with the key numbers;
- where the files are;
- the assumptions you made, and anything you could not test;
- a short offer of descriptive follow-ups, or whatever the user asked for. Do not push into modelling or new scope unprompted if the project rules say to stay descriptive.
