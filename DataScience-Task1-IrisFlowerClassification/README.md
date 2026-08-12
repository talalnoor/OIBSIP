# Iris Flower Classification

## Objective
Train a machine learning classification model to identify the species of an iris flower 
(Setosa, Versicolor, or Virginica) based on sepal and petal measurements.

## Dataset
Built-in Iris dataset from `sklearn.datasets.load_iris()` — 150 samples, 3 species 
(50 each), 4 numeric features: sepal length, sepal width, petal length, petal width.

## Technologies Used
- Python
- pandas, numpy
- matplotlib, seaborn
- scikit-learn

## Project Workflow
1. Load dataset
2. Exploratory Data Analysis (shape, dtypes, nulls, descriptive statistics)
3. Visualizations (pairplot, box plots)
4. Feature selection discussion
5. Train/test split (80/20)
6. Train two classifiers: Logistic Regression, K-Nearest Neighbors
7. Evaluate both models
8. Compare and select the best model

## EDA & Visualizations
- Pairplot showed petal length and petal width as the most discriminative features, 
  with setosa fully separable from the other two species.
- Box plots confirmed petal measurements have the least overlap between species; 
  sepal width had the most overlap.

## Models Used
- Logistic Regression
- K-Nearest Neighbors (k=5)

## Evaluation Metrics
| Model | Accuracy | Precision (avg) | Recall (avg) | F1-score (avg) |
|---|---|---|---|---|
| Logistic Regression | 0.9667 | 0.97 | 0.97 | 0.97 |
| K-Nearest Neighbors | 1.0000 | 1.00 | 1.00 | 1.00 |

## Results & Best Model
**K-Nearest Neighbors (n_neighbors=5)** achieved perfect accuracy (100%) on the test 
set. Logistic Regression achieved 96.67% accuracy, with one versicolor sample 
misclassified as virginica — consistent with the slight overlap between these two 
species observed during EDA.

## Key Findings
- Petal length and petal width are far more useful for species classification than 
  sepal measurements.
- Setosa is trivially separable from the other two species.
- Versicolor and virginica have minor overlap, which is the main source of model error.

## How to Run
1. Clone this repository
2. Install dependencies: `pip install pandas numpy matplotlib seaborn scikit-learn`
3. Open `iris_classification.ipynb` in Jupyter Notebook or VS Code
4. Run all cells in order

## Repository Structure
```
DataScience-Task1-IrisFlowerClassification/
│
├── iris_classification.ipynb
├── README.md
```