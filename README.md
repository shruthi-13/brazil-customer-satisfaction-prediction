# Customer Satisfaction Prediction — Brazilian E-Commerce Survey | KNIME Analytics

## Project Overview

This project explores customer satisfaction patterns in a Brazilian e-commerce survey dataset and applies machine learning classification models to predict whether customers are satisfied or unsatisfied.

Using KNIME Analytics, I performed data exploration, preprocessing, correlation analysis, and model evaluation to understand customer preferences and compare different classification approaches.

**Project Focus:** Customer Experience Analytics | Exploratory Data Analysis | Predictive Analytics

## Business Problem

Understanding customer satisfaction helps e-commerce businesses identify areas that influence the customer experience and make better decisions around service improvement.

The objective of this project was to:

- Explore customer demographics, preferences, and technology awareness.
- Examine relationships between customer experience variables and satisfaction.
- Build classification models to predict customer satisfaction.
- Compare model performance using evaluation metrics.

## Dataset Overview

- **Dataset:** Brazilian e-commerce customer survey dataset
- **Records Analyzed:** 703 respondents
- **Target Variable:** `online_satisfaction_s`
- **Classification Task:** Binary classification — Satisfied / Unsatisfied

The dataset includes information related to:

- Customer demographics, including age, gender, education, and income.
- Geographic distribution across Brazilian regions.
- Online shopping activity and purchasing frequency.
- Technology awareness and customer experience indicators.
- Satisfaction-related variables.

## Tools & Technologies

- KNIME Analytics Platform
- Excel
- Decision Tree
- Random Forest
- Gradient Boosted Trees
- Data preprocessing and classification workflows

## Project Workflow

### 1. Data Exploration

Explored the survey dataset to understand customer characteristics and identify patterns across demographic and behavioral variables.

Key areas examined:

- Gender and age distribution.
- Education and income levels.
- Customer distribution across Brazilian regions.
- Online shopping frequency.
- Technology awareness and satisfaction-related indicators.

### 2. Data Preparation

Prepared the dataset for analysis and model development using KNIME workflows.

Key activities included:

- Inspecting the dataset for missing values and duplicate records.
- Reviewing and selecting relevant columns.
- Filtering the data for Brazilian respondents.
- Defining the satisfaction variable for binary classification.
- Using stratified partitioning to preserve class distribution across training and testing data.

The report recorded no missing values or duplicate records in the analyzed dataset.

### 3. Correlation Analysis

Examined relationships among customer experience and satisfaction-related variables.

Key observations:

- Ease of use, trust, online satisfaction, and loyalty showed relationships with one another.
- Technology awareness variables displayed some clustering patterns.
- Demographic variables generally showed weaker linear correlations.

These findings indicate associations within the dataset and should not be interpreted as evidence of causation.

### 4. Predictive Modeling

Developed and compared three classification approaches in KNIME:

- Decision Tree
- Random Forest
- Gradient Boosted Trees

For Decision Tree and Random Forest, different splitting criteria and training/testing proportions were explored.

### 5. Model Evaluation

Evaluated model performance using:

- Precision
- Sensitivity (Recall)
- Specificity
- F1-score

The following table compares the reported class-specific F1-scores for the 70:30 partition configurations.

| Model | Unsatisfied F1-score | Satisfied F1-score |
|---|---:|---:|
| Decision Tree — Gain Ratio | 0.466 | 0.816 |
| Random Forest — Gain Ratio | 0.552 | 0.852 |
| Gradient Boosted Trees | 0.532 | 0.805 |

**Note:** These are class-specific F1-scores, not overall model F1-scores. The figures are taken from the project report and have not been independently reproduced.

## Key Findings

- The survey included 703 respondents, with a larger representation of female respondents.
- The largest age group was 18–25.
- Most respondents reported shopping online once a month or twice a month.
- The Southeast region had the highest respondent representation.
- Ease of use and trust showed associations with satisfaction-related variables.
- Random Forest achieved the strongest reported class-specific F1-scores among the three models in the 70:30 comparison.

## Business Relevance

The analysis demonstrates how customer survey data can support e-commerce customer experience assessment.

Potential business applications include:

- Identifying customer segments that may need additional support.
- Understanding the relationship between trust, ease of use, and satisfaction.
- Supporting customer experience monitoring.
- Exploring predictive approaches to identify potentially unsatisfied customers.

The model results should be treated as exploratory findings rather than a production-ready prediction system.

## Skills Demonstrated

- Data Cleaning and Preparation
- Exploratory Data Analysis
- Customer Satisfaction Analysis
- Correlation Analysis
- KNIME Analytics
- Decision Tree Classification
- Random Forest Classification
- Gradient Boosting
- Model Evaluation
- Business Interpretation of Data

## Project Files

- `report/Customer_Satisfaction_Prediction_Report.pdf` — Detailed project report
- `screenshots/` — Project workflow and analysis screenshots

## Conclusion

This project provided practical experience in analyzing customer survey data and applying machine learning techniques to a customer satisfaction problem.

By combining exploratory analysis with classification model comparison, I developed a better understanding of how data analytics can help businesses examine customer experience patterns and support data-informed decisions.
