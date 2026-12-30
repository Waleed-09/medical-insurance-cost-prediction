
# Medical Insurance Cost Prediction

A machine learning project focused on predicting individual medical insurance charges using Multiple Linear Regression, statistical analysis, and structured data preprocessing.

The project demonstrates an end-to-end machine learning workflow, from raw data preparation and feature engineering to predictive modeling and performance evaluation.

---

## Project Overview

Medical insurance costs vary significantly depending on demographic characteristics, lifestyle choices, and health-related factors.

This project aims to develop a regression-based predictive model that estimates medical insurance charges using individual attributes such as age, Body Mass Index (BMI), smoking status, gender, number of dependents, and geographical region.

The primary objective is to explore the relationship between these variables and medical expenses while evaluating the effectiveness of Multiple Linear Regression for continuous-value prediction.

## Project Objectives

- Transform raw data into a structured, machine-learning-ready dataset.
- Implement data cleaning and preprocessing techniques.
- Analyze relationships between demographic and health-related variables.
- Develop a Multiple Linear Regression model.
- Evaluate model performance using standard regression metrics.
- Identify significant predictors associated with medical insurance charges.

## Technology Stack

| Technology | Purpose |
|------------|---------|
| Python | Core programming language |
| Pandas | Data manipulation and preprocessing |
| NumPy | Numerical and statistical operations |
| Scikit-Learn | Machine learning and model evaluation |
| Matplotlib | Data visualization and exploratory analysis |

## Dataset Description

The dataset contains demographic, lifestyle, and health-related attributes used to estimate individual medical insurance expenses.

| Feature | Description |
|---------|-------------|
| age | Age of the individual |
| sex | Gender of the individual |
| bmi | Body Mass Index |
| children | Number of dependents |
| smoker | Smoking status |
| region | Geographical region |
| charges | Medical insurance charges (target variable) |

## Machine Learning Workflow

The project follows a structured machine learning development process.

```text
Raw Dataset
     |
     v
Data Cleaning
     |
     v
Exploratory Data Analysis
     |
     v
Feature Engineering
     |
     v
Data Splitting & Feature Scaling
     |
     v
Multiple Linear Regression
     |
     v
Model Evaluation
     |
     v
Insurance Cost Prediction
```

## Data Preprocessing

### 1. Raw Data Preparation

- Assigned explicit column headers to the unlabelled dataset.
- Organized raw records into a structured Pandas DataFrame.
- Identified input features and the target variable.

### 2. Data Cleaning

- Identified and handled missing values.
- Converted invalid entries into NaN values.
- Applied median imputation to relevant numerical features.
- Removed duplicate records to improve data consistency.

### 3. Categorical Encoding

Categorical attributes were transformed into numerical representations suitable for machine learning.

One-Hot Encoding was implemented using `pd.get_dummies()` for categorical features such as gender and geographical region.

### 4. Feature Scaling

Applied Scikit-Learn's `StandardScaler` to standardize numerical feature distributions.

Feature scaling supports consistent feature representation and coefficient interpretation.

### 5. Train-Test Split

The dataset was divided into two subsets:

- Training dataset: 80%
- Testing dataset: 20%

The training dataset was used to fit the regression model, while the testing dataset was used to evaluate its predictive performance.

## Model Architecture

The project implements Multiple Linear Regression, a supervised machine learning algorithm used to predict continuous numerical values based on multiple independent variables.

The general mathematical representation is:

$$
\hat{y} = \beta_0 + \beta_1x_1 + \beta_2x_2 + \cdots + \beta_nx_n
$$

Where:

- $\hat{y}$ represents the predicted insurance charges.
- $\beta_0$ represents the intercept.
- $\beta_1, \beta_2, \ldots, \beta_n$ represent regression coefficients.
- $x_1, x_2, \ldots, x_n$ represent independent input features.

The model estimates the relationship between individual attributes and medical insurance expenses.

## Model Performance

The trained model was evaluated using standard regression evaluation metrics.

| Evaluation Metric | Result |
|-------------------|-------:|
| R² Score | 0.807 |
| Explained Variance (R²) | 80.7% |
| Root Mean Squared Error (RMSE) | 5,956.34 |
| Mean Absolute Error (MAE) | 4,177.05 |

### Performance Interpretation

The model achieved an R² score of approximately 0.807, indicating that it explains approximately 80.7% of the observed variance in medical insurance charges.

The Mean Absolute Error indicates that the predicted insurance charges differ from the actual charges by approximately 4,177.05 monetary units on average.

These results demonstrate the potential of linear regression as a baseline approach for medical insurance cost prediction.

## Feature Analysis and Key Insights

The analysis identified several notable relationships between input features and medical insurance expenses.

### Smoking Status

Smoking status emerged as the strongest positive predictor of medical insurance charges in the reported analysis.

### Age

Age demonstrated a positive relationship with medical insurance expenses, indicating that estimated charges generally increase with age.

### Body Mass Index (BMI)

Higher BMI values were associated with increased medical insurance charges.

### Gender and Geographical Region

Gender and geographical region demonstrated comparatively limited predictive influence within the current model.

These findings represent statistical associations within the dataset and should not be interpreted as causal relationships.

## Getting Started

### Prerequisites

Ensure that the following software is installed:

- Python 3.x
- pip package manager
- Git
- Jupyter Notebook or Visual Studio Code

### Installation

1. Clone the repository:

```bash
git clone https://github.com/your-username/your-repository.git
```

2. Navigate to the project directory:

```bash
cd your-repository
```

3. Install the required dependencies:

```bash
pip install pandas numpy scikit-learn matplotlib
```

4. Open the project notebook or Python script in your preferred development environment.

5. Execute the preprocessing, model training, and evaluation steps.

## Potential Applications

- Educational machine learning projects
- Healthcare expenditure analysis
- Insurance cost estimation research
- Statistical analysis of health-related attributes
- Regression model benchmarking
- Exploratory healthcare data analytics

## Limitations

- Linear Regression assumes a linear relationship between predictors and the target variable.
- Predictions depend on the quality and representativeness of the training dataset.
- Additional medical, financial, and lifestyle factors may influence actual insurance costs.
- The model has not been validated for clinical or commercial insurance decision-making.

## Future Enhancements

- Implement Ridge and Lasso Regression.
- Compare performance with Random Forest and Gradient Boosting models.
- Apply K-Fold Cross-Validation.
- Perform hyperparameter optimization.
- Implement residual analysis and regression assumption testing.
- Evaluate feature interactions and nonlinear relationships.
- Integrate preprocessing and model training using Scikit-Learn Pipelines.
- Develop an interactive prediction interface using Streamlit.
- Deploy the trained model through a Flask or FastAPI REST API.

## Author

**Muhammad Waleed Khan**

Software Engineering Student  
COMSATS University Islamabad, Abbottabad Campus

Areas of Interest:

- Artificial Intelligence
- Machine Learning
- Full-Stack Development
- Software Engineering
- Intelligent Automation

## Disclaimer

This project is developed for educational and research purposes. It is not intended to replace professional medical, financial, or insurance assessments.

## License

Refer to the repository's LICENSE file, if provided, for applicable usage and distribution terms.

---

Developed by Muhammad Waleed Khan.
