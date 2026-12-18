---
name: write-on-brand
description: Use when the user asks to write, draft, or rewrite an email, a LinkedIn post, a presentation outline, or other marketing content that should match their Mark AI brand voice, or wants the result saved in Mark AI or exported to Word.
---

# Write on brand

1. Call `get_brand_voice` first and follow it in everything you write.
2. Pick the writing tool that fits the request:
   - Email: `write_email`
   - LinkedIn post: `write_linkedin_post`
   - Presentation: `outline_presentation`
   - If the user mentions a template, call `list_templates` and pass the one they pick.
3. Show the result to the user and apply their edits.
4. When the user wants to keep it, call `save_draft`. When they want a Word file, call `export_word` and give them the link it returns.

Writing tools use Mark AI credits. Do not call them again for small edits you can make yourself.
