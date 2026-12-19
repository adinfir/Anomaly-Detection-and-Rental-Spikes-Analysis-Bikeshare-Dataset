# Bike Sharing Dataset — Anomaly Detection and Rental Spikes Analysis

## Project Overview

This project analyzes unusual daily bike rental patterns using the Bike Sharing Dataset. It applies the Interquartile Range (IQR) method to identify unusually low and high rental activity compared to the typical rental patterns within each month and year.

The analysis identifies Low Anomalies and High Anomalies, examines their characteristics across seasons, weather conditions, day categories, and user types, and explores how anomaly frequencies vary by month and year.

The goal is to understand unusual rental patterns and provide insights that can support demand monitoring, operational evaluation, and resource planning.

## Business Objectives

### Business Case 1: Identification of Low and High Rental Anomalies

**Objective:** Identify dates classified as Low Anomaly and High Anomaly based on daily bike rental patterns using the IQR method.

### Business Case 2: Characteristics of Anomalous Rental Dates

**Objective:** Examine the characteristics of anomalous dates across seasons, weather conditions, day categories, and user types to understand how unusual rental patterns are distributed across different conditions.

### Business Case 3: Anomaly Frequency by Month and Year

**Objective:** Analyze the frequency of Low Anomalies and High Anomalies by month and year to identify changes in unusual rental patterns throughout the 2011–2012 period.

## Dataset

The analysis uses the **Bike Sharing Dataset**, which contains daily bike rental records from the Capital Bikeshare system in Washington, D.C.

**Main Tables Used:**
- `day.csv` — Daily bike rental records, including rental counts, date information, seasonal indicators, weather conditions, holiday and working-day classifications, and user rental counts.

**Data Scope:**
- Period: 2011–2012
- Total Records: 731 daily observations
- Dataset: Daily bike rental data

## Tools & Technologies

- **Python** — Data analysis and processing
- **Pandas** — Data manipulation and aggregation
- **NumPy** — Numerical operations
- **Matplotlib** — Data visualization
- **Seaborn** — Statistical data visualization
- **Jupyter Notebook** — Interactive analysis environment
- **Tableau** — Dashboard development

## Analysis Workflow

1. **Import Libraries** — Import the required Python libraries for data analysis and visualization.
2. **Data Gathering** — Load the daily bike sharing dataset.
3. **Data Understanding** — Inspect the dataset structure, dimensions, data types, and descriptive statistics.
4. **Data Quality Assessment** — Check for missing values, duplicate records, and data type inconsistencies.
5. **Data Cleaning** — Convert the date column into the appropriate datetime format and ensure data consistency.
6. **Data Preparation** — Rename columns, transform categorical codes into readable labels, and prepare the data for anomaly detection and further analysis.
7. **Exploratory Data Analysis (EDA)** — Identify rental anomalies using the IQR method and examine their characteristics and frequency across different categories and periods.
8. **Key Insights** — Summarize the main findings from each business case.
9. **Business Implications** — Translate the findings into recommendations for monitoring rental demand and evaluating operational patterns.

## Key Findings

### Business Case 1: Identification of Low and High Rental Anomalies

- A total of **34 anomalous dates** were identified using the IQR method, consisting of **26 Low Anomalies** and **8 High Anomalies**.
- The most extreme Low Anomaly occurred on **October 29, 2012**, with only **22 rentals**.
- The highest High Anomaly occurred on **November 11, 2012**, with **6,852 rentals**.
- These results show that unusually low rental activity occurred more frequently than unusually high rental activity during the analysis period.

### Business Case 2: Characteristics of Anomalous Rental Dates

- Low Anomalies were most frequent during Fall and Winter, with **9 dates each**.
- High Anomalies occurred most frequently during Spring, with **5 dates**.
- All identified High Anomalies occurred under Clear weather conditions, while Low Anomalies were found under Clear, Mist / Cloudy, and Light Rain / Snow conditions.
- Most anomalous dates occurred during Non-Holiday periods, accounting for **33 of the 34 dates**.
- Average Casual and Registered Rentals were both higher on High Anomaly dates than on Low Anomaly dates.

### Business Case 3: Anomaly Frequency by Month and Year

- The total number of anomalous dates increased from **15 in 2011** to **19 in 2012**.
- In 2011, High Anomalies occurred most frequently in February, with **3 dates**.
- In 2012, Low Anomalies occurred most frequently in November, with **6 dates**.
- High Anomalies in 2012 occurred only once, in November.
- The distribution of Low and High Anomalies differed between the two years.

## Dashboard Preview

### Interactive Dashboard

**[View the Interactive Dashboard on Tableau Public](https://public.tableau.com/app/profile/adin4572/viz/AnomalyDetectionandRentalSpikesAnalysisBikeshareDataset/AnomalyDetectionandRentalSpikesAnalysisBikeshareDataset)**

### Dashboard Screenshot

![Anomaly Detection and Rental Spikes Analysis Dashboard](Dashboard/Anomaly_Detection_and_Rental_Spikes_Analysis_Bikeshare_Dataset.png)

## Business Implications

1. Monitor monthly rental anomalies to identify unusual changes in demand and support operational evaluation.
2. Investigate periods with frequent Low Anomalies, particularly November 2012, to understand the conditions associated with unusually low rental activity.
3. Monitor Low Anomalies and High Anomalies separately, as unusually low demand and unusually high demand may require different operational responses.
4. Consider seasonal, weather, and day-category patterns when evaluating anomalous rental dates, without assuming these factors directly cause the anomalies.
5. Compare anomaly frequencies across years to support demand monitoring and improve resource planning.

## Repository Structure

```text
Anomaly-Detection-and-Rental-Spikes-Analysis/
├── README.md
├── Anomaly Detection and Rental Spikes Analysis.ipynb
└── Dashboard/
    └── Anomaly_Detection_and_Rental_Spikes_Analysis_Bikeshare_Dataset.png
```

## Conclusion

This analysis identifies unusual daily bike rental patterns using the IQR method, distinguishing between Low Anomalies and High Anomalies. The results show that Low Anomalies occurred more frequently during the analysis period, while the characteristics and frequency of anomalies varied across seasons, weather conditions, day categories, and years.

These findings demonstrate the value of monitoring unusual rental activity and examining its distribution across different conditions to support operational evaluation and demand planning.

## Project Category

Data Analysis | Exploratory Data Analysis (EDA) | Business Intelligence

**Dataset:** [Bike Sharing Dataset — UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/275/bike+sharing+dataset)
