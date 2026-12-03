# Hotel Booking, Revenue & Cancellation Analytics

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-SQL%20Analytics-4169E1?logo=postgresql&logoColor=white)
![Excel](https://img.shields.io/badge/Microsoft%20Excel-Reporting-217346?logo=microsoftexcel&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)

An end-to-end data analytics project analyzing **87,389 cleaned hotel bookings** across City and Resort properties to uncover cancellation drivers, Average Daily Rate (ADR) pricing trends, booking seasonality, customer segment behavior, and country-wise demand.

---

## Business Problem

Hotel cancellations directly erode revenue and complicate capacity planning. This project builds a complete analytics workflow—from raw data cleaning and web scraping to SQL business queries, Excel pivot reporting, and an interactive Power BI dashboard—to answer:

- Which hotel type experiences the highest cancellation percentage?
- Which months drive peak booking volume and seasonality?
- How does Average Daily Rate (ADR) vary across customer segments?
- How does booking lead time relate to cancellation risk?
- Which countries contribute the highest volume of completed bookings?

---

## Pipeline Architecture

```mermaid
flowchart LR
    A["Raw Hotel Booking Data"] --> B["Python & Pandas\n(analysis.ipynb)\nCleaning & Feature Engineering"]
    B --> C["cleaned_dataset.csv\n(87,389 records)"]
    W["External Tourism Web Source"] --> S["Web Scraping\n(tourism_scraping.ipynb)\nRequests & BeautifulSoup"]
    S --> SC["scraped_data.csv"]
    C --> D["PostgreSQL\n(sql_queries.sql)\nBusiness KPI Queries"]
    C --> E["Microsoft Excel\n(analysis.xlsx)\nPivot Tables & Summaries"]
    C --> F["Power BI\n(dashboard.pbix)\nInteractive Executive Dashboard"]
```

---

## Workflow Stages

### 1. Data Cleaning & Feature Engineering (`analysis.ipynb`)
- Inspected schema, data types, missing values, and inconsistent records.
- Removed duplicate bookings to produce **87,389 clean records** (`cleaned_dataset.csv`).
- Engineered derived analytical fields:
  - `Total_Guests`
  - `Stay_Nights`
  - `Booking_Status`

### 2. Tourism Web Scraping (`tourism_scraping.ipynb`)
- Collected supplemental tourism data from an external web source using `requests`, `BeautifulSoup`, and `pandas`.
- Exported structured output to `scraped_data.csv`.

### 3. SQL Business Analysis (`sql_queries.sql`)
- Executed structured PostgreSQL queries answering core hospitality KPIs:
  1. Hotel type with the highest cancellation percentage
  2. Monthly booking volume trends
  3. Average ADR by customer type
  4. Lead time vs. cancellation relationship
  5. Top 5 countries by completed bookings

### 4. Excel Reporting (`analysis.xlsx`)
- Built pivot tables, hotel-wise and booking-status summaries, ADR and cancellation analyses, conditional formatting, and monthly booking trend views.

### 5. Power BI Interactive Dashboard (`dashboard.pbix`)
- Consolidated executive KPIs (total bookings, successful bookings, cancellation rate, average ADR, stay duration) alongside interactive visual breakdowns by month, hotel type, customer segment, country, and lead time.

---

## Key Findings

- **Dataset Scale**: 87,389 cleaned hotel booking records analyzed.
- **Property Mix**: City Hotel accounts for the larger share of total bookings compared to Resort Hotel.
- **Cancellation Behavior**: Cancellation rates differ meaningfully between City and Resort hotels.
- **Seasonality**: August exhibits peak booking volume.
- **Pricing by Segment**: Transient customers generate the highest Average Daily Rate (ADR).
- **Risk Indicator**: Booking lead time serves as a useful signal when evaluating cancellation risk.

---

## Tech Stack

| Category | Tools & Libraries |
|---|---|
| **Programming & Data Prep** | Python, Pandas, Jupyter Notebook |
| **Web Scraping** | Requests, BeautifulSoup |
| **Database & Querying** | PostgreSQL, pgAdmin |
| **Reporting & BI** | Microsoft Excel, Power BI |

---

## Installation & Usage

```bash
# 1. Clone the repository
git clone https://github.com/harikrishn-dev/hotel-booking-analysis.git
cd hotel-booking-analysis

# 2. Create and activate a virtual environment
python3 -m venv .venv
source .venv/bin/activate   # On Windows: .venv\Scripts\activate

# 3. Install Python dependencies
pip install -r requirements.txt

# 4. Launch Jupyter Notebook
jupyter notebook
```

- Open `analysis.ipynb` to review the data cleaning and exploratory analysis workflow.
- Open `tourism_scraping.ipynb` to inspect the web scraping script.
- Load `cleaned_dataset.csv` into PostgreSQL and run `sql_queries.sql` to reproduce the SQL KPIs.
- Open `analysis.xlsx` in Microsoft Excel or `dashboard.pbix` in Power BI Desktop to explore the interactive reports.

---

## Repository Structure

| File | Description |
|---|---|
| `analysis.ipynb` | Data cleaning, feature engineering, and exploratory analysis in Python/Pandas |
| `tourism_scraping.ipynb` | Web scraping notebook using Requests and BeautifulSoup |
| `cleaned_dataset.csv` | Cleaned dataset containing 87,389 hotel booking records |
| `scraped_data.csv` | Supplemental tourism data collected via web scraping |
| `sql_queries.sql` | PostgreSQL queries answering key business questions |
| `analysis.xlsx` | Excel workbook with pivot tables, summaries, and conditional formatting |
| `dashboard.pbix` | Interactive Power BI dashboard file |
| `Project_Summary_Stormbreaker.pdf` | Executive project summary document |
| `requirements.txt` | Python dependencies for running the notebooks |

---

## Team — Stormbreaker

- **S. Harikrishnaa** (Team Lead)
- **Gotham Kumar**
- **Hemanth**
