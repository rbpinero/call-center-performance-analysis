# 📞 Call Center Performance Analysis (2018–2021)

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Power Query](https://img.shields.io/badge/Power%20Query-ETL-217346?style=for-the-badge)
![DAX](https://img.shields.io/badge/DAX-Data%20Modeling-0078D4?style=for-the-badge)

Interactive Power BI business intelligence project evaluating multi-year call center operations, revenue growth, SLA compliance and agent productivity across U.S. branches from 2018 to 2021.

## Project Overview

This project analyzes 131,821 customer service calls across three operational hubs (Jacksonville, Aurora and Spokane) over a four-year period (2018–2021).

The objective was to monitor service-level agreement (SLA) compliance, track revenue generation by call category and evaluate team and manager performance to support operational decision-making.

## Business Problem

### How can call center leadership balance revenue growth with high SLA compliance across branches and teams?

Tracking call volume, wait times, call durations and billing rates enables operations managers to identify bottlenecks, optimize staffing by call type (Billing, Sales, Tech Support) and improve agent productivity.

## Dataset

### Fact Table
- **Call Center Data (2018–2021):** 131,821 call logs containing call timestamps, durations, wait times, call types, employee IDs and composite keys.

### Dimension Tables
- **Calendar:** Date hierarchy supporting year-over-year and monthly trend analysis.
- **Call Types:** Categorization across Billing, Sales and Tech Support inquiries.
- **Call Charges:** Per-minute billing rates linked via a composite key (`Call Type & Year Key`) to account for annual rate changes.
- **Employees:** Organizational hierarchy mapping agents, managers and branch locations.

## Tools Used

- Power BI
- Power Query (ETL)
- DAX (Data Analysis Expressions)
- Star Schema Data Modeling

## Methodology

### ETL & Data Preparation (Power Query)
- **Extract & Clean:** Standardized multi-year call logs, validated timestamps and formatted duration and wait-time fields.
- **Feature Engineering:** Created a composite key (`Call Type & Year Key`) to accurately map historical per-minute charges to each call record, alongside a dedicated `Calendar` dimension table.
- **Load:** Structured the cleaned tables into a normalized Star Schema model in Power BI.

### Data Modeling & DAX Architecture
- Designed a **Star Schema** connecting the central fact table (`Call Center Data 2018-2021`) to four dimension tables (`Calendar`, `Call Types`, `Call Charges`, `Employees`).
- Built a centralized `Measures Table` with 16 custom DAX measures covering:
  - **Financial Performance:** `Revenue`, `YoY Revenue Growth`, `Revenue per Employee`, `Revenue by Manager`
  - **Service Quality & SLA:** `SLA Compliance Rate`, `% Within SLA`, `Calls Outside SLA`, `Average Wait Time per Employee`
  - **Volume & Productivity:** `Total Calls`, `YoY Call Growth`, `Calls by Year`, `Average Calls per Month`, `Average Call Duration`, `Average Duration by Call Type`, `Calls per Manager`, `Employee Call Rank`

### Dashboard Development
Built an interactive single-view executive report featuring dynamic slicers (`Year`, `Month`, `Call Type`, `City`, `Employee Name`, `Manager Name`) to drill down from global KPIs to individual agent performance.

## Key KPIs

- **Total Revenue:** $10.79M
- **YoY Revenue Growth:** +20.44%
- **Total Calls:** 131,821 (132K)
- **SLA Compliance Rate:** 88.22%
- **Average Call Duration:** 12.54 minutes
- **Average Wait Time:** 0.45 minutes

## Key Findings

### 📈 Steady Year-over-Year Revenue Expansion
Annual revenue grew consistently from ~$2.1M in 2018 to ~$3.4M in 2021 (+20.44% YoY growth), driven by sustained call volume and per-minute billing structures.

### ✅ Strong SLA Adherence Across Hubs
Overall SLA compliance reached **88.22%**, with **Jacksonville** handling the highest call volume (47,481 calls; 42K within SLA), followed by **Aurora** (45,279 calls; 40K within SLA) and **Spokane** (39,061 calls; 34K within SLA).

### ⏱️ Consistent Call Handling & Low Wait Times
Average wait time remained under half a minute (**0.45 min**) across branches, while average call duration stayed stable around **12.54 minutes** across Billing, Sales and Tech Support queues.

### 🏙️ Balanced Revenue per Employee Across Cities
Revenue per employee remained closely aligned across all three locations (~$167.3K in Spokane, ~$169.1K in Aurora and ~$169.1K in Jacksonville), indicating uniform operational efficiency across regional teams.

## Project Outcomes

The dashboard supports operations leaders in:
- Monitoring real-time SLA compliance and reducing calls falling outside target thresholds
- Evaluating manager and agent performance using dynamic rankings and revenue-per-employee benchmarks
- Allocating staffing capacity across Sales, Billing and Tech Support queues based on monthly call patterns

## Repository Contents

| Resource | Description |
| :--- | :--- |
| 📊 [Power BI Dashboard (`Exam_PBI_Pinero.pbix`)](Exam_PBI_Pinero.pbix) | Interactive data model, Power Query transformations, DAX measures and report visuals |
| 📁 [Raw Datasets (`datasets/`)](datasets/) | Annual call logs (2018–2021), call charges and lookup tables |
| 🖼️ Screenshots | Data model, DAX measures list and executive dashboard preview shown below |

## Data Model & DAX Preview

| Star Schema Data Model | Custom DAX Measures |
| :---: | :---: |
| ![Data Model](screenshots/model_architecture.png) | ![Measures Table](screenshots/data_table.png) |

## Dashboard Preview

![Call Center Performance Dashboard](screenshots/dashboard_overview.png)

---

📫 Connect with me on [LinkedIn](https://www.linkedin.com/in/rociobpinero/) | Explore more projects on my [GitHub Profile](https://github.com/rbpinero)
