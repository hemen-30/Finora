# Finora – Accounting Rules and Financial Logic

**Project:** Finora  
**Document:** Accounting Rules  
**Version:** 1.1  
**Date:** December 2026  
**Status:** Proposed MVP accounting rules

---

## 1. Accounting Approach

Finora uses a simplified cash-basis bookkeeping approach.

A financial transaction is recorded when money actually moves into or out of a business account.

The MVP does not support:

- Credit sales.
- Unpaid bills.
- Loans.
- Accounts receivable.
- Accounts payable.

Every posted financial transaction generates balanced double-entry journal entries.

---

## 2. Fundamental Accounting Rules

### Rule 1: Every Journal Entry Must Balance

For every journal entry:

**Total Debits = Total Credits**

An entry that does not balance must be rejected.

### Rule 2: Financial Records Must Be Atomic

The financial transaction, its journal entries, and its audit record must be saved within the same database transaction.

If any part fails, the entire operation must roll back.

### Rule 3: Posted Transactions Must Not Be Deleted

Once posted, a financial transaction cannot be silently deleted.

Incorrect transactions must be corrected using reversing entries and, when necessary, a replacement transaction.

### Rule 4: One Accounting Service Writes Journal Entries

All journal entries must be created through the centralized accounting service.

Other modules cannot directly create posted journal entries.

### Rule 5: Financial Amounts Use Decimal Precision

Financial amounts must use decimal database types and appropriate decimal arithmetic.

Floating-point types must not be used for financial calculations.

---

## 3. Chart of Accounts

Finora uses a predefined chart of accounts for the MVP.

| Account Type | Account Names |
|---|---|
| Assets | Cash, Bank, Mobile Wallet |
| Equity | Owner's Capital, Owner's Withdrawals, Opening Balances |
| Income | Sales Revenue, Service Revenue, Other Income |
| Cost of Sales | Inventory Purchases |
| Expenses | Rent, Utilities, Transportation, Supplies, Salaries, Other |

Every account has a unique identifier and belongs to a specific business.

---

## 4. Transaction Accounting Rules

### 4.1 Opening Balances

Opening balances represent the starting financial position of a business.

Example: A business starts with:

- Cash: ETB 5,000.
- Bank: ETB 10,000.
- Mobile Wallet: ETB 2,000.

Journal entry:

| Account | Debit | Credit |
|---|---:|---:|
| Cash | 5,000 | 0 |
| Bank | 10,000 | 0 |
| Mobile Wallet | 2,000 | 0 |
| Opening Balances | 0 | 17,000 |
| **Total** | **17,000** | **17,000** |

Opening balances are not money received. See section 6.5.

### 4.2 Owner Contributions

When an owner adds money to the business:

Example: ETB 5,000 is contributed in cash.

| Account | Debit | Credit |
|---|---:|---:|
| Cash | 5,000 | 0 |
| Owner's Capital | 0 | 5,000 |

Owner contributions are not business revenue.

### 4.3 Owner Withdrawals

When an owner takes money from the business:

Example: ETB 1,000 is withdrawn in cash.

| Account | Debit | Credit |
|---|---:|---:|
| Owner's Withdrawals | 1,000 | 0 |
| Cash | 0 | 1,000 |

Owner withdrawals are not business expenses.

### 4.4 Sales

When a business receives money from a sale:

Example: ETB 2,000 is received in cash.

| Account | Debit | Credit |
|---|---:|---:|
| Cash | 2,000 | 0 |
| Sales Revenue | 0 | 2,000 |

A sale is stored as a transaction of type `SALE`.

Sales are automatically recorded as revenue.

A sale must not be entered again as a separate income transaction.

### 4.5 Service and Other Income

Example: A business receives ETB 1,500 in cash for a service.

| Account | Debit | Credit |
|---|---:|---:|
| Cash | 1,500 | 0 |
| Service Revenue | 0 | 1,500 |

Income that comes from neither sales nor services is credited to Other Income.

### 4.6 Expenses

Example: A business pays ETB 1,000 for utilities.

| Account | Debit | Credit |
|---|---:|---:|
| Utilities | 1,000 | 0 |
| Cash | 0 | 1,000 |

### 4.7 Inventory Purchases

For the simplified MVP, inventory purchases are recorded when payment is made.

Example: A business purchases inventory for ETB 3,000 in cash.

| Account | Debit | Credit |
|---|---:|---:|
| Inventory Purchases | 3,000 | 0 |
| Cash | 0 | 3,000 |

The MVP does not track inventory quantities or calculate the actual cost of individual products sold.

Inventory Purchases is treated as a simplified cost-of-sales account for MVP reporting. This is not a full inventory-based cost-of-goods-sold calculation.

