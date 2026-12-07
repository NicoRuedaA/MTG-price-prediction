![Project Logo](images/title.png)

# 🧙‍♂️ Magic: The Gathering - Price Prediction & Market Analysis

🌍 _Read this in other languages: [English](README.md) | [Español](README.es.md)_

[![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)](https://www.python.org/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-orange.svg)](https://scikit-learn.org/)
[![Status](https://img.shields.io/badge/Status-Completed-success.svg)](https://github.com/NicoRuedaA/MTG-price-prediction)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## 📌 Overview

This project applies Machine Learning and Exploratory Data Analysis (EDA) to test whether **Magic: The Gathering** card prices can be predicted from their gameplay statistics. Using the official Scryfall Bulk Data API, the notebook extracts, cleans, and analyzes **112,632 cards** (filtered down to **19,952 creatures**) to measure how stats like Mana Cost, Power, Toughness, Rarity, and text length relate to market value.

## 🎯 Project Goals

1. **Price Prediction:** Train a Random Forest model (`RandomForestRegressor`) to estimate card prices from gameplay features.
2. **Outlier Handling:** Show how the collector's market (cards > $30) distorts regression models and evaluate domain clipping.
3. **Dimensionality Reduction:** Use **PCA** and **t-SNE** to visualize the market in 2D and 3D, revealing card niches and clusters.

## 📊 Key Results

Separating collector outliers from standard playable cards significantly reduces prediction error, while also exposing the natural ceiling of stats-only pricing:

- **Base Model (Whole Market):** Fails to generalize due to extreme collector outliers (**MAE: $3.65**).
- **Clipped Model (Cards ≤ $30):** Cuts Mean Absolute Error to **$1.11** (**R²: 0.22**). Stats do carry signal in the standard player market, though most price variance still comes from scarcity, art, print runs, and competitive hype rather than raw card stats.

![Model Comparison](images/comparativa_filtrado.png)

## 🧠 Architecture and Data Flow

1. **Extraction:** Direct connection to Scryfall's Bulk Data API (no heavy dataset files committed to the repo).
2. **Feature Engineering:** Color array encoding, `oracle_text` length extraction, and numerical rarity mapping.
3. **Modeling:** `RandomForestRegressor` with `SimpleImputer` and `StandardScaler`.
4. **Interpretability:** Principal Component Analysis (PCA loadings heatmap) and non-linear clustering with t-SNE.

![PCA / t-SNE Visualization](images/t-sne.png)

## 📁 Repository Structure

```text
MTG-price-prediction/
├── images/                                         # Charts generated during EDA and model evaluation
├── notebook/
│   └── Scikit_learn_Magic_The_Gathering.ipynb      # Main notebook with code, analysis, and plots
├── .gitignore                                      # Files ignored by Git
├── LICENSE                                         # MIT License
├── requirements.txt                                # Python dependencies
├── README.md                                       # Project documentation (English)
└── README.es.md                                    # Project documentation (Spanish)
```

## 🚀 How to Run

1. Clone the repository:

   ```bash
   git clone https://github.com/NicoRuedaA/MTG-price-prediction.git
   cd MTG-price-prediction
   ```

2. Install the required dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Open the Jupyter Notebook:

   ```bash
   jupyter notebook notebook/Scikit_learn_Magic_The_Gathering.ipynb
   ```

> **Note:** On the first run, the notebook connects directly to the Scryfall API to fetch up-to-date market data.

## 🛠️ Technologies Used

- **Data Manipulation:** `pandas`, `numpy`, `requests`
- **Machine Learning:** `scikit-learn` (`RandomForestRegressor`, `PCA`, `TSNE`, `SimpleImputer`, `StandardScaler`)
- **Visualization:** `matplotlib`, `seaborn`, `plotly` (interactive 3D charts)

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

**Developed by Nicolás Rueda** — [Portfolio](https://nicorueda.dev/#herramientas)
