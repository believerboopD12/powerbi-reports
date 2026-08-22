[← Back to portfolio](../README.md)

# IPL Performance Analysis (2008–2024)

## Overview

A three-page Power BI report that moves from league-wide results to season context and individual batter/bowler performance.

## Dashboard Preview

![IPL overview](screenshots/ipl-overview.png)

Additional pages: [Season Analysis](screenshots/ipl-season-analysis.png) · [Player Performance](screenshots/ipl-player-performance.png)

## Analytical Questions

- Which teams, venues, and innings patterns define the competition?
- Who won each season and led the batting and bowling awards?
- How do selected batters and bowlers perform in a selected year?

## Key KPIs and Analysis

Total matches, super overs, highest and lowest team scores, title winners, season winner, Orange/Purple Cap holders, fours, sixes, dismissals, total runs, strike rate, and wickets.

## Power BI Implementation

- Pages: **Main**, **Year**, and **Player**
- Year, batter, and bowler slicers with page-navigation buttons
- Cards, winner table, bar charts, donut/pie charts, and distribution visuals
- Model measures used by visuals include `SuperOver_Count`, `MaxScoreTeam`, `MinScoreTeam`, `Winner_Title`, `orange_cap_holder`, `purple_cap_holder`, `fours`, `sixes`, `fours_by_batter`, `sixes_by_batter`, `Total_Runs_Batter`, `Strike_Rate_For_Batsman`, and `Total_Wickets`

## Key Insights

The overview exposes long-run title and venue patterns; the season page isolates a single competition year; the player page keeps batter and bowler selection independent so their KPIs can be reviewed separately.

## Report Pages

1. **IPL Overview** — league KPIs, title winners, venue and innings analysis
2. **Season Analysis** — selected-year winner, awards, boundaries, venues, innings, and dismissals
3. **Player Performance** — batter runs/strike rate/boundaries and bowler wickets

## Files

- [Current PBIX](ipl-analysis-dashboard.pbix)
- [Screenshots](screenshots/)
- [Earlier archived version](archive/README.md)

## Skills

DAX · data modeling · filter context · slicers · page navigation · sports analytics · dashboard storytelling
