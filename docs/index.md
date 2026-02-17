# FastBank API – Multi-Tenant Digital Banking System

## Project Overview

FastBank is a comprehensive multi-tenant digital banking platform built with FastAPI. It enables users to manage bank accounts, perform secure transactions, apply for loans with automated EMI processing, and receive real-time notifications. The system features role-based access control, background task processing, and WebSocket support for live updates.

### Core Goals:
- **Multi-Tenancy:** Complete data isolation between organizations (tenants)
- **Account Management:** Multiple account types with interest accrual
- **Loan System:** Automated EMI deductions, advance repayments, and tenure recalculation
- **Real-time Updates:** WebSocket notifications for transactions and loan updates
- **Background Processing:** Celery-based monthly EMI and interest accrual tasks
- **Security:** JWT authentication, role-based permissions, token blacklisting

---

## Technology Stack

- **Backend:** FastAPI
- **Database:** PostgreSQL with SQLAlchemy (async)
- **Language:** Python 3.12
- **Authentication:** JWT with Redis-based token blacklisting
- **Task Queue:** Celery with Redis broker
- **Caching:** Redis
- **WebSocket:** Native FastAPI WebSocket support
- **Dependency Management:** `uv`

---

## Roles and Permissions

### 1. Super Admin
- Manage all tenants (organizations)
- Create, update, or soft-delete any tenant
- Create admin users for tenants
- View all system data across tenants
- **Cannot** access tenant-specific operations (accounts, loans, transactions)

### 2. Admin (Tenant Admin)
- **User Management:** Create and manage users within their tenant
- **Account Management:** Create accounts for users, manage account types
- **Loan Management:** Approve/reject loan applications, view all loans
- **Configuration:** Manage account types, loan types, and interest rules
- **Visibility:** View all resources within their tenant (including deleted ones)
- Receive notifications for loan applications and high-value transactions

### 3. User (Regular User)
- **Account Operations:** View own accounts, balances, and transaction history
- **Transactions:** Transfer funds, deposit cash
- **Loans:** Apply for loans, make advance repayments, view loan status
- **Notifications:** Receive real-time updates for transactions, EMIs, and loan decisions
- **Self-Service:** Change password, view account details
- Can only access their own data within their tenant

---

## Key Features

### Multi-Tenant Architecture
- Complete data isolation between tenants
- Each tenant has independent users, accounts, loans, and configurations
- Automatic tenant setup with default account types, loan types, and interest rules

### Account System
- Multiple account types (Savings, Current, etc.)
- Interest accrual based on configurable rules with balance slabs
- Monthly automated interest credit via Celery tasks
- Account balance stored in paisa (integer) for precision

### Loan Management
- Configurable loan types (Personal, Vehicle, etc.)
- EMI calculation using standard amortization formula
- **Monthly Auto-Deduction:** Celery task processes all approved loans on 1st of every month
- **Advance Repayments:** Users can pay in advance, reducing tenure or principal
- **Tenure Recalculation:** Automatic tenure adjustment after advance payments
- **Email Notifications:** Sent on EMI failures due to insufficient funds
- Loan statuses: APPLIED → APPROVED/REJECTED → FORECLOSED

### Transaction Processing
- Transfer between accounts (intra and inter-tenant)
- Cash deposits
- Transaction states: PENDING → SUCCESS/FAILED
- Automatic notifications for both sender and receiver
- High-value transaction alerts (₹1,00,000+) sent to admins

### Interest Rules
- Flexible interest configuration for accounts (balance-based slabs)
- Fixed interest rates for loan types
- Monthly interest accrual on 2nd of every month
- Separate rules for ACCOUNT and LOAN types

### Real-time Notifications
- WebSocket support for instant updates
- Persistent notification storage in database
- Notification types:
  - Transaction success/failure
  - Loan application, approval, rejection, disbursement
  - High-value transaction alerts
  - System alerts (EMI failures, insufficient funds)

### Background Tasks (Celery)
- **Monthly EMI Processing:** Runs on 1st of every month at midnight UTC
- **Monthly Interest Accrual:** Runs on 2nd of every month at midnight UTC
- Email notifications for failed operations

---

## Authentication

All authenticated endpoints require a JWT access token in the `Authorization` header:

```
Authorization: Bearer <access_token>
```
---

## Database Structure

The system uses PostgreSQL with the following core entities:

### Core Tables
- **tenants:** Organization/company records
- **users:** User accounts with role-based access
- **user_identities:** KYC information (PAN, phone, address)

### Banking Tables
- **accounts:** Bank accounts with balance tracking
- **account_types:** Configurable account categories
- **transactions:** All financial transactions
- **loans:** Loan applications and records
- **loan_types:** Loan categories
- **loan_repayments:** EMI and advance payment records
- **interest_rules:** Interest configuration for accounts and loans

### Notification
- **notifications:** Persistent notification storage

### Key Relationships
- Users belong to Tenants (1:N)
- Accounts belong to Users and Account Types (N:1, N:1)
- Loans belong to Users and Accounts (N:1, N:1)
- Transactions belong to Accounts (N:1)
- Interest Rules belong to Account Types or Loan Types (N:1)


![database](images/image.png) 
---


---

