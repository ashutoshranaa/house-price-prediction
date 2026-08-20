# House Price Prediction

End-to-end machine learning workflow for predicting California housing values. The notebook covers data loading, exploratory data analysis, missing-value handling, numerical/categorical preprocessing, feature engineering, model training, cross-validation, and hyperparameter tuning.

## Dataset
The project uses the California housing dataset stored in `housing.csv` (20,640 rows, 10 columns in the provided dataset).

## Tech Stack
Python • Pandas • NumPy • Matplotlib • Seaborn • Scikit-learn

## Setup
```bash
python -m venv .venv
# Windows
.venv\\Scripts\\activate
# macOS/Linux
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook "House Price Prediction.ipynb"
```

## Project Structure
```text
house-price-prediction/
├── House Price Prediction.ipynb
├── housing.csv
├── requirements.txt
├── .gitignore
└── README.md
```

## Notes
- The notebook is the primary implementation.
- No local Python virtual environment or installed packages are included in the repository.
- Results can vary slightly across library versions.
