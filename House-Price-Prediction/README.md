# 🏠 House Price Prediction System

## 📌 Overview

The **House Price Prediction System** is a Machine Learning regression project that predicts house prices based on various property features such as area, number of bedrooms, bathrooms, stories, parking facilities, and furnishing status.

The project explores and compares multiple regression algorithms to identify the best-performing model for predicting house prices.

## 🎯 Problem Statement

House prices depend on several factors, including property size, facilities, location preferences, and furnishing status.

The objective of this project is to develop a regression-based machine learning system that learns from historical housing data and predicts house prices based on the available property features.

## 📊 Dataset Information

The project uses a housing dataset containing **545 records and 13 columns**.

- Total records: 545
- Total columns: 13
- Target variable: `price`
- Input features: 12
- Missing values: None in the provided dataset

### Features

| Feature | Description |
|---|---|
| `area` | Area of the house |
| `bedrooms` | Number of bedrooms |
| `bathrooms` | Number of bathrooms |
| `stories` | Number of stories |
| `mainroad` | Whether the property is connected to the main road |
| `guestroom` | Availability of a guest room |
| `basement` | Whether the property has a basement |
| `hotwaterheating` | Availability of hot water heating |
| `airconditioning` | Availability of air conditioning |
| `parking` | Number of parking spaces |
| `prefarea` | Whether the property is in a preferred area |
| `furnishingstatus` | Furnishing status of the property |
| `price` | House price (target variable) |

## 🛠️ Technologies & Libraries

- **Python** – Programming language
- **NumPy** – Numerical operations
- **Pandas** – Data manipulation and analysis
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical visualization
- **Scikit-learn** – Machine Learning and model evaluation

## 🤖 Machine Learning Algorithms

The following regression algorithms were implemented and evaluated:

1. Linear Regression
2. ElasticNet Regression (ElasticNetCV)
3. K-Nearest Neighbors Regression (KNN)
4. Support Vector Regression (SVR)
5. Decision Tree Regression

## ⚙️ Project Workflow

1. **Data Loading:** Import the housing dataset using Pandas.
2. **Exploratory Data Analysis (EDA):** Understand the dataset, feature distributions, and relationships between variables.
3. **Data Visualization:** Create visualizations, including a correlation heatmap.
4. **Data Preprocessing:** Encode categorical features and scale numerical features where required.
5. **Train-Test Split:** Divide the dataset into training and testing sets.
6. **Model Training:** Train multiple regression algorithms.
7. **Hyperparameter Tuning:** Use GridSearchCV to optimize selected models.
8. **Model Evaluation:** Compare models using Mean Squared Error (MSE) and R² Score.
9. **Visualization:** Plot actual vs. predicted house prices and visualize the Decision Tree model.

## 📈 Model Performance

After evaluating the implemented regression algorithms, **Linear Regression** achieved the best performance in the experiments conducted.

### Best Model: Linear Regression

| Evaluation Metric | Result |
|---|---:|
| Mean Squared Error (MSE) | 1,754,318,687,330.6682 |
| R² Score | 0.6529 |

### Performance Interpretation

- **MSE:** Measures the average squared difference between actual and predicted house prices. Lower values indicate better predictions.
- **R² Score:** Indicates how much variation in house prices is explained by the model. An R² score of approximately 0.653 means the model explains around 65.3% of the variation in the target variable.

## 📉 Visualizations

The project includes the following visualizations:

- Correlation Heatmap
- Actual vs. Predicted Values Plot for Linear Regression
- Regression Reference Line
- Decision Tree Visualization

## 📁 Project Structure

```text
House-Price-Prediction/
│
├── data/
│   └── Housing.csv
│
├── main.ipynb
│
└── README.md
```

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone <your-repository-url>
```

### 2. Navigate to the Project Directory

```bash
cd House-Price-Prediction
```

### 3. Install Required Libraries

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

### 4. Run the Jupyter Notebook

```bash
jupyter notebook
```

Open `main.ipynb` and execute the cells to explore the analysis, train the models, and evaluate their performance.

## 🔮 Future Improvements

- Experiment with additional regression algorithms.
- Improve model performance through further hyperparameter tuning.
- Perform feature selection and feature engineering.
- Explore ensemble learning techniques such as Random Forest and Gradient Boosting.
- Deploy the trained model using Streamlit or Flask.

## 👨‍💻 Author

**Aditya Bhalerao**

Machine Learning Project – House Price Prediction System