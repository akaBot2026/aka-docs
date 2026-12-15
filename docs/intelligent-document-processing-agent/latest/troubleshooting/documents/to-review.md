---
title: "Document is waiting for review"
description: "Extraction finished and the document has status To Review."
id: to-review
sidebar_label: "Document is waiting for review"
sidebar_position: 3
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Document is waiting for review

**Check:** Open Documents (or the pipeline's documents) and check that the document's status is To Review.

![Documents table with the To Review badge highlighted for test-invoice.txt](/static/img/scale-xtract/documents/to-review-status.webp)

Documents end up here when the pipeline does not auto-approve them, for example when Auto-Approve Results is off or confidence is below the threshold. Auto-approved documents go straight to Confirmed.

## How to resolve

- [Upload a document for extraction](../../guides/documents/how-to/upload.md) — Upload a file to a published pipeline in the web app to start an extraction job.

## Used in these guides

- [Review and confirm extracted data](../../guides/documents/how-to/review.md) — Open a document waiting for review, correct the extracted fields, and confirm or reject it.
- [Teach the AI while reviewing](../../guides/memory/how-to/teach-during-review.md) — Save per-field guidance from your corrections so future extractions in the pipeline get those fields right.
