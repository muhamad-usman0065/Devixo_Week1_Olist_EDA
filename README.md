# Olist Brazilian E-Commerce – Exploratory Data Analysis (EDA)

## Project Overview

This project performs Exploratory Data Analysis (EDA) on the Olist Brazilian E-Commerce Public Dataset as part of the **Devixo Solutions Data Science Internship – Week 1, Task 01**.

The objective is to explore e-commerce data, identify data quality issues, analyze customer and order patterns, visualize important trends, and extract meaningful business insights.

## Project Objectives

- Understand the structure and characteristics of the datasets.
- Identify missing values, duplicate records, and invalid values.
- Clean and preprocess data for analysis.
- Analyze numerical and categorical features.
- Identify potential outliers using the IQR method.
- Explore relationships between numerical variables using correlation analysis.
- Create meaningful data visualizations.
- Generate business insights and practical recommendations.

## Dataset Information

**Dataset:** Olist Brazilian E-Commerce Public Dataset

**Source:** [Kaggle – Olist Brazilian E-Commerce Public Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

Seven CSV files were selected for this project:

| Dataset | Records |
|---|---:|
| Orders | 99,441 |
| Order Items | 112,650 |
| Customers | 99,441 |
| Products | 32,951 |
| Payments | 103,886 |
| Reviews | 99,224 |
| Category Translation | 71 |

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Visual Studio Code

## Project Structure

```text
Devixo_Week1_Olist_EDA/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   └── 01_olist_ecommerce_eda.ipynb
│
├── figures/
│   ├── visualizations/
│   └── screenshots/
│
├── reports/
│   ├── Olist_Ecommerce_EDA_Report.docx
│   └── Olist_Ecommerce_EDA_Report.pdf
│
├── README.md
└── requirements.txt
```

## Analysis Performed

### 1. Data Understanding
- Loaded and inspected seven CSV datasets.
- Examined dataset dimensions, columns, and data types.
- Generated descriptive statistics.

### 2. Data Cleaning
- Checked missing values.
- Identified duplicate records.
- Converted date columns into datetime format.
- Checked potentially invalid numerical values.

### 3. Feature Analysis
- Analyzed numerical and categorical variables.
- Examined distributions and descriptive statistics.
- Identified potential outliers using the IQR method.

### 4. Correlation Analysis
- Aggregated order-level information to avoid incorrect many-to-many joins.
- Calculated correlations between total price, freight, payment value, and item count.
- Created a correlation heatmap.

### 5. Data Visualization
Created 12 visualizations covering:

- Order status distribution
- Monthly orders trend
- Monthly sales trend
- Payment methods distribution
- Top 10 product categories
- Top 10 customer states
- Review score distribution
- Product price distribution
- Freight value distribution
- Product price vs freight scatter plot
- Monthly average delivery time
- Payment methods share

## Key Business Insights

1. Delivered orders represent the largest share of order records.
2. A total of 625 orders were canceled and 609 were unavailable.
3. Product prices show a right-skewed distribution.
4. Freight values vary significantly across orders.
5. São Paulo has the highest customer record count.
6. Credit cards account for approximately 73.9% of payment records.
7. The average review score is approximately 4.09 out of 5.
8. Total product price and payment value show a very strong positive correlation of 0.996.

## Business Recommendations

- Improve delivery performance and monitor delivery delays.
- Strengthen inventory management to reduce unavailable and canceled orders.
- Analyze actual category-wise sales before making inventory decisions.
- Maintain a reliable credit card payment experience.
- Investigate low customer review scores.
- Review unusually high shipping costs.
- Explore opportunities to expand into less-represented customer regions.

## How to Run the Project

### 1. Clone the Repository

```bash
git clone https://github.com/muhamad-usman0065/Devixo_Week1_Olist_EDA.git
```

### 2. Open the Project Folder

```bash
cd Devixo_Week1_Olist_EDA
```

### 3. Install Required Libraries

```bash
pip install -r requirements.txt
```

### 4. Open the Notebook

Open the following notebook in Jupyter Notebook or Visual Studio Code:

```text
notebooks/01_olist_ecommerce_eda.ipynb
```

### 5. Run the Notebook

Run the notebook cells sequentially to reproduce the analysis and visualizations.

**Note:** The original Olist CSV files must be placed inside the `data/raw/` directory before running the notebook.

## Project Deliverables

- Jupyter Notebook containing the complete EDA.
- Selected original CSV datasets.
- 12 data visualization images.
- Code and analysis screenshots.
- Final project report in PDF format.

## Internship Information

**Organization:** Devixo Solutions  
**Domain:** Data Science  
**Program:** Data Science Internship  
**Task:** Week 1 – Task 01: Exploratory Data Analysis

## Author

**Muhammad Usman**
