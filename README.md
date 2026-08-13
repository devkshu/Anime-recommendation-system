# Anime Recommendation System

A content-based anime recommender built with Python and Streamlit. Pick an anime you like, and the app suggests similar titles based on shared attributes (genre, synopsis, etc.), using cosine similarity over a precomputed feature matrix.

![App preview](jod%20op.png)

---

## How it works

- Anime metadata is preprocessed and stored in `anime.pkl` and `anime_dict.pkl` (pickled pandas objects, so the app loads instantly without recomputing features on every run)
- Similarity between titles is calculated using **cosine similarity** (`scikit-learn`) over vectorized anime features
- The Streamlit frontend (`app.py`) lets you select a title from a dropdown and instantly returns the top similar recommendations

---

## Tech stack

- **Python**
- **Streamlit** — web app / UI
- **pandas** — data handling
- **scikit-learn** — similarity computation
- **Pillow** — image handling

---

## Run it locally

1. Clone the repo
```bash
   git clone https://github.com/devkshu/anime-recommendation-system.git
   cd anime-recommendation-system
```

2. Install dependencies
```bash
   pip install -r requirements.txt
```

3. Run the app
```bash
   streamlit run app.py
```

4. Open the local URL Streamlit gives you (usually `http://localhost:8501`)

---

## Files

| File | Purpose |
|---|---|
| `app.py` | Streamlit app — UI and recommendation logic |
| `anime.pkl` | Preprocessed anime dataset |
| `anime_dict.pkl` | Anime title-to-index mapping used for lookups |
| `requirements.txt` | Python dependencies |
