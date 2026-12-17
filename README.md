# Bug Prioritization using Fuzzy Logic & Genetic Algorithm

An explainable bug-ranking system for **Mozilla Core** bug reports. A Mamdani fuzzy inference engine scores each bug from its severity, how many bugs it blocks, and risk keywords, and a genetic algorithm then tunes the rule base and attribute weights against historical priorities.

Built as a mini project for the Honors in AI & ML course (HAIML), as a team of 3.

---

## Problem

Large open-source projects receive thousands of bug reports, and triage is slow and subjective. Maintainers need a ranked list of what to fix first, and they need to know *why* a bug is ranked where it is.

## Approach

```
Raw Mozilla bug data
      ↓
Cleaning & EDA  →  bugwise_cleaned.csv
      ↓
Feature scoring (severity, blocking count, risk keywords)
      ↓
Mamdani fuzzy inference (27 rules)  →  priority score 0–100  →  P1–P5
      ↓
Genetic algorithm tunes rule outputs and attribute weights
      ↓
Evaluation against baselines + interactive ranking dashboard
```

### 1. Data cleaning and exploratory analysis

- Inspected columns, data types, missing values and duplicate rows.
- Plotted distributions of priority, severity, component and status.
- Tested severity against priority with a **chi-square test** and **Cramér's V** to measure how strongly they are associated.
- Exported the cleaned dataset as `bugwise_cleaned.csv`.

### 2. Explainable Mamdani fuzzy engine

Three inputs, each converted to a 0–100 score:

| Input | How it is scored |
|---|---|
| **Severity** | Mapped from the severity label (for example blocker, critical, normal, trivial, or S1–S5) to a score; unknown values default to 50 |
| **Blocking** | Number of bugs this bug directly blocks, scaled so that 10 or more saturates at 100 |
| **Failure risk** | Highest matching risk keyword (for example `crash`, `regression`, `data-loss`, `security`); issue type provides a floor |

- Each input uses **Low / Medium / High** membership functions (trapezoidal and triangular).
- The rule base has **27 rules**: every combination of severity, blocking and risk level.
- Output membership functions cover **P5 to P1**, and **centroid defuzzification** produces one crisp priority score.
- Every ranked bug carries an **explanation**: its feature scores and the strongest-firing rule.
- The historical `priority` label is **never used as an input**. It is kept only as a reference for evaluation.

### 3. Genetic algorithm optimisation

Two separate GAs are run:

| GA | What it evolves |
|---|---|
| **Weights GA** | Three attribute weights for a simple weighted-sum score |
| **Rules GA** | The output priority label (P5 to P1) of each of the 27 fuzzy rules |

- **Fitness:** `0.5 × NDCG@k + 0.5 × Spearman` against historical urgency. NDCG rewards a correct top of the list, and Spearman rewards the correct order overall.
- **Operators:** tournament selection (size 3), elitism (best 2 kept), crossover (uniform for rules, BLX-α for weights), and mutation (small steps or random jumps for rules, Gaussian noise for weights).
- The initial population is seeded with the expert-designed solutions.
- The GA trains on a stratified subsample of the **training split only**; the best solution is chosen by training fitness, never by test results.

### 4. Evaluation

A stratified **70/30 train/test split** is used, and results are averaged over multiple GA seeds. Six methods are compared on the held-out test set:

1. Random baseline
2. Severity only
3. Fixed-weight score
4. Fuzzy-only (expert rules)
5. GA-optimised weights
6. GA-optimised fuzzy rules

| Metric | What it measures |
|---|---|
| **NDCG@50 / NDCG@200** | Quality of the top of the ranking |
| **Precision@50 / @200** | Share of the top-k that are historically P1 or P2 |
| **Spearman** | Rank correlation with historical priority over all bugs |
| **Macro-F1** | Classification quality after converting scores to P1–P5 labels |

The metrics are **tie-aware**, since many bugs share identical scores. A fixed tie order would add random noise to the results.

The notebook also plots a method comparison, NDCG@k curves and GA convergence, and lists which of the 27 rules the GA changed compared with the expert rule base.

### 5. Interactive dashboard

An `ipywidgets` dashboard ranks bugs by any of the four scoring methods and filters by product, component, severity, historical priority, train/test split, and risk keywords. Each row shows the top-firing rule as its explanation.

---

## Repository Contents

```
├── HAIML_mini_proj.ipynb       # Full pipeline: cleaning, fuzzy engine, GA, evaluation, dashboard
├── README.md
└── Mozilla_core_dataset.csv    # Input data (not included; see below)
```

Running the notebook also generates `bugwise_cleaned.csv`, a `person2_outputs/` folder (ranked bugs, the 27-rule table, membership-function and priority-distribution plots) and `Person2_Colab_Results.zip`.

## How to Run

1. Open the notebook in **Google Colab**.
2. Upload `Mozilla_core_dataset.csv` when prompted by the first cell.
3. Run all cells in order. The dashboard in the last cell needs `ipywidgets`, which Colab includes.

To run locally, install the dependencies:

```bash
pip install numpy pandas scipy scikit-learn matplotlib seaborn ipywidgets jupyter
```

Place `Mozilla_core_dataset.csv` next to the notebook and remove the Colab-specific `files.upload()` and `files.download()` calls.

## Tech Stack

Python, NumPy, pandas, SciPy, scikit-learn, Matplotlib, Seaborn, ipywidgets

## Notes and Limitations

- The fuzzy rules and keyword scores are **explicit expert assumptions**, not Mozilla's official priority rules.
- No actual affected-user counts or reproducibility measurements are available in the data, so none are assumed.
- Historical priority labels are themselves human judgments and can be inconsistent, so agreement with them is a proxy for ranking quality, not ground truth.
