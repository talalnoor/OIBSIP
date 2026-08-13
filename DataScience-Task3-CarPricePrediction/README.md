# Car Price Prediction with Machine Learning

## Objective
Build a regression model that predicts the selling price of a used car based on
features such as brand, age, mileage, fuel type, and transmission.

## Dataset
"Vehicle dataset from cardekho" (Kaggle) — 4,340 used car listings, reduced to
3,577 after removing 763 duplicate rows. Columns: name, year, selling_price,
km_driven, fuel, seller_type, transmission, owner.

## Technologies Used
- Python
- pandas, numpy
- scikit-learn
- matplotlib, seaborn
- Jupyter Notebook

## Project Workflow
1. Load dataset and clean (remove duplicates)
2. Feature engineering — calculate car age from year, extract brand from car name
3. EDA — price distribution, price vs fuel type, price vs car age
4. One-Hot Encode categorical variables (fuel, seller type, transmission, owner, brand)
5. Feature correlation heatmap
6. Train/test split (80/20)
7. Train two regression models — Linear Regression and Random Forest Regressor
8. Evaluate with MAE, RMSE, R²
9. Feature importance analysis for the best model

## EDA & Visualizations
- Selling price distribution is right-skewed, with most cars priced under ₹10 lakh
  and a long tail of higher-priced listings.
- Diesel and automatic-transmission cars tend toward higher selling prices in the
  box plots.
- Selling price generally decreases as car age increases, though with substantial
  spread — brand and condition clearly also drive price.

## Models Used
- Linear Regression
- Random Forest Regressor (200 trees)

## Evaluation Metrics
| Model | MAE (₹) | RMSE (₹) | R² Score |
|---|---|---|---|
| Linear Regression | 180,194.99 | 385,606.09 | 0.5384 |
| Random Forest Regressor | 157,779.93 | 363,563.43 | 0.5897 |

## Results & Best Model
**Random Forest Regressor** outperformed Linear Regression on every metric — lower
MAE, lower RMSE, and a higher R² (0.590 vs 0.538). This means the Random Forest
model explains about 59% of the variance in selling price, compared to 54% for
Linear Regression.

## Feature Importance (Top predictors — Random Forest)
1. Transmission (Manual)
2. Car age
3. Kilometers driven
4. Fuel type (Diesel)
5. Fuel type (Petrol)
6. Brand (Audi)
7. Brand (Land Rover)
8. Brand (Toyota)

## Key Findings
- Transmission type and car age were the two strongest predictors of selling price.
- Certain premium brands (Audi, Land Rover, Toyota, BMW) carried meaningful weight
  in the Random Forest model, reflecting brand-value effects that a purely linear
  model does not capture as well.
- The gap between Linear Regression and Random Forest performance suggests
  non-linear relationships and feature interactions exist in the data.

## How to Run
1. Clone this repository
2. Install dependencies: `pip install pandas numpy matplotlib seaborn scikit-learn`
3. Open `Car_Price_Prediction.ipynb` in Jupyter Notebook or VS Code
4. Run all cells in order (dataset CSV must be in the same folder)

## Repository Structure
```
DataScience-Task3-CarPricePrediction/
│
├── Car_Price_Prediction.ipynb
├── CAR_DETAILS_FROM_CAR_DEKHO.csv
├── README.md
```
