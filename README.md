# 🎵 Spotify Recommendation System using TF-IDF and Cosine Similarity

This project builds a content-based Spotify recommendation system using Natural Language Processing (NLP) techniques. The recommendation engine suggests similar songs based on track metadata such as artist names, genres, albums, popularity, and textual features.

## 📌 Project Overview

Music recommendation systems help users discover songs that match their listening preferences. In this project, a recommendation engine was developed using:

- TF-IDF Vectorization
- Cosine Similarity
- Content-Based Filtering

The system analyzes song metadata and computes similarity scores to recommend related tracks.

---

# 📊 Dataset Information

The dataset contains Spotify song information including:

- Track Name
- Artist
- Album
- Genre
- Popularity
- Release Date
- Duration
- Audio-related metadata

The dataset was cleaned and processed before training the recommendation model.

---

# 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- TF-IDF Vectorizer
- Cosine Similarity
- NLP
- Matplotlib
- Seaborn

---

# 🔍 Methodology

## 1. Data Cleaning

The dataset was preprocessed by:

- Removing duplicates
- Handling missing values
- Cleaning text columns
- Standardizing textual information

---

## 2. Feature Engineering

Important textual features were combined into a single text column, including:

- Song title
- Artist
- Album
- Genre

This combined feature improves recommendation quality.

---

## 3. TF-IDF Vectorization

TF-IDF was applied to transform song metadata into numerical vectors.

This approach measures the importance of words and metadata across songs.

---

## 4. Cosine Similarity

Cosine similarity was used to calculate similarity scores between songs.

The recommendation system returns songs with the highest similarity scores.

---

# ✅ Example Recommendation

If the user searches for:

```python
recommend_songs("Blinding Lights")
