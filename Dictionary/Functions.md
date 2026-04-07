# Functions Reference

## `shopify_seed.py`

### `post(endpoint, payload)`
**What it does:** POST request to Shopify Admin REST API. Returns JSON dict or None on failure.

**Params:**
- `endpoint (str)` — Shopify-defined endpoint e.g. `/products.json`
- `payload (dict)` — Data to send, auto-serialized to JSON

**Returns:** `dict` or `None`

**Key decisions:**
- `json=payload` not `data=payload` — Shopify expects JSON
- `time.sleep(0.5)` — respects 2 req/sec rate limit on Basic plan

---

### `random_date(days_back=90)`
**What it does:** Returns random ISO-8601 UTC timestamp within last N days.

**Why:** Spreads orders across 90 days for meaningful time-series analysis.

**Trade-off:** Uniform distribution — not weighted to real patterns.

---

### `build_line_items(products, n_items=None)`
**What it does:** Picks 1–3 random products, returns as Shopify line items.

**Why 1–3:** Mirrors real D2C purchase behaviour.

---

### Execution Order — `create_products()` → `create_customers()` → `create_orders()`
Products and customers must exist before orders reference them via `variant_id` and `customer.id`. Wrong order → `404 Not Found`.