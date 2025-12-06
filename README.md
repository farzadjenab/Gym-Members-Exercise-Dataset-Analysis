# Gym Members Exercise Dataset Analysis

## Overview
This project analyzes the gym members' exercise dataset, containing various features like age, gender, weight, height, workout type, calories burned, fat percentage, water intake, workout frequency, experience level, and BMI. The objective of the project is to clean, analyze, and build predictive models to understand the relationships between different factors affecting BMI and overall fitness.

## Dataset Description
The dataset consists of 974 entries and 15 columns. Key columns include:
- **Age**: The age of the gym member.
- **Gender**: The gender of the gym member (Male/Female).
- **Weight (kg)**: The weight of the gym member in kilograms.
- **Height (m)**: The height of the gym member in meters.
- **Max_BPM**: The maximum beats per minute during a workout.
- **Avg_BPM**: The average beats per minute during a workout.
- **Resting_BPM**: The resting heart rate in beats per minute.
- **Session_Duration (hours)**: The duration of the workout session in hours.
- **Calories_Burned**: The number of calories burned during the session.
- **Workout_Type**: The type of workout (e.g., Yoga, HIIT, Cardio, Strength).
- **Fat_Percentage**: The body fat percentage of the gym member.
- **Water_Intake (liters)**: The amount of water consumed in liters.
- **Workout_Frequency (days/week)**: The number of days the member works out per week.
- **Experience_Level**: The experience level of the gym member (1 to 5).
- **BMI**: The body mass index calculated from weight and height.

## Data Cleaning and Preprocessing
- Removed any missing data by either filling it with appropriate values (mean for numeric columns, mode for categorical columns) or dropping rows when necessary.
- Converted categorical columns like `Gender` and `Workout_Type` into numeric representations for analysis and modeling.

## Exploratory Data Analysis (EDA)
The EDA phase involved:
- Plotting distributions of BMI by different features such as `Gender`, `Workout_Type`, and `Age`.
- Visualizing correlations between numeric features using heatmaps.
- Analyzing the relationship between BMI and other factors like `Weight`, `Height`, and `Calories_Burned`.

## Predictive Modeling
Two models were trained to predict BMI:
1. **Linear Regression**: Used to predict BMI based on numerical features.
2. **Decision Tree Regression**: Used to predict BMI, aiming to capture non-linear relationships in the data.

### Evaluation
Models were evaluated using metrics like Mean Squared Error (MSE) and R-squared to assess prediction accuracy and model performance.

## Requirements
- Python 3.x
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn

## Installation
To run this project locally, clone this repository and install the required libraries:
bash
git clone https://github.com/farzadjenab/Gym-Members-Exercise-Dataset-Analysis

## License
This project is licensed under the MIT License.

## Author
Farzad Jenab