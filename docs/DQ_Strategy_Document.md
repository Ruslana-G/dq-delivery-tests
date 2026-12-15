# DQ Strategy Document — DQ_Delivery

**Author:** [your name]
**Project:** DQ_Delivery
**Last updated:** [date]
**Status:** Draft — In Progress

> This document is built incrementally throughout Course 1. Each module adds to a specific section.
> Do not delete the guiding questions — answer them inline, then remove the guidance text in italics once filled in.
> Mentor reviews this document in full at the Phase 1 → Phase 2 checkpoint (end of Block II).

---

## 1. Purpose & Scope

### 1.1 Business Goal

**RutaRápida** is a delivery company that has grown to cover five regions of Spain. Its data lives in separate systems, so getting a full picture of how the business is doing means collecting numbers from different places and combining them manually. That worked while the company was small, but with more orders and more regions it no longer gives managers the answers they need.

**DQ_Delivery** solves this by collecting the raw data in one place and processing it step by step until it is ready for a dashboard. Instead of searching through several sources, the Operations Lead and the Finance Lead can open one screen and see how deliveries, revenue, and couriers are performing.

For a courier company, each of these areas is directly connected to its results. Late deliveries mean the service promise to customers is broken, so the company needs to see where SLA issues are concentrated. Cancellations and refunds reduce the revenue the company actually keeps, so gross order value alone is not enough. And couriers are a limited resource: if they are not balanced across regions and demand peaks, some areas will struggle while others are underused. With DQ_Delivery, problems can be noticed early and decisions can be based on data.

### 1.2 Data Sources in Scope

| Source | System type | Format | What it provides |
|--------|-------------|--------|------------------|
| CRM (Customer Relationship Management) | Relational OLTP (PostgreSQL) | CSV | Customers (contacts, region, customer type, active flag) and their delivery addresses |
| OMS (Order Management System) | Document-oriented REST API | JSON | Orders, order items, order status history, couriers, product catalog, product categories |
| PMS (Payment Management System) | Relational financial ledger | Parquet | Payments linked to orders and refunds linked to payments |

### 1.3 Project Team & DQE Responsibilities

**Roles on the project**
On a project like DQ_Delivery I would expect six core roles: Data Owner, Data Engineer, Analytics Engineer, DQE, and two business stakeholders — the Operations Lead and the Finance Lead. Each of them has a clear piece of work: defining what the data means, loading it, transforming it, checking it, and using it for decisions. Some roles from the wider data world are not needed here. There is no machine learning or forecasting, so there is no work for Data Scientists or MLOps engineers. The infrastructure is small, so a separate DevOps role is not necessary, and the Data Engineer covers it. KPI definitions are handled by the Data Owner rather than a separate Data Analyst. One role I would realistically add is a Data Steward: the company stores customer data in Spain, so GDPR and access control will matter even though the project documents do not mention it.
**What the DQE is responsible for**
The DQE's main job is to find data problems and describe them clearly enough for the right person to fix them. According to the RACI matrix, data quality issue flagging is the only activity where the DQE is both Responsible and Accountable, so detecting and documenting issues is fully their area. In practice this includes:
> profiling the data to understand what it looks like and where it may be broken;
> defining quarantine thresholds for records that should not reach the reports;
> running reconciliation tests that compare numbers between the source, the pipeline layers, and the API;
> executing the dashboard acceptance tests before the business signs off.

When an issue is found, the DQE records which test failed and on which layer, then passes it on to the Analytics Engineer for transformation logic, to the Data Engineer for loading or infrastructure problems, or to the Data Owner if a business rule is unclear. The DQE is also Responsible for proposing fix priority and for running the acceptance sign-off, but the final decision in both cases belongs to someone else. On almost every other activity the DQE is Consulted, because data quality can break at any step of the pipeline.

**What the DQE does NOT do**
The DQE does not fix the problems they find. In the RACI matrix, production fix implementation is assigned to the Data Engineer and the Analytics Engineer, while the DQE is only Consulted. The DQE also does not decide business rules. If it is unclear, for example, whether cancelled orders should count in delivery volume, the Data Owner is Accountable for that decision. The DQE's role is to detect and report problems, not to change the data or its meaning.

### 1.4 Definition of "Done"

**Definition of done**

The data quality work is done when the Operations Lead and the Finance Lead can use the dashboard for real decisions without checking the numbers somewhere else.
For this, the following should be true:
> The pipeline runs without errors, all API endpoints work, and the dashboard shows data with the default date range. Quarantined records are not included in any KPI.
> Every KPI on the dashboard is checked against a separate SQL query on the standardized tables. Order counts must match exactly. For rates and averages only small differences are allowed (for example, up to 0.5 pp for the on-time rate).
> The numbers match the business sources. For Operations: the on-time rate matches the order status history within 2 pp, cancelled orders are not lost, and unassigned orders match a direct count. For Finance: total revenue is within 1% of the PMS export, the refund rate matches the finance workbook, and duplicate payments do not inflate revenue.
> The same filters give the same results in different sections. For example, total orders in Delivery Performance and Resource Load are the same.
> If something does not meet the criteria, it is documented as a known gap, so the business knows what they are accepting.
> All three sections are signed off: DQE tests passed, the Analytics Engineer confirmed the logic, and the Operations Lead or Finance Lead approved.

