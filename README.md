# E-Commerce Sales Analytics & Customer Insights

![Dashboard Preview](dashboard_preview.png)

> **Maintained, Audited & Enhanced by:** **Amardeep Singh (Amar Jaglan)**  
> **Repository:** [https://github.com/AmarJaglan/E-commerce_Analytics_project](https://github.com/AmarJaglan/E-commerce_Analytics_project)  
> **Original Starter Concept Attribution:** The baseline visual layout and initial dashboard structure originated from an educational starter project by Praveen ([Praveendinesha/Sales-Insights-Analysis](https://github.com/Praveendinesha/Sales-Insights-Analysis)). This repository represents an extensive technical audit, mathematical validation, and quality upgrade designed to enterprise business intelligence standards.

---

## 1. Project Overview & Business Problem

In multi-channel retail environments, decision-makers often struggle to decouple **top-line revenue movements** from **underlying unit economics, customer repeat behavior, and logistics bottlenecks**. 

This project delivers an enterprise-grade Business Intelligence audit and analytics platform for an e-commerce retail enterprise operating across the United States. Spanning **113,270 order transactions across 2021 and 2022**, the analytical framework investigates:
- Year-over-Year (YoY) revenue and margin trajectory.
- Category mix elasticity and product-level sales concentration.
- Geographic distribution across 49 states and 4 major regions.
- Operational fulfillment integrity (scheduled vs. actual delivery lead times).
- Customer repeat frequency and Average Order Value (AOV) dynamics.

### The Core Business Dilemma
In fiscal year 2022, top-line sales dipped slightly by **-0.83%** (from $11.63M to $11.53M) and order volume dropped significantly by **-13.88%** (from 60,860 to 52,410 orders). Conventional reporting might interpret this as a business decline. However, our deep audit reveals that **net profit expanded by +4.50%** (from $1.28M to $1.34M) and **Average Order Value surged by +15.16%** (from $191.09 to $220.07). This dashboard helps executive stakeholders understand why profit expanded despite lower order volume and uncovers a massive operational vulnerability: **over 56.5% of all orders suffer from shipping delays**.

---

## 2. Objectives & Key Analytical Questions

1. **Executive Performance Tracking:** How did sales, profit, order quantity, and profit margin evolve between 2021 (Prior Year-to-Date / PYTD) and 2022 (Year-to-Date / YTD)?
2. **Category & Product Concentration:** Which merchandise categories drive volume versus margin, and which 5 products represent our highest revenue drivers and underperformers?
3. **Geographic & Regional Dynamics:** How does customer demand divide across the West, East, Central, and South regions, and what are the top states by sales volume?
4. **Logistics & Delivery Reliability:** How effectively is the supply chain meeting promised delivery schedules, and what proportion of orders are delivered late or canceled?
5. **Customer Purchasing Patterns:** What is the customer repeat rate across our 42,047 unique accounts, and how does customer segmentation (Consumer, Corporate, Home Office) shift performance?

---

## 3. Dataset Architecture & Quality Profiling

The solution ingests two core relational datasets:

### A. `Ecommerce_data.csv` (113,270 records, 21 columns)
| Column Name | Data Type | Description | Sample Value |
|---|---|---|---|
| `customer_id` | Text | Unique customer alphanumeric identifier | `C_ID_45866` |
| `customer_first_name` | Text | Customer first name | `Mary` |
| `customer_last_name` | Text | Customer last name | `Fuller` |
| `category_name` | Text | Product merchandise category (3 unique) | `Office Supplies` |
| `product_name` | Text | Specific item name (1,849 unique) | `Xerox 1913` |
| `customer_segment` | Text | Customer classification (`Consumer`, `Corporate`, `Home Office`) | `Corporate` |
| `customer_city` | Text | City of delivery (531 unique) | `New Rochelle` |
| `customer_state` | Text | US State name (49 unique) | `New York` |
| `customer_country` | Text | Country (`United States`) | `United States` |
| `customer_region` | Text | Geographic region (`West`, `East`, `Central`, `South`) | `East` |
| `delivery_status` | Text | Fulfillment outcome (`Late delivery`, `Advance shipping`, `Shipping on time`, `Shipping canceled`) | `Shipping on time` |
| `order_date` | Date (DD-MM-YYYY) | Timestamp when order was placed (2021-01-04 to 2022-12-31) | `11-05-2022` |
| `order_id` | Text | Unique transaction code (113,270 unique) | `O_ID_3001072` |
| `ship_date` | Date (DD-MM-YYYY) | Timestamp when order was dispatched (2021-01-05 to 2023-03-04) | `11-07-2022` |
| `shipping_type` | Text | Delivery tier (`Standard Class`, `Second Class`, `First Class`, `Same Day`) | `Second Class` |
| `days_for_shipment_scheduled` | Integer | Carrier promised transit days | `2` |
| `days_for_shipment_real` | Integer | Actual elapsed transit days | `2` |
| `order_item_discount` | Float | Discount percentage applied (0% to 100%) | `35.0` |
| `sales_per_order` | Float | Gross transaction revenue ($) | `500.0` |
| `order_quantity` | Integer | Number of units purchased | `5` |
| `profit_per_order` | Float | Net operating profit earned ($) | `223.20` |

### B. `Longitude&Latitude_data.csv` (52 records, 4 columns)
Contains geospatial reference data mapping US State 2-letter codes (`state`), decimal coordinates (`latitude`, `longitude`), and full state names (`name`).

### Data Quality & Integrity Audit Findings
- **Zero Missing Cells:** Standard profiling identified 0 empty cells across all 113,270 transaction records.
- **100% Referential Integrity:** Every single customer state in `Ecommerce_data.csv` successfully maps to `Longitude&Latitude_data.csv.name` with 0 orphaned records.
- **Encoding Precaution:** Source CSV contains Latin-1 / CP1252 accented characters; must be ingested with `latin1` or `cp1252` encoding to prevent decoding errors.
- **Date Boundary Nuance:** 2021 data begins on Monday, January 4, 2021 (the holiday weekend Jan 1–3 was unrecorded). In 2022, operations processed 492 orders ($99.9K sales) across Jan 1–3.

---

## 4. Technology Stack

- **Business Intelligence & Reporting:** Microsoft Power BI Desktop (Data Modeling, DAX, Visual Container Design)
- **Data Transformation:** Power Query M Engine
- **Data Modeling Engine:** VertiPaq In-Memory Columnar Database
- **Independent Audit & Mathematical Validation:** Python 3 (Standard Library: `csv`, `sqlite3`, `datetime`)
- **Model Decomposition & Schema Verification:** `pbixray` Python VertiPaq inspection suite

---

## 5. Data Preparation & Power Query Workflow

### Critical Audit Finding: Hardcoded SQL Server Path
In the inherited dashboard, the Power Query M scripts were hardcoded to an inaccessible private machine:
```m
// Inherited Source (Will fail refresh on other machines)
Source = Sql.Database("DESKTOP-JRS7J7D\SQLEXPRESS", "Ecommerce_Database")
```
When opened by external evaluators, clicking **Refresh** causes a connection failure.

### Verified Remediation: Portable File Connector
To make the project 100% portable and refreshable on any computer in Power BI Desktop, redirect the source in Power Query to point to the local CSV files:
```m
// Corrected Portable M Script for ecommerce_data
let
    Source = Csv.Document(File.Contents("C:\YourPath\Ecommerce_data.csv"), [Delimiter=",", Columns=21, Encoding=1252, QuoteStyle=QuoteStyle.None]),
    #"Promoted Headers" = Table.PromoteHeaders(Source, [PromoteAllScalars=true]),
    #"Changed Type" = Table.TransformColumnTypes(#"Promoted Headers",{
        {"order_date", type date},
        {"ship_date", type date},
        {"sales_per_order", Currency.Type},
        {"profit_per_order", Currency.Type},
        {"order_quantity", Int64.Type},
        {"order_item_discount", Percentage.Type},
        {"days_for_shipment_scheduled", Int64.Type},
        {"days_for_shipment_real", Int64.Type}
    }),
    #"Renamed Columns" = Table.RenameColumns(#"Changed Type",{{"category_name", "Category"}})
in
    #"Renamed Columns"
```

---

## 6. Data Model & DAX Architecture

```mermaid
erDiagram
    Calendar ||--o{ ecommerce_data : "Date -> order_date (1:M)"
    us_state_long_lat_codes ||--o{ ecommerce_data : "name -> customer_state (1:M)"

    Calendar {
        date Date PK
        int Year
        string Month
        int MonthNumber
    }

    us_state_long_lat_codes {
        string name PK
        string state
        float latitude
        float longitude
    }

    ecommerce_data {
        string order_id PK
        string customer_id FK
        date order_date FK
        string customer_state FK
        string Category
        string product_name
        string customer_segment
        string customer_region
        string shipping_type
        float sales_per_order
        float profit_per_order
        int order_quantity
    }
```

### Core DAX Measures & Architectural Audit

#### 1. YTD Sales & Prior Year-to-Date (PYTD)
```dax
YTD Sales = 
TOTALYTD(SUM(ecommerce_data[sales_per_order]), 'Calendar'[Date])

PYTD Sales = 
CALCULATE(
    SUM(ecommerce_data[sales_per_order]), 
    DATESYTD(SAMEPERIODLASTYEAR('Calendar'[Date]))
)
```

#### 2. Year-over-Year (YoY) Sales Growth
```dax
-- Original Implementation:
YOY Sales = ([YTD Sales] - [PYTD Sales]) / [PYTD Sales]

-- Senior DAX Best Practice (Protected against division by zero):
YOY Sales = 
DIVIDE([YTD Sales] - [PYTD Sales], [PYTD Sales], BLANK())
```
> **Audit Finding:** The original measures utilized raw arithmetic `/` instead of the `DIVIDE()` function. If prior-year sales or quantity are zero or filtered out, raw division triggers errors. Implementing `DIVIDE(..., ..., BLANK())` provides defensive, production-ready DAX.

#### 3. Profit Margin & YoY Margin Variance
```dax
Profit Margin = 
DIVIDE(SUM(ecommerce_data[profit_per_order]), SUM(ecommerce_data[sales_per_order]), 0)

YTD Profit Margin = 
TOTALYTD([Profit Margin], 'Calendar'[Date])

-- Senior Best Practice for Margin Spread (Percentage Points):
YoY Margin Point Spread = 
[YTD Profit Margin] - [PYTD Profit Margin]
```

#### 4. Dynamic KPI Status Indicators
```dax
Trend = 
VAR positive_icon = UNICHAR(9650) -- ▲
VAR negative_icon = UNICHAR(9660) -- ▼
RETURN 
    IF([YOY Sales] > 0, positive_icon, negative_icon)

Sales Colour = 
IF([YOY Sales] > 0, "#10B981", "#EF4444")
```

---

## 7. Independently Validated KPI Summary

All figures below have been independently recalculated from the raw CSV data using `validate_kpis.py` and matched against the Power BI visual containers:

| Executive Metric | 2021 (PYTD) | 2022 (YTD) | YoY Growth / Variance | Status |
|---|---|---|---|:---:|
| **Total Gross Sales** | $11,630,021.60 ($11.63M) | $11,533,640.96 ($11.53M) | **-0.83%** | Verified (PASS) |
| **Total Net Profit** | $1,277,801.90 ($1.28M) | $1,335,266.99 ($1.34M) | **+4.50%** | Verified (PASS) |
| **Total Order Quantity** | 115,648 units (115.6K) | 107,218 units (107.2K) | **-7.29%** | Verified (PASS) |
| **Profit Margin %** | 10.99% | 11.58% | **+0.59% pts** (+5.37% rel) | Verified (PASS) |
| **Total Transactions** | 60,860 orders | 52,410 orders | **-13.88%** | Verified (PASS) |
| **Average Order Value (AOV)** | $191.09 | $220.07 | **+15.16%** | Verified (PASS) |

### Date Sensitivity: Full Year vs. Strictly Matched Dates (Jan 4 – Dec 31)
- **Full Year YoY:** Sales = **-0.83%** ($11.53M vs. $11.63M), Profit = **+4.50%** ($1.34M vs. $1.28M).
- **Strictly Matched Dates:** Excluding the 492 orders on Jan 1–3, 2022 ($99,863.37 sales / $8,553.54 profit), YoY Sales is **-1.69%** ($11.43M vs. $11.63M) and YoY Profit is **+3.83%** ($1.33M vs. $1.28M).

### Financial Impact of Canceled Orders (Gross vs. Net Realized)
- **2021 Net Realized Sales:** $11,156,205.27 ($473.8K canceled across 2,566 orders / 4.22%).
- **2022 Net Realized Sales:** $11,014,107.19 ($519.5K canceled across 2,330 orders / 4.45%).
- *Business Context:* The baseline dashboard evaluates **Gross Bookings** because no cancellation filter was applied in DAX. Net Realized Sales declined by **-1.27%** YoY.

### Category Performance Matrix (2022 YTD)
| Category | 2022 Sales | 2021 Sales | YoY Sales % | Revenue Share | 2022 Profit | Profit Margin % |
|---|---|---|---|---|---|---|
| **Office Supplies** | $6,918,155.89 | $7,003,458.69 | -1.22% | 59.98% | $824,312.45 | **11.92%** |
| **Furniture** | $2,515,530.18 | $2,497,410.34 | **+0.73%** | 21.81% | $263,892.12 | 10.49% |
| **Technology** | $2,099,954.90 | $2,129,152.57 | -1.37% | 18.21% | $247,062.42 | 11.76% |

### Regional Revenue Share (2022 YTD)
- **West:** $3,716,258.14 (32.22% share) — $433.0K profit (11.65% margin)
- **East:** $3,277,916.38 (28.42% share) — $386.1K profit (11.78% margin)
- **Central:** $2,674,248.78 (23.19% share) — $311.1K profit (11.63% margin)
- **South:** $1,865,217.66 (16.17% share) — $205.0K profit (10.99% margin)

### Product Concentration
- **Top 5 Products by Sales:** Staple envelope ($57.1K), Staples ($51.7K), Easy-staple paper ($47.4K), Staples in misc. colors ($25.5K), KI Adjustable-Height Table ($22.4K).
- **Bottom 5 Products by Sales:** Rediform S.O.S. Phone Message Books ($180), Xerox Blank Computer Paper ($230), Cisco SPA525G2 5-Line IP Phone ($250), Lexmark X 9575 Color Printer ($270), Eldon Jumbo Portable File Boxes ($380).

---

## 8. Strategic Business Insights & Recommendations

### 1. The "AOV Growth vs. Volume Decline" Phenomenon
- **Insight:** Sales volume decreased by 8,450 orders (-13.88%), but average order value increased by +15.16% (from $191 to $220). Customers placed fewer transactions but bought higher-value baskets, improving margin from 10.99% to 11.58% and expanding net profit by $57.5K (+4.50%).
- **Recommendation:** Implement minimum order thresholds for free shipping to protect basket sizes and introduce tiered bundle promotions in Office Supplies to encourage multi-item checkout.

### 2. High Customer Retention Baseline (68.1% Repeat Rate)
- **Insight:** 28,617 out of 42,047 unique customers (68.06%) made multiple purchases (2 to 5 orders). Only 31.94% were one-time purchasers.
- **Recommendation:** Capitalize on this loyal base by creating an automated lifecycle retention program (reorder triggers, subscription models for high-turnover Office Supplies like paper and envelopes).

### 3. Severe Supply Chain Bottleneck (56.56% Delayed Shipments)
- **Insight:** **54.78%** of orders are tagged as `Late delivery`, and **56.56%** exhibit `days_for_shipment_real > days_for_shipment_scheduled`. The average actual transit time is 3.46 days against a 2.93-day promise. Furthermore, **4.32% of all orders (4,896 orders)** were canceled.
- **Recommendation:** Re-negotiate SLA commitments with 3PL carriers or adjust consumer-facing delivery estimates by +1 business day to manage customer expectations and lower costly cancellations.

---

## 9. Setup & Replication Guide

### Option 1: Run the Standalone Python Validation Engine
To verify every KPI calculation directly from the source CSV files without opening Power BI:
```bash
python3 validate_kpis.py
```
*(Runs with zero third-party dependencies using Python's built-in sqlite3 engine in ~3 seconds).*

### Option 2: Open & Refresh in Power BI Desktop (Windows)
1. Clone or download this repository.
2. Open `Ecommerce_Sales_Insights.pbix` in **Microsoft Power BI Desktop**.
3. To point to your local CSV directory:
   - Click **Home > Transform Data**.
   - Under the `ecommerce_data` query, click the gear icon on the **Source** step.
   - Select the local path to `Ecommerce_data.csv`.
   - Repeat for `us_state_long_lat_codes` pointing to `Longitude&Latitude_data.csv`.
   - Click **Close & Apply**.

---

## 10. Known Limitations & Roadmap

1. **Auto Date/Time Inflation:** The current model has Power BI's automatic date hierarchy tables enabled (`LocalDateTable_...`), adding unnecessary metadata overhead.  
   *Roadmap:* Disable Auto Date/Time under Options and standardize all date logic onto the dedicated `Calendar` table.
2. **Single-Page Density:** The single-page layout packs 45 visual containers.  
   *Roadmap:* Refactor into a 3-page executive narrative:
   - *Page 1:* Executive Financials & KPI Cockpit.
   - *Page 2:* Customer Dynamics & Retention Analytics.
   - *Page 3:* Logistics & Carrier SLA Scorecard.
3. **Basis Point Margin DAX:** Update YoY Profit Margin cards to display basis point change (`+59 bps`) rather than relative percentage change (`+5.37%`) to eliminate stakeholder confusion.

---

## 11. Author, Contribution & Attribution Matrix

To maintain 100% intellectual honesty, this matrix distinguishes inherited assets from verified contributions:

| Project Component | Initial / Inherited Contribution (Praveen) | Verified Contribution (Amardeep Singh) |
|---|---|---|
| **Dashboard Concept & Layout** | Created initial single-page visual layout, dark purple canvas, and visual container placement. | Audited layout, resolved visual container text bugs (`Sates` -> `States`, `SEGEMENT` -> `Segment`), updated header title & maintainer subtitle. |
| **Data Extraction & Modeling** | Imported tables from local SQL Server into VertiPaq; established baseline relationships. | Reverse-engineered TMSchema SQLite database via `pbixray`; diagnosed fatal private SQL Server refresh dependency and Auto Date/Time bloat. |
| **DAX Measures** | Wrote 22 initial measures including `YTD Sales`, `TOTALYTD`, and `UNICHAR` icons. | Audited all measures; diagnosed raw division `/` zero-division hazards; formulated hardened `DIVIDE()` logic and basis-point spread measures. |
| **Data Validation & Verification** | Basic summary figures. | Built 100% independent, zero-dependency Python/SQLite validation engine; verified 113,270 records down to the cent; proved row vs distinct order granularity. |
| **Business Insights** | Generic descriptive bullet points. | Extracted unvisualized dimensions: AOV growth (+15.2%), 68.06% repeat customer rate, 56.56% delivery delay rate, and gross vs net cancellation impact. |
| **Documentation & Portability** | Initial 45-line README with external broken image links. | Re-authored comprehensive executive documentation with architecture diagrams, setup guides, local image assets, and interview guide. |

- **Maintained & Audited by:** **Amardeep Singh (Amar Jaglan)**
- **Contact / GitHub:** [https://github.com/AmarJaglan/E-commerce_Analytics_project](https://github.com/AmarJaglan/E-commerce_Analytics_project)
- **Original Starter Concept:** [Praveendinesha/Sales-Insights-Analysis](https://github.com/Praveendinesha/Sales-Insights-Analysis)
- **License:** MIT License. Feel free to use and adapt this project for educational and analytical purposes.
