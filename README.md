# Predicting the nightly price of Paris Airbnb listings

Henri Bellamy & Timotée Richard, Machine Learning, Université Évry Paris-Saclay, 2026

## Question

Can we predict the nightly price of a Paris Airbnb listing at the moment it goes online,
using only information available at that time (location, size, amenities, host profile)?

## Data

- **Source:** [Inside Airbnb](https://insideairbnb.com/get-the-data/), Paris, snapshot of 16 September 2026
- **Files:**
  - `listings.csv.gz`: https://data.insideairbnb.com/france/ile-de-france/paris/2026-09-16/data/listings.csv.gz
  - `neighbourhoods.geojson`: https://data.insideairbnb.com/france/ile-de-france/paris/2026-09-16/visualisations/neighbourhoods.geojson
- **MD5 (`listings.csv.gz`):** `141d5a6ee3fdd003a305ac10e16f72e6`
- **Licence:** data © Inside Airbnb, used under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

The data are not included in this repository. Run `python data.py` to download both files
into `data/` and check the MD5. You can also download them manually from the URLs above
and place them in `data/`.

Personal data (host names, descriptions, photos) are dropped when the data are loaded;
all results are aggregated.

## Repository structure

    .
    ├── README.md
    ├── requirements.txt
    ├── .gitignore
    ├── data.py               # downloads the data into data/ and checks the MD5
    ├── airbnb.ipynb          # preparation, exploration, modelling
    ├── report.pdf            # project report
    └── data/                 # not versioned, created by data.py

## How to run

Requires Python 3.11 or later.

    git clone https://github.com/henribellamy/airbnb-paris-price-prediction.git
    cd airbnb-paris-price-prediction
    pip install -r requirements.txt
    python data.py

Then run `airbnb.ipynb` from top to bottom. Random seeds are fixed, so results are reproducible.

## Results

Evaluation on the test set (20% of hosts, never used during model selection):

| Model | RMSE (log) | MAE (€) | R² |
|---|---:|---:|---:|
| Global median | 0.649 | 163 | -0.02 |
| Median by arrondissement | 0.606 | 153 | 0.11 |
| **XGBoost** | **0.391** | **102** | **0.63** |

XGBoost was selected by 5-fold cross-validation grouped by host, among Ridge regression,
k-nearest neighbours, random forest and XGBoost (see notebook and report).

XGBoost reduces the error of the best baseline by about a third (RMSE 0.391 vs 0.606 on the
log price, MAE 102 € vs 153 €) and explains 63% of the variance of the log price.
Capacity, number of bedrooms and location drive most of the prediction. The model is less
accurate on high-end listings, whose standing is described in the text rather than in the
structured columns.
