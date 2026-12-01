# IBM Applied Data Science Capstone: SpaceX Falcon 9 Landing Prediction

## Project Overview
This repository contains the complete data science workflow for predicting whether the SpaceX Falcon 9 first stage will land successfully. Accurate landing prediction enables launch cost estimation ($62M reusable vs. $165M+ expendable).

## Repository Contents
1. `jupyter-labs-spacex-data-collection-api.ipynb` — SpaceX REST API data collection and JSON normalization.
2. `jupyter-labs-webscraping.ipynb` — Wikipedia Falcon 9 launch table scraping with BeautifulSoup.
3. `labs-jupyter-spacex-Data wrangling.ipynb` — Data cleaning, missing value handling, and binary class labeling.
4. `jupyter-labs-eda-sql-coursera_sqllite.ipynb` — Exploratory Data Analysis using SQLite queries.
5. `jupyter-labs-eda-dataviz-v2.ipynb` — Visual EDA with Seaborn/Matplotlib and One-Hot Encoding (80 features).
6. `lab-jupyter-launch-site-location-v2.ipynb` — Interactive geospatial proximity analysis using Folium.
7. `spacex_dash_app.py` — Interactive Plotly Dash web application for launch site and payload exploration.
8. `SpaceX-Machine-Learning-Prediction-Part-5-v1.ipynb` — Classification modeling (Logistic Regression, SVM, Decision Tree, KNN) with GridSearchCV.

## Key Results
- **Overall Landing Success Rate:** 66.7% (60/90 Falcon 9 launches)
- **Best Validation Accuracy:** Decision Tree (88.89%)
- **Test Set Accuracy:** 83.33% across Logistic Regression, SVM, Decision Tree, and KNN
