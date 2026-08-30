# Student Success Prediction

A simple Machine Learning project that predicts whether a student will **Pass** or **Fail** based on study hours, attendance, past score and sleep hours.

## Features

- Study Hours
- Attendance
- Past Score
- Sleep Hours

## Model Used

**Logistic Regression**

The project includes:
- Data exploration
- Missing value checking
- Label Encoding
- Feature Scaling using StandardScaler
- Train/Test Split
- Logistic Regression
- Classification Report
- Confusion Matrix
- User input based prediction

## Technologies

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

## Dataset

The dataset contains 20 student records with 6 columns.

The model uses 4 features for prediction:
`StudyHours`, `Attendance`, `PastScore`, and `SleepHours`.

## Problems & Solutions

### Categorical Data
`Internet` and `Passed` contained text values such as `Yes` and `No`.

**Solution:** Used `LabelEncoder` to convert them into numerical values.

### Different Feature Scales
The features have different ranges, especially Attendance and Past Score.

**Solution:** Used `StandardScaler` before training the model.

### Making Predictions
I wanted the notebook to accept new student information instead of only predicting the test data.

**Solution:** Added an input section where users can enter study hours, attendance, past score and sleep hours to get a Pass/Fail prediction.

## Note

The dataset is very small, so the model's evaluation results should not be considered reliable real-world performance. A larger dataset would be needed for a better evaluation.

## How to Run

```bash
git clone https://github.com/Supratik271/student_success_prediction.git
cd student_success_prediction
pip install -r requirements.txt
jupyter notebook
