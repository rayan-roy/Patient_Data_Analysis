# Healthcare Informatics and Business Intelligence Analyst Assignment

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

## Data Transformations Steps
This is a high level steps for the data transformation work I did. More details can be found on the Jupyter Notebook. I have added docstring for a brief overview in the Jupyter notebook as well as additional annotation on the code that I was implementing.

### Step 1: Data Transformation