# 🎮 Video Game Sales Analysis & Prediction

![Python](https://shields.io)
![Scikit-Learn](https://shields.io)
![Pandas](https://shields.io)
![License](https://shields.io)

## 📌 Project Overview
This project explores historical video game sales data to uncover industry trends and builds machine learning models to predict **Global Sales** (in millions) based on platform, genre, publisher, release year, and review scores.

---

## 📊 Dataset
Sourced from [Kaggle (Video Game Sales with Ratings)](https://kaggle.com).
* **Features:** `Platform`, `Year_of_Release`, `Genre`, `Publisher`, `Critic_Score`, `User_Score`, and regional sales (`NA`, `EU`, `JP`, `Other`).
* **Target:** `Global_Sales` (in millions of units).

---

## 🗂️ Repository Structure
```text
├── data/               # Raw and processed datasets
├── notebooks/          # EDA and modeling Jupyter notebooks
├── src/                # Preprocessing and training scripts
├── models/             # Saved model artifacts
├── requirements.txt    # Dependencies
└── README.md           # Documentation
```

---

## 🔍 Exploratory Data Analysis (EDA) Highlights
* **Market Leaders:** Identified top-performing consoles, genres, and publishers.
* **Regional Trends:** Compared game preferences across North America, Europe, and Japan.
* **Ratings Impact:** Analyzed how critic and user scores correlate with total sales.

---

## 🤖 Machine Learning Workflow
Handled missing values, encoded categorical features, and trained regression models evaluated via **R²**, **MAE**, and **RMSE**.

### Model Performance Summary

| Model | R² Score | MAE | RMSE |
| :--- | :---: | :---: | :---: |
| Linear Regression | *0.XX* | *0.XX* | *0.XX* |
| Random Forest | *0.XX* | *0.XX* | *0.XX* |
| **XGBoost (Best)** | ***0.XX*** | ***0.XX*** | ***0.XX*** |

---

## 🚀 Getting Started

### Prerequisites
* Python 3.8+

### Installation
```bash
git clone https://github.com
cd video-game-sales-prediction
pip install -r requirements.txt
```

### Usage
```bash
jupyter notebook notebooks/   # Explore analysis & modeling
python src/train.py           # Train the model
```

---

## 🔮 Future Improvements
* Deploy an interactive prediction web app using **Streamlit**.
* Tune hyperparameters with **Optuna** for better accuracy.

---

## 📄 License
Distributed under the MIT License. See `LICENSE` for details.
