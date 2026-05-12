# AML Transaction Monitoring Project

## Overview

This project simulates an Anti-Money Laundering (AML) transaction monitoring environment using SQL and Power BI. The objective was to build a realistic workflow capable of detecting suspicious financial activity patterns such as smurfing, offshore transfers, and high-risk transactional behavior.

The project combines data modeling, SQL analysis, AML logic, and business intelligence visualization into a complete end-to-end monitoring solution.

---

# Objectives

- Simulate a transactional AML monitoring environment.
- Detect suspicious financial patterns through SQL queries.
- Create AML risk flags and scoring models.
- Build a professional Power BI dashboard for monitoring and investigation.
- Demonstrate practical skills applicable to Compliance, AML/PLAFT, Governance, and Data Analytics roles.

---

# Technologies Used

- MySQL Workbench
- SQL
- Power BI
- Excel / CSV datasets

---

# Project Architecture

Excel / CSV Datasets
→ MySQL Database
→ SQL Queries & AML Detection Logic
→ Power BI Dashboard
→ Visual Risk Monitoring

---

# Database Structure

The database was modeled using three main tables:

## customers
Contains customer information.

Fields include:
- customer_id
- full_name
- country
- annual_income
- risk_level

## accounts
Contains banking account information.

Fields include:
- account_id
- customer_id
- account_type
- currency
- balance

## transactions
Contains transactional activity.

Fields include:
- transaction_id
- account_id
- transaction_type
- amount
- transaction_date
- destination_account
- destination_country
- channel

---

# AML Scenarios Simulated

## Smurfing Detection
The dataset includes simulated structuring/smurfing activity:
- Multiple transactions below reporting thresholds.
- High transaction frequency in short periods.
- Transfers distributed across different destination accounts.

## Offshore Transfers
Transactions involving higher-risk jurisdictions such as:
- Panama
- Cayman Islands

## Risk Scoring
Custom AML flags and scoring logic were implemented using Power BI DAX calculations.

---

# SQL Analysis

The project includes SQL queries for:

- Smurfing detection
- High-frequency transaction analysis
- Offshore transaction monitoring
- Risk aggregation
- Suspicious account identification

Example concepts used:
- GROUP BY
- HAVING
- SUM()
- COUNT()
- JOINs
- Foreign Keys

---

# Power BI Dashboard

The dashboard includes:

## KPI Cards
- Total Transactions
- Total Transaction Volume
- Offshore Transactions
- Average Risk Score

## Monitoring Visuals
- Top Customers by Transaction Volume
- Offshore Transactions Monitoring
- Potential Smurfing Activity
- High Risk Score Monitoring

## AML Features
- Conditional risk formatting
- AML flags
- Risk scoring system
- Suspicious activity visualization

---

# Screenshots

## Dashboard Overview
(Add screenshot here)

## Offshore Monitoring
(Add screenshot here)

## Smurfing Detection
(Add screenshot here)

## High Risk Monitoring
(Add screenshot here)

---

# Key Skills Demonstrated

- SQL querying and relational modeling
- AML transaction monitoring concepts
- Risk-based analysis
- Data visualization with Power BI
- Data cleaning and preparation
- Compliance-oriented analytical thinking

---

# Future Improvements

Potential future enhancements:

- Automated anomaly detection
- More advanced AML typologies
- Machine Learning risk scoring
- Real-time monitoring simulation
- Additional dashboards and drill-through pages

---

# Author

Marco Zarate

Lawyer transitioning into Compliance, AML/PLAFT, and Data Analytics.

Focus areas:
- AML / Financial Crime
- Compliance & Governance
- SQL & Data Analytics
- Power BI Reporting

