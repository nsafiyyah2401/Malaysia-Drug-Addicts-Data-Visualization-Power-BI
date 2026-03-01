# 🇲🇾 Malaysia Drug Addicts Dashboard (Power BI)

## 📊 Overview

This project presents an interactive Power BI dashboard analyzing drug addiction statistics in Malaysia using official public datasets from **data.gov.my**.

The dashboard integrates four datasets:

- `drug_addicts_age`
- `drug_addicts_drugtype`
- `drug_addicts_education`
- `drug_addicts_occupation`

The report provides insights into:

- Total drug addicts by year
- Year-over-year percentage change
- Peak year
- Top state with highest cases
- Dominant drug type
- Distribution by age group
- Distribution by education level
- Distribution by occupation

---

## 🗂 Data Source

Data obtained from:

**https://data.gov.my**

All datasets are official Malaysian government open data.

---

## 🔄 ETL Process (Extract, Transform, Load)

### **1️⃣ Extract**

- Imported four CSV datasets into Power BI.
- Verified and corrected data types (Date, Whole Number, Text).
- Ensured consistency across all tables.

---

### **2️⃣ Transform (Power Query)**

All transformations were performed in **Power Query Editor**.

#### ✔ Unpivoting Drug Types

The `drug_addicts_drugtype` dataset was originally in wide format, where each drug type was stored as a separate column.

To enable dynamic aggregation and ranking:

- Selected non-drug columns (`date`, `state`)
- Used **Unpivot Other Columns**
- Converted wide format into long format:

| date | state | DrugType | Addicts |

This allows:
- Dynamic calculation of dominant drug
- Flexible ranking
- Future scalability if new drug types are added

---

#### ✔ Removed Redundant Total Column

After unpivoting, the `total` column was removed to prevent duplication issues.

Totals are calculated dynamically using:
Total Addicts = SUM(Addicts)

---

#### ✔ Date Handling

- Confirmed `date` columns are properly formatted as **Date type**
- Extracted Year using:
Year = YEAR([Date])


---

### **3️⃣ Data Modeling (Star Schema Design)**

To ensure Year and State slicers filter all visuals correctly, a proper dimensional model was implemented.

Two dimension tables were created:

---

### 🗓 **DateTable**
DateTable =
ADDCOLUMNS(
CALENDAR(
MIN(drug_addicts_age[date]),
MAX(drug_addicts_age[date])
),
"Year", YEAR([Date])
)

Purpose:
- Centralized time filtering
- Enables Year slicer to control all fact tables

---

### 📍 **StateTable**
StateTable =
DISTINCT(
UNION(
SELECTCOLUMNS(drug_addicts_age, "State", drug_addicts_age[state]),
SELECTCOLUMNS(drug_addicts_occupation, "State", drug_addicts_occupation[state]),
SELECTCOLUMNS(drug_addicts_education, "State", drug_addicts_education[state]),
SELECTCOLUMNS(drug_addicts_drugtype, "State", drug_addicts_drugtype[state])
)
)


Purpose:
- Centralized state filtering
- Ensures State slicer affects all visuals

---

### 📌 Final Model Structure

**Fact Tables:**
- Drug Addicts by Age
- Drug Addicts by Drug Type
- Drug Addicts by Education
- Drug Addicts by Occupation

**Dimension Tables:**
- DateTable
- StateTable

This star schema ensures:

- Clean one-to-many relationships
- No duplicate slicer values
- Consistent filtering behavior
- Scalable and maintainable model

---

## 📈 Key Measures Created

- **Total Addicts**
- **Peak Year**
- **Peak Year Total**
- **% Change vs Prior Year**
- **Top State**
- **Dominant Drug**
- **Dominant Drug Total**

Example DAX:
% Change Latest Year =
VAR LatestYear =
MAXX(ALL(drug_addicts_age), drug_addicts_age[Year])

VAR CurrentYearTotal =
CALCULATE(
SUM(drug_addicts_age[Addicts]),
drug_addicts_age[Year] = LatestYear
)

VAR PreviousYearTotal =
CALCULATE(
SUM(drug_addicts_age[Addicts]),
drug_addicts_age[Year] = LatestYear - 1
)

RETURN
DIVIDE(
CurrentYearTotal - PreviousYearTotal,
PreviousYearTotal
)


---

## 🎨 Dashboard Features

- Interactive Year slicer
- Interactive State slicer
- KPI cards
- Line chart (trend over time)
- Bar charts (education & jobs)
- Pie chart (age distribution)
- Dynamic dominant drug detection
- Year-over-Year percentage comparison

---

## 🧠 Key Insights

- Peak year recorded: 2019
- Dominant drug: Amphetamine-type stimulants (ATS)
- Certain states consistently record higher cases
- Clear distribution trends across education and occupation categories

---

## 🛠 Tools Used

- Power BI
- Power Query
- DAX
- Star Schema Modeling

---

## 📌 Project Significance

This project demonstrates practical Business Intelligence skills including:

- Data cleaning and transformation
- Dimensional modeling
- Advanced DAX calculations
- Interactive dashboard design
- Analytical storytelling using real-world government data