### 4.8 Transfers Between Business Accounts

Transfers move money between the business's own financial accounts.

Example: ETB 2,000 is transferred from cash to bank.

| Account | Debit | Credit |
|---|---:|---:|
| Bank | 2,000 | 0 |
| Cash | 0 | 2,000 |

Transfers do not represent income or expenses.

They must not increase or decrease total business money.

---

## 5. Reversals and Corrections

Posted financial transactions cannot be directly deleted or silently modified.

When a transaction is incorrect:

1. The owner requests a reversal.
2. Finora verifies that the original transaction exists.
3. Finora verifies that it has not already been reversed and is not itself a reversal.
4. The accounting service generates reversing journal entries.
5. The original transaction remains in the records.
6. A replacement transaction can be recorded if necessary.

A reversal is a new transaction with its own unique identifier that references the original. Each original can be referenced by only one reversal.

A reversal takes the **same transaction date** as the original. Its creation timestamp records when the reversal was actually made. This means reports for past periods can change after a reversal.

---

## 6. Financial Calculations

All figures are calculated from posted journal lines. An original transaction and its reversal are both included, so they cancel each other out. Reversed transactions must not also be filtered out of these sums, as that would count the reversal twice. The only exception is the gross cash flow figures in section 6.5.

### 6.1 Total Revenue

Total revenue is credits minus debits on the income accounts:

- Sales Revenue.
- Service Revenue.
- Other Income.

Owner contributions and transfers are excluded.

### 6.2 Total Expenses

Total expenses are debits minus credits on:

- Operating expense accounts.
- Inventory Purchases, under the simplified MVP treatment.

### 6.3 Net Profit

For the MVP:

**Net Profit = Total Revenue - Total Expenses**

### 6.4 Money on Hand

Money on hand is the combined balance of:

- Cash.
- Bank.
- Mobile Wallet.

**Money on Hand = Cash Balance + Bank Balance + Mobile Wallet Balance**

Transfers between these accounts do not change the combined balance.

### 6.5 Cash Flow

Cash flow reports money entering and leaving the business's financial accounts.

- **Opening Balance:** money on hand from all entries before the period, plus any opening balance entry dated within the period.
- **Money Received:** money entering the business, including owner contributions.
- **Money Spent:** money leaving the business, including owner withdrawals.

Opening balance entries and internal transfers are excluded from Money Received and Money Spent. A reversed transaction and its reversal are also both excluded from these two figures.

**Closing Balance = Opening Balance + Money Received - Money Spent**

### 6.6 Profit and Loss Reporting

The MVP profit and loss report includes:

1. Revenue.
2. Inventory Purchases (simplified cost-of-sales treatment).
3. Operating expenses.
4. Net profit or loss.

Owner contributions, owner withdrawals, opening balances, and internal transfers are excluded from profit calculations.

---

## 7. Negative Balances

Finora allows a Cash, Bank, or Mobile Wallet balance to go below zero, because records are often entered late or out of order.

The system must warn the user when a transaction or reversal would make a balance negative.

---

## 8. Duplicate Prevention

The system must prevent accidental duplicate financial transactions.

For example:

- Submitting the same form twice must not create two sales.
- Repeated confirmation requests must not create duplicate expenses.
- A reversal cannot be posted twice.

Each submission carries an idempotency key that is unique per business. A repeated request with the same key must not create a new transaction.

---

## 9. Accounting Audit Trail

Important financial operations must be recorded.

The audit history should include:

- Transaction creation.
- Transaction reversal.
- Description changes.
- Attachment changes.
- User responsible for the action.
- Timestamp of the action.

Posted financial amounts, dates, categories, and payment methods must be corrected through reversals and replacement entries.

---

## 10. Accounting Validation Checklist

Before a financial operation is accepted:

- The amount must be positive.
- The transaction must belong to the authenticated user's business.
- The user must have permission to perform the operation.
- The selected account must belong to the correct business.
- Journal entries must balance.
- Duplicate submissions must be rejected or safely handled.
- Related records must be saved atomically.

---

## 11. Limitations

Finora's MVP is a simplified bookkeeping system.

It is not intended to replace a complete professional accounting or tax management system.

The following are outside its scope:

- Inventory valuation.
- Depreciation.
- Tax calculations and filing.
- Accounts receivable and payable.
- Loan accounting.
- Accrual accounting.
- Advanced financial statements.

These limitations must be clearly documented in the project README.

---

## 12. Document Maintenance

This document defines the accounting rules used by Finora.

Any changes to the accounting model must be reviewed and reflected in the implementation, tests, and documentation.