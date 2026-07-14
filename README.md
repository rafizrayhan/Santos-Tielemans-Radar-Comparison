# Santos vs Tielemans — Are They Perfect Complements?

## Question
Manchester United have signed Andrey Santos from Chelsea and are 
strongly linked with Youri Tielemans from Aston Villa. Do the two 
players actually complement each other — or do they overlap in the 
same areas? This radar chart answers that question with data.

## Data
FBRef 2024/25 Big 5 European Leagues player statistics (via Kaggle). 
Filtered to pure midfielders (Pos == 'MF') in Ligue 1 and the 
Premier League with a minimum of 900 minutes played — 117 
midfielders in total (55 Ligue 1, 62 EPL).

Santos's data reflects his 2024/25 loan season at Strasbourg 
(Ligue 1, 32 appearances, 2,855 minutes). Tielemans's data reflects 
his 2024/25 season at Aston Villa (Premier League, 36 appearances, 
3,026 minutes).

## Methodology
1. Calculated per-90 values for six key metrics across all 117 
   midfielders — tackles, interceptions, Tkl+Int, goals, 
   progressive passes, and key passes
2. Converted each metric to a percentile rank among the full 
   117-player pool using scipy.stats.percentileofscore
3. Plotted both players on the same radar using mplsoccer's 
   draw_radar_compare method

## Key Findings

| Metric | Santos | Tielemans |
|---|---|---|
| Tackles p90 | 93rd percentile | 56th percentile |
| Interceptions p90 | 50th percentile | 20th percentile |
| Tkl+Int p90 | 86th percentile | 40th percentile |
| Goals p90 | 94th percentile | 62nd percentile |
| Prog Passes p90 | 54th percentile | 92nd percentile |
| Key Passes p90 | 54th percentile | 89th percentile |

The two profiles are almost perfect mirror images. Santos dominates 
the defensive and goal-scoring metrics; Tielemans dominates the 
creative and progressive passing metrics. Together they cover every 
dimension of central midfield — Santos wins the ball and scores, 
Tielemans builds play and creates chances.

Whether this translates into an effective partnership on the pitch 
is a question for the season ahead. But on paper, the data suggests 
these two profiles complement each other as well as any midfield 
pairing could.

## Tools Used
Python · Pandas · NumPy · SciPy · mplsoccer · Matplotlib · 
Jupyter Notebook

## Author
Rafiz Rayhan  
linkedin.com/in/rafiz-rayhan  
github.com/rafizrayhan
