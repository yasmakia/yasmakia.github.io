# yasminemakia.com — portfolio & live tracking case study

My portfolio is also a working demo of what I do as a **Data Analyst (tracking & applied AI)**: privacy-first measurement with GTM and GA4, a documented tagging plan, and an AI assistant grounded in a curated knowledge base.

👉 **Live site:** https://yasminemakia.com · **Full write-up:** https://yasminemakia.com/case-study.html

## Architecture

```
Visitor ─► Consent banner (Consent Mode v2, default denied)
        ─► dataLayer (11 custom events) ─► GTM (consent-gated) ─► GA4 (custom dims, internal-traffic filter)
        ─► Chat widget ("the bird") ─► Cloudflare Worker (CORS, rate limit, knowledge base) ─► Claude API
```

## What's inside

| Area | Implementation |
|---|---|
| **Consent (GDPR / CNIL)** | Consent Mode v2 declared before GTM, everything denied by default · hand-coded banner with equal "Refuse / Accept" buttons, granular choices, 6-month storage, "Cookie settings" link · `_ga` cookies deleted on withdrawal · `_ga` lifetime capped at 13 months |
| **Tagging plan** | One delegated listener pushes `github_click`, `contact_click`, `project_view`, `project_click`, `cta_click`, `form_start`, `generate_lead`, `cv_download`, `chat_open`, `chat_question`, `chat_to_contact` with explicit parameters |
| **GTM** | 1 Google tag fired on `consent_update` (requires `analytics_storage`) · 1 generic GA4 event tag (`{{Event}}`) routed by a single regex trigger · versioned publishes |
| **GA4** | Event-scoped custom dimensions (link_location, project_name, method, form_name) · `generate_lead` key event · internal traffic via `?internal=1` → `tt=internal` → active data filter |
| **AI assistant** | Cloudflare Worker holds the API key as a secret, allows only this origin, 20 questions/hour/visitor · Claude Haiku answers only from a validated skills knowledge base · no conversation stored · typed questions are never sent to GA4 |
| **Privacy** | [Privacy page](https://yasminemakia.com/privacy.html) with a live consent switch · Bunny Fonts instead of Google Fonts |

## Debugging notes

- A `traffic_type` config parameter in the GTM Google tag never reached the hits; `gtag('set', {traffic_type: 'internal'})` in the page did.
- Firing the Google tag on *Initialization* missed returning visitors (consent restored later); firing on `consent_update` fixed it.
- Every change was verified on the live site by reading the actual `/g/collect` requests, not only the GTM UI.

## Stack

Google Tag Manager · GA4 · Consent Mode v2 · JavaScript · Cloudflare Workers · Claude API · GitHub Pages

---
Yasmine Makia · Paris / remote · [GitHub](https://github.com/yasmakia) · [Contact](https://yasminemakia.com/#contact)
