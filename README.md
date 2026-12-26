# Web Traffic Analytics

**VirtualWorks Data Analytics Internship – Task 3**

## Table of Contents

1. [Project Overview](#project-overview)
2. [Project Objectives](#project-objectives)
3. [Tools & Technologies](#tools--technologies)
4. [Dataset](#dataset)
5. [Project Files & Access](#project-files--access)
6. [Key Performance Indicators (KPIs)](#key-performance-indicators-kpis)
7. [Key Findings](#key-findings)
8. [Recommendations](#recommendations)
9. [Project Structure](#project-structure)
10. [Conclusion](#conclusion)
11. [Project Details](#project-details)

## Project Overview

This project analyzes website traffic data for a fictional stationery e-commerce store during October 2026.

The objective is to understand visitor behavior, evaluate website engagement, identify popular pages and traffic sources, and analyze the customer journey from homepage visits to completed purchases.

The analysis was performed using Python and Pandas in Jupyter Notebook.

## Project Objectives

- Measure website traffic and user engagement.
- Identify the most visited website pages.
- Analyze traffic sources and visitor acquisition.
- Evaluate the visitor journey and identify potential drop-off points.
- Compare mobile and desktop performance.
- Provide actionable, data-driven recommendations.

## Tools & Technologies

- **Python** – Data analysis
- **Pandas** – Data cleaning, transformation and analysis
- **Jupyter Notebook** – Analysis environment

## Dataset

The project uses two CSV files:

| File | Description |
|---|---|
| `web_sessions.csv` | Session-level information, including users, devices, traffic channels, engagement and purchases. |
| `page_views.csv` | Page-level information, including session IDs, page paths and time spent on pages. |

**Data Source:** VirtualWorks practice traffic data, October 2026.

**Analysis Period:** October 1–31, 2026.

*Note: The dataset contains synthetic practice data.*

## Project Files & Access

Access the project resources below:

- [Jupyter Notebook – Web Traffic Analysis](notebooks/web_traffic_analysis.ipynb)
- [Web Sessions Dataset](data/web_sessions.csv)
- [Page Views Dataset](data/page_views.csv)
- [Final Project Report](reports/Web_Traffic_Analytics_Report.docx)


## Key Performance Indicators (KPIs)

| Metric | Result |
|---|---:|
| Total Users | 6,439 |
| Total Sessions | 12,480 |
| Total Page Views | 32,789 |
| Average Engagement Time | 102.89 seconds |
| Engaged Sessions | 9,587 |
| Engagement Rate | 76.82% |
| Bounce Rate | 23.18% |
| Purchased Sessions | 651 |
| Conversion Rate | 5.22% |

## Key Findings

1. **Traffic Acquisition:** Organic Search generated the highest traffic, with 4,692 sessions.
2. **Popular Pages:** The homepage recorded the highest number of page views, with 4,259.
3. **Visitor Journey:** The largest page-reach decline occurred between product pages and the cart.
4. **Device Performance:** Desktop conversion rate was 7.64%, compared with 4.21% on mobile.
5. **Checkout Performance:** Mobile payment-to-order-confirmation page reach was 46.69%, compared with 79.08% on desktop.

## Recommendations

1. **Improve Mobile Checkout Experience:** Investigate mobile payment usability and errors to improve the mobile conversion rate.
2. **Optimize Product Pages:** Improve product descriptions, images and Add to Cart visibility to encourage more visitors to proceed to the cart.
3. **Strengthen Organic Search:** Improve keyword targeting and product content to build on the 4,692 sessions generated through Organic Search.

## Project Structure

```text
Web-Traffic-Analytics/
│
├── data/
│   ├── web_sessions.csv
│   └── page_views.csv
│
├── notebooks/
│   └── web_traffic_analysis.ipynb
│
└── reports/
    └── Web_Traffic_Analytics_Report.docx
```

## Conclusion

The analysis indicates that the website has a strong engagement rate, but there are opportunities to improve the purchase journey, particularly on mobile devices.

The findings provide insights into website performance and highlight areas where improvements could increase customer engagement and conversions.

## Project Details

| Category | Details |
|---|---|
| **Project Type** | Exploratory Data Analysis (EDA) |
| **Internship** | VirtualWorks Data Analytics Internship |
| **Task** | Task 3 – Web Traffic Analytics |
| **Domain** | Data Analytics |
| **Tools** | Python, Pandas, Jupyter Notebook |
| **Analysis Period** | October 1–31, 2026 |
