# Data Provenance — Lab 01

- Source: Option A — Synthetic (`scripts/generate_data.py`, seed 2026, hourly 2011–2012)
- Reference UCI: Fanaee-T, H. (2013). Bike Sharing. DOI: 10.24432/C5W894 (17,379 rows, 17 columns)
- Path: `data/raw/hour.csv` (17,544 rows, 17 columns, target `cnt`)
- Caveat: Synthetic data is not real-world observational data; do not generalize findings to actual user behavior. Exclude `casual` and `registered` at prediction time to prevent data leakage.
