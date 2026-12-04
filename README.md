

# Healthcare Dataset Analysis Report

> **A Structured Healthcare Dataset Analysis Using Excel, SQL and PowerBI | Prepared by Victoria Onyenso**

## Table of Contents

1. [Introduction](#1-introduction)
2. [Executive Summary](#2-executive-summary)
3. [Data Description](#2-data-description)
4. [Methodology](#3-methodology)
5. [Analysis and Findings](#4-analysis-and-findings)
6. [Key Insights](#5-key-insights)
7. [Recommendations](#6-recommendations)
8.  [Limitations](#8-limitations)
9. [Conclusion](#7-conclusion)
10.  [Appendix](#9-appendix)


## Domain and Context
This project sits within the **Healthcare Operations and Revenue Cycle Analytics** domain, utilizing the synthetic *Healthcare Dataset* (`healthcare_dataset.csv`). The dataset captures patient-level hospital admission records across multiple facilities, encompassing patient demographics (`Name`, `Age`, `Gender`, `Blood Type`), clinical profiles (`Medical Condition`, `Medication`, `Test Results`), admission logistics (`Date of Admission`, `Discharge Date`, `Admission Type`, `Room Number`, `Doctor`, `Hospital`), and financial/payer details (`Insurance Provider`, `Billing Amount`).

In real-world hospital networks, clinical demand and financial performance are tightly linked: unscheduled emergency admissions strain ward capacity, prolonged patient stays tie up critical beds, and variations in treatment costs directly impact insurance reimbursements. Analyzing these operational, clinical, and financial dimensions together gives healthcare administrators an evidence-based view of resource utilization and payer dynamics.

## Background and Purpose of Study
Hospital groups continuously balance two competing pressures: **maintaining sufficient bed availability and clinical staffing** for incoming patients while **securing fair, predictable reimbursement agreements with insurance providers**. Without a unified view of what drives admission volume, length of stay (`Length_of_Stay`), and billed charges, leadership risks ward bottlenecks during seasonal surges, inefficient staffing across admission types, and suboptimal contract terms with major payers.

The purpose of this study is to clean, structure, and analyze patient admission and billing records  to answer core operational and financial questions for hospital leadership

The project was carried out as a multi-tool data analytics project using:

- **Microsoft Excel** — initial data inspection and cleaning, Duplicate Checks, Sheet organization, and pivot charts
- **SQL Server Management Studio (SSMS) & SQLite** — structured queries, and default-rate breakdowns
- **Power BI** — interactive dashboarding, Visual KPI tracking, Slicers
  


