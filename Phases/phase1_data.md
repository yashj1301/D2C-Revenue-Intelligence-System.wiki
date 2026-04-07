# Phase 1 — Synthetic Data Across Real Platforms

## Goal
Scatter synthetic data across 3 real platforms the way an actual D2C brand operates. Experience the mess firsthand before building the fix.

## Design Principle
Data must live in real platforms — not clean CSVs. Mismatched numbers, different formats, different refresh cycles.

## Tasks

| # | Task | Platform | Status |
|---|---|---|---|
| 1.1 | Shopify dev store + synthetic orders | Shopify | ✅ Done |
| 1.2 | Synthetic Ads data | Meta / Google Ads | 🟡 In Progress |
| 1.3 | Synthetic payment data | Razorpay / Stripe | ⬜ Not Started |

## Scripts
- `phase1_data/shopify_seed.py` — 8 products, 60 customers, 5000 orders

## Output
- ~60 discounted orders
- ~24 partial refunds
- ~9 payment gap orders ← won't reconcile in Phase 3

## Detailed Documentation
→ [Phase 1 README](/phase1_data/Readme.md)