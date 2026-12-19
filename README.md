# California House Price Predictor

My first machine learning project. I am learning ML by building small projects, starting with predicting house prices in California from census data.

## What it does

Given details about an area (median income, house age, rooms, population, and location), the model predicts the median house price. Everything is in one Google Colab notebook: `house_price_model.ipynb`.

## Results

| Model | Train R2 | Test R2 |
|---|---|---|
| Linear Regression | 0.625 | 0.63 |
| Random Forest (default) | 0.97 | 0.78 |
| Gradient Boosting (default) | 0.77 | 0.76 |
| Random Forest (tuned) | 0.923 | 0.786 |
| **Gradient Boosting (tuned)** | 0.86 | **0.811** |

Final model: Gradient Boosting with 500 trees, learning rate 0.05, max depth 4.

## What I did

1. **Baseline:** trained a Linear Regression model and read its coefficients.
2. **Data exploration:** found that prices are capped at $500,000, that some rows have extreme outliers, and that price depends strongly on location (coastal areas are expensive).
3. **Cleaning and comparison:** removed capped prices and outliers, then compared Linear Regression, Random Forest and Gradient Boosting.
4. **Diagnosis:** compared train and test scores to find underfitting (Linear Regression) and overfitting (Random Forest).
5. **Tuning:** limited tree depth and used more, slower-learning trees to raise the test R2 to 0.811.

## What I learned

- Linear Regression underfits because price does not change in a straight line with latitude and longitude.
- Random Forest overfits by default (train 0.97 vs test 0.78); limiting depth reduced the gap.
- Comparing train and test scores is the quickest way to diagnose a model.
- Removing capped values makes the data cleaner but weakens predictions for the most expensive areas.

## Limitations

- The data is from the 1990 census, so prices are far below today's. The model learns patterns, not current prices.
- Houses priced at $500,000 or more were removed, so very expensive areas are underestimated.
- Predictions are for a whole census block, not an individual house.

## Tools

Python, pandas, scikit-learn, matplotlib, Google Colab

## Next projects

- Customer churn predictor (classification)
- Movie recommender (recommendation systems)
