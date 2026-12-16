# Finora – Software Requirements Specification (SRS)

**Project:** Finora  
**Document:** Software Requirements Specification  
**Version:** 1.1  
**Date:** December 2026  
**Status:** Approved for MVP development

---

## 1. Introduction

### 1.1 Purpose

Finora is an AI-powered bookkeeping web application designed to help small and medium-sized businesses manage their financial activities.

The application allows business owners to record income, expenses, sales, and transfers, monitor financial performance, generate financial reports, and extract information from receipts using AI.

This document defines the functional and non-functional requirements of the Finora MVP.

### 1.2 Project Objectives

The main objectives of Finora are to:

- Simplify financial record-keeping for small and medium-sized businesses.
- Provide accurate financial information through automated accounting calculations.
- Reduce manual receipt data entry through OCR and AI.
- Help business owners understand their financial performance.
- Maintain secure and isolated financial records for each business.

### 1.3 Target Users

Finora primarily targets small and medium-sized businesses that need a simple way to manage their financial activities.

The initial implementation will use Ethiopian Birr (ETB) as the default currency.

---

## 2. Project Scope

### 2.1 In Scope – MVP

The initial release will include:

1. User authentication and business management.
2. Owner and cashier roles.
3. Double-entry accounting engine.
4. Income and expense management.
5. Daily sales recording.
6. Financial dashboard.
7. Financial reports.
8. AI-powered receipt scanning and expense categorization.

### 2.2 Out of Scope

The following features will not be implemented in the initial release:

- Financial forecasting.
- Inventory and stock management.
- Supplier and purchase order management.
- Branch management.
- Credit sales and unpaid bills.
- Loans.
- Payroll management.
- Tax filing.
- Multiple currencies within one business.
- External POS integrations.
- Recurring transactions and reminders.

AI financial assistance, CSV imports, and report exports are considered stretch goals.

---

## 3. System Assumptions and Constraints

### 3.1 Accounting Assumptions

- Finora follows a simplified cash-basis bookkeeping approach.
- Transactions are recorded when money actually moves.
- Each business operates using one currency.
- ETB is the default currency.
- Credit sales, unpaid bills, and loans are excluded.

### 3.2 Business Assumptions

- One user may manage multiple businesses.
- Each business maintains separate financial records.
- A business has one owner and may have multiple cashiers.
- Cashiers have restricted access to financial information.
- Each business has a timezone, defaulting to Africa/Addis_Ababa.

### 3.3 Technical Constraints

- Finora is a web application.
- The frontend and backend are separate applications.
- PostgreSQL is used for persistent data storage.
- Financial amounts must use decimal precision.
- Transaction dates are stored as calendar dates, separate from creation timestamps.
- AI-generated information must be reviewed before becoming a financial record.

---

## 4. Functional Requirements

### FR-01: User Authentication

The system shall:

- Allow users to register.
- Allow users to log in and log out.
- Store passwords using secure password hashing.
- Limit repeated failed login attempts.
- Restrict protected resources to authenticated users.

### FR-02: Business Management

The system shall:

- Allow users to create business profiles.
- Store business name, address, contact details, currency, and timezone.
- Allow an owner to manage their business information.
- Support multiple businesses under one user account.
- Isolate the records of different businesses.

### FR-03: Role-Based Access Control

The system shall support two roles:

**Owner**

- Record sales.
- View all sales.
- Reverse posted transactions.
- Record income, expenses, and transfers.
- Upload and confirm receipts.
- View dashboards and reports.
- Manage business settings.
- Create, deactivate, and reactivate cashier accounts.

**Cashier**

- Record sales.
- View their own sales for the current day, based on the business's timezone.

The backend shall enforce role permissions on every protected request. A deactivated cashier shall have no access to the business, while their past records are kept.

### FR-04: Accounting Engine

The system shall:

- Maintain a predefined chart of accounts.
- Generate journal entries for financial transactions.
- Ensure every journal entry has equal total debits and credits.
- Store financial amounts using decimal types.
- Save financial records and their journal entries atomically.
- Prevent direct journal entry creation outside the accounting service.
- Support reversing entries for posted transactions, dated the same as the original.
- Allow each transaction to be reversed only once.
- Warn the user when an operation would make a money account balance negative.

### FR-05: Transaction Management

The system shall support:

- Opening balances.
- Owner contributions.
- Owner withdrawals.
- Sales.
- Other income.
- Expenses.
- Transfers between business accounts.

Each transaction shall contain:

- Transaction date.
- Amount.
- Transaction type.
- Category or account.
- Payment method (source and destination accounts for transfers).
- Description.
- Recording user.
- Associated business.

