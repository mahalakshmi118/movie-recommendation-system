# Movie Recommendation System (Netflix Dataset)

## 📌 Overview
This project builds a movie recommendation system using collaborative filtering on Netflix data. It recommends movies to users based on their past ratings and preferences.

## 📊 Objectives
- Analyze user ratings and movie popularity
- Identify most popular and liked genres
- Build a recommendation system using SVD
- Recommend top movies for users
- Suggest best movie for each genre per user

## 🛠 Tools Used
- Python
- Pandas & NumPy
- Seaborn & Matplotlib
- Scikit-Surprise (SVD)

## ⚙️ Methodology
- Cleaned and processed large Netflix dataset
- Filtered inactive users and low-rated movies
- Built user-item matrix
- Applied Singular Value Decomposition (SVD)
- Predicted ratings for unseen movies

## 📈 Key Insights
- Some genres consistently receive higher ratings
- Active users provide better recommendation accuracy
- Collaborative filtering improves personalization

## 🎯 Recommendation System
- Predicts ratings using SVD model
- Recommends top movies for a given user
- Provides genre-wise best movie suggestions

## 📏 Model Evaluation
- Evaluated using RMSE and MAE

## 📂 Files
- `recommendation_system.ipynb` → main notebook
- `netflix_data.csv` → ratings dataset
- `movies.csv` → movie metadata

## 🚀 How to Run
1. Install dependencies:
pip install -r requirements.txt

2. Run the notebook