# House Prices data

`train.csv` and `test.csv` are the source files from the Kaggle
[House Prices competition](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques).
The instructor obtains them once after accepting the competition rules. The notebooks do not download data from Kaggle.

Run `teacher/00_generate_raw_house_prices.ipynb` to create neutral-named, simulated batches from `train.csv` under `data/raw/house_prices_2026/`. Each row includes a synthetic `arrival_date` column. Commit these generated files so students can use them from their own Databricks workspaces.

Keep `test.csv` separately: it is not part of the raw/Bronze/Silver/Gold pipeline and is loaded only by the final notebook for optional predictions. Arrival dates are synthetic and do not represent actual sale dates.
