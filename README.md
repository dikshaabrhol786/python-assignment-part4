# Student Performance Analysis & Prediction

## Project Overview

This project analyzes student performance data and builds a machine learning model to predict whether a student will **pass or fail**.

It covers the complete data workflow:

* Data exploration
* Visualization
* Model building
* Prediction

---

## Objectives

* Understand student performance patterns
* Visualize key insights using charts
* Build a classification model using Logistic Regression
* Predict outcomes based on study behavior and academic scores

---

## Dataset

The dataset contains records of 15 students with the following features:

* Academic scores: math, science, english, history, pe
* Attendance percentage
* Study hours per day
* Target variable: `passed` (1 = Pass, 0 = Fail)

---

## Project Tasks

### 1️⃣ Data Exploration (Pandas)

* Loaded dataset using pandas
* Displayed:

  * First 5 rows
  * Dataset shape and data types
  * Summary statistics
* Analyzed:

  * Pass vs Fail distribution
  * Average subject scores for pass/fail students
  * Student with highest overall average

---

###  Data Visualization (Matplotlib)

Generated and saved the following plots:

* 📊 Bar Chart → Average score per subject
* 📈 Histogram → Math score distribution
* 🔵 Scatter Plot → Study hours vs average score
* 📦 Box Plot → Attendance comparison (Pass vs Fail)
* 📉 Line Plot → Math & Science scores across students

---

###  Data Visualization (Seaborn)

* Bar plot comparing math & science scores by pass/fail
* Scatter plot with regression lines (attendance vs performance)

📌 Observation:
Seaborn provides cleaner and more visually appealing plots with less code, while Matplotlib offers more customization.

---

###  Machine Learning Model (scikit-learn)

#### 🔹 Model Used:

* Logistic Regression

#### 🔹 Steps:

* Feature selection and target separation
* Train-test split (80-20)
* Feature scaling using StandardScaler
* Model training

#### 🔹 Evaluation:

* Training accuracy
* Test accuracy
* Prediction comparison (Actual vs Predicted)

---

###  Feature Importance

* Extracted model coefficients
* Visualized feature impact:

  * Positive → Increases chance of passing
  * Negative → Increases chance of failing

---

###  Prediction for New Student

* Predicted pass/fail outcome for a new student based on input features

---

##  Tech Stack

* Python
* Pandas
* Matplotlib
* Seaborn
* Scikit-learn

---

## How to Run

1. Clone the repository
2. Ensure `students.csv` is in the project folder
3. Open the `.ipynb` file
4. Run all cells step-by-step

---

## Output Files

* plot1_bar.png
* plot2_histogram.png
* plot3_scatter.png
* plot4_box.png
* plot5_line.png
* seaborn_plots.png

---

##  Key Learnings

* Data preprocessing and exploration
* Data visualization techniques
* Machine learning workflow
* Model evaluation and interpretation

---

## Author

Diksha Abrhol

---
