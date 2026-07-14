# Internal-Audit-Sampling-Testing-Tool

A scalable internal audit analytics project that applies **risk-based and statistical sampling** to a large transaction population, performs automated audit test procedures, identifies exceptions, and extrapolates sample results to estimate population-level control risk and financial exposure.

The project simulates how internal audit teams test large Procure-to-Pay transaction populations using **PySpark, Databricks, SQL, Python, and statistical methods**.

---

## Project Overview

Internal auditors often cannot manually test every transaction in a large population. They therefore use statistical, stratified, and risk-based sampling methods to select representative transactions for detailed testing.

This project automates that workflow by:

1. Preparing and validating a large transaction population.
2. Assigning transaction-level risk scores.
3. Dividing transactions into risk and value strata.
4. Selecting audit samples using multiple sampling methods.
5. Running automated control tests on sampled transactions.
6. Classifying and analysing exceptions.
7. Estimating population exception rates and financial exposure.
8. Producing dashboard-ready outputs and audit documentation.

---

## Business Problem

A company processes hundreds of thousands of vendor payments across multiple departments and locations. The internal audit team needs to determine whether transactions comply with approval, procurement, vendor, documentation, and accounting controls.

Testing the complete population manually is inefficient. The audit team requires a scalable solution that can:

- Prioritise high-risk transactions.
- Select representative samples.
- Detect control failures.
- Measure sample exception rates.
- Estimate the likely number and value of exceptions in the full population.
- Present results in an audit-ready format.

---

## Project Objectives

- Build a realistic Procure-to-Pay transaction population.
- Apply risk-based stratification across large datasets.
- Implement random, systematic, and stratified sampling.
- Test key financial and operational controls.
- Measure exception rates by control, business unit, and risk tier.
- Calculate confidence intervals for population exception rates.
- Estimate projected exceptions and financial exposure.
- Produce reusable audit evidence, methodology, and findings reports.

---

## Technology Stack

| Technology | Usage |
|---|---|
| PySpark | Large-scale cleaning, stratification, sampling, and exception detection |
| Databricks | Scalable notebook execution and Delta table management |
| Spark SQL | Audit test procedures, joins, aggregations, and reconciliations |
| Python | Dataset generation, statistical calculations, and extrapolation |
| Pandas | Small-output validation and reporting |
| SciPy / Statsmodels | Confidence interval calculations |
| Delta Lake | Storage of raw, processed, sampled, and tested datasets |
| Power BI | Audit coverage, exception, risk, and exposure dashboard |
| GitHub | Version control and project documentation |

---

## Project Architecture

```text
Raw Transaction Population
          |
          v
Data Cleaning and Validation
          |
          v
Risk Scoring and Stratification
          |
          v
Statistical Sample Selection
          |
          v
Automated Audit Testing
          |
          v
Exception Classification
          |
          v
Statistical Extrapolation
          |
          v
Dashboard and Audit Report
```

---

## Dataset

The project uses synthetic Procure-to-Pay data containing approximately:

- 200,000 payment transactions
- 2,000 vendors
- 300 employees and approvers
- Multiple business units
- Manual and automated entries
- Low-, medium-, high-, and critical-risk transactions
- Deliberately embedded control exceptions

### Main Transaction Fields

| Column | Description |
|---|---|
| `transaction_id` | Unique transaction identifier |
| `invoice_id` | Vendor invoice number |
| `vendor_id` | Vendor identifier |
| `business_unit` | Department responsible for the transaction |
| `transaction_date` | Original invoice date |
| `posting_date` | Accounting posting date |
| `payment_date` | Date on which payment was processed |
| `invoice_amount` | Amount stated on the invoice |
| `payment_amount` | Amount actually paid |
| `currency` | Transaction currency |
| `approval_status` | Approved, Pending, Rejected, or Missing |
| `approver_id` | Employee responsible for approval |
| `approval_limit` | Maximum amount the approver can authorise |
| `purchase_order_id` | Related purchase order |
| `invoice_vendor_name` | Vendor name on the invoice |
| `master_vendor_name` | Vendor name in the approved master |
| `bank_account_invoice` | Bank account stated on the invoice |
| `bank_account_master` | Approved vendor bank account |
| `entry_type` | Manual or Automated |
| `created_by` | User who created the transaction |
| `document_reference` | Supporting-document reference |
| `payment_status` | Paid, Pending, or Cancelled |
| `risk_country` | Low-, Medium-, or High-risk jurisdiction |
| `is_related_party` | Related-party indicator |

---

## Embedded Audit Exceptions

The synthetic population contains known exceptions so that the testing logic can be validated.

