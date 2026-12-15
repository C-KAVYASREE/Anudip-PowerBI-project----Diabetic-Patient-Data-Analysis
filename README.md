# 🩺 Diabetic Patient Dashboard – Power BI

## 📌 Project Overview

The **Diabetic Patient Dashboard** is an interactive data visualization project developed using Microsoft Power BI to analyze patient health measurements and diabetes prevalence.

The project uses the **Pima Indians Diabetes Database**, consisting of 768 patient records, to identify patterns and trends in diabetes across different age groups and BMI categories.

The dashboard provides meaningful insights through KPI cards, charts, and interactive slicers, helping healthcare professionals understand diabetes prevalence among different patient groups and supporting better screening and awareness planning.

## 🎯 Project Objectives

- Clean and preprocess the diabetes dataset.
- Analyze the distribution of diabetic and non-diabetic patients.
- Calculate key performance indicators (KPIs).
- Compare diabetes prevalence across age groups and BMI categories.
- Visualize average glucose, BMI, and blood pressure measurements.
- Develop an interactive dashboard with dynamic filtering.

## 📂 Dataset Description

**Dataset:** Pima Indians Diabetes Database

**Source:** National Institute of Diabetes and Digestive and Kidney Diseases (NIDDK)

- Total Records: 768
- Total Columns: 9
- Population: Women aged 21 and above of Pima Indian heritage.
- Target Variable: `Outcome`

### Dataset Attributes

| Attribute | Description |
|---|---|
| Pregnancies | Number of pregnancies |
| Glucose | Plasma glucose concentration |
| BloodPressure | Diastolic blood pressure |
| SkinThickness | Triceps skin fold thickness |
| Insulin | 2-hour serum insulin |
| BMI | Body Mass Index |
| DiabetesPedigreeFunction | Diabetes family history score |
| Age | Patient age |
| Outcome | 1 = Diabetic, 0 = Non-Diabetic |

## 🛠️ Technologies Used

- **Microsoft Power BI** – Dashboard development and visualization
- **Power Query** – Data cleaning and transformation
- **DAX (Data Analysis Expressions)** – Measures and calculated columns
- **Python** – Used through Power Query for CSV data import
- **CSV** – Dataset format

## 🔄 Data Preprocessing

The following preprocessing steps were performed:

1. Imported the diabetes dataset into Power BI.
2. Checked and assigned appropriate data types.
3. Checked for missing values and duplicate records.
4. Identified invalid zero values in Glucose, BloodPressure, SkinThickness, Insulin, and BMI.
5. Replaced invalid zeros with representative values:
   - Glucose: 117
   - BloodPressure: 72
   - SkinThickness: 30
   - Insulin: 125
   - BMI: 32
6. Created additional calculated columns for Age Group and BMI Category.

**Note:** Insulin was excluded from the analysis because it contained a large number of zero values.

## 📊 Dashboard Features

The dashboard includes the following visualizations:

- **KPI Cards:** Total Patients and Diabetes Prevalence.
- **Donut Chart:** Distribution of diabetic and non-diabetic patients.
- **Bar Chart:** Diabetes prevalence by BMI category.
- **Column Chart:** Number of diabetic patients by age group.
- **Line Chart:** Diabetes prevalence across age groups.
- **Clustered Column and Line Chart:** Comparison of average age, average BMI, and diabetes prevalence.
- **Scatter and Bar Charts:** Visualization of glucose, BMI, and blood pressure measurements.
- **Interactive Slicers:** Filtering based on glucose range, age group, BMI category, and gender field.

## 📐 DAX Calculations

Some of the important DAX measures used in this project are:

**1. Total Patients**
```dax
Total Patients = COUNTROWS('df')
```

**2. Diabetes Patients**
```dax
Diabetes Patients =
COUNTROWS(
    FILTER('df', 'df'[Outcome] = 1)
)
```

**3. Non-Diabetic Patients**
```dax
Non-Diabetic Patients =
COUNTROWS(
    FILTER('df', 'df'[Outcome] = 0)
)
```

**4. Diabetes Prevalence (%)**
```dax
Diabetes Prevalence (%) =
DIVIDE(
    COUNTROWS(FILTER('df', 'df'[Outcome] = 1)),
    COUNTROWS('df'),
    0
) * 100
```

**5. Age Group**
```dax
Age Group =
IF(
    'df'[Age] < 30, "Young",
    IF('df'[Age] <= 50, "Adult", "Senior")
)
```

**6. BMI Category**
```dax
BMI Category =
IF(
    'df'[BMI] < 18.5, "Underweight",
    IF(
        'df'[BMI] < 25, "Normal",
        IF('df'[BMI] < 30, "Overweight", "Obese")
    )
)
```

## 📈 Key Findings and Insights

The dashboard provides the following insights:

| Analysis | Result |
|---|---|
| Total Patients | 768 |
| Diabetic Patients
