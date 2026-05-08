# Marketing Mix Modelling: Advertising Spend vs Sales

## Project Overview

This project uses a simple Linear Regression model to understand how advertising spend across **TV**, **Radio**, and **Newspaper** affects product Sales.

The aim is not only to predict Sales, but also to interpret which advertising channel has the strongest business impact.

This project is part of my machine learning learning journey, focusing on:

- Exploratory Data Analysis
- Multiple Linear Regression
- Raw vs standardised coefficients
- Model evaluation
- Business interpretation of model outputs

---

## Business Problem

A marketing team wants to understand which advertising channels are most useful for driving Sales.

The key questions are:

1. Does higher advertising spend lead to higher Sales?
2. Which channel has the strongest relationship with Sales?
3. Which channel gives the highest increase per additional $1,000 spent?
4. Which channel has the strongest overall impact when all channels are compared fairly?

---

## Dataset

The dataset contains **200 rows** and 4 columns:

| Column | Meaning |
|---|---|
| TV | TV advertising spend in $1000s |
| Radio | Radio advertising spend in $1000s |
| Newspaper | Newspaper advertising spend in $1000s |
| Sales | Product sales in thousands of units |

The features used for modelling were:

- TV
- Radio
- Newspaper

The target variable was:

- Sales

---

## Exploratory Data Analysis

The EDA focused on three main plots:

### 1. Sales Distribution

The Sales histogram showed that most sales values were between roughly **10,000 and 15,000 units**, with a few markets reaching higher sales.

### 2. Scatter Plots

The scatter plots showed:

- **TV** had the clearest positive relationship with Sales.
- **Radio** also had a positive relationship, but it was slightly more scattered.
- **Newspaper** did not show a clear relationship with Sales.

### 3. Correlation Heatmap

The correlation heatmap confirmed the pattern:

| Feature | Correlation with Sales |
|---|---:|
| TV | 0.78 |
| Radio | 0.58 |
| Newspaper | 0.23 |

This suggested that TV was the strongest predictor, Radio was also useful, and Newspaper had a weak relationship with Sales.

---

## Model Approach

The dataset was split into:

- **80% training data**
- **20% testing data**

Two Linear Regression models were trained:

### 1. Raw Linear Regression Model

The first model used the original advertising spend values.

This model helped explain the effect of each additional **$1,000** spent on each channel.

Raw coefficients:

| Channel | Raw Coefficient | Business Meaning |
|---|---:|---|
| TV | 0.0447 | Each extra $1,000 spent on TV increases Sales by about 44.7 units |
| Radio | 0.1892 | Each extra $1,000 spent on Radio increases Sales by about 189.2 units |
| Newspaper | 0.0028 | Each extra $1,000 spent on Newspaper increases Sales by about 2.8 units |

From the raw coefficients, Radio appears to give the highest increase per additional $1,000 spent.

### 2. Standardised Linear Regression Model

The second model used standardised features.

Standardisation changed each feature so that:

- Mean = 0
- Standard deviation = 1

This made the coefficients easier to compare fairly because TV, Radio, and Newspaper had different spending ranges.

Standardised coefficients:

| Channel | Standardised Coefficient | Rank |
|---|---:|---:|
| TV | 3.7642 | 1st |
| Radio | 2.7923 | 2nd |
| Newspaper | 0.0560 | 3rd |

After standardisation, TV had the strongest overall impact on Sales, Radio was second, and Newspaper had almost no impact.

---

## Key Insight

The main lesson from this project is that raw and standardised coefficients answer different business questions.

Raw coefficients answer:

> Which channel gives the highest Sales increase per extra $1,000 spent?

For this dataset, the answer is **Radio**.

Standardised coefficients answer:

> Which channel has the strongest overall influence on Sales when all features are compared fairly?

For this dataset, the answer is **TV**.

This is because Radio has a higher return per $1,000, but TV has a much larger spending range and a stronger overall relationship with Sales.

Newspaper has a very weak effect in both models, suggesting it contributes little to Sales prediction.

---

## Model Evaluation

Both the raw and standardised models produced the same prediction performance.

| Metric | Raw Model | Standardised Model |
|---|---:|---:|
| R² | 0.8994 | 0.8994 |
| MAE | 1.4608 | 1.4608 |
| RMSE | 1.7816 | 1.7816 |

### Interpretation

The model explains about **89.94%** of the variation in Sales.

The MAE is **1.4608**, meaning the model is off by about **1,461 sales units on average**.

The RMSE is **1.7816**, meaning larger errors are slightly higher, but not extreme.

The identical metrics show that standardisation did not improve or reduce prediction accuracy. It only changed how the coefficients were interpreted.

---

## Visual Results

### Actual vs Predicted Sales

![Actual vs Predicted Sales](actual_vs_predicted_advertising.png)

The points are close to the diagonal line, showing that the model's predictions are close to the actual Sales values.

### Standardised Coefficients

![Standardised Coefficients](standardised_coefficients_advertising.png)

This chart shows that TV has the strongest overall impact, followed by Radio, while Newspaper has almost no impact.

---

## Final Business Takeaway

The model performs well and gives clear marketing insight:

- **TV** is the strongest overall driver of Sales.
- **Radio** appears to be the most efficient channel per additional $1,000 spent.
- **Newspaper** contributes very little to Sales and may not be worth prioritising.

A marketing manager could use this insight to prioritise TV for broad sales impact, consider Radio for efficient incremental spend, and review whether Newspaper advertising is worth continuing.

---

## Technologies Used

- Python
- pandas
- NumPy
- Matplotlib
- Seaborn
- scikit-learn
- Jupyter Notebook

---

## Files in This Repository

| File | Description |
|---|---|
| `ad-spend-vs-sales.ipynb` | Main notebook containing the full analysis and model |
| `README.md` | Project documentation |
| `requirements.txt` | Python dependencies |
| `actual_vs_predicted_advertising.png` | Model prediction plot |
| `standardised_coefficients_advertising.png` | Feature importance plot |
