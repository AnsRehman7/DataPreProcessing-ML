# Data preprocessing and exploratory analysis

This folder is a set of Jupyter notebook exercises for getting familiar with tabular data. It works through two datasets, starting with a look at the data and then cleaning, encoding, or scaling selected columns. The notebooks are exploratory examples; they do not train or evaluate a predictive model.

## What's here

- `main.ipynb` explores the medical insurance dataset in `insurance.csv`. It checks the data, removes duplicate rows, encodes categorical fields, creates BMI groups, scales a few numeric features, and looks at feature relationships with insurance charges.
- `heart.ipynb` explores the heart disease dataset in `heart.csv`. It checks distributions and missing values, replaces zero values in `Cholesterol` and `RestingBP` with the mean of their nonzero values, compares features across the heart disease label, and prepares encoded and scaled data.
- `insurance.csv` and `heart.csv` are the datasets used by the notebooks.

The notebook transformations happen in memory. Running them does not create a separate cleaned dataset file.

## Getting started

Use Python 3 with Jupyter Notebook or JupyterLab. From this folder, install the main libraries with:

```bash
python -m pip install jupyter numpy pandas matplotlib seaborn scikit-learn scipy
```

Then start Jupyter:

```bash
jupyter notebook
```

Open either notebook and run its cells from top to bottom. Keep the CSV files in this folder so the notebook paths (`heart.csv` and `insurance.csv`) resolve correctly.

The heart notebook also has an optional profile report using `sheryanalysis`. If you want to run that section, install it with `python -m pip install sheryanalysis`. In Jupyter, use `%pip install sheryanalysis` in a cell; the notebook's plain `pip install sheryanalysis` line is not valid Python syntax on its own. The rest of the analysis does not depend on that report.

## A note on the data

The notebooks make a few choices for learning and exploration, such as filling zero readings with a mean and scaling columns before further analysis. Review those choices before using the resulting data for any other purpose. The code here is intended to be read and experimented with, and the output can depend on the order in which cells are run.
