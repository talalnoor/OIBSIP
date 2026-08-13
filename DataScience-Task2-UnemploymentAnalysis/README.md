# Unemployment Analysis with Python

## Objective
Perform exploratory data analysis on unemployment data to uncover regional and temporal
trends, focusing on the impact of COVID-19 on unemployment rates in India.

## Dataset
"Unemployment in India" dataset (Kaggle) — 768 rows covering 28 states/regions,
Rural and Urban areas, monthly data from May 2019 to June 2020.

Columns used: Region, Date, Frequency, Estimated Unemployment Rate (%), Estimated
Employed, Estimated Labour Participation Rate (%), Area.

## Technologies Used
- Python
- pandas, numpy
- matplotlib, seaborn
- Jupyter Notebook

## Project Workflow
1. Load dataset and clean column names
2. Check shape, data types, and missing values
3. Drop fully-blank rows and convert Date to datetime
4. EDA — region-wise and month-wise average unemployment rates
5. Visualizations — time-series line chart, top-10 bar chart, correlation heatmap
6. Pre-COVID vs post-COVID comparison (split at 25 March 2020, India's lockdown start)

## EDA & Visualizations
- **Time-series chart** for Delhi, Maharashtra, and Uttar Pradesh shows unemployment
  rates spiking sharply around April 2020, coinciding with the COVID-19 lockdown.
- **Top 10 states by average unemployment rate:** Tripura (28.35%), Haryana (26.28%),
  Jharkhand (20.59%), Bihar (18.92%), Himachal Pradesh (18.54%), Delhi (16.50%),
  Jammu & Kashmir (16.19%), Chandigarh (15.99%), Rajasthan (14.06%), Uttar Pradesh (12.55%).
- **Correlation heatmap:** Unemployment rate has a weak negative correlation with
  Employed count (-0.22) and essentially no linear correlation with Labour
  Participation Rate (0.003) across the full dataset.

## Pre-COVID vs Post-COVID Comparison
Split at 25 March 2020 (start of India's nationwide lockdown):

| Period | Avg Unemployment Rate | Avg Labour Participation Rate | Sample Size |
|---|---|---|---|
| Pre-COVID | 9.51% | 43.89% | 536 |
| Post-COVID | 17.77% | 39.33% | 204 |

## Key Findings
- Average unemployment rate nearly **doubled** after the COVID-19 lockdown began,
  rising from 9.51% to 17.77%.
- Labour participation rate dropped from 43.89% to 39.33% post-COVID, consistent
  with more people exiting the workforce during the lockdown period.
- Tripura and Haryana had the highest average unemployment rates over the full
  observation window, well above the national trend.
- Employment count shows only a weak negative correlation with unemployment rate,
  suggesting unemployment rate movements weren't purely a function of raw employment
  counts over this period (regional population differences affect this).

## How to Run
1. Clone this repository
2. Install dependencies: `pip install pandas numpy matplotlib seaborn`
3. Open `Unemployment_Analysis.ipynb` in Jupyter Notebook or VS Code
4. Run all cells in order (dataset CSV must be in the same folder)

## Repository Structure
```
DataScience-Task2-UnemploymentAnalysis/
│
├── Unemployment_Analysis.ipynb
├── Unemployment_in_India.csv
├── README.md
```
