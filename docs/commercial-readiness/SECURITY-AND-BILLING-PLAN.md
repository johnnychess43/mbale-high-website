# Mbale High Website — Security and Commercial Billing Work Plan

**Branch:** `commercial/phase-1-security-billing-20261227`  
**Commercial owner:** Individual  
**Brand model:** Standalone product brand  
**Status:** Preparation only — no production deployment, live payment activation, or merge authorized.

## Product-specific direction
- **Product:** Mbale High Website
- **Commercial model:** School website and maintenance service
- **Billing boundary:** Treat this primarily as a school website maintenance/support contract rather than a recurring consumer SaaS subscription until a reusable multi-school product exists.

## First implementation sequence
1. 1) Re-audit the actual source tree and current deployment because the earlier README lookup was unavailable
2. 2) Identify any forms, admin routes and student/staff data
3. 3) Add security headers and protect admin credentials
4. 4) Define maintenance scope, response times and renewal terms
5. 5) Use invoices and verified payment records for contracts; do not add checkout until a school customer needs it
6. 6) Verify backups and content restoration

## Shared payment safety contract
- Select and onboard a payment provider only after confirming merchant eligibility in Kenya, supported KES settlement, international card acceptance, M-Pesa availability, fees, recurring-payment behavior and refund/dispute handling.
- Keep provider secrets in server-side environment variables. Never store raw card data.
- Create payment attempts on the server with a unique merchant reference and expected amount/currency.
- Treat browser redirects and client success messages as untrusted. Verify webhook signatures and independently query provider transaction status before granting access or marking an order paid.
- Make webhook processing idempotent. A repeated notification must not grant duplicate subscription time, credits, orders or certificates.
- Persist provider, provider reference, merchant reference, amount, currency, status, customer/account ID, product/plan ID and relevant billing period or order ID.
- Define cancellation, failed renewal, grace period, refund, dispute, receipt and customer-support workflows before launch.
- Keep this product's customer records, business data and entitlements logically isolated from every other product.

## Release gates
- [ ] Automated tests cover authorization, tenant isolation and payment state transitions.
- [ ] Sandbox tests cover success, decline, timeout, duplicate webhook, invalid signature, refund and cancellation.
- [ ] Secrets and production configuration are validated at startup.
- [ ] Database migrations, backup and restore have been tested.
- [ ] Terms, privacy notice, pricing, support contact and refund policy are published.
- [ ] Owner approval is recorded before merge, live credentials or deployment.

## Explicit non-goals for this branch
- No live payment credentials or real-money transactions.
- No production database migration or provider onboarding.
- No deployment or merge without owner approval.
