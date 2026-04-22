# Data-Interpretation-cllg-project-

1. Project Title
Student Performance Prediction and Data Analysis System

2. Project Objective
The primary objective of this project is to analyze student behavior (Study Hours and Attendance) and predict their academic outcomes using Statistical Regression and Data Visualization techniques in Microsoft Excel.

3. The Dataset (Input Table)
Create a table in Excel from cells A1 to E11.

Student Name,Study Hours (X1),Attendance % (X2),Previous Score,Final Score (Target)
Student 1,10,95,85,92
Student 2,2,40,30,34
Student 3,7,80,70,76
Student 4,5,70,60,65
Student 5,8,85,75,81
Student 6,3,55,45,49
Student 7,9,90,80,89
Student 8,4,60,50,54
Student 9,6,75,65,70
Student 10,1.5,35,25,28

4. Data Interpretation (Visual Analysis)To interpret the data effectively, create the following two visualizations:A. Correlation Scatter PlotAction: Select the Study Hours and Final Score columns.Insert: Scatter Chart.Analysis: Add a Trendline. If the line slopes upward, it indicates a Strong Positive Correlation, meaning performance improves as study hours increase.R-Squared Value: Right-click the trendline > "Display R-squared value on chart." An $R^2$ value close to 1.0 indicates high prediction accuracy.B. Attendance Distribution (Heatmap)Action: Select the Attendance % column.Formatting: Go to Home > Conditional Formatting > Color Scales.Interpretation: This visually categorizes students into "Safe Zone" (Green) and "At-Risk Zone" (Red) based on their presence in class.

5. Prediction Logic (The Model)
We use the Linear Regression formula to predict scores for new students.

Interactive Predictor Setup:
In cell G2, type: Input Study Hours.

In cell G3, type: Predicted Final Score.

In cell H3, enter this formula:
=FORECAST.LINEAR(H2, E2:E11, B2:B11)

How it works: When you enter a value (e.g., 7.5) in cell H2, the system auto
matically calculates the expected score based on the historical pattern of the dataset.

6. Project Analysis Summary
Feature Influence: Based on the analysis, Study Hours is the most significant predictor of the Final Score.

Threshold Identification: Data interpretation shows that students with less than 60% attendance consistently score below the average.

Predictive Modeling: The system uses the Least Squares Method (via the FORECAST function) to provide a data-driven estimate rather than a manual guess.

7. Technology Stack
Software: Microsoft Excel / Google Sheets.

Tools: Data Analysis Toolpak, Charting Engine, Forecasting Functions.

Technique: Descriptive Analysis & Predictive Modeling.
