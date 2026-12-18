# Serie A Exploratory Data Analysis

Exploratory data analysis of Italian Serie A match data from the 2020–2025 seasons.

## Project structure

```text
serie-a-eda/
├── data/
│   └── matches_seriea.csv
├── notebooks/
│   └── serie_a_eda.ipynb
├── requirements.txt
└── .gitignore
```

## Analysis

The notebook explores:
- data quality and preprocessing;
- distributions of match and performance statistics;
- match outcomes and home advantage;
- team performance across seasons;
- expected goals and finishing/defensive performance;
- exploratory K-means clustering of team-season profiles;
- Pearson and Spearman correlations.

Each row represents one team's performance in a match, so most fixtures appear twice (once from each team's perspective). Match-level analyses account for this structure.

The 2025 season contains only five matchdays in this dataset and is treated as incomplete.

## Run locally

1. Clone or download this repository.
2. Create and activate a virtual environment.
3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Open `notebooks/serie_a_eda.ipynb` in Jupyter or VS Code and run all cells.

The notebook expects the dataset at `data/matches_seriea.csv` relative to the repository root or notebook location.

## Dataset and attribution

The dataset was described in the project notebook as sourced from Kaggle and collected by Marcel Biezunski. Please verify the original dataset's licence and attribution requirements before making the CSV publicly available on GitHub. If redistribution is not permitted, remove the CSV from the repository and provide the original source link instead.

## Notes

- The notebook is exploratory, not a predictive model.
- Correlations are descriptive and do not establish causality.
- The clustering solution is exploratory; cluster labels do not represent objectively fixed team types.
