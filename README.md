# HR Analytics: Employee Churn Prediction 📉

## Project Overview
This project focuses on **People Analytics**. The goal is to build a Machine Learning model capable of predicting whether an employee is likely to leave the company (Churn) based on factors such as satisfaction level, tenure, and department.

Unlike standard regression problems, this is a **Binary Classification** task (Stay vs. Leave), tackling real-world challenges like handling non-numeric data.

## Business Problem
Employee turnover is costly. Finding, hiring, and training a replacement can cost up to 2x the employee's annual salary.
**Objective:** By predicting churn probability, HR departments can intervene proactively with retention strategies for high-risk, high-value employees.

## Tech Stack & Methods
* **Python 3.x**
* **Pandas:** Data manipulation & Feature Engineering.
* **Scikit-Learn:** Model building (Logistic Regression).
* **Seaborn/Matplotlib:** Data Visualization (Heatmaps).

### Key Technical Concepts Implemented:
1.  **Logistic Regression:** Chosen for its interpretability in binary classification problems (Probability of 0 or 1).
2.  **One-Hot Encoding:** Converted categorical variables (e.g., 'Sales', 'IT', 'HR') into a machine-readable format using `pd.get_dummies`, avoiding ordinal bias in the model.
3.  **Confusion Matrix:** Used to evaluate the model's performance beyond simple accuracy, visualizing True Positives (correctly predicted churn) vs. False Negatives.

## Results
The model was evaluated using a Confusion Matrix to visualize the performance:

*(Please upload the screenshot of your Confusion Matrix here)*

* **Accuracy:** [Insert your accuracy score here, e.g., 0.85]
* **Key Insight:** Satisfaction level combined with tenure creates a strong predictor for potential resignation.

## How to Run
1.  Open the notebook in **Google Colab**.
2.  Run the "Data Generation" cell to create the synthetic HR dataset.
3.  Execute the preprocessing and training steps to see the model in action.

---
*Developed by Ana Valero Redondo as part of my #BuildingInPublic journey in Data Science.*
