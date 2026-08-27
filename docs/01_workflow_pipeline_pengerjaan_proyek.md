````markdown
# Marketing Campaign Analytics — Data Modeling & Dashboard Architecture

## 1. Project Architecture

```text
Raw CSV
   ↓
Python
(Pandas + NumPy)
   ↓
Data Cleaning
   ↓
Feature Engineering
   ↓
Scikit-learn
(Customer Segmentation / ML)
   ↓
Customer_Analytics
   ↓
Power BI
   ↓
Semantic Model
   ↓
Dashboard
   ↓
Business Insights & Recommendations
````

---

## 2. Data Processing

### Python

Tools:

* Pandas
* NumPy
* Scikit-learn
* Matplotlib

Processes:

* Data loading
* Data profiling
* Missing value checking
* Duplicate checking
* Data type validation
* Outlier detection
* Data cleaning
* Feature engineering
* Exploratory Data Analysis (EDA)
* Customer segmentation
* Campaign response analysis
* Visualization

---

## 3. Analytical Dataset

### Customer_Analytics

**Grain:**
One row represents one customer.

Dataset contains:

* Customer_ID
* Demographic attributes
* Income
* Age
* Customer tenure
* Recency
* Purchase frequency
* Total spending
* Deal ratio
* Product preference
* Campaign response
* RFM metrics
* Customer segment

> `Customer_Analytics` is a customer-level analytical table rather than a traditional transaction fact table because each row represents one customer.

---

## 4. Power BI Data Model

A simple dimensional model is sufficient because the dataset is relatively small.

```text
                    Dim_Customer
                         │
                         │
                         ▼
Dim_Date ─────── Customer_Analytics ─────── Dim_Campaign
                         │
                         │
                         ▼
                    Dim_Segment
```

### Customer_Analytics

Main analytical table containing:

* Customer_ID
* Income
* Recency
* Total_Spending
* Purchase_Frequency
* Deal_Ratio
* Campaign_Response
* RFM_Score
* Segment_ID

### Dim_Customer

Customer descriptive attributes:

* Customer_ID
* Education
* Marital_Status
* Age_Group
* Income_Group

### Dim_Date

Date attributes:

* Date
* Year
* Quarter
* Month
* Month_Name

### Dim_Campaign

Campaign information:

* Campaign_ID
* Campaign_Name
* Response

### Dim_Segment

Customer segmentation:

* Segment_ID
* Segment_Name
* Segment_Description

---

## 5. Why Use Data Modeling?

The star-schema approach is not primarily required to make this dataset faster because the dataset is relatively small.

The main benefits are:

* Cleaner data structure
* Clear table relationships
* Easier DAX development
* Better scalability
* Easier maintenance
* More professional BI architecture
* Easier expansion for future analysis

Avoid creating too many tables just to make the project look like an enterprise system.

---

## 6. Power BI Dashboard

### Dashboard 1 — Executive Overview

KPIs:

* Total Customers
* Total Spending
* Average Customer Value
* Campaign Response Rate
* Average Purchase Frequency
* Average Recency

Visuals:

* Customer Segment Distribution
* Campaign Performance
* Customer Value Distribution
* Spending Trend / Distribution

---

### Dashboard 2 — Customer Segmentation

Analysis:

* Customer Segment
* Customer Count
* Total Spending
* Average Spending
* Average Recency
* Purchase Frequency

Example segments:

* Premium Active
* Premium At-Risk
* Price-Sensitive Active
* Dormant

---

### Dashboard 3 — Campaign Performance

KPIs:

* Campaign Acceptance Rate
* Customers Responded
* Response Rate
* Campaign Contribution

Analysis:

* Campaign performance comparison
* Response by customer segment
* Response by income group
* Response by age group
* Response by customer value

---

### Dashboard 4 — Customer Behavior

Analysis:

* Purchase frequency
* Product preference
* Deal usage
* Recency
* Customer tenure
* Income
* Spending behavior

---

### Dashboard 5 — Business Recommendations

Translate analysis into actionable decisions:

* Which customer segments should be prioritized?
* Which campaign performs best?
* Which customers are at risk?
* Which segments generate the highest spending?
* Which customers are price-sensitive?
* Which campaign should receive more resources?
* Which customer groups need retention campaigns?

---

## 7. Final Technology Stack

### Data Preparation & Analytics

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib

### Data Modeling

* Power BI
* Star Schema / Dimensional Modeling
* DAX

### Visualization

* Power BI

### Documentation

* Markdown (`.md`)
* README
* Data Dictionary
* Data Model Documentation
* Business Insights Documentation

---

## 8. Recommended Project Structure

```text
marketing-campaign-analytics/
│
├── data/
│   └── customer_personality.csv
│
├── notebooks/
│   ├── 01_data_cleaning.ipynb
│   ├── 02_eda.ipynb
│   └── 03_customer_segmentation.ipynb
│
├── data_processed/
│   └── customer_analytics.csv
│
├── powerbi/
│   └── marketing_campaign_dashboard.pbix
│
├── docs/
│   ├── data_dictionary.md
│   ├── data_model.md
│   └── business_insights.md
│
└── README.md
```

---

# di setiap step harus ada Tujuan, menggunakan file .md

- Tujuan
- Input
- Proses Analisis
- Temuan
- Output
- Kesimpulan

## 9. Final End-to-End Workflow

Customer Personality Dataset
          ↓
     Python / Pandas
          ↓
     Data Profiling
          ↓
     Data Cleaning
          ↓
   Feature Engineering
          ↓
          EDA
   ┌──────┴──────┐
   ↓             ↓
Pandas/NumPy   Matplotlib
   └──────┬──────┘
          ↓
   Scikit-learn
          ↓
Customer Segmentation
      / ML Analytics
          ↓
   Customer_Analytics
          ↓
      Power BI
          ↓
    Data Modeling
          ↓
     DAX Measures
          ↓
      Dashboard
          ↓
   Business Insights
          ↓
Recommendations
   & Action Plan

## 10. Project Objective

The project demonstrates an end-to-end **Marketing Campaign Analytics workflow**, starting from raw customer data preparation and exploratory analysis using Python, followed by customer segmentation and analytical modeling with Scikit-learn, and ending with a dimensional Power BI model, interactive dashboard, business insights, and actionable marketing recommendations.

```
```