Done does not mean there are no defects. It means all remaining issues are within tolerance or documented, and the business agrees to use the data.

## 2. Acronyms & Definitions


| Term | Definition in DQ_Delivery |
|------|---------------------------|
| Revenue | Sum of amount of PMS payments with payment_status = 'completed', filtered by payment **created_at**. Refunds are not subtracted (they are shown separately as Refund Rate). A completed payment for a cancelled order **is counted** in Total Revenue, and the same amount is also shown separately as Cancelled Revenue Lost. Known risk: duplicate **payment_id** rows are counted twice unless deduplicated. |
| On-Time Delivery | A delivered order where **actual_delivery_date <= promised_delivery_date** (both dates present). On-Time Rate is calculated only among delivered orders. |
| Active Courier | A courier with **is_active = TRUE** who has at least one order in the selected period. Inactive couriers with assigned orders are not counted. |
| Unassigned Order | An order with **courier_id = NULL**. This is a valid business state, not a data error, so these orders are not quarantined. |
| Quarantined Record | A row with **_is_quarantined = TRUE** in a standardized table (with the reason in **_quarantine_reason**). It is kept for investigation but must not affect any dashboard KPI. |

---

## 3. Entry & Exit Criteria

### 3.1 Entry Criteria

*Under what conditions does DQ testing start in this project? What needs to exist before you can begin (data availability, environment readiness, documentation)?*

[Your answer]

### 3.2 Exit Criteria

*Under what conditions is testing considered complete for a given scope (e.g., for Phase 1, or for a specific layer)? Include measurable acceptance thresholds where possible, not just "testing is finished."*

[Your answer]

### 3.3 Four Lines of Defense — Mapped to DQ_Delivery

*Map the four lines of defense to the actual DQ_Delivery pipeline. What gets checked at each line?*

| Line of Defense | What It Checks in DQ_Delivery |
|---|---|
| Pre-Screening | |
| 1st Line of Defense | |
| 2nd Line of Defense | |
| 3rd Line of Defense | |

---

## 4. DQ Best Practices for This Project

### 4.1 Profiling Metrics to Track

*Which metrics will you track over time, and why? (e.g., row counts per layer, null rates per critical column, job run times once pipelines run on a schedule)*

[Your answer]

### 4.2 SCD Mapping

*Which tables in DQ_Delivery are candidates for Slowly Changing Dimension tracking? Which SCD type applies, and why?*

[Your answer]

### 4.3 Data Contracts

*What should a Data Contract define before data is accepted into the staging layer? Sketch the shape of a contract for one source (e.g., crm.customers_staging) — fields, types, required/optional, allowed values.*

[Your answer]

---

## 5. Testing Types & Levels

*Which testing types apply to this project, and at what level? Map them to the DQ_Delivery pipeline. If a testing type does not apply to DQ_Delivery, put a dash (—) and briefly explain why.*

| Testing Type | Level | Applies Where in DQ_Delivery | Comment |
|---|---|---|---|
| Data Contract & Schema Validation | | | |
| Business Rules Validation | | | |
| Anomaly & Outlier Detection | | | |
| Data Migration Testing | | | |
| Idempotency Testing | | | |
| Volume Testing | | | |
| Data Masking & Governance | | | |
| Timeliness / SLA Monitoring | | | |
| Smoke Testing | | | |
| Regression Testing | | | |
| Reconciliation Testing| | |

---

## 6. Test Data & Environment (TDM Strategy)

### 6.1 PII Inventory

*List every field across the schema that qualifies as PII. Classify as Sensitive or Non-Sensitive.*

| Table | Field | PII Type |
|---|---|---|
| | | |

### 6.2 TDM Approach

*How will test data be handled for this project? Masking, synthetic generation, or both? Which fields need which approach?*

[Your answer]

### 6.3 Environment Notes

*Local Docker setup specifics relevant to testing — anything a future reader of this document needs to know to reproduce your test environment.*

[Your answer]

---

## 7. DQ Dimensions & Measurement Structure

*For each dimension, identify the most critical fields in DQ_Delivery, define how quality will be measured, and set an acceptable threshold.*

| Dimension | Table | Column | Formula | Threshold | Priority | Comments |
|---|---|---|---|---|---|---|
| Completeness | | | | | | |
| Uniqueness | | | | | | |
| Validity | | | | | | |
| Accuracy | | | | | | |
| Consistency | | | | | | |
| Timeliness | | | | | | |

---

## 8. Test Cases

*Minimum 15 test cases, each traceable to a business rule.*

| ID | Table | Column | DQ Dimension | Business Rule | Expected Result |  Severity |
|---|---|---|---|---|---|---|
| TC-001 | | | | | | |
| TC-002 | | | | | | |

*Add rows as test cases are designed. Each test case implemented in SQL or pytest should reference its ID (e.g., a comment `-- TC-014` in the SQL file).*

---

## Document History

| Date | Module | Change |
|---|---|---|
| | M01 | Initial draft — Section 1 |
