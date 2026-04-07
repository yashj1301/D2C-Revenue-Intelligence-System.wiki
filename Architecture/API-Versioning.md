# API Versioning

## Pinned version
`API_VER = "2024-10"`

## Why pin
Shopify releases quarterly updates. Pinning prevents silent breaking changes. Update intentionally, never accidentally.

## Usage
```python
BASE = f"https://{SHOP_URL}/admin/api/{API_VER}"
```

## When to update
- New feature only available in newer version
- Current version nearing deprecation (Shopify gives 12 months notice)