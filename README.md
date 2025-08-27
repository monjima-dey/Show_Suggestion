# 🎬 Netflix-Style Recommendation System

A machine learning project that builds a **content-based recommendation system** to suggest movies and TV shows based on a user's watch history. The model uses the official Netflix titles dataset and provides an interactive interface using Streamlit.

## 📌 Features

- 🔍 Recommends similar shows/movies based on content
- 🧠 Uses TF-IDF vectorization and genre-based features
- 📊 Includes data visualizations for content distribution
- ⚡ Interactive Streamlit web app for demo
- 🗃 Cleaned and preprocessed real-world Netflix dataset

---

## 📁 Dataset

**Source:** [Netflix Movies and TV Shows Dataset on Kaggle](https://www.kaggle.com/datasets/shivamb/netflix-shows)

- `title` — Name of the show/movie
- `description` — Summary used for NLP-based similarity
- `listed_in` — Genre(s), used for genre-based similarity
- `cast`, `director`, `type`, `release_year`, etc.

---

## 🧪 Tech Stack

- **Python** 🐍
- **Pandas**, **NumPy** – Data analysis
- **Scikit-learn** – TF-IDF, Cosine Similarity
- **Seaborn**, **Matplotlib** – Visualizations
- **Streamlit** – Web interface

---

## 🚀 Getting Started

### 1. Clone the Repository
```bash
git clone https://github.com/your-username/netflix-recommender.git
cd netflix-recommender
