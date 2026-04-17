[readmefile.md](https://github.com/user-attachments/files/26822019/readmefile.md)
# 🏥 Medical Insurance Cost Prediction

## 📁 Files

- **`insurance.csv`** – Dataset with 1338 records, 7 columns: age, sex, bmi, children, smoker, region, charges.
- **`ML_Insurance.ipynb`** – Jupyter notebook for EDA, data cleaning, feature engineering, encoding, scaling, and training a Linear Regression model.

## 🔧 Steps

1. Load and explore data (shape, info, nulls, distributions)
2. Visualize with histograms, boxplots, heatmaps, countplots
3. Handle duplicates and missing values
4. Label encode (`sex`, `smoker`) and one-hot encode (`region`)
5. Create BMI and Age categories
6. Feature selection via correlation and chi-square tests
7. Train-test split (80-20)
8. Train `LinearRegression` model
9. Evaluate with R² and Adjusted R²

## 📈 Results

- **R² Score:** ~0.799
- **Adjusted R²:** ~0.798

## 📦 Dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy
