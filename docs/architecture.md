# Finora – System Architecture

**Project:** Finora  
**Document:** System Architecture  
**Version:** 1.1  
**Date:** December 2026  
**Status:** Proposed architecture

---

## 1. Architecture Overview

Finora follows a client-server architecture with a separate frontend and backend.

The frontend provides the user interface, while the backend handles authentication, authorization, business logic, accounting operations, and integrations with external AI services.

PostgreSQL serves as the primary database.

The application follows a modular backend structure to separate responsibilities and improve maintainability.

```mermaid
flowchart TD
    UI["React + Tailwind frontend"] -->|HTTPS / REST| API["Node.js + Express backend"]
    API --> ACC["Accounting service"]
    ACC --> DB[("PostgreSQL via Prisma")]
    API --> DB
    API --> FS["Private receipt storage"]
    API --> OCR["OCR / Vision API"]
    API --> AI["Gemini API"]
```

### 1.1 Architectural Principles

The system follows these principles:

1. Separation of concerns.
2. Centralized accounting operations.
3. Backend-enforced authorization.
4. Business-level data isolation.
5. Database transaction integrity.
6. Controlled AI integration.
7. Financial calculations performed by application logic rather than AI.

---

## 2. Technology Stack

| Layer | Technology | Responsibility |
|---|---|---|
| Frontend | React | User interface |
| Styling | Tailwind CSS | Interface styling |
| Routing | React Router | Frontend navigation |
| Backend Runtime | Node.js | Backend execution |
| Backend Framework | Express.js | REST API |
| Database | PostgreSQL | Persistent data storage |
| ORM | Prisma | Database access |
| Authentication | JWT or secure sessions | User authentication |
| Visualization | Recharts | Financial charts |
| OCR | Tesseract or Vision API | Receipt text extraction |
| AI | Gemini API | Expense categorization and explanations |
| File Storage | Private object storage | Receipt image storage |

The final OCR and authentication implementation choices will be confirmed during technical setup.

---

## 3. High-Level System Components

### 3.1 Frontend

The frontend is responsible for user interaction.

Main responsibilities:

- Registration and login.
- Business management interface.
- Transaction forms.
- Sales recording.
- Financial dashboard.
- Financial reports.
- Receipt upload and review.
- Role-aware navigation.

The frontend communicates with the backend through REST API requests.

The frontend must not be trusted to enforce permissions independently.

### 3.2 Backend

The backend handles the application's core business logic.

Main responsibilities:

- Authentication.
- Authorization.
- Business isolation.
- Request validation.
- Transaction processing.
- Accounting operations.
- Financial calculations.
- Receipt processing.
- AI integration.
- Error handling.

The backend is organized into modules to keep responsibilities separate.

### 3.3 Database

PostgreSQL stores:

- Users.
- Businesses.
- Business memberships, roles, and active status.
- Chart of accounts.
- Financial transactions.
- Journal entries.
- Journal lines.
- Receipt metadata.
- Audit logs.

Prisma provides the application with structured database access.

Financial amounts use appropriate decimal database types.

### 3.4 External AI Services

Finora uses external AI services for limited tasks.

**OCR / Vision**

Extracts information from uploaded receipts.

**Gemini API**

Suggests expense categories and, if implemented, explains financial information.

AI-generated information is treated as unconfirmed until reviewed by an authorized user.

---

## 4. Backend Module Responsibilities

| Module | Responsibility |
|---|---|
| Authentication | Registration, login, logout, password security |
| Businesses | Business profiles and membership |
| Authorization | Role and business access checks |
| Accounting | Journal entries, balancing, and reversals |
| Transactions | Income, expenses, transfers, and contributions |
| Sales | Daily sales recording |
| Dashboard | Financial summaries and calculations |
| Reports | Profit and loss, cash flow, and breakdowns |
| Receipts | Uploads, extraction, review, and confirmation |
| Audit | Tracking important changes |

### 4.1 Accounting Service

The accounting service is a critical part of Finora.

It is the only application service allowed to create posted journal entries.

Other modules request accounting operations through this service.

The accounting service must:

