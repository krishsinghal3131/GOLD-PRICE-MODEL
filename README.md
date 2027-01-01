# Gold Price Model

A Streamlit educational prototype that trains a Random Forest regressor on historical gold-price features and displays an R-squared score.

## Implemented workflow
- Loads `gld_price_data.csv`.
- Uses the non-date columns as model features and `GLD` as the target.
- Splits the data into training and test subsets.
- Fits a `RandomForestRegressor`.
- Displays the R-squared score and input dataset in a Streamlit interface.

## Setup

Python 3.10+ is recommended.

```bash
git clone https://github.com/krishsinghal3131/GOLD-PRICE-MODEL.git
cd GOLD-PRICE-MODEL
python -m venv .venv
python -m pip install -r requirements.txt
```

Place the permitted dataset `gld_price_data.csv` and image asset `img.jpeg` in the project root, then run:

```bash
streamlit run app.py
```

## Validation
GitHub Actions checks Python syntax only. The dataset and image are not included, so training and the displayed score cannot be reproduced from this repository alone.

## Limitations
This is an educational historical-data modelling exercise, not a real-time price forecast or investment recommendation. The source currently uses a single train/test split and does not document a time-aware validation strategy, hyperparameter search or leakage analysis. No predictive performance claim is made.

## License
No license file is currently present.
