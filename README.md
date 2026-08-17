# 🎬 Movie Recommender System

A content-based Movie Recommendation System built with **Python**, **Scikit-Learn**, **Pandas**, and **Streamlit**. The application utilizes text vectorization and Cosine Similarity to analyze movie overviews and genres, suggesting the top 5 most similar movies alongside high-quality movie posters fetched live via **The Movie Database (TMDB) API**.

---

## 📌 Overview

With thousands of movies available across streaming platforms, finding what to watch next can be overwhelming. This project implements a **Content-Based Recommendation Engine** that calculates similarity scores between movies based on textual metadata (plot overviews, genres, and key tags).

Users can select any movie from a database of **8,900+ titles**, and the app instantly presents 5 tailored recommendations in an intuitive, responsive Streamlit dashboard featuring an interactive movie poster carousel.

---

## ✨ Features

- **Content-Based Filtering**: Analyzes plot overviews and genres using Natural Language Processing (NLP) techniques.
- **Cosine Similarity Engine**: Precomputed vector distance matrix for instant recommendation queries without runtime latency.
- **Live Poster Fetching**: Integrates TMDB REST API to render high-resolution movie poster artwork.
- **Interactive UI**: Clean Streamlit dashboard featuring a custom React/TypeScript image carousel component.
- **Extensible Pipeline**: Jupyter Notebook included for re-training or updating recommendations with new dataset releases.

---

## 🛠️ Tech Stack & Dependencies

- **Language**: Python 3.8+
- **Machine Learning & NLP**: `scikit-learn` (`CountVectorizer`, `cosine_similarity`), `pandas`, `numpy`
- **Frontend / UI**: `streamlit`, custom React component (`Streamlit-Image-Carousel`)
- **API & Networking**: `requests` (TMDB API integration)
- **Serialization**: `pickle`

---

## 📁 Directory Structure

```text
MovieRecommenderSystem/
│
├── README.md               # Project documentation
├── app.py                  # Streamlit web application
├── Main.ipynb              # Jupyter Notebook (Data cleaning, vectorization & model building)
├── dataset.csv             # Raw movie dataset (8,938 movies with metadata)
├── movies_list.pkl         # Serialized DataFrame containing movie IDs, titles, and tags
├── similarity.pkl          # Serialized (8938 x 8938) Cosine Similarity matrix
│
└── frontend/               # Custom Streamlit React/TypeScript carousel component
    ├── src/                # React component source files
    ├── public/             # Build output consumed by Streamlit
    ├── package.json        # Frontend dependencies
    └── rollup.config.js    # Component bundler configuration
```

---

## ⚙️ Installation & Setup

### 1. Prerequisites
Ensure you have **Python 3.8+** installed on your system.

### 2. Clone or Navigate to the Workspace
```bash
git clone https://github.com/your-username/MovieRecommenderSystem.git
cd MovieRecommenderSystem
```

### 3. Install Python Dependencies
Install the required packages using `pip`:

```bash
pip install streamlit pandas scikit-learn requests
```

---

## 🚀 How to Run the Project

### Launch the Streamlit Web App
Run the following command in your terminal inside the project directory:

```bash
streamlit run app.py
```

The app will launch automatically in your default web browser at `http://localhost:8501`.

---

## 🧠 How It Works (Behind the Scenes)

```
[ dataset.csv ] ──> [ Data Cleaning ] ──> [ Feature Engineering (Tags) ]
                                                       │
                                                       ▼
[ Similarity Matrix ] <── [ Cosine Similarity ] <── [ CountVectorizer ]
         │
         ▼
[ app.py ] ──> [ TMDB API ] ──> [ Streamlit Web UI ]
```

1. **Data Preprocessing (`Main.ipynb`)**:
   - Reads `dataset.csv` (containing columns: `id`, `title`, `genre`, `overview`, `popularity`, `release_date`, `vote_average`, `vote_count`).
   - Combines textual columns (`overview` and `genre`) into a unified `tags` attribute.

2. **Text Vectorization**:
   - Converts the text in `tags` into 10,000-dimensional bag-of-words vectors using Scikit-Learn's `CountVectorizer(max_features=10000, stop_words='english')`.

3. **Similarity Computation**:
   - Computes pairwise **Cosine Similarity** between movie vector representations:
     $$\text{Cosine Similarity}(A, B) = \frac{A \cdot B}{\|A\| \|B\|}$$
   - Saves the processed dataset (`movies_list.pkl`) and similarity matrix (`similarity.pkl`) for rapid retrieval in the web application.

4. **Recommendation Generation (`app.py`)**:
   - Looks up the index of the selected movie.
   - Ranks all movies by cosine similarity distance.
   - Fetches the top 5 closest matches and retrieves their posters live via TMDB API.

---

## 🔑 TMDB API Key

The application retrieves poster images dynamically via TMDB REST API calls:
```python
https://api.themoviedb.org/3/movie/{movie_id}?api_key=YOUR_API_KEY
```

> **Note**: An API key is included for testing purposes. If you plan to deploy this app publicly, register for your own free API key at [The Movie Database (TMDB)](https://www.themoviedb.org/settings/api) and set it securely as an environment variable or via `st.secrets`.

---

## 🔮 Future Improvements

- [ ] **Hybrid Recommendation System**: Combine content-based filtering with collaborative filtering (user ratings).
- [ ] **Advanced NLP**: Utilize Transformer embeddings (BERT / Sentence-Transformers) for richer semantic understanding.
- [ ] **Search & Filter**: Add filters by genre, release year, or min TMDB rating.
- [ ] **Cloud Deployment**: Host app on Streamlit Community Cloud or HuggingFace Spaces.

---

## 📄 License & Acknowledgments

- **Dataset**: Sourced from TMDB / Kaggle.
- **Posters & Metadata**: Powered by [The Movie Database (TMDB) API](https://www.themoviedb.org/).
