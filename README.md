# 🏠 House Price Prediction using Linear Regression

A Machine Learning project that predicts house prices using the Boston Housing dataset. The project applies data preprocessing, normalization, visualization, and Linear Regression to estimate housing prices based on various socioeconomic and property-related features.

---

## 📌 Project Overview

The objective of this project is to predict the median value of houses using historical housing data. By analyzing factors such as crime rate, number of rooms, property tax, pollution levels, and location characteristics, the model learns patterns that influence house prices.

This project demonstrates the complete machine learning workflow:

- Data Loading
- Data Preprocessing
- Missing Value Handling
- Feature Scaling
- Data Visualization
- Model Training
- Model Evaluation
- House Price Prediction

---

## 📊 Dataset Information

The dataset contains 506 records and 14 attributes.

### Features

| Feature | Description |
|----------|-------------|
| CRIM | Per capita crime rate by town |
| ZN | Residential land zoned for large lots |
| INDUS | Non-retail business acres per town |
| CHAS | Charles River dummy variable |
| NOX | Nitric oxide concentration |
| RM | Average number of rooms per dwelling |
| AGE | Percentage of old houses built before 1940 |
| DIS | Distance to employment centers |
| RAD | Accessibility to highways |
| TAX | Property tax rate |
| PTRATIO | Pupil-teacher ratio |
| B | Demographic-related feature |
| LSTAT | Percentage of lower-status population |
| MEDV | Median house value (Target Variable) |

### Target Variable

**MEDV** – Median value of owner-occupied homes.

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## 🔧 Data Preprocessing

The following preprocessing steps were performed:

- Loaded the Boston Housing dataset
- Handled missing values
- Selected relevant features
- Standardized data using `StandardScaler`
- Split dataset into training and testing sets

---

## 📈 Data Visualization

The project includes:

- House Price Distribution Histogram
- Correlation Heatmap
- Actual vs Predicted Price Plot
- Residual Plot

These visualizations help understand feature relationships and model performance.

---

## 🤖 Machine Learning Model

### Linear Regression

Linear Regression was chosen because:

- It is simple and interpretable
- Suitable for continuous target variables
- Provides feature coefficients
- Acts as a strong baseline regression model

The model learns the relationship between house features and house prices.

---

## 📂 Project Structure

```text
House-Price-Prediction/
│
├── BostonHousing.csv
├── House_price_prediction.ipynb
├── README.md
└── requirements.txt
```

---

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/ishitapatel14/House-Price-Prediction.git
```

Navigate to the project folder:

```bash
cd House-Price-Prediction
```

Install required libraries:

```bash
pip install -r requirements.txt
```

---

## ▶️ Running the Project

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```text
House_price_prediction.ipynb
```

Run all cells sequentially.

---

## 📊 Model Evaluation Metrics

The model performance was evaluated using:

- R² Score
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)

### Sample Results

```text
R² Score : 0.6672
MAE      : 3.2064
RMSE     : 4.9401
```

---

## 🔮 Sample Prediction

The trained model can predict house prices based on housing features.

Example:

```text
Predicted House Price = 24.6
```

---

## 📚 Learning Outcomes

This project helped in understanding:

- Data Cleaning and Preprocessing
- Feature Scaling
- Correlation Analysis
- Linear Regression
- Regression Evaluation Metrics
- Data Visualization
- Predictive Modeling

---

## 👩‍💻 Author

**MANAN SUTARIYA**
---

## ⭐ If you found this project useful, consider giving it a star!
