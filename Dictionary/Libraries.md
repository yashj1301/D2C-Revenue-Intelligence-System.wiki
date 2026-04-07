# Libraries Reference

## `requests`
**What it is:** Python library for HTTP requests — GET, POST, PUT, DELETE.

**Why we use it:** Simplest, most widely used. Handles JSON serialization via `json=` argument.

**`json=` vs `data=`:**
- `data=` → form-encoded → Shopify rejects
- `json=` → JSON, auto-sets Content-Type → Shopify accepts

**Trade-offs:**
- Synchronous only — fine for 300 orders, use `httpx` for 10,000+
- No built-in rate limiting — handled with `time.sleep()`

**Alternatives:** `httpx`, `urllib`, `aiohttp`

---

## `faker` (locale: `en_IN`)
**What it is:** Generates realistic fake data in multiple locales.

**Why we use it:** Indian names, `+91` phones, city/state combos for D2C simulation.

**Trade-offs:**
- Uniform random — not weighted to real purchase patterns
- Some city data needs manual definition (`INDIAN_CITIES`)

**Alternatives:** Manual CSV, `mimesis`

---

## `python-dotenv`
**What it is:** Loads `.env` file into `os.environ` at runtime.

**Why we use it:** Keeps secrets out of codebase. `.env` is gitignored.

**Trade-offs:**
- Local only — use GitHub Secrets / AWS Secrets Manager in production
- Accidental commit = credentials exposed

**Alternatives:** `os.environ` directly, cloud secret managers