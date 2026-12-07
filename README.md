# Procurement & Supply Chain Performance Analysis: Delta Manufacturing GmbH

A Procure-to-Pay (P2P) analytics project built with Excel, Power BI and DAX, using a simulated SAP-style procurement dataset for a fictional manufacturing company.

**Created by Anwita Kunde**  |  [View the presentation](06_Presentation/Delta_Manufacturing_P2P_Analytics_Presentation.pptx)  |  [Business analysis report](04_Business_Analysis_Report/Business_Analysis_Report.md)

![Delta Manufacturing P2P Dashboard](05_Screenshots/Delta_P2P_Dashboard.png)

> **Please note:** This is an independent learning project. The company and all data are fictional, nothing was extracted from a live SAP system, and the figures below are indicative only. They are not audited financial results.

---

## Table of Contents

1. [Summary](#1-summary)
2. [Project Overview](#2-project-overview)
3. [Data Preparation and Quality](#3-data-preparation-and-quality)
4. [KPIs](#4-kpis)
5. [Findings](#5-findings)
6. [Risks](#6-risks)
7. [Recommendations](#7-recommendations)
8. [Action Plan](#8-action-plan)
9. [Limitations and Assumptions](#9-limitations-and-assumptions)
10. [Conclusion](#10-conclusion)

---

## 1. Summary

Procurement data in real organisations is rarely clean. Records go missing, amounts don't agree with each other, and references between documents get broken. That makes it hard to trust the numbers, and harder still to make decisions from them.

For this project I took a simulated procurement dataset for Delta Manufacturing GmbH, cleaned it in Excel, modelled it in Power BI and wrote the KPIs in DAX. The result is an interactive dashboard that looks at four areas:

- **Procurement spend:** how much is being purchased and where the money goes.
- **Supplier performance:** whether deliveries are complete and whether they arrive on time.
- **Invoice verification:** whether invoices agree with what was ordered and received.
- **Payment management:** whether suppliers are paid on time, and how much is still outstanding.

A few results stood out and need attention. The on-time delivery rate is **36.73%**, the on-time payment rate is **63.27%**, and **€6.88K** in invoices is still pending.

A second goal of the project was to show why data quality has to come first. Missing values, inconsistent amounts, invalid quantities and incomplete references all have to be found and investigated before any KPI can be trusted.

**Objective:** to show how raw procurement data can be turned into insight that supports supplier management, operational efficiency, financial control and better decisions.

---

## 2. Project Overview

### 2.1 Business scenario

Delta Manufacturing GmbH is a fictional manufacturer that buys materials from several suppliers to keep production running. It follows a standard Procure-to-Pay process, which starts with a purchase requisition and ends with a payment to the supplier. The dataset covers these steps:

1. **Purchase requisition:** an internal need for materials is identified and recorded.
2. **Supplier selection:** a supplier is chosen based on what is being bought.
3. **Purchase order:** an order is created with agreed quantities and prices.
4. **Goods receipt:** delivered materials are recorded and checked against the order.
5. **Invoice verification:** the supplier's invoice is checked against the order and the goods receipt.
6. **Supplier payment:** approved invoices are paid.

### 2.2 Objectives

- Analyse procurement spend and purchasing activity.
- Evaluate supplier delivery performance and punctuality.
- Find invoice discrepancies and verification exceptions.
- Monitor pending invoices and payment timeliness.
- Identify data quality issues that could affect reporting accuracy.
- Build an interactive Power BI dashboard for procurement monitoring.
- Turn the results into practical business recommendations.

### 2.3 Tools

| Tool | What I used it for |
|---|---|
| Microsoft Excel | Managing the raw data, cleaning and validation |
| Power BI Desktop | Data modelling, dashboard and visuals |
| DAX | KPI calculations and measures |
| GitHub | Documentation, version control and portfolio |
| SAP P2P concepts | Understanding the process and workflow behind the data |

The project simulates SAP-related procurement processes. It does not use transactions from a live SAP system.

### 2.4 Repository structure

```
Delta-Manufacturing-P2P-Analytics/
│
├── 01_Raw_Data/                   Original uncorrected P2P dataset
├── 02_Cleaned_Data/               Cleaned dataset and correction log
├── 03_PowerBI/                    Interactive Power BI dashboard
├── 04_Business_Analysis_Report/   Written findings and recommendations
├── 05_Screenshots/                Dashboard screenshot
├── 06_Presentation/               Project presentation (PowerPoint)
└── README.md
```

### 2.5 Dashboard features

- KPI cards for orders, spend, delivery, invoice and payment measures.
- Supplier delivery performance comparison.
- On-time versus late delivery analysis.
- Invoice verification analysis.
- Procurement spend by supplier.
- Interactive filters for supplier, material and payment status.

---

## 3. Data Preparation and Quality

Any dashboard is only as good as the data behind it, so I treated preparation as a proper stage of the project and not a quick step before the visuals.

The original dataset had data quality problems built into it on purpose, to reflect what can go wrong in real procurement records.

### 3.1 Issues identified

| Issue | Why it matters |
|---|---|
| Duplicate transaction IDs | Counts are wrong and values get double-counted |
| Missing supplier or material IDs | Supplier and material reports are incomplete |
| Missing unit prices | Procurement values can't be calculated correctly |
| Incorrect purchase order amounts | Spend is misstated |
| Negative or invalid quantities | Purchasing and inventory analysis is distorted |
| Inconsistent invoice amounts | Could point to verification exceptions |
| Missing payment dates | Payment performance can't be fully reported |
| Inconsistent payment statuses | Outstanding payments are calculated incorrectly |
| Missing or inconsistent references | Hard to connect a PO to its goods receipt and invoice |

### 3.2 How I cleaned the data

1. Went through the raw workbook and each of its worksheets.
2. Looked for missing values, duplicate references and inconsistent records.
3. Compared quantities and unit prices with the calculated order amounts.
4. Compared goods receipt quantities with the quantities ordered.
5. Checked invoice values against the purchase order and goods receipt where the information was available.
6. Reviewed payment statuses against due dates and payment dates.
7. Logged each issue along with a proposed correction.
8. Prepared the cleaned dataset for Power BI.

### 3.3 What I couldn't fix

Not every issue could be settled from the data alone. Where I couldn't verify the right value independently, I kept the record as an exception for further investigation and did not overwrite it with an assumption. A guessed correction shouldn't be treated as a confirmed fact.

The analysis therefore runs on the current cleaned dataset, and the unresolved records may still affect some of the KPI results.

---

## 4. KPIs

The dashboard has seven KPIs that give an overview of procurement and supplier performance.

### 4.1 Results

| KPI | Result | What it measures |
|---|---:|---|
| Total Purchase Orders | 50 | Purchasing activity |
| Total Procurement Spend | €515.03K | Recorded procurement expenditure |
| On-Time Delivery Rate | 36.73% | Delivery punctuality |
| Supplier Delivery Performance | 81.63% | Delivery completeness |
| Invoice Matching Rate | 91.67% | Invoice matching among classifiable records |
| On-Time Payment Rate | 63.27% | Payment timeliness |
| Pending Payment Value | €6.88K | Recorded outstanding invoice value |

These are the current dashboard outputs and should be read as indicative, not as audited figures.

### 4.2 How each KPI works

**Total Purchase Orders**
The number of distinct purchase orders in the dataset. It gives a sense of how much purchasing activity took place in the period.

**Total Procurement Spend**
The sum of the expected purchase order amounts in the cleaned dataset. It is used to track spending and see where most of the money goes.

**On-Time Delivery Rate**
The percentage of deliveries recorded as arriving on or before the expected delivery date. A low rate may point to problems with supplier scheduling, transport or coordination, but the data alone doesn't say which.

**Supplier Delivery Performance**
The share of delivery records classified as complete, out of complete, short and over-delivered records. This is a different thing from on-time delivery. A delivery can be complete but late, or on time but incomplete.

**Invoice Matching Rate**
The share of invoices classified as matched, out of those classified as either matched or discrepant. Records marked "cannot verify" or "no invoice" are left out of the denominator. This means the percentage should not be read as the share of all purchase orders that successfully completed invoice verification.

**On-Time Payment Rate**
The share of classifiable payment records paid on or before the due date, out of records classified as on time or late.

**Pending Payment Value**
The recorded invoice amount for invoices marked as pending. It shows how much in outstanding payment obligations is visible in the dataset.

---

## 5. Findings

### 5.1 Spend and supplier concentration

The dashboard shows total spend of €515.03K across 50 purchase orders. The supplier-spend visual shows that a large share of that spend goes to one supplier.

**What this could mean:** heavy reliance on one supplier creates dependency. If that supplier has a production problem, a capacity limit, a transport disruption or financial trouble, Delta could be affected quickly. That said, concentration isn't automatically bad. It can come from deliberate sourcing decisions, volume discounts or materials that only a few suppliers can provide.

**Worth looking at:**

- The share of total spend that goes to each supplier.
- Which critical materials come from the most concentrated suppliers.
- Whether there are alternative suppliers for strategically important materials.
- Pricing and purchasing agreements with the main supplier.
- Whether the concentration is commercially justified.

This observation should be checked against the underlying purchase order records before it is treated as a confirmed risk.

### 5.2 Delivery completeness vs. punctuality

- Supplier Delivery Performance: **81.63%**
- On-Time Delivery Rate: **36.73%**

The gap between these two numbers is the most important thing in the dashboard. Delivery performance only asks whether the full quantity was delivered. On-time delivery only asks whether it arrived when expected.

So most deliveries are complete, but a large share of them arrive late. They need to be managed as two separate dimensions. A supplier can deliver everything that was ordered and still hold up production, and a supplier can deliver on time and still send less than ordered. In a manufacturing setting, late materials affect production schedules, inventory availability and planning.

**Worth looking at:**

- Expected delivery dates against actual receipt dates.
- Suppliers with repeated late deliveries.
- Short deliveries and over-deliveries, tracked separately.
- Regular supplier performance reviews.
- Delivery reliability as a factor in future sourcing decisions.

### 5.3 Invoice verification and financial control

The invoice matching rate is **91.67%**.

Invoice verification is a key control in P2P. It makes sure suppliers are paid only for what was actually ordered and received. This is done through three-way matching, which compares:

1. **Purchase order:** what the company agreed to buy.
2. **Goods receipt:** what the company actually received.
3. **Supplier invoice:** what the supplier is asking to be paid for.

Discrepancies can come from differences in quantities, unit prices, taxes, additional charges or incomplete references between documents. If they aren't investigated, the result can be incorrect payments, delayed approvals or disputes with suppliers.

**Worth looking at:**

- Every invoice classified as a discrepancy.
- Invoice quantities against goods receipt records.
- Unit prices against the approved purchase order.
- Missing documents, which should be obtained before an invoice is approved.
- A documented process for resolving exceptions.

### 5.4 Supplier payments

The on-time payment rate is **63.27%**, and the pending payment value is **€6.88K**.

Paying on time matters for supplier relationships and for financial discipline. Late payments can make suppliers unhappy, weaken the company's position in future negotiations, and in some cases lead to contractual penalties or supply interruptions.

Pending payments need careful reading, though. An invoice may be pending because it is waiting for approval, for documentation, for a discrepancy to be resolved, or simply for its scheduled payment date. A pending invoice is not necessarily an overdue one.

**Worth looking at:**

- Invoice due dates against payment dates.
- Overdue invoices separated from those not yet due.
- Pending invoices that have unresolved discrepancies.
- A regular accounts payable review.
- Closer coordination between procurement, finance and accounts payable to clear exceptions.

---

## 6. Risks

The findings point to several areas that management should keep an eye on.

| Risk area | Possible business impact | Suggested control |
|---|---|---|
| Supplier concentration | Dependency on a limited supplier base | Supplier diversification, sourcing reviews |
| Late deliveries | Production disruption, material shortages | Delivery tracking, supplier scorecards |
| Incomplete deliveries | Inventory shortages, extra follow-up | Goods receipt quantity checks |
| Invoice discrepancies | Incorrect payments, financial loss | Three-way matching, exception management |
| Late supplier payments | Supplier dissatisfaction, possible penalties | AP ageing, due-date monitoring |
| Poor data quality | Inaccurate reports, unreliable decisions | Data validation, master-data controls |

These are potential risks suggested by the results. The dataset doesn't show that any of them has already caused an actual loss or disruption.

---

## 7. Recommendations

### 7.1 Strengthen supplier performance management

Set up a supplier scorecard that tracks on-time delivery percentage, delivery completeness, the number of short and over-deliveries, how often invoice discrepancies occur, and spend by supplier. Review it periodically and use it in supplier selection and negotiations.

### 7.2 Improve delivery planning and monitoring

Introduce a process that compares planned and actual receipt dates. Where possible, identify recurring delays, ask suppliers for updated delivery commitments, escalate delays on critical materials, and improve communication between procurement, suppliers and the warehouse.

### 7.3 Strengthen three-way matching

Use one consistent invoice verification procedure. Invoices should be checked against purchase orders and goods receipts before payment is approved, and any difference in quantity or price should be documented and resolved through an exception process.

### 7.4 Improve accounts payable visibility

Track pending invoices, approved invoices awaiting payment, invoices due soon, overdue invoices, and invoices under dispute as separate groups. This would help finance prioritise payments and avoid delays that could have been prevented.

### 7.5 Set up stronger data governance

Add validation rules to improve the reliability of procurement records:

- Unique transaction IDs.
- Mandatory supplier and material references.
- Positive, valid order quantities.
- Valid unit prices and calculated amounts.
- Consistent date formats.
- Logical combinations of payment status and payment date.
- Traceable links between purchase orders, goods receipts and invoices.

### 7.6 Expand the analytics

The dashboard could be extended with:

- Supplier risk segmentation.
- Monthly spend trends.
- Purchase price variance analysis.
- Supplier lead-time analysis.
- Invoice exception ageing.
- Overdue payment analysis.
- Material-level spend analysis.

These would give management a deeper view of procurement efficiency and supplier risk.

---

## 8. Action Plan

| Priority | Action | Suggested owner | Measure |
|---|---|---|---|
| High | Investigate late delivery records | Procurement / Supplier Management | On-time delivery rate |
| High | Review pending and overdue invoices | Accounts Payable | Pending and overdue invoice value |
| High | Resolve invoice discrepancies | Procurement / Finance | Invoice matching rate |
| Medium | Review supplier spend concentration | Strategic Procurement | Spend share by supplier |
| Medium | Introduce supplier scorecards | Supplier Management | Supplier performance KPIs |
| Medium | Strengthen data validation controls | Procurement Operations / Data Team | Number of data quality exceptions |

These priorities are my proposals based on the current dashboard. They are not actions that have been approved or carried out.

---

## 9. Limitations and Assumptions

Keep these in mind when reading the results:

1. **Simulated data:** the dataset is fictional and doesn't represent real company transactions.
2. **Unresolved data issues:** some records still have missing values, inconsistent amounts or proposed corrections that would need independent verification.
3. **KPI definitions:** the values depend on the calculation logic and on which records are included in each denominator.
4. **Available information:** the dataset doesn't show the root causes of late deliveries, invoice discrepancies or payment delays.
5. **Supplier concentration:** this should be confirmed with validated, transaction-level data.
6. **Pending payments:** pending value doesn't automatically mean overdue.
7. **Delivery performance:** this KPI is based on recorded status categories, not on quantities.
8. **Transaction relationships:** where a purchase order has several goods receipts or invoices, a consolidated dataset may not capture every detail at transaction level.

Because of these, the dashboard should be treated as an analytical demonstration and not as an audited financial or operational report.

---

## 10. Conclusion

This project shows how raw procurement data can be turned into something a business can use. By combining Excel cleaning, Power BI visuals and DAX calculations, I built one view of spend, supplier delivery performance, invoice verification and supplier payments.

The main lesson for me was that you can't judge procurement from a single KPI. Delivery completeness and punctuality have to be looked at separately. Invoice matching depends on reliable references between documents. Pending payments only mean something once you know the due dates and approval status.

It also showed me that analytics is about more than building a dashboard. It needs an understanding of the business process, the quality of the data, the operational risks, and the decisions the numbers are meant to support.

**Overall takeaway:** reliable data, good supplier monitoring and stronger P2P controls help an organisation see what is happening, manage risk, and make better purchasing decisions.

---

**Project type:** Simulated SAP Procure-to-Pay (P2P) analytics case study
**Organisation:** Delta Manufacturing GmbH (fictional)
**Tools:** Microsoft Excel | Power BI | DAX | GitHub
**Focus areas:** Procurement analytics, supplier performance, invoice verification, accounts payable, data quality

*This is an independent educational portfolio project using fictional data. No live SAP system, confidential company information or real business transactions were used.*


---

## Copyright & Intellectual Property

© 2026 Anwita Kunde. All Rights Reserved.

This SAP Procure-to-Pay Analytics project is an original portfolio project developed by the author.

The project includes original documentation, dashboard designs, analytical models, DAX calculations, data-cleaning processes and supporting materials.

This repository is provided for portfolio demonstration, educational viewing and recruitment evaluation.

No permission is granted to reproduce, redistribute, republish or commercially use this project or its original components without prior written authorization from the author.

**Author:** Anwita Kunde  
**Project:** SAP Procure-to-Pay Analytics – Delta Manufacturing GmbH  
**Year:** 2026

