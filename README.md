   Customer Churn Prediction using Machine Learning
📌 Project Overview

This project focuses on predicting customer churn using machine learning techniques.
Customer churn refers to customers who stop using a company’s services. Predicting churn helps businesses take preventive actions and reduce revenue loss.

The project includes:

Exploratory Data Analysis (EDA)

Data preprocessing

Training multiple ML models

Model comparison

Final model selection and evaluation

📂 Project Structure
📁 Customer-Churn-Prediction
│
├── churn_eda.ipynb              # Exploratory Data Analysis
├── churn_model_training.ipynb   # Model training & evaluation
├── churn_report.docx            # Detailed project report
└── README.md                    # Project documentation

🔍 Exploratory Data Analysis (EDA)

During EDA, the following steps were performed:

Checked dataset shape and structure

Analyzed data types and missing values

Studied customer behavior patterns

📈 Key Insights from EDA:

Customers with short tenure are more likely to churn

Contract type strongly impacts churn

Higher monthly charges increase churn probability

⚙️ Data Preprocessing

Converted categorical variables into numerical form

Encoded target variable:

Yes → 1

No → 0

Selected important features

Split dataset:

80% Training

20% Testing

Applied feature scaling for fair model comparison

🤖 Machine Learning Models Used

Multiple models were trained and evaluated:

Logistic Regression

Decision Tree

Random Forest

XGBoost

👉 Instead of choosing a single model randomly, all models were tested and compared.

🏆 Model Comparison & Selection

All models were evaluated using accuracy

Logistic Regression achieved the highest performance

Selected as the final model

This highlights that:

A simpler model can outperform complex models when data is properly prepared.

📊 Final Model Performance (Logistic Regression)

Accuracy: ~80%

Evaluation metrics:

Accuracy

Precision

Recall

F1-Score

Confusion Matrix used for detailed analysis

📌 Recall is especially important in churn prediction because missing a churn customer can lead to business loss.

📌 Business Insights

Churn prediction enables proactive customer retention

Key churn factors identified:

Short tenure

High monthly charges

Short-term contracts

Data-driven decisions are more reliable than assumptions

🎓 What I Learned from This Project
✅ Technical Learnings

Performing EDA on real-world business data

Data preprocessing and feature scaling

Training and comparing multiple ML models

Model selection based on evaluation metrics

Importance of simplicity in machine learning

✅ Business Learnings

How ML supports business decision-making

Understanding customer behavior using data

🔚 Final Conclusion

Multiple ML models were tested

Logistic Regression delivered the best performance

Final predictions were made using Logistic Regression

This project strengthened both machine learning and analytical skills

🚀 Future Improvements

Hyperparameter tuning

Cross-validation

Deployment using Flask / FastAPI

Dashboard for churn visualization

👤 Author

Syed Taseer Abbas Naqvi <br>
Machine Learning & Data Science Enthusiast
