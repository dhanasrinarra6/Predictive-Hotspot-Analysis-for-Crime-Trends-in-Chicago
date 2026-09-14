# 📍 Predictive Hotspot Analysis for Crime Trends in Chicago

An academic machine learning project exploring spatial and temporal patterns in Chicago crime data and evaluating an XGBoost classification model for identifying higher-risk areas.

## 📌 Project Context

Crime patterns can vary by **location, time, and crime type**. This project explores whether historical spatial and temporal features can provide useful predictive signals for hotspot analysis.

## 🎯 Objectives

- Explore geographic and time-based crime patterns
- Engineer spatial and temporal features
- Build an XGBoost classification model
- Evaluate model performance using ROC-AUC and recall
- Translate analytical findings into resource-planning insights

## 📊 Dataset

- **21,955 crime records**
- Key information includes location, time, and crime type

## 🔍 Analysis Approach

1. Cleaned and prepared the crime dataset
2. Conducted exploratory data analysis (EDA)
3. Examined geographic crime patterns
4. Created spatial features from location information
5. Created temporal features from time-related fields
6. Built an XGBoost classification model
7. Evaluated the model using ROC-AUC and recall

## 📈 Reported Results

| Metric | Result |
|---|---:|
| ROC-AUC | **0.66** |
| Recall | **0.72** |

These results provide a baseline for evaluating the predictive usefulness of the selected features and modeling approach.

## 💡 Key Insights

- Crime frequency varies across different times of day.
- Some geographic areas show consistently higher crime density.
- Combining spatial and temporal information can provide additional context for hotspot analysis.

## 🧰 Tools & Technologies

- Python
- Pandas
- XGBoost
- Data Visualization
- Geospatial Analysis
- Exploratory Data Analysis

## 🏢 Business / Operational Relevance

The analysis can serve as a starting point for exploring how historical crime patterns may support **resource-planning and prioritization decisions**. It should be treated as an analytical project rather than a standalone basis for real-world policing decisions.

## ⚠️ Project Scope

This was completed as an **academic capstone project**. The reported metrics reflect the evaluation performed for the project and should not be interpreted as evidence of production-level predictive performance.
