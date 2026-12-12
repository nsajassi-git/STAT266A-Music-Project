# STAT 266A: Has Popular Music Gotten Faster?

Final written report for STAT 266A, Fall 2026. The project analyzes tempo in Billboard Hot 100 number-one hits from 1958 through 2025, including decade and genre comparisons, danceability, and a simple regression.

## Main runbook

**[`run-analysis.qmd`](run-analysis.qmd)** is the full final-report runbook. It reads the public data, cleans it, checks key assumptions about the cleaned records, produces all four figures, runs the regression, and explains the results and limitations. It is designed to execute from the repository root without running a separate R script first.

`MusicMidQuatro.qmd` is the earlier mid-quarter submission, retained as project history. `MidQAnalysis.R` is an optional exploratory script; it is **not** required to run the final analysis.

## Reproduce from a fresh clone

1. Install R, Quarto, and Git. Clone this repository and open the repository folder in Positron or RStudio.
2. From the repository root, restore its R environment:

   ```r
   renv::restore()
   ```

3. Render the final report from the repository root:

   ```sh
   quarto render run-analysis.qmd
   ```

4. Open the resulting `run-analysis.html`. No manually prepared data files or prior workspace objects are needed.

The report downloads the source CSV from TidyTuesday at render time, so an internet connection is required. The [`renv.lock`](renv.lock) records package dependencies. If needed, install `renv` in R before step 2 using `install.packages("renv")`.

## Dataset and results

The [data README](data/README.md) documents sources, provenance, reuse notes, and limitations. The project downloads the publicly available Billboard CSV rather than committing a rewritten raw dataset.

The source contains 1,177 songs and 105 variables. After excluding records with missing BPM or year, the main analysis uses 1,175 songs. The single-label five-genre plot uses 1,002 songs. The simple linear regression estimates approximately +0.078 BPM per year, with R-squared about 0.0035; this is an association rather than a causal effect.

## Feedback and AI disclosure

See **Feedback and revisions**, **Contribution statement**, and **AI use** at the end of [`run-analysis.qmd`](run-analysis.qmd). The report discusses proposal and mid-quarter revisions, peer-review feedback, and improvements made after preparing the final presentation.
