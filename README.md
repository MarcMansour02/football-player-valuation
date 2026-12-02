# Finding mispriced footballers

**Predicting Transfermarkt market values for 4,313 players across 14 European leagues, and flagging the players whose price doesn't match their season.**

A player's market value moves with his season: minutes, output, age, club and league. This project models that movement and turns it into scouting shortlists of players who look **undervalued** or **overpriced** compared with what the model expects.

![Predicted vs actual market value](figures/10_pred_vs_actual.png)

## Results

Scored once, on 863 players held out from training and tuning:

| Model | R² (log value) | Median error | Within ±50% of actual |
|---|---|---|---|
| **Stacked ensemble (neural network + CatBoost)** | **0.95** | **20%** | **87%** |
| Benchmark: last July's value | 0.68 | 39% | 63% |
| Benchmark: average value | 0.00 | 86% | 25% |

- The model **halves the error** of the "nothing changed since July" benchmark, and cuts it by **two thirds for big movers** (players whose value rose by more than 50% or fell by more than a third).
- Cross-validated and test errors agree (MAE 0.263 vs 0.251 on log value), so the model is not overfitting.

## Approach

1. **Data pipeline.** Six tables of the public Transfermarkt dataset (players, appearances, match events, valuations, clubs and competitions) are filtered to the 2025/26 club season and aggregated to one row per player. Only games played *before* each player's own valuation date are used, so the model never sees the future.
2. **Feature engineering (52 features).** Playing time and share of team minutes, goals and assists per 90 relative to position, change from last season, age, contract, caps, club European level, and league. Missing values are handled explicitly, because missingness carries information: players with no recorded caps are a cheaper group than players with zero caps.
3. **Modelling.** Every model predicts the *change* in log value since the start of the season. Ten models were compared against three simple baselines on the same five cross-validation folds: ridge regression, decision tree, bagging, random forest, XGBoost, LightGBM, CatBoost, KNN, a neural network (MLP, averaged over 5 seeds) and a stacked ensemble of the two best. The stack wins on both overall error and big movers.
4. **Robustness checks.**
   - *Leakage:* contract dates were scraped slightly after the valuation date. Removing them changes the error by only +0.006.
   - *Unseen clubs:* grouping the folds by club, so the model is scored on clubs it never trained on, changes the error by only +0.010.
5. **Interpretation.** Permutation importance by feature group, and how value changes with age.

![Model comparison](figures/09_model_comparison.png)

## What moves a player's value

After his value at the start of the season, **club and league, age and playing time** decide how a player's value moves. Young players who play more than the year before gain the most; older players losing their place lose the most. Goals and assists per 90, contract length and caps add surprisingly little once those are known.

![Feature importance by group](figures/11_importance_by_group.png)

## Scouting shortlists

The gap between a player's market value and the model's estimate gives three shortlists: undervalued players at €10–25m and €25–60m, and overpriced players at €10–60m. Each player's estimate comes from a model that never saw his own value. To make a list, a player needs at least 1,800 league minutes and a gap of 1.25× to 2.5× (larger gaps are model extrapolations). Each list is ranked two ways: by the euro gap, and by the gap relative to the player's price. A few examples:

| Shortlist | Player | Club | Market value | Model estimate |
|---|---|---|---|---|
| Undervalued €10–25m | Andrea Cambiaso | Juventus | €20m | €35m |
| Undervalued €10–25m | Juma Bah | OGC Nice | €10m | €23m |
| Overpriced €10–60m | Iliman Ndiaye | Everton | €55m | €26m |

Full lists: [`output/shortlist_undervalued.csv`](output/shortlist_undervalued.csv) and [`output/shortlist_overpriced.csv`](output/shortlist_overpriced.csv). These are leads for a scout to look at, not verdicts: the model can't see injuries, hype or underlying stats such as xG.

## Limitations

- Market value here is Transfermarkt's crowd-sourced estimate, not actual transfer fees.
- Covers regular outfield players (450+ league minutes) in the 14 leagues the dataset covers. Goalkeepers are excluded.
- Breakouts and collapses driven by things not in the data (injuries, hype, underlying performance) are only partly captured.

## Repository

```
player_valuation.ipynb   full analysis, saved with all outputs (readable without running)
data_dictionary.md       every variable and how it was built
output/                  cleaned dataset, model-ready table, model comparison, predictions, shortlists
figures/                 all charts
requirements.txt         package versions
```

## Running it

The notebook is saved with its outputs, so you can read it on GitHub without running anything. To reproduce it:

1. Download the dataset from Kaggle ([davidcariboo/player-scores](https://www.kaggle.com/datasets/davidcariboo/player-scores)) and put `players.csv`, `appearances.csv`, `game_events.csv`, `player_valuations.csv`, `competitions.csv` and `clubs.csv` in a `raw_data/` folder. The raw files (about 420 MB) are not included here. The dataset is updated weekly, so a newer download may give slightly different numbers.
2. Install the packages and run all cells (about 12 minutes):

```bash
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook player_valuation.ipynb
```

## Data

Transfermarkt data via the community-maintained [transfermarkt-datasets](https://github.com/dcaribou/transfermarkt-datasets) project (CC0-1.0), published on Kaggle as *player-scores*. Season covered: 2025/26, with valuations from late May to early June 2026.

---

**Marc Mansour**, MSc in Business Analytics & Data Science, IE Business School.
[LinkedIn](https://www.linkedin.com/in/marc-mansour02/)
