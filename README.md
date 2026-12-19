# ISOM5270 Group 8 — Predicting Nightly Prices of Airbnb Listings in Hong Kong

| File | Content |
|---|---|
| `HK_Airbnb_Final_Report_Group8.docx` | Final report (10-page body + appendix) |
| `HK_Airbnb_Price_Prediction.ipynb` | All code: Part A data preparation, Part B model building (23 trials, 5-fold CV), Part C test evaluation |
| `data/` | Inside Airbnb Hong Kong snapshot, 20 Sep 2026 (`listings.csv.gz`, `neighbourhoods.geojson`), CC BY 4.0 |
| `outputs/` | Every figure, table and number used in the report (`outputs/report_numbers.json`) |

## Reproduce

```bash
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace HK_Airbnb_Price_Prediction.ipynb
```

Or open the notebook and run all cells (about 2 minutes). If `data/` is missing, the notebook downloads the snapshot from Inside Airbnb. Random seeds are fixed at 42, so the results match the report.
