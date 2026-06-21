# Remittances as a Structural Feature of Georgia’s Economy

**Research Project** — Data analysis and article using public data sources.

## Goal
Explore the macroeconomic role of remittances in Georgia, focusing on their size, trends over time, and comparison with other external inflows (exports, FDI, tourism).

## Scope (v1)
- Time period: 2010 – latest available
- Key metrics: Remittance inflows (USD and % of GDP)
- Comparisons: Exports of goods & services, FDI, tourism receipts
- Main sources: World Bank, National Bank of Georgia, Geostat

## Project Structure
- `data/raw/` — Original downloaded files
- `data/processed/` — Cleaned and transformed data
- `notebooks/` — Exploratory analysis (Jupyter)
- `src/` — Reusable functions (future)
- `article.qmd` — Final Quarto article
- `figures/` — Exported visualizations

## How to Run
```bash
uv run jupyter lab
uv run quarto render article.qmd
