# Russia–Ukraine war 2022: data wrangling and visualisation

My final project for the Python Programming for AI module of my B.Tech in Software Engineering (UCAM, BDSE programme), December 2023. I cleaned, sorted and visualised **285 days of reported equipment and personnel losses**, from 25 February to 6 December 2022, using pandas, Matplotlib and Seaborn.

![Reported losses over time](images/all_losses_over_time.png)

## Data

| File | What it holds |
|---|---|
| `Data_1_.csv` | Cumulative equipment losses per day (285 rows, 18 columns): aircraft, helicopters, tanks, armoured personnel carriers (APCs), field artillery, multiple rocket launchers (MRLs), military vehicles, fuel tanks, drones, naval ships, anti-aircraft systems, cruise missiles, and the direction of the heaviest losses |
| `Data_2.csv` | Cumulative personnel losses and prisoners of war per day |

The figures are the daily loss counts for Russian forces published by Ukraine's General Staff, as collected in the Kaggle dataset [2022 Ukraine Russia War](https://www.kaggle.com/datasets/piterfm/2022-ukraine-russian-war). They are one side's reported numbers. This project is about the data skills, not a verdict on the figures.

## What I did

- **Data wrangling:**
  - read both files and inspected their types and shape
  - counted missing values per column
  - dropped columns that didn't help the analysis
- **Sorting and selection:** sorted by one and by several columns (such as tanks and naval ships), and selected rows and columns with `loc`.
- **Visualisation:**
  - line charts of each equipment type over time
  - scatter plots
  - a correlation heatmap
  - a histogram of the reported personnel figures
  - bar charts comparing totals
- **Explanations:** for each chart type I wrote down what it is, its syntax and when to use it, as the brief asked.

| Aircraft and helicopter losses | Correlation heatmap |
|---|---|
| ![Aircraft and helicopter losses over time](images/aircraft_and_helicopter_losses.png) | ![Correlation heatmap](images/correlation_heatmap.png) |

## What I learned

- **Practical pandas:** `info` and `isnull` to understand a dataset, `drop`, `sort_values` on several keys, and selecting with `loc`.
- **Picking the right chart:** lines for trends over time, histograms for distributions, bars for comparisons and heatmaps for relationships.
- **Correlation in cumulative data mostly measures time.** Almost every column correlates strongly with every other because they all only go up. To compare equipment types properly, you'd use daily differences instead of running totals.
- **Real-world data is messy:** columns appear and disappear mid-series (vehicles and fuel tanks were merged later, and cruise missiles were added), and that needs deliberate handling.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook war_analysis.ipynb
```

The data files are included, and the notebook is saved with all 16 charts.

## Tools

Python, pandas, NumPy, Matplotlib, Seaborn, Jupyter.
