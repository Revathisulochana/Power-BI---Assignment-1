# 📊 Power BI Data Import & Transformation Practice

## 📖 Project Overview

This project demonstrates essential **Power BI** data import, cleaning, transformation, aggregation, and data modeling techniques using three CSV datasets. The objective was to prepare raw data for reporting by leveraging **Power Query Editor** to perform real-world ETL (Extract, Transform, Load) operations and establish a robust data model for business analysis.

---

## 📁 Datasets Used

- 📄 List of Orders.csv
- 📄 Order Details.csv
- 📄 Sales Target.csv

---

## 🚀 Tasks Performed

### 1️⃣ Data Import

- Imported **List of Orders.csv** into Power BI Desktop.
- Opened the dataset using **Transform Data** in Power Query Editor.
- Imported **Order Details.csv** and **Sales Target.csv** into Power Query Editor.

---

### 2️⃣ Data Cleaning & Transformation

Performed the following transformations:

- Restricted the **List of Orders** table to the first **500 rows**.
- Converted **Order Date** to the **Date** data type.
- Changed **Amount** and **Target** columns to **Fixed Decimal Number**.
- Formatted **CustomerName** to **Proper Case** for consistent capitalization.

---

### 3️⃣ Custom Columns

#### 📍 Location Column

Created a **Location** column by combining:

- City
- State

**Format**

```
City, State
```

**Example**

```
Chennai, Tamil Nadu
```

#### 📈 Profit Margin

Created a **Profit Margin** column using:

```
Profit Margin = Profit / Amount
```

Formatted the result as a **Percentage**.

---

### 4️⃣ Conditional Column

Created a **Profit Status** column using the following conditions:

| Profit Condition | Profit Status |
|------------------|--------------|
| Profit < 0 | Loss |
| Profit = 0 | Break-Even |
| Profit > 0 | Profit |

---

### 5️⃣ Merge Queries

Merged the following tables:

- **List of Orders**
- **Order Details**

Using:

- **Order ID**

The merged query was renamed to:

```
Orders Data
```

---

### 6️⃣ Duplicate Handling

Performed data quality checks by:

- Identifying duplicate records.
- Removing unnecessary duplicate rows based on appropriate business rules while preserving valid transactional data.

---

### 7️⃣ Sorting & Filtering

Applied data organization techniques by:

- Sorting **Orders Data** by **Order Date** in **Descending Order**.
- Filtering records to analyze orders from **Tamil Nadu**.

---

### 8️⃣ Grouping & Aggregation

#### 📊 Order Details (Duplicated)

Performed the following aggregations:

- Count of **Order ID**
- Average **Profit** by **Category**
- Total **Amount** by **Sub-Category**

#### 🎯 Sales Target (Duplicated)

Aggregated:

- Total **Target** by **Month of Order Date**

---

### 9️⃣ Data Modeling

Created relationships using **Model View**.

| Table | Related Table | Relationship |
|-------|---------------|-------------|
| List of Orders | Order Details | Order ID |
| Order Details | Sales Target | Category |

<img width="863" height="326" alt="image" src="https://github.com/user-attachments/assets/4f5bb78a-276a-4bba-b28e-a2b3ef13a613" />


# Verified relationships using **Manage Relationships** to ensure:

- ✅ Active relationships
- ✅ Correct relationship definitions
- ✅ Appropriate cardinality
- ✅ Proper cross-filter direction
- <img width="607" height="230" alt="image" src="https://github.com/user-attachments/assets/addd7ed2-3dd0-4166-bdfb-42576f7689e6" />


---

## 🛠 Power BI Features Used

- Power BI Desktop
- Power Query Editor
- Transform Data
- Data Type Conversion
- Merge Queries
- Custom Columns
- Conditional Columns
- Group By
- Aggregation
- Sorting
- Filtering
- Remove Duplicates
- Data Modeling
- Manage Relationships

---

## 🎯 Skills Demonstrated

- Data Import
- Data Cleaning
- Data Transformation
- ETL (Extract, Transform, Load)
- Data Preparation
- Query Merging
- Custom Calculations
- Conditional Logic
- Data Aggregation
- Data Modeling
- Relationship Management
- Power Query
- Business Data Preparation

---

## 💻 Tools Used

- Microsoft Power BI Desktop
- Power Query Editor
- CSV Files

---

- 📌 Imported Data
- 📌 Power Query Transformations
- 📌 Merge Queries
- 📌 Custom Columns
- 📌 Conditional Columns
- 📌 Group By Operations
- 📌 Data Model Relationships

---

## 📚 Learning Outcomes

Through this project, I gained practical experience in:

- Importing and managing multiple datasets
- Cleaning and transforming raw data
- Creating calculated and conditional columns
- Merging queries using common keys
- Removing duplicate records
- Performing grouping and aggregations
- Building relationships between tables
- Designing a clean and scalable Power BI data model
- Preparing data for interactive dashboards and business reporting

---

## 📌 Conclusion

This project strengthened my understanding of **Power BI's data preparation and modeling workflow** by applying real-world ETL techniques using **Power Query Editor**. The cleaned, transformed, and well-structured data model is optimized for building interactive dashboards and generating meaningful business insights.

---
