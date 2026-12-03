# Excellence CRM & ERP — Engineering Showcase

> **Note:** This repository is a public **engineering & architecture showcase**. Production source code is kept private to protect client business logic and data.

**Status:** Production — Deployed and actively used by a business  
**Live Admin Portal:** [excellence-crm-system.vercel.app/admin](https://excellence-crm-system.vercel.app/admin)

---

## Business Problem
The business previously relied on disconnected spreadsheets and manual workflows to track quotations, sales orders, invoices, inventory levels, customer balances, supplier purchasing, and expenses—creating stock discrepancies and manual reconciliation overhead.

## System Architecture

```mermaid
flowchart TB
    U["Authorized Users (Management / Sales / Inventory / Accounting)"] --> F["Filament 5.7 + Livewire UI (PWA)"]
    F --> R["Spatie RBAC & Policy Layer"]
    R --> S["Transactional Service Layer (DB::transaction)"]
    S -->|"lockForUpdate()"| INV["Immutable Inventory Movement Ledger"]
    S --> FIN["Decimal Accounting Engine (Revenue / COGS / Net Profit)"]
    S --> AUD["Spatie Activitylog Audit Trail"]
    INV --> PG[("PostgreSQL")]
    FIN --> PG
    AUD --> PG
```

## Key Engineering Highlights
- **Transactional Sales & Inventory Integrity:** Consolidated 4 formerly manual operational steps (quotation → sales order → invoice → inventory deduction & customer balance update) into a single atomic database transaction.
- **Negative-Stock Prevention:** Enforced pessimistic row locking (`lockForUpdate`) and immutable inventory movement records with reconciliation and low-stock alerts.
- **Financial Precision:** Implemented decimal-based financial calculations across invoices, receipt/payment vouchers, credit-limit validation, printable customer statements, and revenue/COGS/net-profit reporting.
- **Executive Visibility & Auditing:** Built a 6-KPI executive dashboard with sales/collection charts, invoice distribution, CSV import/export, role-based access control, and full activity logging.

## Verification & Tech Stack
- **Automated Testing:** **79 automated PHPUnit tests** and **323 assertions** passing.
- **Stack:** PHP 8.3 · Laravel 13 · Filament 5.7 · Livewire · Tailwind CSS 4 · Vite 8 · PostgreSQL · Spatie Permission · Spatie Activitylog · PHPUnit 12.5
