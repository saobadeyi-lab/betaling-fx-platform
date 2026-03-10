# Betaling Africa — FX Platform

**Product specification repository | CPO/Co-Founder**

Betaling Africa is an FX platform that enables African SMEs and individuals to pay international suppliers, school fees, and personal recipients — with transparent fees, same-day delivery on priority corridors, and full compliance documentation handled on-platform.

This repository contains the product specifications, architecture decisions, and design rationale for the platform. It is a product artefact, not a code repository.

---

## The problem

Paying an international supplier from Nigeria, Kenya, or Ghana through a bank costs between $600–$1,400 on a $20,000 transfer — most of it hidden inside the exchange rate. Transfers take 3–5 business days, offer no tracking, and require physical documentation and branch visits. For SMEs paying 5–10 suppliers a month, this is operationally unsustainable.

---

## What we built

Two core product lines sharing the same rate engine, payment infrastructure, KYC/KYB compliance layer, and transaction tracking system:

### Individual Product
- **Send Money** — personal international transfers (remittance, family support, freelancer payments)
- **Pay Tuition** — school fee payments to overseas institutions with automated Payment Confirmation Letter generation

### Business Product
- **Pay Supplier** — B2B international transfers with invoice upload, compliance declaration, and supplier profile management
- **Betaling Wallet** — multi-currency stored-balance account enabling instant supplier payments without per-transaction bank transfers
- **Get Paid** — inbound payment request flow generating a hosted payment link for client-to-business settlement

---

## Key product decisions

### Rate engine
Exchange rates sourced from Binance/Bybit spot prices with a per-corridor margin applied via database config — no code deployment required to adjust pricing. Rates are locked for 10 minutes. The fee and the rate are always shown as separate line items and are never blended. A silent refresh band (±0.5%) avoids interrupting the user on minor rate movements; outside that band, the user must actively accept the updated rate.

### Compliance architecture
KYC routes through YouVerify with webhook-driven status updates — no manual review queue built inside the platform. Business KYB requires mandatory compliance sign-off for every account regardless of risk category; there is no auto-approval path. Documents are encrypted at rest, retained for 7 years per AML/CFT requirements, and accessible only via presigned URLs with a 1-hour expiry.

### Virtual account reconciliation
Each Direct Bank Transfer generates a unique virtual account per `transaction_id` — never reused, expires after 24 hours. Reconciliation matches inbound amount by narration reference and virtual account number. Partial payment detection is required: shortfalls are held and the user is notified of the outstanding amount.

### Wallet infrastructure
Wallet balances stored as integers in the smallest denomination of each currency — no floating point for financial values. All debit and credit operations are atomic database transactions to prevent double-spend from concurrent requests. Reserved balance moves to `reserved_balance` at transfer initiation and releases back on failure or permanently deducts on `Delivered`.

### KYB handover process
Sales-to-compliance handover is structured to prevent email chains and information gaps. After sales closes, the business fills a compliance-owned Google Form directly — sales has no further involvement in onboarding. Compliance contacts the business directly for any additional information. The sales team has read-only visibility on KYB status via a shared tracking sheet.

---

## Supported corridors

| Destination | Currency | Primary use case |
|---|---|---|
| China | CNY / USD | Manufacturers, electronics, textiles |
| UAE | AED / USD | Re-export hub, Dubai-based traders |
| India | INR / USD | Textiles, pharma, machinery |
| Turkey | TRY / USD | Textiles, furniture |
| Europe | EUR | Machinery, industrial equipment |
| United Kingdom | GBP | Professional services |
| United States | USD | SaaS, technology, equipment |
| Intra-Africa | KES, GHS, ZAR, TZS, UGX | Nigeria–Kenya, Nigeria–Ghana, and reverse flows |

New corridors are added via database configuration. No code deployment required.

---

## Payment methods

| Method | Provider | Settlement |
|---|---|---|
| Card | Paystack (NGN) / Flutterwave (other) | Instant on approval |
| Direct Bank Transfer | Wema / Providus virtual accounts (NG) | 5–30 min after receipt confirmed |
| Betaling Wallet | Internal | Instant |
| MTN MoMo | MTN MoMo API | Instant on approval |
| M-Pesa | Safaricom STK Push | Instant on approval |
| USSD | Africa's Talking | Instant on completion |

---

## KYC / KYB tiers

| Tier | Monthly limit | Requirements |
|---|---|---|
| Starter | $500 | Phone OTP + BVN / national ID |
| Verified | $5,000 | Government ID + liveness selfie via YouVerify |
| Business | $50,000 | Full KYB + mandatory compliance sign-off |
| Custom | Above $50,000 | Manual — no self-service path |

---

## North Star metrics

| Metric | Target |
|---|---|
| Transaction Success Rate | >95% |
| Business Repeat Rate | >60% within 30 days |
| Average Business Transaction Size | >$3,000 |
| Support Ticket Rate | <2 per 100 business transactions |
| Time to First Transfer (Individual) | <10 minutes |
| Compliance Hold Rate | <0.5% |

---

## Tech stack context

This is a product specification repository. The engineering implementation is handled by the development team. Key integration dependencies:

- **YouVerify** — KYC/KYB document verification, liveness check, PEP/sanctions screening
- **ComplyAdvantage** — AML monitoring and sanctions list screening (OFAC, UN)
- **Anchor** — Nigerian collections and payout infrastructure
- **Firebase FCM** — push notifications
- **WhatsApp Business API** — status updates and payment reminders (pre-approved templates only)
- **Intercom** — in-app customer support with KYB context passing

---

## Document structure

```
/specs
  individual-product-spec-v5.md     # Send Money and Pay Tuition
  business-product-spec-v6.md       # Pay Supplier, Wallet, Business Dashboard
/compliance
  kyc-kyb-requirements.md           # Onboarding and compliance flows
  youverify-integration.md          # Document routing and webhook handling
/api
  endpoints.md                      # API reference for all payment flows
```

---

## About

Built by [Oluseye "Oba" Obadeyi](https://linkedin.com/in/seyeobadeyi) — CPO/Co-Founder.  
GitHub: [github.com/saobadeyi-lab](https://github.com/saobadeyi-lab)  
Previously: Cellulant · Equity Bank Group · Norebase · Glovo.  
MBA candidate, IESE Business School (Barcelona, May 2026).