## Background Tasks

### Celery Beat Schedule

| Task | Schedule | Description |
|------|----------|-------------|
| `process_monthly_emi_deductions` | 1st of month, 00:00 UTC | Deduct EMI from all approved loans |
| `process_monthly_interest_accrual` | 2nd of month, 00:00 UTC | Credit interest to eligible accounts |

---

# API Endpoints Reference

## Base URL

```
http://localhost:8000/
```

---

## Authentication Endpoints

### User Authentication

| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| POST | `auth/login` | Public | Login with email and password |
| POST | `auth/refresh` | Public | Refresh access token using refresh token |
| POST | `auth/logout` | Authenticated | Logout and blacklist tokens |
| GET | `auth/verify-email?token={token}` | Public | Verify email address |
| POST | `auth/forgot-password` | Public | Request password reset email |
| POST | `auth/reset-password` | Public | Reset password with token |
| POST | `auth/resend-verification` | Public | Resend verification email |

---

## User Management

| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| GET | `users/` | Admin, Super Admin | List all users (filtered by tenant for Admin) |
| POST | `users/` | Admin, Super Admin | Create a new user |
| GET | `users/{id}` | User (own), Admin, Super Admin | Retrieve user details |
| PATCH | `users/{id}` | Admin, Super Admin | Update user details |
| DELETE | `users/{id}` | Admin, Super Admin | Soft delete a user |
| POST | `users/change-password` | Authenticated | Change own password |

---

## Tenant Management

| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| GET | `tenants/` | Super Admin | List all tenants |
| POST | `tenants/` | Super Admin | Create a new tenant |
| GET | `tenants/{id}` | Super Admin | Retrieve tenant details |
| PATCH | `tenants/{id}` | Super Admin | Update tenant or restore deleted tenant |
| DELETE | `tenants/{id}` | Super Admin | Soft delete tenant |

---

## Account Management

### Accounts

| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| GET | `accounts/` | Admin | List all accounts in tenant |
| POST | `accounts/` | Admin | Create a new account for a user |
| GET | `accounts/me` | User | Get current user's accounts |
| GET | `accounts/{id}` | Admin | Retrieve account details |
| PATCH | `accounts/{id}` | Admin | Update account (activate/deactivate) |
| DELETE | `accounts/{id}` | Admin | Soft delete account (requires zero balance) |

### Account Types

| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| GET | `account-types/` | User, Admin | List all account types |
| POST | `account-types/` | Admin | Create a new account type |
| GET | `account-types/{id}` | User, Admin | Get account type with interest rules |
| PATCH | `account-types/{id}` | Admin | Update account type |
| DELETE | `account-types/{id}` | Admin | Delete account type (if not in use) |

---

## Transaction Management

| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| POST | `transactions/transfer` | User | Transfer funds between accounts |
| POST | `transactions/deposit` | User | Deposit cash into account |
| GET | `transactions/` | User, Admin | List transactions (own for User, all for Admin) |
| GET | `transactions/{id}` | User, Admin | Get transaction details with counterparty info |

---

## Loan Management

### Loans

| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| GET | `loans/` | Admin | List all loans with status filter |
| POST | `loans/` | User | Apply for a new loan |
| GET | `loans/me` | User | Get current user's loans |
| GET | `loans/{id}` | Admin | Retrieve loan details |
| POST | `loans/{id}/decision` | Admin | Approve or reject loan application |
| DELETE | `loans/{id}` | Admin | Soft delete loan (APPLIED/REJECTED only) |
| POST | `loans/{id}/advance-repayment` | User | Make advance loan repayment |
| GET | `loans/{id}/repayments` | Admin | List loan repayment history |
| GET | `loans/{id}/repayments/{repayment_id}` | Admin | Get repayment details |

### Loan Types

| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| GET | `loan-types/` | User, Admin | List all loan types |
| POST | `loan-types/` | Admin | Create a new loan type |
| GET | `loan-types/{id}` | User, Admin | Get loan type with interest rate |
| PATCH | `loan-types/{id}` | Admin | Update loan type |
| DELETE | `loan-types/{id}` | Admin | Delete loan type (if not in use) |

---

## Interest Rules

| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| GET | `interest-rules/` | User, Admin | List all interest rules |
| POST | `interest-rules/` | Admin | Create a new interest rule |
| GET | `interest-rules/{id}` | User, Admin | Get interest rule details |
| PATCH | `interest-rules/{id}` | Admin | Update interest rate |
| DELETE | `interest-rules/{id}` | Admin | Delete interest rule |

---

## Notification Management

| Method | Endpoint | Access | Description |
|--------|----------|--------|-------------|
| GET | `notifications/` | Authenticated | List notifications (with pagination) |
| GET | `notifications/unread-count` | Authenticated | Get unread notification count |
| PATCH | `notifications/{id}/read` | Authenticated | Mark notification as read |
| POST | `notifications/mark-all-read` | Authenticated | Mark all notifications as read |
| DELETE | `notifications/{id}` | Authenticated | Delete notification |

---

## WebSocket Connection

| Endpoint | Access | Description |
|----------|--------|-------------|
| `WS /ws?token={jwt_token}` | Authenticated | Connect for real-time notifications |
