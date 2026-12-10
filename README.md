# Are NBA Players Paid for What They Produce?

Final group project for **Data Management**. It brings together our HW3 (SQL) and HW4 (Python visualisation) work into one analysis. The analysis compares NBA salaries for 2017-18 with what players produced on the court.

**Team:** Hasmik Ananyan, Elen Galstyan, Karine Hovhannisyan, Susanna Khardoghlyan

## Files

| File | What it is |
|---|---|
| `NBA_Final_Project.ipynb` | **The final notebook.** It contains the data description, the final SQL queries with their results, and the Python charts with visible outputs. |
| `nba_salary.sqlite` | The SQLite database the notebook reads. It has two tables: `NBA_season1718_salary` and `Seasons_Stats`. |
| `NBA_Dashboard.html` | Optional interactive HTML dashboard. It shows only findings and charts that are already in the notebook. |

## How to open and run the notebook

1. Install Python 3.9 or newer.
2. Install the packages the notebook uses:
   ```bash
   pip install pandas numpy matplotlib seaborn plotly jupyter
   ```
3. Put `NBA_Final_Project.ipynb` and `nba_salary.sqlite` in the **same folder**. The notebook finds the database by its file name in that folder.
4. From that folder, start Jupyter and open the notebook:
   ```bash
   jupyter notebook NBA_Final_Project.ipynb
   ```
5. Run every cell: **Kernel → Restart & Run All**. This takes about 30 seconds.

The notebook opens the database **read-only** and creates only temporary views, so `nba_salary.sqlite` is never changed. It also works in JupyterLab, VS Code and Google Colab. In Colab, upload `nba_salary.sqlite` to the session first.

The notebook is saved with all outputs, so you can read the results without running it. GitHub's preview does not display the interactive Plotly charts (Figures 4, 10 and 12). To see them, run the notebook or open it in Jupyter or VS Code.

## How to open the dashboard

Download `NBA_Dashboard.html` and double-click it to open it in any web browser. Nothing needs to be installed. The page needs an internet connection, because it loads the Plotly charting library from `cdn.plot.ly`. The dashboard is not deployed online.

What the dashboard lets you do:
- filter the salary vs win shares scatter by position;
- search for a player;
- pick a team to see its payroll card;
- switch positions on and off in the league history charts.

## What the notebook contains

| Section | Content |
|---|---|
| 1. Setup | Libraries, the read-only database connection, and a small `q()` helper that runs SQL and returns a table. |
| 2. About the data | 2.1 the two tables; 2.2 how they are related; 2.3 data quality problems (Figure 1); 2.4 the six SQL views the analysis is built on. |
| 3. Insights | Eight findings (3.1-3.8). Each has its SQL query, the query result and a chart (Figures 2-14). |
| 4. Conclusions | The answer to the question, what it means for teams, and the limitations. |

### The data and how the tables are related

- `NBA_season1718_salary`: 573 contracts for the 2017-18 season (535 players, 30 teams, \$3.36B in total).
- `Seasons_Stats`: 24,691 rows of player statistics, one per player, team and season, from 1950 to 2017.
- The two tables have no shared ID. They are linked by **player name**, and we use `Year = 2017` (the 2016-17 season) as the production the 2017-18 contracts were priced on.

### Cleaning done in SQL

- Players with several contracts are added up.
- For traded players we keep only the season-total (TOT) row, so nobody is counted twice.
- Three names are spelled differently in the two tables, and we fix them.
- Eight names belong to two different players (fathers and sons), and we flag them.
- Only players with 500+ minutes are compared, which leaves **338 players**.
- The INTEGER columns (3P, 3PA, STL, BLK, TOV and others) are damaged: they hold only 0 and 1. We do not use them. Three-pointers are rebuilt from healthy columns: 3P = FG - 2P and 3PA = FGA - 2PA.

### SQL used

Joins and anti-joins, aggregations with `GROUP BY`, CTEs, temporary views, `CASE`, `UNION ALL`, and window functions (`NTILE`, `ROW_NUMBER`, `SUM() OVER`, `AVG() OVER`).

## Main findings

1. **Money is concentrated:** the top 20% of players take 61% of the payroll. The median salary (\$2.7M) is less than half the mean (\$6.3M), and the Gini coefficient is 0.58.
2. **Pay follows production, mostly volume:** salary correlates with win shares (0.69), points (0.67) and minutes (0.62), but only weakly with shooting efficiency (0.30).
3. **The \$10-20M band is the worst value:** it costs \$3.26M per win share, compared with \$0.69M for players under \$2M.
4. **Bargains are young players on rookie deals** (Jokic: \$0.15M per win share). Eight players paid \$10M+ cost \$112M for 5.1 win shares.
5. **Pay comes after production:** production peaks at ages 25-27, pay at 28-33. Salary jumps 2.7 times after the rookie contract.
6. **Centers are the best value, shooting guards the worst.**
7. **Teams differ by about 2 times** in the cost of a win: Minnesota pays \$1.81M per win share, Memphis \$3.63M. The top player takes 13-29% of a team's payroll, and that share does not predict value.
8. **The game changed:** threes went from 3% to 32% of shots, the league is more efficient than ever, and centers lead in efficiency.