| Exception Type | Approximate Population Rate |
|---|---:|
| Duplicate payments | 1.0% |
| Missing approvals | 2.5% |
| Approval-limit breaches | 1.5% |
| Vendor-name mismatches | 1.0% |
| Bank-account mismatches | 0.5% |
| Back-dated entries | 2.0% |
| Missing purchase orders | 3.0% |
| Missing supporting documents | 2.5% |

---

## Risk Scoring Methodology

Each transaction receives a risk score based on its characteristics.

| Risk Indicator | Score |
|---|---:|
| Payment above ₹500,000 | 30 |
| Manual journal or payment entry | 15 |
| High-risk country | 15 |
| Missing approval | 25 |
| Vendor-name mismatch | 20 |
| Bank-account mismatch | 30 |
| Related-party transaction | 20 |
| Missing purchase order | 15 |
| Weekend posting | 5 |
| Newly created vendor | 10 |

### Risk Tiers

| Risk Score | Risk Tier | Sampling Treatment |
|---:|---|---|
| 60 or above | Critical | 100% testing |
| 40–59 | High | 40% sample |
| 20–39 | Medium | 15% sample |
| Below 20 | Low | 5% sample |

The scoring model is configurable and can be adjusted according to the organisation's risk appetite and audit methodology.

---

## Sampling Methods

### 1. Risk-Based Sampling

Critical-risk transactions are fully tested. Larger sample proportions are selected from high-risk groups, while smaller proportions are selected from medium- and low-risk populations.

### 2. Stratified Random Sampling

Transactions are grouped into strata based on:

- Risk tier
- Business unit
- Transaction-value band
- Manual versus automated entry
- Vendor-risk category

Random samples are selected independently from each stratum to ensure sufficient representation.

### 3. Simple Random Sampling

Every transaction in the selected population has an equal probability of selection.

### 4. Systematic Sampling

Transactions are sorted and every `n`th transaction is selected after a random starting point.

### 5. Monetary Unit Sampling

Transactions with higher monetary values have a greater probability of selection. This method is useful when the audit objective focuses on potential financial misstatement or exposure.

---

## Audit Test Procedures

### Test 1: Duplicate Payment

Flags multiple transactions with the same:

```text
Vendor ID + Invoice ID + Payment Amount
```

### Test 2: Missing Approval

Flags transactions where:

```text
approval_status is null or missing
OR
approver_id is null or missing
```

### Test 3: Approval-Limit Breach

Flags transactions where:

```text
payment_amount > approval_limit
```

### Test 4: Vendor-Name Mismatch

Compares the invoice vendor name with the approved vendor-master name.

### Test 5: Bank-Account Mismatch

Compares the bank account on the invoice with the approved bank account in the vendor master.

### Test 6: Back-Dated Entry

Flags transactions where the delay between posting and payment exceeds the permitted period.

```text
datediff(payment_date, posting_date) > 30
```

### Test 7: Missing Purchase Order

Flags high-value payments without a valid purchase order.

```text
payment_amount > 50000
AND purchase_order_id is null
```

### Test 8: Inactive or Blocked Vendor

Flags transactions processed for vendors marked as inactive or blocked.

### Test 9: Missing Supporting Document

Flags transactions without an invoice image, document reference, or supporting evidence.

### Test 10: Threshold Splitting

Identifies multiple transactions from the same vendor that individually remain below an approval threshold but collectively exceed it within a short period.

---

## Statistical Extrapolation

Sample results are projected to the complete population.

### Sample Exception Rate

```text
Sample Exception Rate =
Number of Sample Exceptions / Total Sample Size
```

### Projected Number of Exceptions

```text
Projected Exceptions =
Sample Exception Rate × Population Size
```

### Monetary Exception Rate

```text
Monetary Exception Rate =
Sample Exception Amount / Total Sample Value
```

### Projected Financial Exposure

```text
Projected Financial Exposure =
Monetary Exception Rate × Population Value
```

### Confidence Interval

A confidence interval is calculated for the estimated population exception rate.

For a normal approximation:

```text
p̂ ± z × sqrt[p̂(1 − p̂) / n]
```

Where:

- `p̂` = observed sample exception rate
- `z` = confidence coefficient
- `n` = sample size

Wilson or exact binomial intervals can also be used when the sample is small or the exception rate is close to zero.

> Extrapolated results are audit estimates and should not be treated as confirmed population errors without further investigation.

---

## Databricks Tables

The project creates the following Delta tables:

```text
audit.transactions_raw
audit.vendor_master
audit.employee_approval_limits
audit.transactions_cleaned
audit.transactions_risk_scored
audit.audit_sample
audit.test_results
audit.audit_exceptions
audit.extrapolation_results
```

---

## Repository Structure