The system shall also:

- Allow transaction searching and filtering.
- Allow descriptions and attachments to be edited.
- Maintain an audit history of changes.
- Require reversal and replacement when posted financial details need correction.
- Prevent duplicate submissions.

### FR-06: Sales Management

The system shall:

- Allow owners and cashiers to record sales.
- Record each sale as a transaction of type `SALE`.
- Capture sale amount, description, date, and payment method.
- Display daily sales history, with reversed sales clearly marked.
- Display daily sales totals that net out reversals.
- Support sales totals for selected periods.
- Automatically generate corresponding accounting entries.
- Prevent a sale from being recorded again as separate income.

### FR-07: Financial Dashboard

The dashboard shall display:

**Summary cards**

- Total revenue.
- Total expenses, including the MVP's simplified cost-of-sales treatment.
- Net profit.
- Money on hand.

**Visualizations**

- Revenue versus expenses.
- Expenses by category.
- Cash flow trends.

Additional functionality:

- Date range selection.
- Previous-period comparison.
- Recent transactions.

All financial figures shall be calculated from database records and accounting logic.

### FR-08: Financial Reports

The system shall generate:

**Profit and Loss Report**

- Revenue.
- Cost of sales.
- Operating expenses.
- Net profit or loss.

**Cash Flow Report**

- Opening balance.
- Money received.
- Money spent.
- Closing balance.

Transfers, opening balance entries, and reversed transaction pairs shall not count as money received or spent.

**Income and Expense Reports**

- Income breakdown by category.
- Expense breakdown by category.
- Comparisons across reporting periods.

### FR-09: Receipt Scanner

The system shall:

- Allow owners to upload receipt images.
- Validate supported file types and file sizes.
- Extract merchant name, date, total amount, tax, and reference number where available.
- Suggest an expense category using AI.
- Allow users to review, correct, or reject extracted information.
- Warn about possible duplicate receipts.
- Record an expense only after owner confirmation.
- Attach the original receipt to the recorded expense.
- Restrict receipt access to authorized users of the relevant business.

Tax information is stored for reference only. Finora does not perform tax filing.

---

## 5. Non-Functional Requirements

### NFR-01: Security

- Passwords must be securely hashed.
- Authentication and authorization must be enforced by the backend.
- Business data must be isolated.
- Uploaded receipts must not be publicly accessible.
- Secrets and API keys must not be committed to GitHub.
- Financial records must be protected against unauthorized modifications.

### NFR-02: Data Integrity

- Every journal entry must balance.
- Financial amounts must use decimal precision.
- Related financial operations must be atomic.
- Posted transactions must not be silently deleted.
- Duplicate transaction submissions must be prevented using idempotency keys unique per business.

### NFR-03: Reliability

- The system must handle invalid requests safely.
- Failed financial operations must not leave incomplete records.
- Errors must be handled consistently.
- Important financial changes must be auditable.

### NFR-04: Usability

- The interface should be simple and understandable.
- Financial information should be presented clearly.
- Forms should provide meaningful validation messages.
- Users should be able to review extracted receipt information before saving it.

### NFR-05: Maintainability

- Frontend and backend code should be organized into logical modules.
- Business logic should be separated from controllers and routes.
- Accounting operations should be centralized.
- API documentation and setup instructions should be maintained.

---

## 6. Acceptance Criteria

The MVP will be considered functionally complete when:

1. Users can register, log in, and create businesses.
2. Owners can create and deactivate cashier accounts.
3. Cashiers cannot access owner-only operations.
4. Businesses cannot access one another's financial records.
5. Financial transactions generate balanced journal entries.
6. Sales automatically generate their corresponding income entries.
7. Duplicate submissions do not create duplicate transactions.
8. Posted transactions can be reversed only once.
9. Dashboard figures match manually calculated results.
10. Financial reports correctly account for transfers, reversals, and opening balances.
11. Owners can upload, review, and confirm receipt information.
12. Receipt attachments remain private to their respective businesses.
13. The project includes setup instructions, architecture documentation, and test results.

---

## 7. Project Development Constraints

The MVP is planned for a two-week development period.

Development priorities:

1. Correctness of financial calculations.
2. Security and business data isolation.
3. Core bookkeeping functionality.
4. Financial reporting.
5. Receipt scanning and AI integration.
6. Optional enhancements.

Stretch goals must not delay the completion of the core accounting system.

---

## 8. Document Maintenance

This document serves as the baseline requirements specification for Finora.

Changes to project scope or system behavior should be reflected in this document to keep the implementation aligned with the agreed requirements.