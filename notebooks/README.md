# House Prices Databricks notebook sequence

## Setup and run order

1. The instructor runs `teacher/00_generate_raw_house_prices.ipynb` locally or from the instructor Git Folder. It generates labeled, neutral-named CSV batches under `data/raw/house_prices_2026/`; each row has a synthetic `arrival_date` column.
2. Commit and push the generated `data/raw/` files with the course repository. They are shared through Git, not through the instructor's Databricks workspace or Volume.
3. Each learner opens the course Git Folder in their own Databricks workspace and runs `notebooks/01_raw_to_bronze_students.ipynb`. That notebook copies the shared files into the learner's own Unity Catalog Volume; students then complete the Bronze exercise.
4. Complete `notebooks/02_bronze_to_silver_students.ipynb`; the instructor solution is `teacher/02_bronze_to_silver_solution.ipynb`.
5. Complete `notebooks/03_silver_to_gold_students.ipynb`; the instructor solution is `teacher/03_silver_to_gold_solution.ipynb`.
6. Run `notebooks/04_house_prices_data_mining.ipynb` for analysis and modeling. It loads Gold train and reads the separate `data/test.csv` for final predictions.

Arrival dates are synthetic, not actual sale dates. The raw files are flat batches with `arrival_date` as a regular column. The Bronze, Silver, and Gold Delta tables are also unpartitioned: the dataset is too small for physical partitioning to help. Each learner creates tables in their own Unity Catalog catalog/schema and needs permission to create them. Set the catalog, schema, Volume, and the same student ID in notebooks 01–04. The `teacher/` folder is excluded from Git; generated `data/raw/` files must be committed.
