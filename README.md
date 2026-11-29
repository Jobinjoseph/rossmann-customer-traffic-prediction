# Rossmann Customer Traffic Prediction

This project explores how to predict the number of customers visiting a Rossmann store on a given day. The analysis focuses on recorded open days and uses historical data from the Rossmann Store Sales competition.

## Project structure

- [01 · Data preparation](notebooks/01_data_preparation.ipynb)
- [02 · Exploratory analysis](notebooks/02_exploratory_analysis.ipynb)
- [03 · Linear regression](notebooks/03_linear_regression.ipynb)
- [04 · Generalized additive model](notebooks/04_gam.ipynb)
- [05 · Poisson regression](notebooks/05_poisson_glm.ipynb)
- [06 · Neural network](notebooks/06_neural_network.ipynb)
- [07 · Support vector machine](notebooks/07_svm.ipynb)

## Data

1. Download `train.csv` and `store.csv` from the
   [Rossmann Store Sales competition on Kaggle](https://www.kaggle.com/competitions/rossmann-store-sales/data)
   using your own Kaggle account and following the competition terms. Place both files in `data/`.
2. Open [the data preparation notebook](notebooks/01_data_preparation.ipynb) and run all cells to create `data/data.csv`.

The prepared dataset contains 99,477 recorded open store-days from 132 stores between January 2013 and July 2015. Each row combines a daily record from `train.csv` with store information from `store.csv`.

Keep downloaded data and generated CSVs out of Git.
