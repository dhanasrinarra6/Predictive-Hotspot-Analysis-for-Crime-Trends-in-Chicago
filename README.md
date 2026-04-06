# Predictive-Hotspot-Analysis-for-Crime-Trends-in-Chicago
Machine Learning model to predict high-risk crime areas using geospatial and temporal analysis data-driven policing.
# 📌 Problem Statement
Law enforcement agencies struggle to efficiently allocate resources due to lack of predictive insights into crime-prone areas.
# 🎯 Objective
- Identify high-risk crime zones.
- Predict future hotspots.
- Support proactive policing.
# 🛠️ Tools & Technologies
- Python (Pandas, XGBoost)
- Data Visualization
- Geospatial Analysis
# 📊 Dataset
- 21,955 crime records
- Features: location, time, crime type
# 🔍 Approach
- Cleaned and pre-processed crime dataset
- Performed exploratory data analysis (EDA)
- Engineered spatial (location-based) features
- Created temporal features(time patterns)
- Built XGBoost classification model
- Evaluated model using ROC-AUC and Recall

# 📈 Results
- ROC-AUC Score : 0.66
- Recall: 0.72
- Successfully identified high-risk zones

# 🔑 Key Insights
- Crime frequency varies significantly by time of day
- Certain regions consistently show higher crime density

# 🚀 Business Impact
Helps law enforcement allocate patrol units efficiently and reduce crime through proactive planning.
