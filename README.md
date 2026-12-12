# Salary-Analysis-Prediction
**Salary Analysis and Prediction**

Project Overview
This project analyzes the Ask A Manager Salary Survey 2021 to explore factors associated with annual salary and evaluate regression models for predicting salary in USD. It focuses on education, professional experience, industry, job function, age, and country. The goal is to provide an exploratory salary benchmark for employees, job seekers, employers, and human-resource teams.


**Objectives**
- Explore salary patterns across education, experience, industries, job functions, and countries.
- Prepare the survey data for analysis.
- Build and compare three regression models.
- Summarize findings and explain the limitations of the analysis.

  
**Dataset and Methodology**
  
The original dataset contained 28,246 responses and 18 variables. After preparation, the analysis dataset contained 22,754 responses and 11 variables. Annual salary in USD was the target variable. The six predictors were age, industry, job title, country, overall professional experience, and education.

Salary values reported in 11 currencies were converted to USD using 2021 average exchange rates. Sixty-one records with ambiguous or unavailable currency information were removed. The data was checked for duplicate records; none were found. Missing values were treated with suitable imputation or replacement labels. Category entries were standardized, less frequent industry and country groups were combined, and job titles were organized into 14 occupational categories. The selected predictors were encoded, resulting in 51 model features.

Multiple Linear Regression, Ridge Regression, and Lasso Regression were trained. The data was divided into 80% training and 20% testing sets, using random_state=42. Five-fold cross-validation was used to select regularization parameters for Ridge and Lasso. Models were evaluated using test R², Mean Absolute Error (MAE), and Root Mean Squared Error (RMSE).


**Key Findings**

Salary was positively associated with education and professional experience and varied across industries and job functions. Median salary was approximately $89,000 for respondents with a PhD or professional degree, compared with approximately $55,000 for those with a high school education.

All three models performed similarly, with test R² near 0.32, MAE near $21,126, and RMSE near $27,576. Ridge Regression had the lowest RMSE, but its advantage over Multiple Linear Regression was negligible. The models explain about 32% of salary variation in the test data.
