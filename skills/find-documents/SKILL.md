---
name: find-documents
description: Use when the user asks to find, open, or read one of their Mark AI documents, or looks for information stored in their Mark AI knowledge base.
---

# Find documents

- To browse documents, call `list_documents`, then `read_document` on the one the user wants.
- To answer a question from company knowledge, call `search_knowledge_base` and cite the sources it returns.
- To ask one of the user's Mark AI agents, call `list_agents`, then `ask_agent`.

Only show content the tools return. Do not guess what a document says.
