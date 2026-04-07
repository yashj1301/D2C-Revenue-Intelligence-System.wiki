# Architecture

## REST vs GraphQL

| | REST | GraphQL |
|---|---|---|
| Structure | Fixed endpoints | Single endpoint, flexible queries |
| Data returned | Full object | Only what you ask for |
| Best for | Structured pipelines | Search engines, AI knowledge bases |
| We use in | Phase 1–5 | Phase 7 (AI insight layer) |

**Why REST now:** Known fields, simpler, easier to debug at this scale.

**Why GraphQL in Phase 7:** AI layer needs targeted queries — only relevant fields, less token usage when feeding an LLM.

---

## API Versioning

**Pinned version:** `API_VER = "2024-10"`

**Why pin:** Shopify releases quarterly updates. Pinning prevents silent breaking changes. Update intentionally, never accidentally.
```python
BASE = f"https://{SHOP_URL}/admin/api/{API_VER}"
```

**When to update:**
- New feature only available in newer version
- Current version nearing deprecation (Shopify gives 12 months notice)

---

## Intentional Data Anomalies

| Anomaly | % of Orders | How Created | What It Simulates |
|---|---|---|---|
| Discount codes | 20% | `discount_codes` in payload | Promotions — gross vs net gap |
| Partial refunds | 8% | Separate refund API call | Returns — reconciliation gap |
| Payment pending | 3% | `financial_status = "pending"` | Gateway delays — order in Shopify, missing in payment records |

**Why this matters:** Shopify shows ₹X. Payment gateway shows ₹Y. The gap is what Phase 3 detects and explains.