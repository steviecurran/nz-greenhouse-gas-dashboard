# New Zealand Greenhouse Gas Emissions Dashboard (2007–2021)

An interactive Plotly Dash dashboard analysing New Zealand's greenhouse gas emissions by region, sector and gas type, built from Stats NZ data.

![Dashboard](assets/images/screen.png)


## Overview

This project analyses greenhouse gas emissions data published by [Stats NZ](https://www.stats.govt.nz/), using the most comprehensive of three available datasets — "Greenhouse gas emissions by region, industry and household: Year ended 2021" — covering emissions by sector and region from 2007 to 2021.

## Data Processing

The raw dataset required careful cleaning before analysis: overlapping sector categories and duplicate reporting of CO<sub>2</sub> alongside CO<sub>2</sub> -equivalent figures created a risk of double-counting emissions. This was identified and resolved as part of the data preparation pipeline before any analysis was performed.

## Key Insights

**Agriculture dominates New Zealand's emissions profile**
Agriculture, forestry and fishing is New Zealand's largest greenhouse gas emissions sector by a wide margin, with agriculture itself the dominant contributor within that category.

**Waikato and Auckland are the highest-emitting regions**
Regional breakdown shows these two regions consistently leading total emissions over the period.

**Per-capita emissions are falling — but total emissions aren't**
Combining emissions data with population figures shows a clear decline in emissions per capita from 2007 to 2021. However, total national emissions have remained roughly constant over the same period — meaning population growth, not improved efficiency, is driving the per-capita trend.

## Technologies Used

- Python
- Plotly Dash
- Pandas
- Choropleth mapping

## Skills Demonstrated

- Data Cleaning & De-duplication
- Geospatial Data Visualisation
- Per-Capita Normalisation
- Government/Public Sector Data Analysis
- Interactive Dashboard Development
- Exploratory Data Analysis

## Data Source

[Stats NZ](https://www.stats.govt.nz/) — Greenhouse gas emissions by region, industry and household, year ended 2021.

## Live Demo

Accessible at [steviecurran.pythonanywhere.com](http://steviecurran.pythonanywhere.com) — note this runs on free-tier hosting and may be slow to load or require a page reload.

## Author

**Steve Curran, PhD**
Data Scientist | Astrophysicist Pivoting to ML & Analytics | Python

*This project uses publicly available government data for portfolio and educational purposes.*