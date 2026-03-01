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
