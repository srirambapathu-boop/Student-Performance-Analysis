# Student Performance Analysis Using Clustering and Linear Regression

## Project Overview

This project analyses student academic performance using the Students Performance in Exams dataset, which contains examination scores for 1,000 students in mathematics, reading and writing.

The main objective is to identify patterns in student performance, examine relationships between different subjects and group students based on their academic results.

Python was used for data analysis, visualisation, K-Means clustering and linear regression.

## Student Details

- **Student Name:** Sriram Reddy Bapathu
- **Student ID:** 25118317
- **Project:** Assignment 2 – Clustering and Fitting

## Dataset Description

The dataset contains 1,000 student records with the following information:

- Gender
- Race/Ethnicity
- Parental level of education
- Lunch type
- Test preparation course
- Mathematics score
- Reading score
- Writing score

## Technologies and Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Statsmodels
- SciPy
- Jupyter Notebook

## Data Preparation

The following data preparation steps were performed:

1. Loaded the dataset using Pandas.
2. Checked dataset dimensions and data types.
3. Checked missing values and duplicate records.
4. Removed duplicate rows and missing values.
5. Calculated the average score for each student.
6. Standardised examination scores before applying K-Means clustering.

## Data Visualisation

The project includes the following visualisations:

1. **Distribution of Average Student Scores** – Histogram showing the distribution of student performance.
2. **Relationship Between Reading and Writing Scores** – Scatter plot with a linear regression line.
3. **Correlation Heatmap of Student Scores** – Shows relationships between mathematics, reading and writing.
4. **Elbow Method and Silhouette Score** – Used to identify a suitable number of clusters.
5. **K-Means Clustering of Student Performance** – Shows student groups and their cluster centres.
6. **Regression Predictions with 95% Confidence Intervals** – Shows predicted writing scores and uncertainty.

## Machine Learning Techniques

### K-Means Clustering

K-Means clustering was applied to group students according to their mathematics, reading and writing scores.

- Number of clusters selected: 2
- Silhouette score: 0.474
- Cluster 0: 560 students
- Cluster 1: 440 students

### Linear Regression

Linear regression was used to investigate the relationship between reading and writing scores.

- Independent variable: Reading score
- Dependent variable: Writing score
- R-squared: 0.911
- Correlation coefficient: 0.955

The model was also used to predict writing scores for different reading scores, including confidence and prediction intervals.

## Project Structure

```text
Student-Performance-Analysis/
│
├── Student_Performance_Analysis.ipynb
├── StudentsPerformance.csv
├── README.md
├── requirements.txt
│
└── Assignment_Graphs/
    ├── plot1_histogram.png
    ├── plot2_regression.png
    ├── plot3_heatmap.png
    ├── plot4_elbow_silhouette.png
    ├── plot5_clusters.png
    └── plot6_regression_confidence.png
```

## How to Run the Project

1. Clone or download this repository.
2. Install the required Python libraries.
3. Open the Jupyter Notebook.
4. Run the notebook cells in order.
5. View the generated plots in the Assignment_Graphs folder.

## Conclusion

This project demonstrates how data visualisation, K-Means clustering and linear regression can be used to analyse student academic performance. The results identify two broad performance groups and show a strong positive relationship between reading and writing scores.

## Author

**Sriram Reddy Bapathu**