# Predicting Long-Term Player Retention on Steam

## Business Question
How many people will still be playing a video game on Steam three years after its release?

## Target Variable
Average concurrent players of a game three years after release

## Prediction Unit
One row in my ML feature table = one video game.

## Data Sources
| Source | What it provides | Access |
|---|---|---|  
| Steamworks (partner.steamgames.com/doc/home)| Official dev tools from Steam. API includes information like release date, Metacritic rating, and much more | Free API access, no API key required (for the data used in this project) |
| Steam Charts (steamcharts.com) | Third party source that provides an “ongoing analysis of Steam’s concurrent players”, including historical concurrent player data | Public HTML tables, can be scraped with a Python program (or there’s a dataset on Kaggle as a backup) |
| Steam Spy (steamspy.com) | Third party source with details about Steam games not available in official API, such as user tags and playtime | Free API access, no API key required |


## How to Run
1. Create and activate a virtual environment.
2. Install packages: `pip install -r requirements.txt`.
3. Build the database: create empty database and run sql/schema.sql in pgAdmin.
4. Create a .env file with your PGHOST, PGPORT, PGDATABASE, PGUSER, PGPASSWORD, and ANTHROPIC_API_KEY (see .env.example).
    - Optional: run `python db_check.py` to confirm the connection. 
5. Run `python run_pipeline.py` from the project folder.
    - Runs extract, transform, load, quality checks, the model, and the AI summaries, in that order.
    - Extract scripts take hours to run, and extraction is skipped by default. The data for the original project is stored in the folder data/raw. To pull fresh data, set `run_extract_steps = True` in `run_pipeline.py`. Note that the source data updates over time, so a fresh pull will give slightly different results than those in the reports.      
    - The AI summaries step makes one Claude API call per game in the test set (~180 games, a few cents).
6. After running the pipeline, use command `streamlit run dashboard/app.py` to load the dashboard.

## AI Usage
Claude (Anthropic) was used to explain how the Steam Store API, SteamSpy API, and SteamCharts pages are structured, to help write and debug the extract scripts (requests, JSON handling, BeautifulSoup parsing, and error handling), and to review the schema and field-source documentation. Additionally, Claude was used to generate the code in `transform.py` that builds the ML Features table from the dimension and fact tables. For the dashboard, Claude was used extensively as a tutor and coding assistant to learn Streamlit and to write and debug the dashboard and AI summary code.

## Folder Map
```
bmkt670-final-project/
├── README.md
├── requirements.txt
├── .gitignore
├── .env.example        # template for .env
├── .env                # not committed: create from .env.example
├── data/
│   ├── raw/            # raw data from the extract steps (committed)
│   └── clean/          # cleaned tables built by the pipeline (not committed)
├── docs/               # data flow, field sources, model report, dashboard notes, figures
├── etl/                # extract, transform, load, quality checks
├── model/              # train_model.py; saves player_model.joblib (not committed)
├── ai/                 # generate_summaries.py
├── dashboard/          # Streamlit app: app.py plus one python program per dashboard page
├── sql/schema.sql      # builds all database tables
├── db_check.py         # checks your Postgres connection
└── run_pipeline.py     # runs every step in order
```