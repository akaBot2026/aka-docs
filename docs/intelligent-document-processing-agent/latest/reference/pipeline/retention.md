---
title: "Data retention policy"
description: "Job data is deleted automatically after the number of days the company's plan sets; the same retention applies to every pipeline."
id: retention
sidebar_label: "Data retention policy"
sidebar_position: 3
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Data retention policy

**Requirement level:** Note

- Data retention is set by the company's plan (the Intelligent Document Processing Agent license in ScaleX), not per pipeline. Every pipeline uses the same number of days.
- See the current value under **Data retention** on **Settings → Plan & Usage**. Pipelines no longer have a Data Retention setting.
- The countdown starts when a job finishes (Completed, Failed, Cancelled, Timed Out or Upload Failed). After that, the job's documents, extracted fields, signature and seal images and execution data are permanently deleted and cannot be recovered.
- To keep data longer, ask the company's ScaleX administrator to change the plan (**Change plan** on Plan & Usage, when shown).
- Export or download anything you need to keep before the retention period ends.

## Used in these guides

- [Control how long documents are kept](../../guides/pipeline/set-retention.md) — See how many days Intelligent Document Processing Agent keeps documents and results before deleting them automatically, and how to get that period changed.
- [Export confirmed results](../../guides/documents/how-to/export.md) — Download a confirmed document's extracted data as XML, CSV, XLSX or JSON.
- [Create a pipeline with the wizard](../../guides/pipeline/how-to/create-manual.md) — Configure a new pipeline step by step (details, classification, extraction mappings, approval rules) and publish it.
- [Generate a pipeline from sample documents](../../guides/pipeline/how-to/create-with-ai.md) — Upload sample documents and let the AI model draft the pipeline's prompts and JSON Schemas, then review and publish.
