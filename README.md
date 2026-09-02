# 🏠 House Price Prediction using Machine Learning

## 📌 Project Overview

This project predicts the selling price of houses using Machine Learning.

The project uses the **Ames Housing Dataset**, which contains different features related to residential properties such as house quality, area, number of rooms, garage information, construction year, neighborhood, and other property characteristics.

A **Linear Regression** model is trained after preprocessing and scaling the dataset.

The model achieved an **R² score of approximately 0.80**, indicating that the model explains around 80% of the variation in house prices.

---

## 🎯 Objective

The main objective of this project is to:

* Analyze housing data
* Preprocess numerical and categorical features
* Convert categorical variables into numerical form
* Scale the input features
* Train a Linear Regression model
* Evaluate the model using R² score
* Save the trained model for future use

---

## 📊 Dataset

The project uses the **Ames Housing Dataset**.

The dataset contains information about different aspects of houses, including:

* Overall Quality
* Overall Condition
* Living Area
* Basement Area
* Garage Area
* Garage Cars
* Number of Bedrooms
* Number of Bathrooms
* Year Built
* Year Remodeled
* Neighborhood
* Exterior Quality
* Kitchen Quality
* Heating Quality
* Lot Area
* Sale Condition
* Sale Price

The target variable is:

```text
SalePrice
```

---

## 🔄 Machine Learning Workflow

The overall workflow of the project is:

```text
Ames Housing Dataset
        ↓
Data Cleaning
        ↓
Handling Missing Values
        ↓
Categorical Encoding
        ↓
Feature & Target Separation
        ↓
Feature Scaling
        ↓
Train-Test Split
        ↓
Linear Regression
        ↓
Prediction
        ↓
Model Evaluation
```

---

## 🧹 Data Preprocessing

The dataset contains both numerical and categorical features.

### 1. Handling Categorical Features

Categorical variables are converted into numerical representation using encoding techniques.

After encoding, the processed dataset contains **211 input features**.

### 2. Separating Features and Target

`SalePrice` is used as the target variable.

```python
X = finalencoded.drop(columns=['SalePrice'])
y = finalencoded['SalePrice']
```

This ensures that the house price is not used as an input feature during prediction.

### 3. Feature Scaling

`StandardScaler` is used to standardize the input features.

```python
from sklearn.preprocessing import StandardScaler

ss = StandardScaler()

X_scaled = ss.fit_transform(X)
```

The scaler is fitted only on the input features and not on `SalePrice`.

---

## 🤖 Machine Learning Model

The project uses:

### Linear Regression

Linear Regression is a supervised machine learning algorithm used to predict a continuous numerical value.

In this project, it is used to predict:

```text
House Sale Price
```

Model implementation:

```python
from sklearn.linear_model import LinearRegression

lr = LinearRegression()

lr.fit(X_train, y_train)
```

---

## 📈 Model Evaluation

The model is evaluated using the **R² (R-squared) score**.

```python
from sklearn.metrics import r2_score

y_pred = lr.predict(X_test)

print(r2_score(y_test, y_pred))
```

### Result

```text
R² Score ≈ 0.8008
```

This means the model explains approximately **80% of the variation in house prices** on the test data.

---

## 💾 Saving the Model

The trained model, scaler, and feature names can be saved using Python's `pickle` module.

```python
import pickle

model_data = {
    "model": lr,
    "scaler": ss,
    "features": X.columns.tolist()
}

with open("house_price_model.pkl", "wb") as file:
    pickle.dump(model_data, file)
```

The saved file contains:

* Trained Linear Regression model
* StandardScaler
* Feature column names

---

## 📁 Project Structure

```text
House-Price-Prediction/
│
├── house_price_prediction.ipynb
├── house_price_model.pkl
├── README.md
└── dataset/
    └── train.csv
```

> If you don't want to upload the dataset to GitHub, remove the `dataset/` folder from this structure and mention the dataset source in the README.

---

## 🛠️ Technologies Used

* Python
* Jupyter Notebook
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn
* Pickle

---

## 📦 Installation

Clone the repository:

```bash
git clone <your-repository-url>
```

Navigate to the project directory:

```bash
cd House-Price-Prediction
```

Install the required libraries:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
```

---

## ▶️ How to Run

Start Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```text
house_price_prediction.ipynb
```

Run the notebook cells sequentially to:

1. Load the dataset
2. Explore the data
3. Preprocess the data
4. Encode categorical features
5. Scale the features
6. Split the dataset
7. Train the Linear Regression model
8. Generate predictions
9. Evaluate the model
10. Save the trained model

---

## 🚀 Future Improvements

The model can be improved in the future by:

* Trying advanced regression algorithms
* Hyperparameter tuning
* Feature selection
* Feature engineering
* Cross-validation
* Handling outliers more effectively
* Comparing multiple machine learning models
* Using ensemble models such as Random Forest and Gradient Boosting

---

## 📌 Conclusion

This project demonstrates a complete Machine Learning workflow for predicting house prices.

The project covers data preprocessing, categorical encoding, feature scaling, model training, prediction, and evaluation using Linear Regression.

The trained model achieved an R² score of approximately **0.80**, providing a good baseline for house price prediction.

---

## 👩‍💻 Author

**Amrita Singh**

B.Tech Computer Science & Engineering
