🍷 Wine Quality Classification
📌 Overview

This project predicts wine quality using machine learning classification models.
The dataset contains physicochemical properties of red and white wines, and the goal is to classify wine quality levels.

📂 Dataset

Source: Wine Quality Dataset on Kaggle

Features: acidity, density, alcohol, pH, sulphates, etc.

Target: Wine Quality (score 0–10)

⚙️ Methods

Data Preprocessing

Handling missing values

Normalization of features

Train-test split

Feature Analysis

Correlation heatmap

Distribution plots

Models Used

Random Forest Classifier

Stochastic Gradient Descent (SGD) Classifier

Support Vector Classifier (SVC)

Evaluation Metrics

Accuracy

Precision, Recall, F1-score

Confusion Matrix

📊 Visualizations

Correlation heatmap of chemical features

Distribution of wine quality scores

Model performance comparison

🚀 Results

Random Forest performed best with highest accuracy.

Features like alcohol, sulphates, and acidity were key predictors of wine quality.

💡 Insights

Higher alcohol content is positively correlated with better wine quality.

Balanced acidity and sulphates improve classification accuracy.

Non-linear models like Random Forest capture complex feature interactions effectively.

🛠️ Tech Stack

Python

Pandas, NumPy

Matplotlib, Seaborn

Scikit-learn

📎 How to Run

Clone the repository

git clone https://github.com/your-username/wine-quality-classification.git
cd wine-quality-classification


Open and run the Colab notebook:
Wine_Quality_Classification.ipynb
