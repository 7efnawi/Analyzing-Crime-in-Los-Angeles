# Los Angeles Crime Analysis

Exploratory data analysis of Los Angeles crime records — when and where incidents happen, which crime types dominate, and who the victims are — to surface patterns relevant to resource allocation and policy.

![Los Angeles skyline](la_skyline.jpg)

## Highlights

- **Temporal trends** — incidents by year, month, day of week, and hour of day
- **Geographic patterns** — breakdown by LAPD area / patrol division (`AREA NAME`)
- **Crime types** — distribution across crime descriptions (`Crm Cd Desc`)
- **Victim demographics** — age, sex, and descent breakdowns
- **Feature engineering** — parsed dates, extracted year/month/day/hour, weekday/weekend flags, area groupings
- **Visualizations** — line plots, histograms, bar charts, and heatmaps

## Dataset

- **File:** `crimes.csv` (~27 MB), adapted from the public [Los Angeles Open Data](https://data.lacity.org/) crime dataset
- **Key columns:** `DR_NO` (incident ID), `Date Rptd`, `DATE OCC`, `TIME OCC` (24-hour), `AREA NAME`, `Crm Cd Desc`, `Vict Age`, `Vict Sex`, `Vict Descent`

## Tech Stack

- **Python 3.9+** — Pandas, NumPy
- **Visualization** — Matplotlib, Seaborn
- **Jupyter Notebook** — narrative, visuals, and results in one place

## How to Run

```bash
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook notebook.ipynb
```

The notebook expects `crimes.csv` in the project root, next to `notebook.ipynb`. Run all cells to reproduce the cleaning, feature engineering, and charts.

## Repository Structure

| File | Description |
|------|-------------|
| `notebook.ipynb` | Main analysis notebook |
| `crimes.csv` | Input dataset |
| `la_skyline.jpg` | Image used in the notebook/README |

## Possible Extensions

Geospatial mapping (GeoPandas/Folium), forecasting for specific crime categories, or an interactive dashboard (e.g., Streamlit).

*Data adapted from Los Angeles Open Data; provided for educational and analytical purposes.*
