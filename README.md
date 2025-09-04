# Task 02 - Data Cleaning & Exploratory Data Analysis (EDA)

Internship: Data Science Internship at SkillCraft Technology  
Intern: Ishika Arora  

## 🎯 Objective
The goal of this task is to perform **data cleaning** and **exploratory data analysis (EDA)** on the Titanic dataset to identify missing values, handle them appropriately, and uncover meaningful insights about passenger survival patterns.

## 📂 Dataset
Source: [Kaggle Titanic Dataset](https://www.kaggle.com/c/titanic/data)  
File Used: `train.csv`  
Data contains passenger details such as Age, Sex, Passenger Class, Fare, and Survival status.

---

## ⚙️ Approach
1. Data Cleaning
   - Handled missing values in `Age`, `Embarked`, and `Fare`.  
   - Dropped `Cabin` column due to too many missing values.  

2. Exploratory Data Analysis (EDA)
   - Survival count (overall distribution).  
   - Survival by **gender**.  
   - Survival by **passenger class**.  
   - Age distribution of passengers.  
   - Correlation heatmap of numeric variables.  

3. Visualizations
   - Countplots and histograms with Seaborn & Matplotlib.  
   - Heatmap to analyze relationships between variables.  

## 📝 Insights
- Women had significantly higher survival rates compared to men.  
- 1st class passengers had a higher survival probability compared to 2nd and 3rd class.  
- Most passengers were between 20–40 years old.  
- Correlation shows survival is strongly influenced by gender and passenger class.  
