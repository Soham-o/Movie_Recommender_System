# Movie Recommender

Pick a film and get five similar ones, based on plot, genre, keywords, cast and director. Built with scikit-learn and Streamlit on the TMDB 5000 dataset.

## How it works

1. Merge the TMDB movies and credits files (4,809 rows; 4,806 after dropping those with no overview).
2. Build one text field per film from the overview, genres, keywords, top three cast members and director.
3. Lowercase and stem it, then turn it into word counts with `CountVectorizer` (5,000 features).
4. Compare every pair of films with cosine similarity and return the five closest.

```mermaid
flowchart LR
    A[TMDB CSVs] --> B[Clean and build tags] --> C[CountVectorizer]
    C --> D[Cosine similarity] --> E[(.pkl files)]
    E --> F[Streamlit app]
    G[TMDB API] -->|posters| F
```

Example from the notebook: *Batman Begins* returns *The Dark Knight*, *Batman* (two films share that title), *The Dark Knight Rises* and *10th & Wolf*.

## Run it

```bash
git clone https://github.com/Soham-o/Movie_Recommender_System.git
cd Movie_Recommender_System
pip install -r requirements.txt
```

1. Download `tmdb_5000_movies.csv` and `tmdb_5000_credits.csv` from the [TMDB 5000 dataset](https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata) into this folder.
2. Run every cell in `movies_recommendation_system.ipynb`. This creates `movies.pkl` and `similarity.pkl`, which are too large to keep in the repository.
3. Optional: set a [TMDB API key](https://developer.themoviedb.org/docs/getting-started) to show posters. Without one, the app shows titles only.

   ```bash
   export TMDB_API_KEY=your_key      # PowerShell: $env:TMDB_API_KEY="your_key"
   ```

4. Start the app:

   ```bash
   streamlit run movies_rs.py
   ```

## Limitations

- It only compares film descriptions. It doesn't learn from ratings or viewing history.
- Films that share a title are treated as one when you select them.
- There is no quantitative evaluation of the recommendations yet.

This product uses the TMDB API but is not endorsed or certified by TMDB.
