# What Body Type Wins in CrossFit?

Final project for DATASCI 507 (University of Michigan) by Robert Musante.

This project uses the full CrossFit Open leaderboards for 2017–2026 to study how age,
height, and weight relate to performance. It answers three research questions, for men and
women separately:

1. **RQ1:** Which age, height, and weight have the highest average percentile?
2. **RQ2:** Does the best body type change between heavy lifting, gymnastics, and
   conditioning workouts?
3. **RQ3:** How much of an athlete's percentile can age, height, and weight explain
   together?

The full write-up is in `report/report.pdf`.

## Repository contents

```
DATASCI-507-Final-Project/
├── README.md
├── requirements.txt          Python packages used
├── workouts.csv              Official description of each Open workout, with its source page
├── src/                      Notebooks, run in the order below
│   ├── collect.ipynb
│   ├── label_workouts.ipynb
│   ├── load_database.ipynb
│   ├── clean_data.ipynb
│   ├── rq1_best_profile.ipynb
│   ├── rq2_by_workout_type.ipynb
│   └── rq3_how_much_explained.ipynb
├── figures/                  Figures saved by the analysis notebooks
├── report/                   Final report (PDF and LaTeX source)
└── data/                     Created when the notebooks run (not in the repository)
```

The `data/` folder is not in the repository because the files are large and hold athletes'
personal information (age, height, and weight). Running the notebooks in order creates it.

## Setup

Python 3 and Jupyter are required. Install the packages with:

```
pip install -r requirements.txt
```

Open the notebooks from the `src/` folder. Each notebook reads and writes files with paths
relative to `src/` (for example, `../data/crossfit.db`).

## Running the project

Run the notebooks in this order. Each one uses the output of the ones before it.

| Order | Notebook | What it does | Output |
|---|---|---|---|
| 1 | `collect.ipynb` | Downloads every page of the 2017–2026 Men's and Women's Rx leaderboards from the public CrossFit Games API (58,790 pages, 50 athletes each) | One JSON file per page in `data/raw/` |
| 2 | `label_workouts.ipynb` | Scores each workout description in `workouts.csv` as heavy lifting, gymnastics, and conditioning with the Hugging Face zero-shot model `facebook/bart-large-mnli` | `data/workout_labels.csv` |
| 3 | `load_database.ipynb` | Checks that every page was collected, then loads the pages, `workouts.csv`, and the workout labels into SQLite | `data/crossfit.db` (tables `athletes`, `scores`, `workouts`) |
| 4 | `clean_data.ipynb` | Keeps athletes who completed every workout Rx and reported height and weight, removes clear typing errors, and converts ranks to percentiles | Tables `athletes_clean` and `scores_clean` in `data/crossfit.db` |
| 5 | `rq1_best_profile.ipynb` | Average percentile by age, height, and weight, and by height and weight together | Figs. 2 and 3, Table I |
| 6 | `rq2_by_workout_type.ipynb` | Regression slopes and average percentile curves for each workout type | Fig. 4, Table II |
| 7 | `rq3_how_much_explained.ipynb` | Trains a regression on 2017–2024 and tests it on 2025–2026 against a mean baseline | Fig. 5, Table III |

**Time and download notes:**

- `collect.ipynb` waits one second between requests, so a full run takes at least 16 hours.
  It saves each page as it goes, so if it stops, running it again downloads only the
  missing pages.
- `label_workouts.ipynb` downloads the Hugging Face model (about 1.6 GB) the first time it
  runs.
- If the notebooks are run out of order, use **Kernel → Restart & Run All** in each one
  so every cell runs from the top.

## Figures

The analysis notebooks save these files in `figures/`:

| File | Report figure | Made by |
|---|---|---|
| `rq1_profiles.png` | Fig. 2 | `rq1_best_profile.ipynb` |
| `rq1_height_weight_heatmap.png` | Fig. 3 | `rq1_best_profile.ipynb` |
| `rq2_profiles_by_type.png` | Fig. 4 | `rq2_by_workout_type.ipynb` |
| `rq2_slopes.png` | Not in the report (the same slopes appear in Table II) | `rq2_by_workout_type.ipynb` |
| `rq3_predicted_vs_actual.png` | Fig. 5 | `rq3_how_much_explained.ipynb` |

Fig. 1 (the pipeline diagram) is drawn in the report itself.

## Data sources

- CrossFit Games Open leaderboard API: `https://c3po.crossfit.com/api/competitions/v2/competitions/open/{year}/leaderboards`
- Official Open workout pages: `https://games.crossfit.com/workouts/open`
- Hugging Face model: `https://huggingface.co/facebook/bart-large-mnli`
