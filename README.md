# Bolton Wanderers Championship Survival Predictor

An experimental Python and Power BI project estimating how Bolton Wanderers could perform in the 2026/27 Championship using historical outcomes of clubs promoted from League One.

## Project overview

Bolton entered the 2026/27 Championship after finishing 5th in League One with 75 points and winning promotion through the play-offs.

Because Bolton had not yet played a Championship match, the project does not use current Championship form. Instead, it asks:

> Based on how similar promoted clubs performed historically, what is a reasonable range of outcomes for Bolton?

The analysis uses 33 promoted clubs across 11 seasons, combining historical league results, baseline analysis, machine-learning experiments and 10,000 simulations.

## Headline prediction

- Central points prediction: **54.0**
- Middle 80% simulation range: **41.3–69.7 points**
- Survival probability: **68.2%**
- Relegation probability: **31.8%**
- Play-off-or-better probability: **6.1%**

These results are experimental and should not be treated as a guaranteed forecast or betting recommendation.

## Power BI dashboard

### Bolton prediction

![Bolton prediction dashboard](images/dashboard_page_1_prediction.png)

### Historical promoted clubs

![Historical promoted clubs dashboard](images/dashboard_page_2_history.png)

### Model explanation

![Model explanation dashboard](images/dashboard_page_3_model.png)

## Data source

Historical match results were collected from Football-Data.co.uk CSV files for League One and the Championship.

The project calculates league tables directly from match results and applies confirmed administrative points deductions where required.

## Methodology

The workflow was:

1. Download historical League One and Championship results.
2. Rebuild final league tables from match-level data.
3. Create team-season features, including:
   - points per game
   - goals scored per game
   - goals conceded per game
   - goal difference per game
   - win, draw and loss rates
   - promotion method
4. Identify the three promoted clubs from each League One season.
5. Match each promoted club to its following Championship outcome.
6. Compare a historical mean baseline with:
   - Linear Regression
   - Ridge Regression
   - Random Forest Regression
7. Validate the models by leaving out one promotion season at a time.
8. Use historical prediction errors to simulate 10,000 possible Bolton seasons.
9. Visualise the findings in Power BI.

## Model comparison

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Historical mean baseline | 8.7 | 12.1 | -0.06 |
| Ridge regression | 10.3 | 14.3 | -0.47 |
| Random forest | 10.8 | 13.5 | -0.30 |
| Linear regression | 10.8 | 15.4 | -0.70 |

The historical mean baseline produced the lowest cross-validated error.

This suggests that League One performance alone did not reliably predict Championship points within this small 33-team sample. The simpler baseline was therefore selected for the final forecast.

## Historical findings

Across the 33 promoted clubs:

- Average Championship points: **54.0**
- Historical survival rate: **72.7%**
- Average finishing position: **17.2**
- Automatic and play-off promoted teams had very similar survival rates

## Limitations

The dataset contains only 33 promoted clubs.

The model does not include:

- squad quality
- transfer activity
- injuries
- managerial changes
- wage budgets
- ownership or financial strength
- fixture difficulty

The project should therefore be treated as a transparent pre-season estimate rather than a precise forecast.

## Repository structure

```text
bolton-championship-survival-predictor/
├── notebooks/
│   └── bolton_survival_model.ipynb
├── outputs/
│   ├── bolton_prediction.csv
│   ├── bolton_simulations.csv
│   ├── historical_promoted_teams.csv
│   ├── historical_baseline.csv
│   ├── model_performance.csv
│   └── simulation_outcome_summary.csv
├── powerbi/
│   ├── bolton_championship_prediction.pbix
│   └── bolton_championship_prediction.pdf
├── images/
│   ├── dashboard_page_1_prediction.png
│   ├── dashboard_page_2_history.png
│   └── dashboard_page_3_model.png
└── README.md
```

## Tools used

- Python
- pandas
- NumPy
- scikit-learn
- matplotlib
- Google Colab
- Power BI Desktop
- GitHub
