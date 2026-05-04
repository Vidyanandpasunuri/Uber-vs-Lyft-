# Uber vs Lyft — Ride-Hailing Data Analysis

A Python data analysis project that explores a **Kaggle “Uber vs Lyft”**-style ride dataset (Boston-area trips with rideshare, route, price, and weather fields). The work lives mainly in **`regproj.ipynb`**: data cleaning, exploratory data analysis (EDA), and visual comparisons between **Uber** and **Lyft** on price, demand, routes, and context (time of day, weather-related fields).

## What this project does

- **Loads** tabular ride data (timestamps, pickup/drop-off, `cab_type`, product name, **price**, distance, surge multiplier, coordinates, and rich weather fields).
- **Cleans** the data: handles missing **price** values (e.g. median imputation by `cab_type`), fixes dtypes (`datetime`, categorical `cab_type`).
- **Explores** patterns:
  - Mix of Uber vs Lyft rides  
  - Price distributions and outliers (e.g. IQR, boxplots)  
  - Mean price and **surge multiplier** behavior by cab type  
  - Price by **service tier** (e.g. Lux, XL, Pool)  
  - **Hour-of-day** vs price (commute / peak traffic)  
  - Relationships such as **UV index** vs price  
  - Popular **source → destination** pairs  

The notebook is written as an investigative walkthrough with markdown notes and plots (**matplotlib** / **seaborn**).

## Requirements

- **Python** 3.9+ (notebook metadata references 3.11)
- **pandas**, **matplotlib**, **seaborn**

Install dependencies (example):

```bash
pip install pandas matplotlib seaborn jupyter
```

## How to run

1. **Dataset**  
   Download the Kaggle **Uber vs Lyft** (or equivalent) CSV and place it where your notebook expects it (the notebook uses a DataFrame named `ride`; ensure the **load** cell reads your file path correctly).

2. **Start Jupyter** from this folder:

   ```bash
   jupyter notebook regproj.ipynb
   ```

3. Run cells **in order**. The first cells assume `ride` is created by reading the CSV; if you see `NameError: name 'ride' is not defined`, add or run a cell such as:

   ```python
   ride = pd.read_csv("your_dataset.csv")
   ```

## Project layout

| Item           | Description                                      |
|----------------|--------------------------------------------------|
| `regproj.ipynb`| Main notebook: cleaning + EDA + visualizations   |
| `README.md`    | This file                                        |

## Notes

- This repo is intentionally minimal: **no** committed dataset file (typical for size/licensing). You must supply the CSV locally or via Kaggle.
- If you extend the project with **regression** (predicting `price`), keep using the same cleaned `ride` table and add modeling cells (e.g. scikit-learn) as a natural next step.

## License

Use of the **dataset** is governed by Kaggle’s terms for that dataset. Code in the notebook is for learning and analysis unless you specify otherwise.
