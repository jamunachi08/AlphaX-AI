## Compatibility
- ERPNext v15 onwards (Frappe v15+)

## Desk Page Setup (MVP)
This repo includes the front-end JS for a Desk Page: `alphax-ai-assistant`.

To create the Page in your site:
1. Developer → **Page** → New
2. Name: `alphax-ai-assistant`
3. Module: `AlphaX AI Platform`
4. Standard: ✅
5. Save

Then reload Desk. The UI will appear and call:
`alphax_ai_platform.alphax_ai.api.chat.chat`

(Phase-1.1: ship the Page as fixtures.)
