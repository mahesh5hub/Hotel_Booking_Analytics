# Hotel_Booking_Analytics
The pipeline follows the **Medallion Architecture (Bronze → Silver → Gold)** to ingest raw data, perform data cleaning and validation, and generate aggregated analytical datasets for reporting and dashboards.

The objective is to transform raw booking data into **clean, analysis-ready datasets** to uncover booking trends and revenue insights.

#  Architecture

This project follows the **Medallion Data Architecture**, commonly used in modern data platforms.

### Bronze Layer (Raw Data)
- Raw hotel booking dataset ingested directly into Snowflake
- Data stored without transformation
- Acts as the source layer for all downstream processing

### Silver Layer (Cleaned Data)
Data quality improvements applied:
- Data type conversion
- Email validation
- Removal of invalid booking dates
- Standardization of city and customer names
- Handling negative revenue values
- Cleaning inconsistent booking statuses

### Gold Layer (Business Analytics)
Aggregated datasets used for analytics and dashboards:
- Daily booking trends
- Revenue by hotel city
- Clean dataset for analysis

#  Tech Stack

- **Snowflake** – Cloud Data Warehouse  
- **SQL** – Data Transformation and Analysis  
- **GitHub** – Version Control  
- **Medallion Architecture** – Bronze / Silver / Gold Data Pipeline

---

#  Data Pipeline Workflow

## 1️⃣ Data Ingestion

The hotel booking dataset is loaded into Snowflake using:

- File Format
- External Stage
- COPY INTO command

### Create Database

```sql
CREATE DATABASE HOTEL_DB;
```

### Create File Format

```sql
CREATE OR REPLACE FILE FORMAT FF_CSV
TYPE = 'CSV'
FIELD_OPTIONALLY_ENCLOSED_BY = '"'
SKIP_HEADER = 1
NULL_IF = ('NULL','null','');
```

### Create Stage

```sql
CREATE OR REPLACE STAGE STG_HOTEL_BOOKING
FILE_FORMAT = FF_CSV;
```

---

# 🥉 Bronze Layer – Raw Data

Table:

```
BRONZE_HOTEL_BOOKING
```

Stores **raw hotel booking data** exactly as ingested.

Example columns:

- booking_id  
- hotel_id  
- hotel_city  
- customer_id  
- customer_name  
- customer_email  
- check_in_date  
- check_out_date  
- room_type  
- num_guests  
- total_amount  
- currency  
- booking_status  

### Load Data into Bronze Table

```sql
COPY INTO BRONZE_HOTEL_BOOKING
FROM @STG_HOTEL_BOOKING
FILE_FORMAT = (FORMAT_NAME = 'FF_CSV')
ON_ERROR = 'CONTINUE';
```

---

# 🔍 Data Quality Checks

Before transforming the dataset, several **validation checks** are performed.

### Invalid Email Check

```sql
SELECT customer_email
FROM BRONZE_HOTEL_BOOKING
WHERE NOT (customer_email LIKE '%@%.%')
OR customer_email IS NULL;
```

### Negative Revenue Check

```sql
SELECT total_amount
FROM BRONZE_HOTEL_BOOKING
WHERE TRY_TO_NUMBER(total_amount) < 0;
```

### Invalid Date Check

```sql
SELECT check_in_date, check_out_date
FROM BRONZE_HOTEL_BOOKING
WHERE TRY_TO_DATE(check_out_date) < TRY_TO_DATE(check_in_date);
```

---

# 🥈 Silver Layer – Cleaned Data

Table:

```
SILVER_HOTEL_BOOKING
```

This layer stores **cleaned and standardized booking data**.

Transformations performed:

- Converted string dates to **DATE datatype**
- Converted numeric columns to **INTEGER / FLOAT**
- Standardized city and customer names
- Cleaned email values
- Corrected booking status values
- Removed invalid date records
- Converted negative revenue values

Example transformation:

```sql
CASE
WHEN customer_email LIKE '%@%.%'
THEN LOWER(TRIM(customer_email))
ELSE NULL
END
```

---

# 🥇 Gold Layer – Business Analytics

The Gold layer contains **analytics-ready datasets** used for reporting and dashboards.

---

## Daily Booking Metrics

Table:

```
GOLD_AGG_DAILY_BOOKING
```

Provides:

- Total bookings per day
- Total revenue per day

```sql
SELECT
check_in_date AS date,
COUNT(*) AS total_booking,
SUM(total_amount) AS total_revenue
FROM SILVER_HOTEL_BOOKING
GROUP BY check_in_date
ORDER BY date;
```

---

## Revenue by Hotel City

Table:

```
GOLD_AGG_HOTEL_CITY_SALES
```

```sql
SELECT
hotel_city,
SUM(total_amount) AS total_revenue
FROM SILVER_HOTEL_BOOKING
GROUP BY hotel_city
ORDER BY total_revenue DESC;
```

---

## Clean Booking Dataset

Table:

```
GOLD_BOOKING_CLEAN
```

This dataset can be used for:

- Business analytics
- Dashboard creation
- Further SQL analysis

---

# 📊 Example Business Insights

Using the Gold layer datasets we can answer questions like:

- Which hotel cities generate the highest revenue?
- What are the daily booking trends?
- How many bookings occur per day?
- What is the overall hotel revenue performance?

---

# 📁 Project Structure

```
hotel-booking-snowflake-project
│
├── README.md
├── sql
│   └── hotel_booking_pipeline.sql
│
├── dataset
│   └── hotel_booking.csv
│
├── dashboard
│   └── hotel_booking_dashboard.png
```

---

# 🎯 Key Learning Outcomes

This project demonstrates:

- Building a **data pipeline in Snowflake**
- Implementing **Bronze → Silver → Gold architecture**
- Performing **data cleaning using SQL**
- Creating **aggregated datasets for analytics**
- Applying **data validation and quality checks**

---