- Validate transaction information.
- Generate debit and credit lines.
- Verify that total debits equal total credits.
- Save the transaction, journal entries, and audit record atomically.
- Handle reversals.
- Prevent duplicate reversal operations.

### 4.2 Dashboard and Reporting Services

These modules retrieve accounting information and calculate financial results.

They must not depend on AI-generated financial figures.

Financial calculations are performed using database queries and application logic.

### 4.3 Key Data Design Decisions

- A sale is a transaction of type `SALE`, not a separate table.
- A reversal is a new transaction with a unique `reversesTransactionId`.
- A reversal uses the original's transaction date.
- Each submission has an `idempotencyKey`, unique per business.
- Business memberships can be active or inactive.
- Transaction dates are plain dates. "Today" is determined by the business's timezone.

---

## 5. Main Data Flow

### 5.1 Normal Financial Transaction

1. User submits a financial transaction through the frontend.
2. Backend authenticates the request.
3. Backend verifies active business membership and permissions.
4. Request data and idempotency key are validated.
5. Transaction service calls the accounting service.
6. Accounting service generates journal entries.
7. The transaction, journal entries, and audit record are saved in a database transaction.
8. Backend returns the result, with any negative balance warning.
9. Dashboard and reports reflect the updated financial records.

### 5.2 Sales Processing

1. Owner or cashier submits a sale.
2. Backend validates the user and business.
3. Sales service requests a transaction of type `SALE`.
4. Accounting service generates corresponding journal entries.
5. Transaction and journal entries are saved atomically.
6. The sale appears in sales history and financial reports.

A sale must not require a separate income entry.

### 5.3 Receipt Processing

1. Owner uploads a receipt.
2. Backend validates file type and size.
3. The image is stored privately.
4. OCR or an AI vision model extracts receipt information.
5. AI suggests an expense category.
6. Extracted information is presented for review.
7. Owner confirms or rejects the information.
8. On confirmation, the expense is recorded through the accounting service.
9. Receipt metadata and attachment are linked to the transaction.

Unconfirmed receipt extraction results must not affect financial reports.

---

## 6. Security Architecture

### 6.1 Authentication

Users must authenticate before accessing protected application resources.

Passwords are securely hashed.

Authentication attempts are rate-limited.

### 6.2 Authorization

The backend checks the user's role and membership status before allowing restricted operations.

The owner has full business access.

The cashier can only record sales and view their own sales for the current day.

A deactivated cashier has no access to the business.

### 6.3 Business Data Isolation

Every business-related financial record must be associated with a business.

Backend queries must enforce business ownership or membership.

A user must never be able to access another business's financial information by changing an identifier in an API request.

### 6.4 File Security

Receipt files must:

- Be stored privately.
- Have validated file types and sizes.
- Be associated with a business.
- Be accessible only to authorized users.

### 6.5 Environment Security

API keys, database credentials, and other secrets must be stored in environment variables and excluded from version control.

---

## 7. Error Handling and Data Integrity

The backend must use consistent error responses.

Financial operations must be atomic.

If journal entry creation fails, the associated transaction must not be saved independently.

Invalid or unbalanced journal entries must be rejected.

Duplicate transaction submissions must be prevented using idempotency keys.

---

## 8. Deployment Architecture

The planned deployment consists of:

- React frontend hosted on a frontend hosting platform.
- Express backend hosted on a backend hosting platform.
- PostgreSQL hosted on a managed database service.
- Receipt images stored in private object storage.
- External AI services accessed securely from the backend.

The frontend communicates with the backend over HTTPS.

---

## 9. Architecture Constraints

The MVP intentionally excludes:

- Microservices.
- Distributed accounting services.
- Complex message queues.
- External POS integrations.
- Multiple currencies per business.
- Machine-learning forecasting.

A modular monolithic backend is preferred because it is easier to develop, test, and maintain within the two-week development period.

---

## 10. Future Architecture Improvements

Possible future improvements include:

- Dedicated forecasting services.
- External POS integrations.
- More advanced financial analytics.
- Background receipt-processing jobs.
- Additional accounting modules.

These improvements are not required for the MVP.

---

## 11. Document Maintenance

This document describes the intended system architecture.

It should be updated when significant architectural decisions change during development.