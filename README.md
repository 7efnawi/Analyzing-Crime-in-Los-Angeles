# Los Angeles Crime Analysis

A data analysis project supporting the Los Angeles Police Department (LAPD) by exploring patterns in criminal activity across the city. The analysis focuses on identifying temporal, geographic, and demographic trends to inform resource allocation and policy decisions.

![Los Angeles skyline](la_skyline.jpg)

## Project Overview

- **Goal**: Explore and visualize crime patterns in Los Angeles to surface actionable insights.
- **Approach**: Use exploratory data analysis (EDA) within a Jupyter notebook to clean data, engineer features, and visualize trends.
- **Scope**: Single CSV dataset (`crimes.csv`) derived from LA Open Data, analyzed end-to-end in `notebook.ipynb`.

## Dataset

- **File**: `crimes.csv`
- **Source**: Modified version of the public dataset from Los Angeles Open Data.
- **Size**: ~27 MB
- **Notable columns** (see full schema in `notebook.ipynb`):
  - `DR_NO`: Division of Records number (unique incident identifier)
  - `Date Rptd`: Report date (MM/DD/YYYY)
  - `DATE OCC`: Occurrence date (MM/DD/YYYY)
  - `TIME OCC`: Time of occurrence (24-hour)
  - `AREA NAME`: LAPD geographic area / patrol division
  - `Crm Cd Desc`: Crime description/category
  - `Vict Age`, `Vict Sex`, `Vict Descent`: Victim demographics

## Repository Structure

- `notebook.ipynb` — Main analysis notebook with narrative, visuals, and results
- `crimes.csv` — Input dataset used by the notebook
- `la_skyline.jpg` — Decorative image used in the notebook/README
- `README.md` — Project documentation

## Requirements

This project runs in a standard Python data stack.

- Python 3.9+
- Jupyter (Notebook or Lab)
- Core packages used in the notebook:
  - pandas, numpy
  - matplotlib, seaborn
  - (optional) geopandas/folium if you extend to geographic mapping

Install the basics:

```bash
pip install jupyter pandas numpy matplotlib seaborn
```

If you plan to add mapping/geospatial analysis:

```bash
pip install geopandas folium shapely pyproj rtree
```

## Getting Started

1. Create and activate a virtual environment (recommended):
   ```bash
   python -m venv .venv
   .venv\Scripts\activate  # Windows
   ```
2. Install dependencies (see above).
3. Launch Jupyter and open the notebook:
   ```bash
   jupyter notebook
   # or
   jupyter lab
   ```
4. Open `notebook.ipynb` and run cells top-to-bottom.

## What the Notebook Covers

- **Data loading and preview** of `crimes.csv`
- **Cleaning & preprocessing**: parsing dates, handling missing values, standardizing categories
- **Feature engineering**: extracting year/month/day/hour, weekday/weekend flags, and simple area groupings
- **Exploratory analysis**:
  - Temporal trends (by year, month, day-of-week, hour)
  - Crime type distributions (`Crm Cd Desc`)
  - Demographic breakdowns (victim age/sex/descent)
  - Geographic patterns by `AREA NAME`
- **Visualization**: line plots, histograms, bar charts, heatmaps
- (Optional) **Mapping** if geospatial extensions are added

## Reproducibility Notes

- The notebook assumes `crimes.csv` resides in the project root next to `notebook.ipynb`.
- For large runs, set a random seed where applicable and document any filtering applied.
- If you add a `requirements.txt` or `environment.yml`, update this README accordingly.

## Potential Extensions

- Add geospatial visualizations with `geopandas`/`folium`.
- Build forecasting models for specific crime categories.
- Construct a dashboard (e.g., Streamlit) to interactively explore trends.
- Incorporate external data (weather, events, census) for richer context.

## Attribution

- Data adapted from the public dataset on Los Angeles Open Data.
- Image credit: Los Angeles skyline (`la_skyline.jpg`).

## License

This repository is provided for educational and analytical purposes. If you plan to distribute or publish derived results, verify licensing for the original data source and include appropriate attribution.
