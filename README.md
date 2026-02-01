
# Business Intelligence Analysis & Sales Dashboard (AdventureWorks)

## Project Overview
This project transforms raw data from the **AdventureWorks** database into a strategic decision-making tool. Using Power BI, I developed a comprehensive Business Intelligence solution that analyzes sales performance, product trends, and regional growth.

### Dashboard Preview
![Dashboard Screenshot](docs/dashboard_main.jpg)
*Main Commercial Intelligence Interface.*

---

## Key Features & Technical Implementation

### 1. Data Engineering (Power Query)
* **ETL Process:** Integrated and transformed **10+ tables** (Sales, Products, Customers, Territories, etc.) ensuring data consistency.
* **Data Cleaning:** Applied normalization techniques, handled null values, and optimized data types for performance.
* **Star Schema:** Designed a robust relational model to ensure efficient filtering and scalability.

### 2. Advanced Analytics (DAX)
Implemented complex business logic using DAX measures, including:
* **Time Intelligence:** Year-to-Date (YTD), Previous Year (PY), and Year-over-Year (YoY) growth comparisons.
* **Dynamic Rankings:** Created Top-N product and category rankings using `RANKX` and `CALCULATE`.
* **Contextual Filters:** Developed measures that adapt to slicer selections for deeper drill-down capabilities.

### 3. Data Visualization & UX
* **Strategic KPIs:** Focused on Total Revenue, Profit Margin, and Order Volume.
* **Interactive Navigation:** Used Bookmarks, Selection Panes, and Slicers to create a seamless user experience.
* **Geospatial Analysis:** Integrated regional maps to identify high-performing markets and expansion opportunities.

---

## Data Model
Understanding the relationship between entities was crucial for this project.
![Data Model Screenshot](docs/data_model.jpg)
*View of the Star Schema/Snowflake architecture.*

---

## Technical Stack
* **Power BI Desktop:** Core development and visualization.
* **Power Query (M):** Data extraction and transformation.
* **DAX:** Advanced analytical calculations.

## Repository Structure
* **`/src`**: Contains the primary Power BI file (`sales_performance_analysis.pbix`) with the complete data model and dashboard.
* **`/data`**: Includes the AdventureWorks dataset files.
* **`/docs`**: High-resolution screenshots of the Sales Dashboard and the relational model.
