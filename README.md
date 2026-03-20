# Video Game Sales Analysis and Predictive Modeling

This project explores the `vgsales.csv` dataset to identify trends in the gaming industry, determine the statistical significance of genre on global success, and build a predictive model for global sales based on regional performance.

## Statistical Findings
* **Non-Normality:** Using the Shapiro-Wilk test, it was determined that sales data across all genres are not normally distributed.
* **Genre Impact:** A Kruskal-Wallis test (p-value approx 1.27e-201) confirmed that the genre significantly impacts global sales.
* **Market Dominance:** A Chi-Squared Goodness-of-Fit test proved that certain genres (like Action and Sports) consistently outperform others as "Top Genre of the Year" significantly more often than would happen by chance.

## Data Cleaning and Preprocessing
* Handled missing values in Year and Publisher.
* Standardized string data by stripping whitespace.
* **Outlier Removal:** Performed IQR-based filtering to create a "no outliers" dataset for more stable regression modeling.
* **Feature Engineering:** Utilized One-Hot Encoding (pd.get_dummies) for categorical variables like Platform, Genre, and Publisher.

## Modeling and Results
The project compared two different approaches to predicting Global_Sales:

### 1. Descriptive Features Model
* **Variables:** Platform, Genre, Publisher, and Year.
* **Performance:** R-squared approx 0.25.
* **Conclusion:** Metadata alone is a poor predictor of sales. Factors like marketing budget, critical reception, and brand loyalty (not in the dataset) likely play larger roles.

### 2. Regional Correlation Model
* **Variables:** Regional Sales (NA, EU, JP, Other).
* **Performance Results:**
    * **NA Sales alone:** R-squared approx 0.84
    * **NA + EU Sales combined:** R-squared approx 0.97
* **Conclusion:** Global success is almost entirely dictated by performance in the North American and European markets. A developer focusing on these two regions can explain 97% of the variability in global success.

## Technologies Used
* **Language:** Python 3.12
* **Data Analysis:** pandas, numpy
* **Visualization:** matplotlib, seaborn
* **Statistics:** scipy.stats, scikit-posthocs
* **Machine Learning:** scikit-learn (LinearRegression, Train-Test-Split)

---
