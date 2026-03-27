Mushroom Classification using XGBoost
Overview

This project presents a machine learning solution to classify mushrooms as edible or poisonous using the XGBoost algorithm. It follows a complete pipeline including data analysis, preprocessing, model training, and evaluation, with a focus on both performance and interpretability.

Objectives
Build an accurate classification model
Analyse feature importance and relationships
Compare PCA and NCA for dimensionality reduction
Improve performance through hyperparameter tuning
Dataset
Source: UCI Mushroom Dataset (via KaggleHub)
All features are categorical (e.g., odor, cap shape, gill size)
Target classes:
e = Edible
p = Poisonous
Methods Used
Exploratory Data Analysis (EDA)
One-Hot Encoding and Label Encoding
XGBoost Classifier
GridSearchCV for hyperparameter tuning
Dimensionality Reduction:
PCA (unsupervised)
NCA (supervised)
Results
Achieved very high accuracy (~99%+)
Improved recall after tuning (fewer misclassifications)
Odor identified as the most important feature
NCA showed better class separation than PCA
Visualizations
Feature distributions (boxplots)
Correlation plots
Confusion matrix and ROC curve
Feature importance plots
Decision boundaries (PCA vs NCA)
How to Run
1. Install dependencies
pip install pandas numpy matplotlib seaborn scikit-learn xgboost kagglehub
2. Run the project
Open the notebook (.ipynb) or Python script
Execute all cells step-by-step
Project Structure
mushroom-classification/
│── notebook.ipynb        # Main code
│── report.pdf            # Final report
│── README.md             # Documentation
Accessibility

All visualizations use clear labels, readable fonts, and high-contrast colours for better accessibility.

Author

Minarva Pendota

License

This project is for academic use. It may be reused with proper attribution.

Notes
Developed as part of a Machine Learning tutorial assignment
Focuses on both model accuracy and interpretability

