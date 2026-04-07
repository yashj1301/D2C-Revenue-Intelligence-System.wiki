# Intentional Data Anomalies

| Anomaly | % of Orders | How Created | What It Simulates |
|---|---|---|---|
| Discount codes | 20% | `discount_codes` in payload | Promotions — gross vs net gap |
| Partial refunds | 8% | Separate refund API call | Returns — reconciliation gap |
| Payment pending | 3% | `financial_status = "pending"` | Gateway delays — order in Shopify, missing in payment records |

## Why this matters
Shopify shows ₹X. Payment gateway shows ₹Y. The gap is what Phase 3 detects and explains.