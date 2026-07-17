# Loan Recovery and Repayment Tracking System — Excel

## Project Overview

This is an Excel-based loan recovery and repayment tracking system designed to demonstrate how a financial institution undergoing liquidation can organise outstanding loan accounts, record debtor's repayments, reconcile transactions and generate individual repayment statements.

The workbook contains **150 fictional loan accounts** and **795 fictional repayment transactions** covering the period from **August 2019 to July 2026**.

The project was independently recreated for portfolio purposes using entirely fictional names, account balances, transaction references and financial figures. It contains no real customer or employer information.

---

## Business Context

When a financial institution enters liquidation, its outstanding loan portfolio must still be monitored and recovered.

Debtors make repayments through different channels, including:

* Mobile Money
* Bank deposits
* Bank transfers
* Cheques

The recovery team records each payment, verify it against the receiving bank or Mobile Money account and determine whether the transaction has been confirmed or returned.

Debtors also request repayment statements to:

* Review all payments made
* Confirm that every payment has been recorded
* Check their original loan balance
* Determine the total amount repaid
* View their current outstanding balance

This workbook was designed to support that process in a structured and user-friendly format.

---

## Project Objectives

The project aims to demonstrate how Microsoft Excel can be used to:

* Maintain a structured loan account register
* Record and monitor repayment transactions
* Reconcile confirmed and returned payments
* Calculate running outstanding balances
* Classify loans by performance and purpose
* Generate individual customer repayment statements
* Protect formulas while allowing controlled user input
* Prepare data for future loan portfolio analysis

---

## Dataset Summary

### Loan Accounts

The workbook contains **150 fictional loan accounts** distributed across five branches:

| Branch      | Number of Accounts |
| ----------- | -----------------: |
| Head Office |                 60 |
| Sakaman     |                 25 |
| Tema        |                 25 |
| Opeibea     |                 20 |
| Kumasi      |                 20 |
| **Total**   |            **150** |

Head Office has the largest number of accounts because it is assumed to manage a greater proportion of the institution’s loan portfolio.

### Loan Status

Each account is assigned one of four loan classifications:

| Loan Status | Number of Accounts |
| ----------- | -----------------: |
| Standard    |                100 |
| Loss        |                 18 |
| Doubtful    |                 17 |
| Settled     |                 15 |
| **Total**   |            **150** |

Loss, Doubtful and Settled accounts together represent one-third of the total portfolio. NB. Loss and Doubtful accounts were flagged by the institution before liquidation.

### Loan Categories

Accounts are also classified according to the original purpose of the loan:

* Business Loan
* Personal Loan
* School Loan
* Church Loan

The dataset contains patterns that support meaningful analysis:

* Business loans account for most Loss cases.
* Personal loans account for most Doubtful cases.
* School loans are predominantly classified as Standard.
* Church loans have the highest proportion of Settled accounts.

These patterns make it possible to analyse which loan categories are more likely to perform well, become doubtful or eventually be classified as losses.

---

## Loan Balance Structure

Each loan account contains:

* Principal
* Accumulated Interest
* Total Loan Balance
* Loan Status
* Loan Category

The total loan balance is calculated as:

> **Principal + Accumulated Interest**

The accumulated interest represents interest that had already accrued before the institution entered liquidation.

Interest stopped accumulating when the liquidation process began.

### Loss Accounts

Loss accounts have extremely high accumulated interest compared with their original principal. This represents long-outstanding loans that remained unpaid for extended periods before the institution entered liquidation.

<img width="939" height="540" alt="Screenshot 2026-07-17 at 7 31 57 AM" src="https://github.com/user-attachments/assets/b82f331a-0860-4eac-b01e-e0f2710b0a50" />


### Doubtful Accounts

Doubtful accounts generally have accumulated interest that is close to, or significantly higher than, their original principal.

These accounts have made only a few irregular repayments and still have substantial outstanding balances.

<img width="951" height="528" alt="Screenshot 2026-07-17 at 7 34 02 AM" src="https://github.com/user-attachments/assets/0af69980-9ac4-4ffb-980d-775823ca33f6" />

### Standard Accounts

Standard accounts have more reasonable accumulated interest and generally show more consistent repayment activity.

### Settled Accounts

