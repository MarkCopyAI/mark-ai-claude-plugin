---
name: run-content-workflow
description: Use when the user wants to run one of their Mark AI workflows, such as producing a batch of content from a saved workflow, or asks which workflows they have.
---

# Run a content workflow

1. Call `list_workflows` and help the user pick one. Ask for any inputs the workflow needs.
2. Call `start_workflow` with the chosen workflow and inputs.
3. Call `get_workflow_run` every few seconds until the run is finished or failed. Tell the user it is in progress in the meantime.
4. When it finishes, summarize the result and show the link to the run in Mark AI.

Running a workflow uses Mark AI credits. Confirm with the user before you start it.
