# Customer Shopping Behavior Analysis

## Overview

This project analyzes customer shopping behavior using Python, MySQL, and Power BI. The objective is to uncover customer purchasing patterns, product preferences, and key business insights through data analysis and visualization.

The project covers the complete data analytics workflow, including data loading, exploratory data analysis (EDA), data cleaning, SQL-based analysis, dashboard development, and business reporting.

---

## Dataset

The dataset contains customer shopping information, including:

* Customer demographics
* Product categories
* Purchase amounts
* Review ratings
* Payment methods
* Purchase frequency
* Discounts and promotions

The data was used to identify trends, customer preferences, and sales insights.

---

## Tools & Technologies

* **Python**

  * Pandas
  * NumPy
  * Matplotlib
  * Seaborn

* **MySQL**

  * Data storage
  * Business analysis using SQL queries

* **Power BI**

  * Interactive dashboard creation
  * KPI visualization

* **Gamma**

  * Presentation creation

* **Microsoft PowerPoint**

  * Final project presentation

---

## Project Workflow

### 1. Data Loading

* Imported dataset into Python using Pandas.
* Examined dataset structure and data types.

### 2. Exploratory Data Analysis (EDA)

Performed:

* Descriptive statistics
* Missing value analysis
* Distribution analysis
* Category-wise analysis
* Customer behavior exploration

### 3. Data Cleaning

* Removed duplicate records
* Handled missing values
* Corrected data formats
* Standardized column names

### 4. SQL Analysis

Loaded cleaned data into MySQL and executed SQL queries to:

* Identify top-selling products
* Analyze customer spending
* Calculate average ratings
* Compare category performance
* Generate business insights

### 5. Power BI Dashboard

Built an interactive dashboard featuring:

* Total Sales
* Total Customers
* Average Review Rating
* Product Category Analysis
* Purchase Frequency Trends
* Customer Segmentation
* Sales Performance KPIs

### 6. Reporting & Presentation

* Created a business report summarizing key findings.
* Designed a presentation using Gamma.
* Exported final presentation for stakeholder communication.

---

## Dashboard Highlights

The Power BI dashboard provides:

* Executive summary view
* Product performance analysis
* Customer purchasing behavior
* Sales and revenue trends
* Interactive filters and slicers

---

## Key Results

Some major insights discovered:

* Identified highest-performing product categories.
* Analyzed customer purchasing patterns.
* Determined products with the highest ratings.
* Evaluated spending behavior across customer segments.
* Highlighted opportunities for improving sales performance.

---

## Project Structure

```text
Customer-Shopping-Behavior-Analysis/
│
├── data/
│   ├── raw_data.csv
│   └── cleaned_data.csv
│
├── notebooks/
│   └── EDA_and_Data_Cleaning.ipynb
│
├── sql/
│   └── analysis_queries.sql
│
├── dashboard/
│   └── PowerBI_Dashboard.pbix
│
├── reports/
│   ├── Business_Report.pdf
│   └── Presentation.pptx
│
└── README.md
```

---

## How to Run

### Python Analysis

1. Clone the repository.

```bash
git clone https://github.com/yourusername/customer-shopping-behavior-analysis.git
```

2. Install required packages.

```bash
pip install pandas numpy matplotlib seaborn
```

3. Run the Jupyter Notebook.

```bash
jupyter notebook
```

### MySQL Analysis

1. Create a database in MySQL.
2. Import the cleaned dataset.
3. Execute the SQL queries provided in the `sql` folder.

### Power BI Dashboard

1. Open the `.pbix` file in Power BI Desktop.
2. Refresh the data source if required.
3. Explore the interactive dashboard.

---

## Conclusion

This project demonstrates an end-to-end Data Analytics workflow, combining Python, SQL, and Power BI to transform raw customer shopping data into actionable business insights. It showcases skills in data cleaning, analysis, visualization, dashboard development, and business reporting.
