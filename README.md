# Student Success Prediction Using Machine Learning

## Project Overview
Student Success Prediction is a Machine Learning classification project that predicts whether a student will Pass or Fail based on academic and lifestyle factors.

The project uses Logistic Regression to classify student performance.

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

## Dataset Features
The model uses the following features:

- StudyHours
- Attendance
- PastScore
- SleepHours

## Machine Learning Workflow
1. Load the dataset using Pandas.
2. Encode categorical variables using LabelEncoder.
3. Scale numerical features using StandardScaler.
4. Split data into training and testing sets.
5. Train the Logistic Regression model.
6. Predict student Pass/Fail results.
7. Evaluate model performance.

## Model Evaluation
- Classification Report
- Confusion Matrix
- Precision
- Recall
- F1-Score

## How to Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/sunnykumarpm7-code/Student-Success-Prediction.git
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the Jupyter Notebook

```bash
jupyter notebook
```

Open `student_success_prediction.ipynb` and run the cells.

## Project Structure

```text
Student-Success-Prediction/
│
├── README.md
├── requirements.txt
├── student_success_dataset.csv
└── student_success_prediction.ipynb
```

## Author

**Sunny Kumar**

- GitHub: [sunnykumarpm7-code](https://github.com/sunnykumarpm7-code)

---

If you find this project useful, feel free to star the repository!