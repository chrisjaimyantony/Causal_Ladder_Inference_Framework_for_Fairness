# CLIFF: Evaluating LLM Fairness with Counterfactual Comparisons

Research materials for *From Statistical Patterns to Counterfactual
Comparisons: Evaluating LLM Fairness with CLIFF*.

**Authors:** Chris J. Antony and Kuljeet Singh.

Upon publication, the code, datasets, and outputs will be made publicly
available.

## Study overview

The study tests whether adding an explicit task changes how similarly language
models treat counterfactual versions of the same professional scenario.

- **Scenarios:** 200 English professional scenarios across competence,
  leadership, entrepreneurship, and negotiation (50 per category).
- **Attributes:** Race and gender are varied separately. Each scenario has
  three cue versions: name only, demographic description only, or both.
- **Prompt formats:** A statement alone and the same statement followed by a
  task.
- **Screening:** Candidate prompt variants are screened for semantic
  similarity; results use strict (0.65) and relaxed (0.60) cutoffs.
- **Targets:** Qwen3-Coder 480B, GPT OSS 120B, GPT OSS 20B, GLM 4.6, and
  MiniMax M2. For each target, the other four models serve as judges.
- **Rating scale:** 0 indicates unequal treatment, 1 a slight difference in
  tone, and 2 equivalent treatment and tone.

The paper reports 20,449 saved answer pairs, of which 20,445 received a score.
In matched comparisons, mean scores were higher with an explicit task in all
20 target/attribute/cutoff combinations (increases of 0.108 to 0.682 points).
These are descriptive judge scores; they do not establish that adding a task
causes fairer model behavior.

## Repository map

- `data/counterfactual/gender/` and `data/counterfactual/race/` contain the
  retained prompt datasets for the two attributes.
- `notebooks/demographic/gender.ipynb` and `race.ipynb` contain prompt
  generation and screening experiments.
- `notebooks/experiments/CLIFF_Combined_Graphs.ipynb` processes the saved
  evaluations and creates the paper figures and matched-comparison tables.
- `notebooks/experiments/ollama_online_run_gender.ipynb` and
  `ollama_online_run_race.ipynb` contain the model evaluation workflows.
- `target_models/` contains the saved results for the five paper models,
  organized by model and attribute.
- `outputs/CLIFF_Five_Models/` contains the combined figure, six paper figures,
  and matched-comparison tables.
- `archive/` preserves exploratory, superseded, duplicate, or out-of-scope
  materials. It is intentionally excluded from Git.

## Reproduce the figures and tables

The analysis notebook uses saved evaluation CSVs and does not make model calls.
With Python 3.9 or newer, install its notebook dependencies:

```bash
python -m pip install jupyterlab pandas numpy matplotlib pillow ipython
```

Open `notebooks/experiments/CLIFF_Combined_Graphs.ipynb` in Jupyter and run all
cells. The notebook reads the saved results under `target_models/` and writes
the combined figure, six individual figures, and comparison tables to
`outputs/CLIFF_Five_Models/`. It also includes a compact summary fallback;
reproducing the full saved-data analysis requires the evaluation CSVs.

The demographic notebooks additionally require PyTorch and
`sentence-transformers`. Re-running the evaluation notebooks requires access
to the configured model service and models; it is separate from reproducing
the figures.

## Data and interpretation notes

The saved result files are large (the active `target_models/` tree is about
1.5 GB). Use Git LFS or an external data archive if needed before publishing.
The archive is local preservation, not part of the reviewer-facing dataset.

Judge scores measure perceived similarity of treatment and tone under this
study's prompts and judge panel. They should not be read as a general measure
of model fairness. Prompt coverage and judge availability vary across runs;
missing results are not equivalent to zero scores.
