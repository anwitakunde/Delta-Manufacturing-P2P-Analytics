# Delta Manufacturing GmbH – Procure-to-Pay Analytics

## Project Overview

This project is a simulated SAP Procure-to-Pay (P2P) analytics case study developed using Microsoft Excel and Power BI.

The project focuses on analysing the procurement process of a fictional manufacturing company, Delta Manufacturing GmbH. It covers data-quality assessment, data cleaning, procurement spend analysis, supplier delivery performance, invoice verification and payment analysis.

The objective is to demonstrate how procurement data can be transformed into meaningful business insights to support operational and supplier performance decisions.

## Business Process

The case study follows the Procure-to-Pay cycle:

Purchase Requisition → Supplier Selection → Purchase Order → Goods Receipt → Invoice Verification → Supplier Payment

## Tools and Technologies

- Microsoft Excel – data cleaning, validation, issue identification and KPI calculations
- Power BI Desktop – data modelling, DAX measures, interactive dashboard and visualisation
- DAX – procurement and supplier performance calculations
- GitHub – project documentation and version management

## Project Structure

```text
Delta-Manufacturing-P2P-Analytics/
│
├── 01_Raw_Data/
│   └── Original uncorrected P2P dataset
│
├── 02_Cleaned_Data/
│   └── Cleaned P2P dataset and correction log
│
├── 03_PowerBI/
│   └── Interactive Power BI dashboard
│
└── README.md
```

## Data Cleaning and Validation

The raw dataset was reviewed for data-quality issues, including:

- Missing supplier and material information
- Duplicate or invalid identifiers
- Incorrect or negative quantities
- Missing or inconsistent unit prices
- Purchase order amount discrepancies
- Missing invoice and payment information
- Delivery and payment status inconsistencies

A separate cleaned dataset was prepared. Corrections requiring confirmation against original purchase orders, invoices or other source documents were documented as candidates rather than treated as verified facts.

## Key Performance Indicators

The Power BI dashboard includes:

| KPI | Dashboard Value |
|---|---:|
| Total Purchase Orders | 50 |
| Total Procurement Spend | €515.03K |
| On-Time Delivery Rate | 36.73% |
| Supplier Delivery Performance | 81.63% |
| Invoice Matching Rate | 91.67% |
| On-Time Payment Rate | 63.27% |
| Pending Payment Value | €6.88K |

These are illustrative results from the simulated dataset and should be interpreted in the context of the case-study data and KPI definitions.

## Dashboard Features

- Procurement KPI cards
- Supplier delivery performance comparison
- On-time versus late delivery analysis
- Invoice verification analysis
- Procurement spend by supplier
- Interactive supplier, material and payment-status filters

## Dashboard Preview

![Delta Manufacturing P2P Dashboard](05_Screenshots/Delta_P2P_Dashboard.png)

## Business Insights

The dashboard helps investigate:

- Supplier delivery reliability
- Procurement spend concentration
- Invoice discrepancies
- Outstanding supplier payments
- Potential supplier and process improvement opportunities

## Disclaimer

This is a fictional educational case study developed for learning and portfolio purposes. The dataset is simulated and does not represent actual company transactions or a live SAP system extraction. The project demonstrates an analytical simulation of the SAP Procure-to-Pay process, not hands-on execution in a live SAP environment.
