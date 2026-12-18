---
name: brand-check
description: Use when the user asks whether a text, document, or draft follows their brand guide, or wants it reviewed for brand consistency in Mark AI.
---

# Brand check

1. Get the text to check. If it is a Mark AI document, find it with `list_documents` or `read_document`.
2. Call `start_brand_check` with the text.
3. Call `get_brand_check` every few seconds until the check is done.
4. Present the findings grouped by rule: what is wrong, where, and the suggested fix. Offer to apply the fixes.

A brand check uses Mark AI credits.
