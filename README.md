# Zomato Restaurant Recommendation System

## Project overview
This project analyzes Zomato restaurant and review data and builds a restaurant recommendation workflow using restaurant attributes, cuisine information, location, cost and ratings. The notebook also includes rating prediction, exploratory data analysis, sentiment analysis and clustering.

## Project objectives
- Prepare and combine restaurant metadata and customer review data.
- Explore restaurant ratings, cuisines, cost and locations.
- Train and compare machine-learning models for restaurant rating prediction.
- Recommend restaurants using content similarity and user preference filters.
- Analyze review sentiment and explore restaurant clusters.

## Repository structure
```text
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   └── Zomato_Restaurant_Recommendation.ipynb
├── data/
│   └── (add the two input CSV datasets here)
├── models/
│   └── (generated trained model goes here)
├── results/
│   └── (generated CSV evaluation and processed data files go here)
└── visualizations/
    └── (exported charts go here)
```

## Dataset files required
The notebook expects two CSV files:
1. A restaurant reviews CSV whose filename contains `reviews`.
2. A restaurant metadata CSV whose filename contains `metadata`.

Place both files in the notebook's working directory (or upload them when prompted by the notebook). The actual dataset files were not included with the supplied notebook, so they are not bundled in this repository. Add them only if their licence permits redistribution. Otherwise, document the original source and provide download instructions.

## Setup
Python 3.9 or later is recommended.

```bash
python -m venv .venv
```
Activate the environment, then install dependencies:

```bash
pip install -r requirements.txt
```

Open and run `notebooks/Zomato_Restaurant_Recommendation.ipynb` in Jupyter Notebook or Google Colab. Run the cells in order and provide the two required CSV files when prompted. The notebook currently includes Google Colab upload support; for local Jupyter use, place the CSV files in the notebook's working directory.

## Outputs
The notebook creates a `zomato_submission_artifacts/` directory containing:
- `zomato_rating_prediction_model.joblib` — trained rating prediction model.
- `processed_restaurant_data.csv` — processed restaurant-level data.
- `model_comparison.csv` — model comparison results.
- `clustered_restaurant_sentiment_data.csv` — restaurant data exported after sentiment and clustering analysis.

Copy these generated files into `models/` and `results/` if you want to keep the repository organized. Add exported charts to `visualizations/`.

## Main technologies
Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn, SciPy, Joblib, NLTK and ipywidgets.

## Important note
Model scores, charts and generated output files are not pre-populated here because the source CSV datasets were not supplied with the notebook. Run the notebook with the correct datasets to generate genuine results; do not upload fabricated metrics or outputs.
