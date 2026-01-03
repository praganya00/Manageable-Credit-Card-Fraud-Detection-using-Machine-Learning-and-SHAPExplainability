
Credit Card Fraud Detection

📌 Project Overview
This project detects fraudulent credit card transactions using multiple machine learning models, including Logistic Regression, Random Forest, and XGBoost. It also leverages SHAP explainability to interpret predictions and understand the contribution of features to fraud detection.

The objective is to identify fraud accurately, understand key patterns, and provide actionable insights for risk mitigation.

🛠 Tools & Technologies

Python – Programming for data analysis and machine learning

Pandas & NumPy – Data manipulation and numerical computations

Scikit-learn – Machine learning algorithms and model evaluation

XGBoost – Gradient boosting classifier for high accuracy

Matplotlib & Seaborn – Data visualization

SHAP – Model interpretability and explainability

📂 Data Source

creditcard.csv – Dataset of credit card transactions including features such as transaction amount, time, and anonymized user features

Imbalanced dataset with fraudulent transactions being a minority class

📊 Key Features & Analysis

Data Preprocessing:

Handling missing values

Scaling and normalization

Feature selection to reduce dimensionality

Machine Learning Models Used:

Logistic Regression

Random Forest Classifier

XGBoost Classifier

Model Evaluation:

Accuracy, Precision, Recall, F1-Score

Confusion Matrix and ROC-AUC

Explainable AI with SHAP:

Identifies which features most impact predictions

Visual explanations for individual and global predictions

Supports actionable business insights to prevent fraud

📁 Project Structure
CreditCardFraudDetection/
├── data/
│   └── creditcard.csv
├── src/
│   ├── creditcard.py      # Main execution for training and prediction
│   └── testread.py        # Testing and exploratory scripts
└── README.md

💻 How to Run

Open the project folder in your Python environment or VS Code

Run the main script for model training and evaluation:

python creditcard.py


Run the testing script for additional analysis:

python testread.py


View visualizations and SHAP explainability outputs generated in the notebook or plots folder (if saved).

🔍 Key Insights

Fraudulent transactions represent a small fraction of total transactions

Transaction amount and time-based features strongly influence fraud detection

SHAP analysis highlights which features contribute most to model predictions, helping identify high-risk transactions

Ensemble models like XGBoost achieve higher accuracy and recall on imbalanced data

🎯 Business Impact

Early detection of fraudulent transactions

Minimized financial losses

Enhanced risk management strategies

Transparent model explanations for audit and compliance purposes

🚀 Future Enhancements

Implement real-time fraud detection pipelines

Use SMOTE or other resampling techniques to better handle class imbalance

Build a web dashboard to visualize fraud risk scores

Integrate transaction network analysis for advanced fraud patterns

📌 Author
Praganya K
Aspiring Data Analyst | Python | Machine Learning | Data Visualization | Explainable AI