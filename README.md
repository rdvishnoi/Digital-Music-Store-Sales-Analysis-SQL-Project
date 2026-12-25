# Digital Music Store Sales & Customer Behavior Analysis (SQL)

![PostgreSQL](https://shields.io)
![SQL](https://shields.io)
![Status](https://shields.io)

## Project Overview
This end-to-end SQL data analysis project explores transactional records from a digital music store to extract actionable business intelligence. By querying a normalized relational database of **11 interconnected tables**, this analysis uncovers patterns in **year-over-year (YoY) revenue growth, customer lifetime value (LTV), regional genre preferences, sales representative performance, and catalog profitability**.

---

## Database Architecture & Schema
The database consists of **11 relational tables**: `Employee`, `Customer`, `Invoice`, `InvoiceLine`, `Track`, `Album`, `Artist`, `Genre`, `MediaType`, `Playlist`, and `PlaylistTrack`.

![Database Schema](schema_diagram.png)

### Key Schema Relationships:
* **Sales & Customers:** `Customer` connects to `Invoice` (1:N), which breaks down into line-item purchases in `InvoiceLine` (1:N).
* **Catalog Hierarchy:** `Artist` → `Album` → `Track`, classified by `Genre` and `MediaType`.
* **Support & Management:** `Employee` features self-referencing reporting (`ReportsTo`) and maps to `Customer` via `SupportRepId`.

---

## Tech Stack & Advanced SQL Concepts
* **Database Engine:** PostgreSQL / pgAdmin 4
* **SQL Techniques Applied:**
  * **Window Functions:** `LAG()` for YoY growth calculation, `DENSE_RANK()` for intra-genre track ranking, and `ROW_NUMBER()` for regional partitioning.
  * **CTEs & Recursive CTEs:** Modularized complex multi-step queries and solved tie-breaking logic using two distinct methodologies.
  * **Multi-Table Joins:** `INNER JOIN` across up to 6 tables to trace revenue from customer invoices back to individual artists.
  * **Date & String Manipulation:** `EXTRACT(YEAR FROM ...)` for time-series analysis, string concatenation, and type casting (`ROUND(...::numeric, 2)`).

---

## Business Problems Solved (17 Queries Across 3 Tiers)

### Tier 1: Operational & Market Fundamentals (7 Queries)
1. **Organizational Hierarchy:** Identified the senior-most employee based on job title and seniority level.
2. **Global Market Footprint:** Ranked countries by total invoice volume to pinpoint core geographic markets.
3. **High-Value Transactions:** Extracted top invoice amounts to evaluate peak order sizes.
4. **Promotional Event Targeting:** Identified the single highest-grossing city to host a promotional Music Festival.
5. **VIP Customer Identification:** Calculated total customer expenditure to find the highest-spending buyer.
6. **Catalog Format Distribution *(Custom)*:** Analyzed track counts across all `MediaType` formats to understand catalog composition.
7. **High-Ticket Cities *(Custom)*:** Ranked the top 5 cities by average invoice value (`AVG(total)`) to identify premium markets.

### Tier 2: Genre, Artist & Employee Performance (5 Queries)
8. **Targeted Email Campaign:** Extracted an alphabetically sorted list of all **Rock music listeners** using both subquery and multi-join approaches.
9. **Top Rock Bands Analysis:** Ranked the top 10 artists by total Rock track volume to guide licensing partnerships.
10. **Track Duration Benchmarking:** Filtered tracks longer than the catalog's average duration (`Milliseconds`), sorted longest first.
11. **Top-Grossing Albums *(Custom)*:** Calculated exact line-item revenue (`unit_price * quantity`) to rank the top 5 revenue-generating albums and their artists.
12. **Sales Support Rep Performance *(Custom)*:** Evaluated sales representatives based on total customers managed and total revenue generated.

### Tier 3: Advanced Segmentation & Time-Series Analytics (5 Queries)
13. **Artist-Specific Customer Spend:** Isolated the #1 best-selling artist via `InvoiceLine` and ranked customers by their exact spending on that artist.
14. **Most Popular Genre by Country:** Determined the top-purchased genre per country—including ties—comparing **CTE + `ROW_NUMBER()`** vs. **Recursive CTE** approaches.
15. **Top Spender per Country:** Segmented buyers by billing country to identify the highest-spending customer(s) in every region.
16. **Year-over-Year (YoY) Revenue Growth *(Custom)*:** Used the `LAG()` window function and `EXTRACT()` to track annual revenue trends and percentage growth rates.
17. **Top 3 Tracks per Genre *(Custom)*:** Applied `DENSE_RANK() OVER(PARTITION BY genre)` to isolate the top 3 highest-grossing songs within every music genre.

---

## Key Business Insights & Strategic Recommendations
* ** Event & Ad Targeting:** Focus promotional budgets and live festivals on top-grossing cities and high average-invoice markets where buyer purchasing power is strongest.
* ** Genre Prioritization:** **Rock** dominates catalog volume and listener demand; targeted email campaigns and curated Rock bundles offer the highest conversion potential.
* ** Performance Tracking:** Monitoring YoY growth metrics and individual Sales Support Representative revenue enables data-driven quota setting and reward structures.
* ** Localized Merchandising:** Because top genres and VIP spenders vary significantly across countries, regionalized storefront recommendations should replace global defaults.

---

## Repository Structure
```text
├── README.md                    # Complete project documentation & business insights
├── schema_diagram.png           # Entity-Relationship (ER) diagram of the 11 tables
├── music_store_database.sql     # Database schema creation & data population script
├── analysis_queries.sql         # All 17 SQL queries (Easy, Moderate, Advanced + Custom)
├── query_outputs/               # pgAdmin execution screenshots verifying query results
└── .gitignore                   # Excludes OS, IDE, and temporary database backup files
```

---

## How to Run This Project Locally
1. **Clone the repository:**
   ```bash
   git clone https://github.com/rdvishnoi/Digital-Music-Store-Sales-Analysis-SQL-Project.git
   ```
2. **Initialize the Database:**
   * Open **pgAdmin 4** (or any PostgreSQL client) and create a database named `music_store`.
   * Load and execute `music_store_database.sql` in the Query Tool to create tables and import data.
3. **Execute Analysis Queries:**
   * Open `analysis_queries.sql` and run the queries across Tiers 1–3 to reproduce the findings.

---

## Connect With Me
* **LinkedIn:** https://www.linkedin.com/in/ram-vishnoi-463b7188
* **GitHub:** https://github.com/rdvishnoi