```text
internal-audit-sampling-tool/
|
|-- data/
|   |-- raw/
|   |   |-- transactions.csv
|   |   |-- vendor_master.csv
|   |   `-- employee_approval_limits.csv
|   |
|   `-- processed/
|       |-- cleaned_transactions.csv
|       |-- audit_sample.csv
|       |-- audit_exceptions.csv
|       `-- extrapolation_results.csv
|
|-- notebooks/
|   |-- 01_generate_audit_data.py
|   |-- 02_population_validation.py
|   |-- 03_risk_stratification.py
|   |-- 04_statistical_sampling.py
|   |-- 05_audit_control_testing.sql
|   |-- 06_exception_analysis.py
|   `-- 07_statistical_extrapolation.py
|
|-- sql/
|   |-- duplicate_payment_test.sql
|   |-- missing_approval_test.sql
|   |-- vendor_mismatch_test.sql
|   |-- threshold_breach_test.sql
|   `-- backdated_entry_test.sql
|
|-- dashboard/
|   `-- audit_testing_dashboard.pbix
|
|-- documentation/
|   |-- sampling_methodology.md
|   |-- risk_control_matrix.xlsx
|   |-- test_procedure_document.md
|   `-- audit_findings_report.md
|
|-- requirements.txt
|-- LICENSE
`-- README.md
```

---

## Implementation Workflow

### Step 1: Generate the Population

Run:

```text
notebooks/01_generate_audit_data.py
```

This notebook creates synthetic transactions, vendor-master records, approver information, and known audit exceptions.

### Step 2: Validate the Population

Run:

```text
notebooks/02_population_validation.py
```

Validation includes:

- Duplicate transaction IDs
- Null-value checks
- Invalid dates
- Negative or zero payment values
- Invalid vendor references
- Invalid approver references
- Reconciliation of record counts and values

### Step 3: Calculate Risk Scores

Run:

```text
notebooks/03_risk_stratification.py
```

The notebook assigns risk indicators, calculates the total risk score, and classifies each transaction into a risk tier.

### Step 4: Select the Audit Sample

Run:

```text
notebooks/04_statistical_sampling.py
```

The notebook performs risk-based and stratified sampling and records the sampling method, stratum, and selection probability for every sampled transaction.

### Step 5: Execute Audit Tests

Run:

```text
notebooks/05_audit_control_testing.sql
```

Each selected transaction is tested against the defined audit procedures.

### Step 6: Analyse Exceptions

Run:

```text
notebooks/06_exception_analysis.py
```

Exceptions are classified by:

- Control
- Business unit
- Vendor
- Risk tier
- Severity
- Root-cause category
- Monetary value

### Step 7: Extrapolate Results

Run:

```text
notebooks/07_statistical_extrapolation.py
```

The notebook calculates sample exception rates, confidence intervals, projected population exceptions, and estimated financial exposure.

---

## Installation

### Prerequisites

- Python 3.10 or later
- PySpark
- Databricks workspace or local Spark environment
- Power BI Desktop for dashboard development

### Clone the Repository

```bash
git clone https://github.com/your-username/internal-audit-sampling-tool.git
cd internal-audit-sampling-tool
```

### Install Python Dependencies

```bash
pip install -r requirements.txt
```

Suggested dependencies:

```text
pyspark
pandas
numpy
scipy
statsmodels
faker
openpyxl
```

---

## Databricks Setup

1. Create a Databricks workspace.
2. Create or start a Spark cluster.
3. Upload the project notebooks.
4. Upload the raw CSV files or generate them inside Databricks.
5. Create the `audit` database.
6. Save processed outputs as Delta tables.
7. Run notebooks in numerical order.

Example:

```sql
CREATE DATABASE IF NOT EXISTS audit;
```

---

## Example PySpark Stratified Sampling

```python
sampling_fractions = {
    "Critical": 1.00,
    "High": 0.40,
    "Medium": 0.15,
    "Low": 0.05
}

audit_sample_df = risk_scored_df.sampleBy(
    col="risk_tier",
    fractions=sampling_fractions,
    seed=42
)
```

For production audit sampling, the selected sample should also be checked against required minimum sample sizes by stratum.

---

## Example SQL Audit Test

```sql
SELECT
    transaction_id,
    vendor_id,
    invoice_id,
    payment_amount,
    approval_limit,
    CASE
        WHEN approver_id IS NULL
          OR approval_status IS NULL
          OR approval_status <> 'Approved'
        THEN 1
        ELSE 0
    END AS missing_approval_exception,
    CASE
        WHEN payment_amount > approval_limit
        THEN 1
        ELSE 0
    END AS approval_limit_exception
FROM audit.audit_sample;
```

