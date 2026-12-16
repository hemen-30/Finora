# Finora

**AI-powered bookkeeping and financial management for small and medium-sized businesses.**

Finora is a bookkeeping web application designed to help businesses record financial transactions, monitor their financial performance, and manage their finances more effectively.

## Project Overview

Finora provides a centralized platform for managing business income, expenses, sales, and financial records. It combines traditional accounting principles with AI-powered receipt processing to simplify bookkeeping.

**Core principle:** Financial figures are calculated using application logic and database records. AI assists with information extraction and financial explanations, while users review and approve anything before it becomes a financial record.

## Core Features

- **User & Business Management:** Authentication, business profiles, role-based access, and business-level data isolation.
- **Double-Entry Accounting:** Automatically generated, balanced journal entries for financial transactions.
- **Income & Expense Tracking:** Record, categorize, search, and manage business transactions.
- **Sales Management:** Record daily sales and automatically generate corresponding accounting entries.
- **Financial Dashboard:** Monitor revenue, expenses, net profit, and available cash.
- **Financial Reports:** Generate profit and loss statements, cash flow reports, and income and expense breakdowns.
- **AI Receipt Scanner:** Extract receipt information using OCR or AI vision and suggest expense categories for user approval.

### Planned Enhancements

- AI-powered financial assistant.
- CSV transaction imports.
- Financial report exports.
- Financial forecasting.
- POS integrations.
- Recurring transactions.

## Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React |
| Styling | Tailwind CSS |
| Backend | Node.js, Express.js |
| Database | PostgreSQL |
| ORM | Prisma |
| Authentication | JWT / secure sessions |
| Data Visualization | Recharts |
| OCR | Tesseract / Google Cloud Vision |
| AI Integration | Gemini API |

## Accounting Principles

Finora follows a simplified cash-basis bookkeeping approach.

- Transactions are recorded when money moves.
- Each financial transaction generates balanced debit and credit entries.
- Financial amounts use decimal precision.
- Posted transactions are not deleted; corrections are made through reversing entries.
- Transfers between business accounts do not count as income or expenses.
- Financial reports are calculated from accounting records.

## Security & Data Integrity

- Passwords are securely hashed.
- Role-based authorization is enforced by the backend.
- Each business's financial records are isolated.
- Journal entries must balance before being saved.
- Duplicate transaction submissions are prevented.
- Receipt attachments are private to their respective businesses.

## Known Limitations

Finora's MVP is a simplified bookkeeping system and does not replace professional accounting or tax software. It does not support:

- Inventory tracking or valuation (inventory purchases are treated as cost of sales when paid).
- Depreciation.
- Tax calculations or filing.
- Credit sales, unpaid bills, accounts receivable or payable.
- Loan accounting.
- Accrual accounting.
- Advanced financial statements.
- Multiple currencies within one business.

## Project Status

**Currently in development.**

The initial release focuses on core bookkeeping functionality, financial reporting, and AI-powered receipt scanning.

## Getting Started

Setup instructions will be added as the application architecture and development environment are implemented.

## Project Structure

The project will be organized into separate frontend and backend applications:

```text
finora/
├── client/             # React frontend
├── server/             # Express backend
├── docs/               # Project documentation
├── README.md
└── .gitignore
```

## Future Vision

Finora aims to make financial management more accessible to small and medium-sized businesses through reliable accounting tools and practical AI integration.