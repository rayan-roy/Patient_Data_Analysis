# Healthcare Informatics and Business Intelligence Analyst Assignment

## Link to Notebook:
https://github.com/rayan-roy/Patient_Data_Analysis/blob/main/Python%20Analysis.ipynb

## Overview

The goal of this project is to processes healthcare enrollment and outpatient visit data to generate analytical insights. The solution transforms monthly enrollment data into continuous enrollment periods and aggregates outpatient visit metrics within those periods.

---

## Objective

Create a single CSV file (`result.csv`) containing the following 5 fields:
1. `patient_id` (Primary Key)
2. `enrollment_start_date` (Primary Key)
3. `enrollment_end_date` (Primary Key)
4. `ct_outpatient_visits`
5. `ct_days_with_outpatient_visit`

---

## Operating system and package version
- MacOS
- numpy==2.3.2
- pandas
- datetime

---

## Setup for code reproduction
Install the relevant packages mentioned above

```
git clone https://github.com/rayan-roy/Patient_Data_Analysis.git
cd Patient_Data_Analysis
```
---

## Data Sources
1. Patient Enrollment Data: [URL](https://docs.google.com/spreadsheets/d/1nry5xBNR45TsrHKt0u1wBj7LFtrS7aN9M2O_Jb5tSvw)
2. Outpatient Visits Data: [URL](https://docs.google.com/spreadsheets/d/1OVLFbEYaPlw0wqY01NBlLg9TneuImg6y0VLESvGQSNc)

---

## Data Transformations + aggregatation Steps
This is a high level steps for the data transformation and aggregation work I did. More details can be found on the Jupyter Notebook. I have added docstring for a brief overview in the Jupyter notebook as well as additional annotation on the code that I was implementing.

### Step 1: Data Transformation
1. Load the monthly enrollment data and then convert month_year to datetime format.
2. Calculate the month start/end date. 
3. For each patient, identify continuous enrollment periods by checking if months are consecutive (no gaps)
4. Group consecutive months into single enrollment periods with start and end dates
5. Save the transformed data in `patient_enrollment_span.csv`. The final result can be found [here](https://github.com/rayan-roy/Patient_Data_Analysis/blob/feature/analysis/patient_enrollment_span.csv). Please download it to view the data.

**Question 1**: Report the number of rows in `patient_enrollment_span.csv`.

**Answer 1: The number of rows in `patient_enrollment_span.csv` is 3105**

---

### Step 2: Data Aggregation
1. Read the patient enrollment span data (from Step 1) and outpatient visits data.
2. Then I made sure all date columns are in datetime format.
3. Now, for each enrollment period:
    1. I found all visits that occurred within that time frame
    2. I calculated the `ct_outpatient_visits` which is sum of all visit counts
    3. I calculated the `ct_days_with_outpatient_visit` which is the count of distinct days with visits
4. Create the final dataset with all 5 required fields and export the result in `result.csv`. The data can be found [here](https://github.com/rayan-roy/Patient_Data_Analysis/blob/feature/analysis/result.csv). Please download it to view the data.

**Question 2:** Report the number of distinct values of `ct_days_with_outpatient_visit` in
`result.csv`.

**Answer 2: The number of distinct values of `ct_days_with_outpatient_visit` is 33**