---

## Key Output Metrics

The final solution reports:

- Total population count
- Total population value
- Sample size
- Sample coverage percentage
- Sample value coverage
- Pass and fail counts
- Exception rate
- Exception amount
- Projected population exceptions
- Projected financial exposure
- Confidence interval
- Exceptions by control
- Exceptions by business unit
- Exceptions by risk tier
- Exceptions by vendor
- Root-cause distribution

---

## Power BI Dashboard

### Page 1: Population and Sampling Overview

- Total transaction population
- Total population value
- Sample size
- Sample coverage
- Transactions by risk tier
- Population versus sample by business unit
- Manual versus automated entries

### Page 2: Audit Test Results

- Tests performed
- Passed and failed tests
- Overall exception rate
- Exception rate by control
- Exceptions by business unit
- Risk heatmap
- Exception severity distribution

### Page 3: Extrapolation and Exposure

- Projected population exceptions
- Projected financial exposure
- Lower and upper confidence bounds
- Exception rate by risk tier
- Highest-risk controls
- Highest-exposure business units

### Page 4: Exception Details

- Transaction ID
- Vendor
- Business unit
- Failed control
- Exception amount
- Risk score
- Risk tier
- Auditor remarks
- Evidence status

---

## Audit Documentation

The project includes four audit deliverables:

### Sampling Methodology

Documents:

- Population definition
- Sampling objectives
- Sampling unit
- Stratification criteria
- Sample-size rationale
- Random seed
- Selection method
- Confidence level
- Limitations

### Risk Control Matrix

Maps:

- Business risks
- Control objectives
- Key controls
- Audit procedures
- Data fields
- Exception conditions
- Risk severity

### Test Procedure Document

Explains the purpose, logic, expected result, and exception criteria for every audit test.

### Audit Findings Report

Summarises:

- Scope
- Methodology
- Results
- Root causes
- Projected exposure
- Recommendations
- Management action plans

---

## Key Controls Covered

| Control Area | Audit Objective |
|---|---|
| Payment authorisation | Verify that payments were appropriately approved |
| Approval hierarchy | Confirm approvers acted within delegated limits |
| Duplicate prevention | Identify duplicate or repeated payments |
| Vendor-master integrity | Verify vendor details against approved master data |
| Bank-detail validation | Detect unauthorised changes to payment accounts |
| Purchase-order compliance | Confirm required POs exist |
| Supporting documentation | Verify evidence is complete |
| Period-end accounting | Detect unusual back-dated postings |
| Vendor status | Prevent payments to blocked or inactive vendors |
| Threshold compliance | Detect transaction splitting to bypass approvals |

---

## Project Outcomes

This project demonstrates the ability to:

- Process large datasets using distributed computing.
- Translate audit controls into SQL and PySpark rules.
- Design a risk-based audit sampling methodology.
- Apply statistical reasoning to audit evidence.
- Automate control testing and exception analysis.
- Estimate population-level risk from sample results.
- Present technical results as audit findings and business insights.
- Build an end-to-end analytics solution using Databricks and Power BI.

---

## Resume-Ready Project Description

**Internal Audit Sampling & Testing Tool | PySpark, Databricks, SQL, Python**

- Developed a scalable audit analytics pipeline to stratify over 200,000 Procure-to-Pay transactions by value, business unit, entry type, and transaction risk.
- Implemented risk-based, random, systematic, and stratified sampling methods using PySpark to generate representative audit samples.
- Automated control tests for duplicate payments, missing approvals, approval-limit breaches, vendor mismatches, back-dated entries, and missing documentation.
- Calculated sample exception rates, confidence intervals, projected population exceptions, and estimated financial exposure.
- Produced dashboard-ready audit results and documented the sampling methodology, control-testing procedures, findings, and recommendations.

---

## Future Enhancements

- Add anomaly detection using Isolation Forest or Autoencoders.
- Integrate document validation using OCR.
- Add continuous-control monitoring.
- Build an interactive Streamlit application.
- Add role-based audit review and sign-off workflows.
- Use MLflow to track anomaly-detection models.
- Automate Power BI refreshes.
- Add audit evidence attachments and review comments.
- Integrate with ERP systems such as SAP or Oracle.
- Add Benford's Law testing for unusual amount distributions.

---

## Disclaimer

This project uses synthetic data and is intended for learning and portfolio demonstration purposes. Sampling methodology, confidence levels, and extrapolation approaches should be reviewed and approved by qualified audit professionals before being used in a real audit engagement.

---

## Author

**Krishna Rathi**

Aspiring Data Analyst with interests in analytics, internal audit, risk, controls, PySpark, Databricks, SQL, Python, and business intelligence.
