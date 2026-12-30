# Health & Lifestyle Classification

An End-to-End Data Science and Machine Learning Project focused on analyzing health and lifestyle characteristics, identifying influential risk factors, and exploring classification and clustering techniques.

## Project Overview

Health and lifestyle factors play an important role in understanding individual health conditions and assessing potential health risks.

This project focuses on developing a data-driven analytical workflow to explore health and lifestyle patterns using Python and Machine Learning.

Using a dataset containing 100,000 individual records, the project implements data preprocessing, Exploratory Data Analysis (EDA), feature selection, supervised classification, and unsupervised clustering.

The analysis explores how demographic, medical, behavioral, and lifestyle attributes can contribute to health risk assessment and data-driven decision-making.

## Business Problem

Understanding the relationship between health indicators and lifestyle choices is important for identifying potential health risks and developing effective risk assessment strategies.

This project explores how data analytics and machine learning can help:

- Identify important health and lifestyle risk factors.
- Analyze relationships between demographic and health-related attributes.
- Classify individuals based on health-related characteristics.
- Discover underlying patterns and similarities among individuals.
- Support data-driven health risk assessment and customer segmentation.

## Dataset Information

**Dataset:** Health Lifestyle Classification

**Source:** Kaggle

**Dataset Link:** https://www.kaggle.com/datasets/mahdimashayekhi/disease-risk-from-daily-habits

**Dataset Characteristics:**
- Total Records: 100,000
- Total Features: 48 (including the target variable)
- Numerical Features: 30
- Categorical Features: 18

The dataset includes different dimensions of health and lifestyle information:

- **Demographics:** Age, gender, and personal characteristics.
- **Health Indicators:** BMI, blood pressure, cholesterol, glucose, and medical history.
- **Lifestyle Factors:** Exercise, smoking, alcohol consumption, diet, and sleep patterns.
- **Behavioral Attributes:** Stress levels, mental health, and daily activity.
- **Environmental and Genetic Factors:** Environmental risk scores and genetic indicators.

## Technologies & Tools

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Development Environment | Jupyter Notebook, Google Colab |
| Data Manipulation | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Statistical Analysis | SciPy |
| Version Control | Git, GitHub |

## Project Workflow

### 1. Business Understanding
- Identified the business problem and analytical objectives.
- Defined the requirements for health and lifestyle classification.
- Established potential applications in health risk assessment.

### 2. Data Acquisition
- Acquired the dataset from Kaggle.
- Loaded the dataset into a Pandas DataFrame.
- Examined dataset dimensions, column structures, data types, and statistical summaries.

### 3. Data Preparation
- Identified duplicate records and missing values.
- Standardized categorical values.
- Removed duplicate records.
- Applied mean imputation for numerical attributes.
- Applied mode imputation for categorical attributes.
- Performed one-hot encoding of categorical variables.
- Prepared the data for subsequent analysis and machine learning within the notebook.

### 4. Exploratory Data Analysis (EDA)
- Examined numerical and categorical feature distributions.
- Analyzed relationships between individual attributes and the target variable.
- Used scatter plots and box plots to investigate feature distributions.
- Applied correlation analysis and heatmaps to identify relationships and potential multicollinearity.
- Explored patterns across health, lifestyle, and behavioral attributes.

### 5. Feature Selection

Implemented univariate feature selection techniques to identify relevant predictors.

**Techniques Used:**
- Mutual Information
- Chi-Squared Test

Compared feature selection results and examined the relationships between individual attributes and the target variable.

### 6. Machine Learning Implementation

**A. Decision Tree Classification**

Implemented a Decision Tree Classifier to predict the target health classification.

Key implementation steps:
- Separated independent variables and the target variable.
- Split the dataset into training and testing sets (80:20).
- Trained the Decision Tree classification model.
- Generated predictions on the test dataset.
- Evaluated classification performance using multiple evaluation metrics.

**B. K-Means Clustering**

Implemented K-Means clustering to discover underlying patterns and groupings within the health and lifestyle dataset.

Key implementation steps:
- Excluded the target variable from clustering inputs.
- Handled missing values.
- Standardized numerical features using StandardScaler.
- Implemented K-Means with two clusters.
- Evaluated cluster separation using the Silhouette Score.
- Applied Principal Component Analysis (PCA) to visualize clusters in two dimensions.

### 7. Model Evaluation

**Classification Metrics:**
- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- Confusion Matrix

**Clustering Metrics:**
- Silhouette Score
- PCA-based cluster visualization

The evaluation examines predictive performance in supervised learning and grouping patterns identified through unsupervised learning.

## Key Learning Outcomes

- Developed an end-to-end Data Science workflow using Python.
- Gained practical experience in handling large-scale structured datasets.
- Applied missing value imputation, duplicate removal, and categorical encoding.
- Performed exploratory data analysis to identify meaningful relationships.
- Implemented statistical feature selection techniques.
- Built a supervised classification model using Decision Trees.
- Applied unsupervised learning using K-Means clustering.
- Used dimensionality reduction through PCA for cluster visualization.
- Evaluated machine learning models using multiple performance metrics.

## Repository Structure

```text
Health-Lifestyle-Classification/
│
├── README.md
│
├── data/
│   └── raw/
│       └── health_lifestyle_classification.csv
│
└── notebooks/
    └── Health_&_Lifestyle_Classification.ipynb
```

## Potential Applications

- Health risk profiling.
- Lifestyle pattern analysis.
- Customer health segmentation.
- Data-driven health risk assessment.
- Preventive healthcare analytics.

## Disclaimer

This project is developed for educational and analytical purposes. The dataset and machine learning models are not intended for clinical diagnosis or medical decision-making.

## Author

**Jainil Kamal Sanghavi**

M.Tech – Data Science & Engineering  
BITS Pilani | Work Integrated Learning Programme


---

*Exploring the intersection of Data Science, Machine Learning, and Health Analytics.*