Settled accounts retain their original principal and accumulated interest in the Account Register.

Their repayment transactions gradually reduce the outstanding balance until it reaches zero.

---

## Repayment Transaction Dataset

The workbook contains **795 fictional repayment transaction records** covering:

> **1 August 2019 to 14 July 2026**

<img width="973" height="649" alt="Screenshot 2026-07-17 at 7 40 21 AM" src="https://github.com/user-attachments/assets/087c604c-2f3b-42b3-9eb4-ceec22e85278" />


## Transaction Types

Four repayment methods are included:

### Mobile Money

Mobile Money references contain 10 digits.

Example:

```text
1110357882
```

### Cheque

Cheque references contain a three-letter bank code followed by six digits.

Example:

```text
EBG 000267
```

### Bank Deposit

Bank deposit references contain 12 alphanumeric characters.

Example:

```text
TT24535MC237
```

### Bank Transfer

Bank transfer references begin with `BT` followed by 10 digits.

Example:

```text
BT0881731283
```

---

## Transaction Confirmation

Every transaction is classified as either:

* Confirmed
* Returned

### Confirmed Transactions

Confirmed transactions have been successfully reconciled with the finance team and verified against the relevant bank or Mobile Money records.

Only confirmed transactions reduce the outstanding loan balance.

### Returned Transactions

Returned transactions represent failed payment attempts.

Most returned transactions are cheques, while a smaller number are Mobile Money reversals.

Returned payments remain visible in the customer’s transaction history but do not reduce the outstanding balance.

The dataset includes:

* 46 returned cheque transactions
* 13 returned Mobile Money transactions

Conditional formatting is used to make reconciliation results easier to identify:

* Confirmed transactions appear in green.
* Returned transactions appear in red.

---

## Repayment Behaviour

The fictional repayment history follows different patterns depending on the account classification.

### Loss Accounts

* Have no repayment transactions
* Represent accounts considered unrecoverable
* Carry extremely high accumulated interest
* Maintain their full outstanding balance

### Doubtful Accounts

* Have only a few repayments
* Show irregular payment patterns
* Often have long periods without activity
* Maintain large outstanding balances

### Standard Accounts

* Have more regular repayment activity
* May pay weekly, fortnightly or monthly
* Still have outstanding balances
* Demonstrate relatively better repayment behaviour

### Settled Accounts

* Have sufficient confirmed repayments to clear the original balance
* Reach a final outstanding balance of GH₵0.00
* May include returned transactions, but only confirmed payments contribute to settlement

All 15 Settled accounts were designed to reach a zero balance.

---

## Repayment Frequency

Repayment frequency varies according to the type of borrower.

Schools and churches generally make more frequent repayments, including:

* Weekly payments
* Fortnightly payments
* Monthly payments

Personal and business borrowers are more likely to make:

* Monthly repayments
* Irregular payments
* Larger one-off payments

Some accounts also experience missed payments and extended periods of inactivity.

---

## Workbook Structure

### 1. Account Register

The Account Register contains the complete fictional loan portfolio.

<img width="936" height="635" alt="Screenshot 2026-07-17 at 7 45 19 AM" src="https://github.com/user-attachments/assets/e89370de-ee7f-44e8-a889-af91692ee4a0" />

This sheet serves as the main reference table for all customer account information.

---

### 2. Repayment Transactions

This sheet contains every fictional repayment transaction.

It records:

* Payment date
* Branch
* Account name
* Payment amount
* Running outstanding balance
* Transaction method
* Transaction reference
* Confirmation status

The running balance is calculated as:

> **Original Loan Balance − Cumulative Confirmed Repayments**

Returned transactions are excluded from this calculation.

---

### 3. Repayment Statement

The Repayment Statement allows a user to select a customer account and retrieve the relevant account and repayment information.

<img width="1138" height="363" alt="Screenshot 2026-07-17 at 7 49 53 AM" src="https://github.com/user-attachments/assets/2c8c708b-20af-4de0-a6a1-8b81ea047254" />

Both confirmed and returned transactions are displayed so the customer can review the full transaction history.

Only confirmed payments reduce the outstanding balance.

The user-input cells are left unlocked, while formulas and statement results are protected from accidental editing.

---

