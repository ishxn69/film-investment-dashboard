# Film Investment Review Dashboard - Netflix Theme
An interactive PowerBI Dashboard that answers 4 questions for the Director of Content Strategy of a film studio:
* Which film genres give the best returns?
* Does spending more actually pay off?
* How has this changed over time?
* Do audiences and the box office agree?
* Top 10 Lists - Hits and Flops.

<img width="2404" height="1392" alt="image" src="https://github.com/user-attachments/assets/6af347a0-261e-40dc-b0e7-c0b29d3fb9ce" />

Watch the dashboard in action: https://youtu.be/-_Fja8Zba4s 

## Tools & Skills
- **Power BI Desktop**: report design, interactive visuals, slicers
- **Power Query (M)**: data cleaning, JSON parsing, staging queries
- **DAX**: calculated measures
- **Data modelling**: star schema, one-to-many relationships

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

## Contact
Ishan Gadekar • [LinkedIn](https://linkedin.com/in/ishangadekar)
