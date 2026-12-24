# Movie Recommendation System

Content-based movie recommendation system built on the TMDB 5000 dataset. After the two source files are merged on movie ID and rows with null overviews are dropped, 4,800 movies remain. Choosing a title in the Streamlit app returns the top 4 similar titles, with posters loaded from TMDB when the search API returns one.

## Pipeline

Feature extraction uses the overview, genres, keywords, the first three cast names, and the first listed Director. Those fields are lowercased, Porter-stemmed, and combined into one tag string per movie. `CountVectorizer(max_features=5000, stop_words='english')` turns the tags into counts. A pairwise cosine similarity matrix (4800 x 4800) ranks the other movies. Posters come from the TMDB v3 Search API (`/3/search/movie`) using `TMDB_API_KEY`.

## Setup and run

1. Install dependencies:

```bash
pip install -r requirements.txt
```

2. Download `tmdb_5000_movies.csv` and `tmdb_5000_credits.csv` from the Kaggle TMDB 5000 Movie Dataset and place both files in the project root.

3. Copy `.env.example` to `.env` and set `TMDB_API_KEY` to your TMDB API key.

4. Start the app from the project root:

```bash
streamlit run app.py
```