### 4. Transaction Summary

The Transaction Summary provides an overview of the repayment dataset.

<img width="799" height="364" alt="Screenshot 2026-07-17 at 7 54 03 AM" src="https://github.com/user-attachments/assets/3e3f7940-6147-453c-b048-23ae6a3ae6b6" />

This sheet can support future portfolio analysis and dashboard development.

---

### 5. Design Notes

The Design Notes sheet explains:

* The purpose of the project
* Portfolio assumptions
* Branch allocation
* Loan classification patterns
* Interest treatment
* Repayment behaviour
* Balance-calculation logic
* Confidentiality considerations

  <img width="642" height="565" alt="Screenshot 2026-07-17 at 7 56 07 AM" src="https://github.com/user-attachments/assets/f824d0ae-1cc4-4b63-8024-3bdc67227421" />

---

### 6. Reference Lists

The Reference Lists sheet contains the values used for dropdown menus and data validation.

<img width="872" height="194" alt="Screenshot 2026-07-17 at 7 57 35 AM" src="https://github.com/user-attachments/assets/54619cac-e398-4305-9826-0278d0f0b1f2" />

---

## Excel Features and Skills Demonstrated

The project demonstrates the practical use of:

* Microsoft Excel
* Structured tables
* Data validation
* Dropdown lists
* Conditional formatting
* Sheet protection
* Cell locking and unlocking
* INDEX and MATCH
* Today ()
* SUMIFS
* COUNTIFS
* IF and IFERROR
* Running-balance calculations
* Customer account lookups
* Dynamic repayment statements
* Financial data reconciliation
* Loan portfolio classification
* Transaction monitoring
* Spreadsheet-based reporting

---

## How to Use the Repayment Statement

1. Open the Repayment Statement sheet.
2. Enter an Account Name in the designated input cell.
3. The customer’s account information will automatically populate.
4. Review the original principal and accumulated interest.
5. View the total confirmed repayments.
6. Review returned transactions separately.
7. Check the current outstanding balance.
8. Scroll through the complete repayment history.

The formulas and output cells are protected to prevent accidental changes.

---

## Potential Analysis

The dataset can be used to answer questions such as:

* Which branch manages the largest outstanding loan balance?
* Which loan category has the highest proportion of Loss accounts?
* Which loan category is most likely to settle its debt?
* Which branches have the largest number of Doubtful accounts?
* Which repayment method is used most frequently?
* What proportion of cheque payments are returned?
* How have confirmed collections changed over time?
* Which customer categories make the most frequent repayments?
* What percentage of the original loan portfolio has been recovered?
* Which accounts have experienced the longest repayment inactivity?

The workbook can also be connected to Power BI for further analysis and dashboard development.

---

## Confidentiality and Data Disclaimer

This project is an independently recreated portfolio demonstration.

All of the following are entirely fictional:

* Customer names
* Account IDs
* Branch allocations
* Loan balances
* Transaction amounts
* Transaction dates
* Transaction references
* Loan classifications
* Repayment histories

No real customer data, employer information, bank account details, Mobile Money details or confidential financial records are included in this repository.

The workbook is intended strictly for educational and portfolio purposes.

---

## Author

**Edwin Debrah**

Economics graduate and data analytics professional with experience in banking operations, loan recovery reporting, financial reconciliation, spreadsheet development and accounting record management.

### Skills

* Microsoft Excel
* SQL
* Power BI
* Financial data analysis
* Loan recovery reporting
* Bank reconciliation
* Data cleaning
* Dashboard development
* Financial record management

---

## Repository Contents

```text
Loan-Recovery-and-Repayment-Tracking-System/
│
├── Loan_Portfolio_with_repayment_transaction.xlsx
├── README.md
└── screenshots/
    ├── account-register.png
    ├── repayment-transactions.png
    ├── repayment-statement.png
    └── transaction-summary.png
```

---

## Project Status

The Excel loan recovery and repayment tracking system is complete.

Possible future improvements include:

* Creating an interactive Power BI dashboard
* Adding branch-level recovery performance analysis
* Calculating recovery rates by loan category
* Measuring repayment inactivity periods
* Developing ageing analysis for outstanding balances
* Adding monthly collection targets and variance analysis
