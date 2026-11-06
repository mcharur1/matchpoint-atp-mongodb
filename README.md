# What Really Shapes a Tennis Match? An ATP Analytics Pipeline in MongoDB
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

![MatchPointDB logo](images/logo.png)

A MongoDB data pipeline that joins four ATP seasons (2023–2026) with tournament weather data, then uses aggregation pipelines to ask: **do factors outside playing ability (weather, home country, age) affect how professional tennis matches unfold?**

Built for the NoSQL Lab course (MSc Applied Data Science and AI, HSLU).

**[Read the full report (PDF)](report/matchpointdb_atp_analytics.pdf)**

## What it does

1. **Extract:** downloads ATP match results (CSV) and queries the Open-Meteo Historical Weather API per tournament.
2. **Load:** inserts raw data into MongoDB Atlas.
3. **Transform (ELT, inside MongoDB):** filters to Grand Slam and Masters 1000 events, reshapes flat rows into nested `tournament / location / winner / loser` documents, and merges weather in with `$lookup` + `$out`.
4. **Check:** document counts, distinct tournaments and null checks.
5. **Analyse:** three aggregation-pipeline analyses with charts.

## Data model

![Schema](images/mongodb.svg)

## Findings

| Question | Result |
|---|---|
| Does heat change match length? | Weak effect in best-of-5 (Grand Slams); essentially flat in best-of-3 (Masters 1000). |
| Do top-10 players win more at home? | Small, inconsistent boost; not a reliable marker. |
| Does age change set duration? | Flat for ages 19–35 (~43–45 min per set); extremes have a single observation. |

Overall, these factors look secondary at the tournament-average level used here.

## Tech

Python, MongoDB Atlas, PyMongo, pandas, seaborn / matplotlib, Jupyter, Quarto (PDF export).

## Run it

```bash
pip install -r requirements.txt
cp .env .env     # then put your own Atlas connection string in .env
jupyter notebook matchpointdb_atp_analytics.ipynb
```

Note: the notebook drops and recreates the collections in the `tennis_db` database.

## Generate the PDF report

The report is exported from the notebook with [Quarto](https://quarto.org) (the formatting options are in the notebook's first cell). After running all cells:

```bash
quarto render matchpointdb_atp_analytics.ipynb --to pdf
```

The PDF is created next to the notebook. Your connection string only lives in `.env`, so it never appears in the report.

## Data sources

- Match statistics: [tennismylife.org](https://stats.tennismylife.org)
- Weather: [Open-Meteo Historical Weather API](https://open-meteo.com)

## AI disclosure

AI was used for debugging, exploring MongoDB operators beyond the course, generating plots, and improving sentence flow.
