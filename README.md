# ChurnVista: Interpretable customer churn prediction
ChurnVista is a machine learning project that predicts customer churn and explains predictions with SHAP. It focuses on clarity and actionable insights so stakeholders understand not just who might churn, but why.
Project overview
- *Modeling:* Trains a classification model and outputs churn probabilities.
- *Interpretability:* Generates SHAP explanations at feature and case levels.
- *Case reporting:* Saves detailed JSON reports for selected low/mid/high risk cases.
- *Visualization:* Plots top positive and negative features driving predictions.

## Repository structure
project_churn1/
├── notebooks/
│   └── project_churn1.ipynb              # Main notebook with full pipeline
├── outputs/
│   └── case_details.json                 # SHAP-based case reports
├── src/
│   └── model_pipeline.py                 # Optional: reusable model code
├── requirements.txt                      # Python dependencies
└── README.md                             # Project summary and instructions
Sample output
Each case report includes:
- *Probability:* Predicted churn probability.
- *Top features:* Top 5 contributors with SHAP values.
- *Feature values:* The actual feature values for the case.
- *Label:* Predicted class (e.g., churn vs. retain).

## Feature importance visualization
A horizontal bar chart highlights the top 10 positive and top 10 negative features. Colors indicate impact direction (red = negative, blue = positive). This helps quickly identify drivers of churn.

## Setup instructions
1. *Install dependencies:*
   pip install -r requirements.txt
2. *Run the notebook locally:*
   jupyter notebook notebooks/project_churn1.ipynb
   (Or open directly in Google Colab.)

## How to use
1. *Load data* and run all cells in the notebook.
2. *Train the model* and compute SHAP values.
3. *Export case insights* to outputs/case_details.json.
4. *Visualize features* to summarize drivers of churn.
5. *Review results* for business decisions and reporting.

## Requirements
- *Python:* 3.8+
- *Libraries:* pandas, numpy, scikit-learn, shap, matplotlib

## Notes
- Ensure numeric conversions for JSON: convert NumPy types (e.g., float32, int64, ndarray) to native Python types before serialization.
- Use consistent input shapes for model methods: pass rows as 2D arrays (e.g., reshape(1, -1)).

## Contact
Open a GitHub Issue for questions or improvements. Contributions and feedback are welcome.
