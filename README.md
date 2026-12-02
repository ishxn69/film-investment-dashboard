# Film Investment Review Dashboard - Netflix Theme
An interactive PowerBI Dashboard that answers 4 questions for the Director of Content Strategy of a film studio:
* Which film genres give the best returns?
* Does spending more actually pay off?
* How has this changed over time?
* Do audiences and the box office agree?
* Top 10 Lists - Hits and Flops.

<img width="1752" height="1000" alt="image" src="https://github.com/user-attachments/assets/4c2cd0f9-2c74-44fa-b553-c8841f7bb289" />

Watch the dashboard in action: https://youtu.be/-_Fja8Zba4s 

## Tools & Skills
- **Power BI Desktop**: report design, interactive visuals, slicers
- **Power Query (M)**: data cleaning, JSON parsing, staging queries
- **DAX**: calculated measures
- **Data modelling**: star schema, one-to-many relationships

## High Level Steps
1. Generate stakeholder request with unclear requirements modelling real life requests
2. Source dataset (TMDB)
3. Map requirements to targets
4. Define KPIs and visuals
5. Wireframe the dashboard
6. Clean data in a staging query (load disabled)
7. Derive movies and movie_genres tables
8. Relate tables (1:*, cross-filter Both)
9. Add calculated columns
10. Write DAX measures
11. Build visuals
12. Validate
13. Publish

## Data Preparation

1. Loaded the raw CSV into a **staging query** (not loaded to the model).
2. Set correct data types and removed [duplicates / zero-budget rows / etc.].
3. Parsed the nested JSON `genres` column (e.g. `[{"id": 28, "name": "Action"}]`) and expanded it into a separate `movie_genre` table.
4. Built the final `movies` and `movie_genre` tables from staging, keeping the raw data untouched.

## Key DAX Measures

| Measure | Purpose |
|---|---|
| `Total Revenue` | Sum of box-office revenue |
| `Profit` | Revenue minus budget |
| `ROI %` | Profit as a percentage of budget |
| `Average Rating` | Mean vote average, filtered to films with enough votes (>=50 votes) |

Full measure definitions: [`movies.tmdl`](MovieDashboard.SemanticModel/definition/tables/movies.tmdl)

## Key Insights

- **Mid-budget films are the riskiest bet.** Films budgeted at $50–100M have the lowest median ROI (1.9x) and the lowest hit rate (48%). Both small films under $10M (3.3x, 64%) and blockbusters over $100M (2.7x, 68%) do better, making returns U-shaped rather than "more money, more return".
- **Blockbusters are the most reliable.** $100M+ films have the highest hit rate of any budget band (68%), even though small films have a higher median ROI.
- **Horror is the most consistent genre.** It combines a 2.8x median ROI with the highest hit rate (67%) across 309 films. Music ranks first on ROI (2.9x) but from only 104 films.
- **Better-rated films earn more.** Median revenue rises steadily with rating, from $38M for films rated below 5 to $109M for films rated 8+, nearly 3x higher.
- **Averages overstate typical returns.** Average revenue ($125.1M) is about 3x average budget ($42.1M), but the median film returns only 2.3x. A few huge hits like Avatar ($2.6bn profit) pull the average up.
- **ROI fell sharply after the 1980s** (4.0x → 2.0–2.4x from the 1990s on), though this partly reflects which older films have budget data recorded (see Limitations).

## Limitations

- Profit is box office revenue minus production budget. Marketing costs and home-video income are not included.
- Older films in the dataset skew toward well-known successes, which likely inflates 1980s ROI (survivorship bias).
- Figures are not inflation-adjusted. ROI is a ratio, so it is less affected than dollar values.
- Findings show associations, not causes. For example, higher ratings do not necessarily *cause* higher revenue.
- 1,690 films were excluded for missing budget or revenue, or budgets under $1M.

## Data
Dataset - [TMDB 5000 Movie Dataset (Kaggle)](https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata/), Sourced from TMDB.
The dataset is not included in this repo. Download it from the link attached.

## How to Run

1. Download `tmdb_5000_movies.csv` from Kaggle (a free account is required).
2. Save it as:
   `C:\data\movies\tmdb_5000_movies.csv`
3. Open `movie-dashboard-phase7-netflixtheme.pbib` in Power BI Desktop.
4. Click **Home → Refresh** to load the data.

**Using a different location?**
Go to **Transform data ▾ → Data source settings → Change Source** and select the file's new location.

## Repository Structure

    Under powerbi_project/ folder:
    movie-dashboard-phase7-netflixtheme.pbib              → open this in Power BI Desktop
    movie-dashboard-phase7-netflixtheme.SemanticModel/    → data model, Power Query and DAX
    movie-dashboard-phase7-netflixtheme.Report/           → report pages and visuals

## Notes
- Films Analyzed shows 3.12K films, but Q1 totals to 3097 films. This is because Q1 chart has a filter that only displays genres with >= 50 films.

## Contact
Ishan Gadekar • [LinkedIn](https://linkedin.com/in/ishangadekar)
