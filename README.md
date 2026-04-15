#  Smartphone Ranking System using Fuzzy AHP + ML + Sentiment Analysis

## 🔍 Overview

This project presents a **Multi-Criteria Smartphone Ranking** that combines Machine Learning and Multi-Criteria Decision-Making techniques. It integrates **Autoencoder (MFAE), XGBoost, Fuzzy AHP, and Sentiment Analysis** to generate accurate and user-centric rankings.

---

##  Key Features

* 🔹 **Autoencoder (MFAE)** for feature reconstruction from partial inputs
* 🔹 **XGBoost Refinement** to improve prediction accuracy
* 🔹 **Fuzzy AHP** for calculating criteria importance weights
* 🔹 **Sentiment Analysis Integration** for user opinion scoring
* 🔹 **Custom User Input Ranking System** (10-feature input supported)
* 🔹 **Graph-based comparisons** and ranking analysis

---

##  Methodology

1. Data preprocessing and normalization
2. Feature reconstruction using Masked Autoencoder (MFAE)
3. Feature refinement using XGBoost
4. Criteria weighting using Fuzzy AHP
5. Sentiment score normalization and integration
6. Final ranking using hybrid scoring formula:

Final Score = (1 - k) × (ML Score + Fuzzy Score) + k × Sentiment Score

---

## 🛠️ Tech Stack

* Python
* Pandas, NumPy
* Scikit-learn
* XGBoost
* PyTorch
* Matplotlib

---

## 📊 Outputs

* 📈 Final smartphone ranking
* 📉 Comparison graphs (ML vs Fuzzy vs Final)
* 📂 Excel reports:

  * AE_Reconstructed_and_Refined.xlsx
  * Final_Ranking_FuzzyAHP+ML.xlsx
  * Ranking_With_Sentiment_50_50.xlsx
  * User_Custom_Ranking.xlsx

---

## ▶️ How to Run

### 1. Clone the repository

```bash
git clone https://github.com/priyankakush8890/smartphone_ranking_system.git
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the project

```bash
jupyter notebook
