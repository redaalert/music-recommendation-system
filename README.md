# Spotify Music Recommendation System

A content-based music recommendation system that identifies similar songs using audio features from Spotify tracks.

## Overview

This project explores content-based recommendation techniques by comparing songs based on their musical characteristics. Rather than relying on user listening history or collaborative filtering, it uses numerical audio features to identify tracks with similar profiles.

The recommendation system currently implements two similarity metrics:
- **Euclidean distance** — measures the distance between songs in the feature space.
- **Cosine similarity** — compares the orientation of song feature vectors.

## Dataset

The project uses a Spotify tracks dataset containing approximately 170,000 songs released between 1921 and 2020.

Features include:
- **Musical characteristics:** danceability, energy, valence, acousticness, instrumentalness, liveness and speechiness.
- **Audio properties:** loudness, tempo, key and mode.
- **Additional metadata:** track name, artist, release year and popularity.

Data preprocessing includes duplicate removal and feature standardisation using Z-scores.

## Methodology

1. **Data cleaning:** Remove duplicate tracks based on track name and artist.
2. **Feature selection:** Select numerical audio features to represent each song.
3. **Standardisation:** Apply Z-score normalisation to ensure features are on comparable scales.
4. **Similarity computation:** Calculate pairwise similarity between a selected track and the dataset.
5. **Recommendation:** Return the top N most similar tracks.

## Technologies

- Python
- Pandas & NumPy
- Scikit-learn
- Matplotlib / Seaborn
- Jupyter Notebook

## Usage

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/spotify-recommendation-system.git
cd spotify-recommendation-system
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Open the notebook:

```bash
jupyter notebook
```

Run the notebook to explore the dataset and generate recommendations.

## Future Improvements

- Investigate the impact of feature selection and feature weighting on recommendation quality.
- Compare Euclidean distance and cosine similarity systematically.
- Explore alternative similarity metrics.
- Build a simple interface to generate recommendations interactively.

---

*This project is an ongoing exploration of content-based music recommendation methods.*
