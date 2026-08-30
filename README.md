# Student Success Prediction

A simple machine learning project that predicts whether a student will **Pass** or **Fail** based on:

- Study Hours
- Attendance
- Past Score
- Sleep Hours

## Machine Learning Workflow

1. Load and inspect the dataset
2. Check missing values and basic statistics
3. Encode categorical columns using `LabelEncoder`
4. Standardize numerical features using `StandardScaler`
5. Split the data into training and testing sets
6. Train a `LogisticRegression` model
7. Evaluate the model using a classification report and confusion matrix
8. Enter custom student information to generate a prediction

## Files

```text
student-success-prediction/
├── student_success.ipynb
├── student_success.csv
├── requirements.txt
├── README.md
└── .gitignore
```

## Run Locally

```bash
git clone <your-repository-url>
cd student-success-prediction
pip install -r requirements.txt
jupyter notebook
```

Open `student_success.ipynb` and run the cells from top to bottom.

## Model

The project uses **Logistic Regression** as the classification algorithm. The numerical input features are standardized before training.

## Disclaimer

This is a learning/demo project. Predictions are based only on the provided dataset and should not be treated as a reliable real-world assessment of a student's academic outcome.
