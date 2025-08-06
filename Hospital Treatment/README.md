# Hospital Treatment Cost Prediction

## Overview
This project aims to predict hospital treatment costs using patient demographic and lifestyle information (age, sex, BMI, number of children, smoking status, and geographic region) with a machine learning model. Accurate predictions help patients, hospitals, and insurers make better decisions around healthcare budgeting.

## Dataset
- **Source:** Medical Cost Personal Dataset from Kaggle
- **Main features:** age, sex, bmi, children, smoker, region
- **Target:** medical charges (`charges` column)

## Project Workflow

1. **Data Preprocessing**
   - Encoded categorical features: Converted sex (male/female) and smoker (yes/no) to numeric format, and region to dummy variables.
   - Checked for and handled missing data (none found).

2. **Data Split**
   - Randomly split the data into training (80%) and test (20%) sets for unbiased evaluation.

3. **Model Training: Random Forest Regression**
   - Trained a Random Forest model to learn cost patterns from the data.
   - Chose Random Forest for its ability to handle non-linear relationships and variable importance estimation.

4. **Model Evaluation**
   - **Metrics used:**
     - **RMSE:** ~4,549 (average squared prediction error magnitude)
     - **MAE:** ~2,527 (average direct prediction error in dollars)
     - **R²:** ~0.87 (model explains 87% of charge variance)

5. **Feature Importance & Interpretation**
   - Most influential features: Smoking status, age, BMI, number of children, and region.

6. **Visualization**
   - Plotted actual versus predicted charges to check how closely the model’s predictions align with reality.
   - Analyzed error distribution to assess any bias.

## Results
- The model provides strong predictive performance, with most predictions within $2,500 of actual charges on average.
- Smoking status and demographic factors heavily impact predicted costs.
