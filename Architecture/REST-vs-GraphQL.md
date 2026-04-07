# REST vs GraphQL

| | REST | GraphQL |
|---|---|---|
| Structure | Fixed endpoints | Single endpoint, flexible queries |
| Data returned | Full object | Only what you ask for |
| Best for | Structured pipelines | Search engines, AI knowledge bases |
| We use in | Phase 1–5 | Phase 7 (AI insight layer) |

## Why REST now
Known fields, simpler, easier to debug at this scale.

## Why GraphQL in Phase 7
AI layer needs targeted queries — only relevant fields, less token usage when feeding an LLM.