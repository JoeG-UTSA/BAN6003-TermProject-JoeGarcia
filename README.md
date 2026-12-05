# BAN 6003 Final Project: Movies, Keywords and Low Audience Ratings

Joe Garcia | BAN 6003: Data Management and Analytics Integration | Fall 2026

## Project summary
I studied whether the keywords attached to a movie, and 14 broader themes made by grouping those keywords, are associated with a low average audience rating (below 3.0) among 2,219 movies with at least 10 ratings. Individual keywords did no better than flagging movies at random, while the themes did somewhat better, mostly because of science fiction and technology content, but both results are weak and show association, not cause.

## How to run
1. Install the packages: `python -m pip install -r requirements.txt`
2. Open `notebooks/movies_project_starter.ipynb` in VS Code or Jupyter.
3. Choose Restart & Run All. The notebook runs top to bottom.
4. Database steps: the notebook uses a Neon Postgres database through a `.env` file (`PROJECT_DATABASE_URL`), which is not committed. Without `.env`, it loads the saved query results from `outputs/sql_results/`, so it runs without a database connection.

## Repository contents
- `notebooks/movies_project_starter.ipynb`: the final report notebook (12 sections, run with saved outputs)
- `data/`: the course's curated CSV files (movies, ratings, keywords, credits, links) and the data README
- `outputs/movies_final_abt.csv`: the final analytic base table, one row per movie (9,082 rows, 317 columns). The `in_analysis_set` column marks the 2,219 movies the models use
- `outputs/movies_data_dictionary.csv`: the data dictionary, one row per ABT column
- `outputs/movies_validation_checklist.csv`: checks on the movie-level ABT
- `outputs/movies_recoding_decision_log.csv`: how keywords were grouped into themes, and what was left out
- `outputs/movies_keyword_rates.csv` and `outputs/movies_theme_rates.csv`: low-rated rates by keyword and by theme
- `outputs/movies_model_metrics.csv` and `outputs/movies_theme_model_comparison.csv`: model results
- `outputs/preliminary_abt.csv`: the 33-column ABT before trimming (it still includes director and cast names)
- `outputs/sql_results/`: saved results of the SQL queries run in Neon
- `requirements.txt`: Python packages
- `reports/`: reserved for optional exports (empty)

## Notes
- These results show association only, not cause, and they are a weak signal. They rest on only 71 low-rated test movies, so I would use them to prompt a closer look at a project, not to screen or reject projects.
- The `.env` file is ignored by git and is not in this repository.