# Subscription Payment Gateway Blueprint (Bangladesh First)

## 1) Vision
Build a Bangladesh-first subscription-focused payment gateway platform with Laravel + MySQL that supports:
- Merchant onboarding and KYC
- Hosted checkout and API payments
- Recurring subscriptions (monthly/yearly/custom cycles)
- Webhook/callback lifecycle
- Refunds, charge retries, and settlements
- Internal ledger and reconciliation

## 2) Suggested Architecture (Modular Monolith)
Start as a modular monolith in one Laravel codebase, then split services later.

Modules:
1. Identity & Access (Auth, RBAC, API credentials)
2. Merchant Management (onboarding, KYC, pricing profiles)
3. Checkout & Payment Orchestration
4. Subscription Billing Engine (plans, billing cycles, retries, dunning)
5. Transaction Processing (attempts, status transitions, retries)
6. Ledger (double-entry journal)
7. Settlement & Payouts
8. Risk & Fraud Rules
9. Reconciliation
10. Notification/Webhooks
11. Admin/Ops Console

## 3) Laravel Project Structure
Suggested structure:

```text
app/
  Domain/
    Merchant/
    Payment/
    Subscription/
    Ledger/
    Settlement/
    Risk/
    Reconciliation/
  Actions/
  DTO/
  Jobs/
  Policies/
  Services/
  Support/

routes/
  api.php
  merchant.php
  admin.php

database/
  migrations/
  seeders/
```

## 4) Core Database Tables (MySQL 8)

### Identity and Merchant
- users
- roles
- permissions
- role_user
- permission_role
- merchants
- merchant_profiles
- merchant_kyc_documents
- merchant_api_credentials
- merchant_webhook_endpoints

### Payments
- payment_orders
- payment_attempts
- payment_methods
- payment_method_configs
- payment_events
- idempotency_keys

### Subscription Billing
- subscription_plans
- plan_prices
- subscriptions
- subscription_items
- billing_cycles
- invoices
- invoice_line_items
- retry_schedules
- dunning_events
- mandate_tokens

### Ledger and Settlement
- ledger_accounts
- ledger_journals
- ledger_entries
- settlement_batches
- settlement_items
- payouts
- payout_attempts

### Governance/Ops
- risk_rules
- risk_events
- reconciliations
- reconciliation_items
- disputes
- refunds
- audit_logs

## 5) Payment + Subscription State Machines
Recommended payment order state:
- created
- pending
- processing
- succeeded
- failed
- cancelled
- refunded_partial
- refunded_full
- disputed

Recommended subscription state:
- trialing
- active
- past_due
- paused
- cancelled
- expired

Transition rules (subscription):
- trialing -> active
- active -> past_due (failed renewal)
- past_due -> active (retry success)
- active|past_due -> paused|cancelled
- paused -> active (resume)

## 6) Merchant API (v1)

Base path: `/api/v1`

### Core Payment APIs
1. `POST /auth/token`
2. `POST /payments/initiate`
3. `GET /payments/{payment_id}`
4. `POST /payments/{payment_id}/capture`
5. `POST /payments/{payment_id}/cancel`
6. `POST /payments/{payment_id}/refund`

### Subscription APIs
7. `POST /plans`
8. `GET /plans/{plan_id}`
9. `POST /subscriptions`
10. `GET /subscriptions/{subscription_id}`
11. `POST /subscriptions/{subscription_id}/pause`
12. `POST /subscriptions/{subscription_id}/resume`
13. `POST /subscriptions/{subscription_id}/cancel`
14. `GET /subscriptions/{subscription_id}/invoices`

### Reporting/Settlement APIs
15. `GET /payments/{payment_id}/events`
16. `GET /settlements`
17. `GET /settlements/{batch_id}`
18. `GET /reports/transactions`
19. `GET /reports/subscriptions`

Security headers:
- `Authorization: Bearer <token>`
- `X-Api-Key: <key>`
- `Idempotency-Key: <uuid>`
- `X-Signature: <hmac_sha256>`

## 7) Hosted Checkout + Recurring Flow
1. Merchant creates plan and subscription.
2. Platform creates first invoice and returns `checkout_url`.
3. Customer completes first payment on hosted page.
4. Subscription becomes `active`.
5. Renewal job creates next invoice at cycle boundary.
6. Auto-charge by saved mandate/token (if available).
7. On failure, retry policy + dunning notifications executed.
8. Signed webhook sent to merchant backend for all lifecycle events.

## 8) Billing & Dunning Rules
- Support monthly/yearly/custom intervals.
- Per-merchant configurable retry policy (e.g., Day 1, Day 3, Day 5).
- Soft-fail grace period before `past_due`/`paused`.
- Email/SMS/webhook notifications for payment failure and renewal success.

## 9) Ledger Principles
- Use double-entry accounting for every monetary movement.
- Never update balances directly without journal entries.
- Keep immutable transaction history.
- Separate payable, fee, reserve, and settlement accounts.
- Invoice-level linkage for subscription renewals.

## 10) Settlement Model
- Initial approach: T+1 or T+2 configurable per merchant.
- Batch generation job calculates payable amount:
  - Gross amount
  - MDR/fees
  - VAT/tax
  - Refund/dispute adjustments
  - Net payout
- Store batch + line-items before payout execution.

## 11) Security Baseline
- Do not store raw card PAN/CVV in your DB.
- Encrypt secrets at rest (Laravel encrypted casts + KMS/HSM later).
- Verify all webhook signatures.
- Enforce idempotency on all write endpoints.
- Add per-merchant rate limits.
- Full audit logging for admin/ops actions.

## 12) First 30-Day Execution Plan

### Week 1
- Bootstrap Laravel app and environment
- Implement auth, RBAC, merchant model
- Create migrations for merchant + payment + subscription core tables

### Week 2
- Plan + subscription create APIs
- Hosted checkout UI skeleton
- Payment/subscription status query APIs
- Webhook dispatcher with HMAC signatures

### Week 3
- Renewal scheduler job + retry policy
- Invoice generation and listing endpoints
- Refund API (basic)
- Queue jobs + retries

### Week 4
- Ledger journal posting for success/refund/renewal
- Settlement batch generation (manual trigger)
- Reconciliation import skeleton
- API docs (OpenAPI) + sandbox guide

## 13) Phase Expansion (After MVP)
- Smart routing by success rate/cost
- Fraud scoring and rule engine UI
- Automated payout rails integration
- Dispute automation
- Multi-tenant white-label checkout
- Real-time analytics dashboard

---

This blueprint is designed to start fast with Laravel + MySQL for subscription payments while preserving a migration path to a full provider-grade platform.
