# Loan Approval Prediction - EMFE Assignment 1

A machine learning project that analyzes loan approval data and compares the performance of simple and ensemble models for predicting loan approval decisions.

## 📋 Project Overview

This project performs comprehensive analysis on the loan approval dataset, implementing both simple (Logistic Regression) and ensemble (Random Forest) machine learning models to predict loan approval outcomes. The models are compared using various evaluation metrics and visualizations.

## 🎯 Objectives

- Load and explore the loan approval dataset
- Perform data cleaning and preprocessing
- Develop a simple machine learning model (Logistic Regression)
- Develop an ensemble model (Random Forest Classifier)
- Compare model performance using metrics and visualizations
- Determine the best model for loan approval prediction

## 📊 Dataset

The project uses the **loan_approval_dataset.csv** from [Kaggle](https://www.kaggle.com/datasets/architsharma01/loan-approval-prediction-dataset).

**Dataset Features:**
- Numerical features: income, loan amount, credit history, etc.
- Categorical features: education, self-employment status, loan status
- Target variable: loan approval status (Approved/Rejected)

## 🛠️ Technologies Used

- **Python 3.x**
- **Libraries:**
  - pandas - Data manipulation and analysis
  - numpy - Numerical computing
  - scikit-learn - Machine learning models and evaluation
  - matplotlib - Data visualization
  - seaborn - Statistical data visualization
  - kagglehub - Dataset downloading

## 📁 Project Structure

```
EMFEassignment/
│
├── loan_approval_prediction.ipynb   # Main Jupyter notebook with complete analysis
├── README.md                         # Project documentation
├── requirements.txt                  # Python dependencies
├── .gitignore                        # Git ignore file
└── LICENSE                           # Project license
```

## 🚀 Getting Started

### Prerequisites

- Python 3.7 or higher
- pip package manager
- Jupyter Notebook or JupyterLab (or use Google Colab)

### Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/loan-approval-prediction.git
cd loan-approval-prediction
```

2. Install required dependencies:
```bash
pip install -r requirements.txt
```

3. Open the Jupyter notebook:
```bash
jupyter notebook loan_approval_prediction.ipynb
```

Or upload to Google Colab and run it there.

### Running on Google Colab

1. Upload `loan_approval_prediction.ipynb` to Google Colab
2. The notebook will automatically download the dataset from Kaggle using kagglehub
3. Run all cells sequentially

## 📈 Results

### Model Performance Comparison

| Model | Accuracy | Precision | Recall | F1-Score |
|-------|----------|-----------|--------|----------|
| **Logistic Regression** | 90.52% | 87.86% | 86.48% | 87.16% |
| **Random Forest** | 97.66% | 97.76% | 95.91% | 96.83% |

### Key Findings

- ✅ **Random Forest Classifier** significantly outperforms Logistic Regression across all metrics
- ✅ Random Forest achieved **97.66% accuracy** with minimal false positives (7) and false negatives (13)
- ✅ Logistic Regression achieved **90.52% accuracy** with higher error rates (38 FP, 43 FN)
- ✅ ROC curve analysis confirms Random Forest's superior performance
- ✅ No missing values in the dataset

## 🔍 Analysis Workflow

1. **Data Loading**: Dataset loaded from Kaggle using kagglehub
2. **Data Cleaning**: 
   - Handled missing values
   - One-hot encoded categorical features
   - Standardized numerical features using StandardScaler
3. **Model Development**:
   - Split data (80% train, 20% test)
   - Trained Logistic Regression model
   - Trained Random Forest Classifier
4. **Model Evaluation**:
   - Calculated accuracy, precision, recall, F1-score
   - Generated confusion matrices
   - Plotted ROC curves
5. **Model Comparison**:
   - Side-by-side performance metrics
   - Combined ROC curve visualization
   - Confusion matrix comparison

## 💡 Insights & Recommendations

### Best Model
**Random Forest Classifier** is the recommended model for loan approval prediction due to:
- Significantly higher accuracy (97.66% vs 90.52%)
- Better precision and recall balance
- Fewer misclassifications
- Superior ROC curve performance

### Next Steps
- Perform hyperparameter tuning on Random Forest
- Explore other ensemble methods (XGBoost, Gradient Boosting)
- Conduct feature importance analysis
- Implement cross-validation for robust evaluation
- Deploy the model as a web service

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👤 Author

Created as part of EMFE Assignment 1

## 🙏 Acknowledgments

- Dataset provided by [Archit Sharma on Kaggle](https://www.kaggle.com/datasets/architsharma01/loan-approval-prediction-dataset)
- scikit-learn documentation and tutorials
- Machine learning community for best practices

## 📧 Contact

For questions or feedback, please open an issue in this repository.

---

⭐ If you found this project helpful, please consider giving it a star!
