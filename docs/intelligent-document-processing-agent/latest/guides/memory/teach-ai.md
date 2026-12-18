---
title: "Teach the AI"
description: "Correction memory turns a reviewer's field-level guidance into instructions for future extractions on the same pipeline."
id: teach-ai
sidebar_label: "Teach the AI"
sidebar_position: 2
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Teach the AI

Correction memory turns a reviewer's field-level guidance into instructions for future extractions on the same pipeline.

**When to use:**

- User keeps correcting the same field in review
- User wants extraction accuracy to improve over time

## Before you start

- **[Learn from Reviewed Corrections is on](#check-learn-from-reviewed-corrections-is-on)** — The pipeline's published version has Learn from Reviewed Corrections turned on.
- **[Document is waiting for review](../documents/extract.md#result)** — Extraction finished and the document has status To Review.

## Steps

1. Open the document for review (**Documents** → row menu … → **Review**).
2. Correct the wrong field values.  ![Review panel with a corrected Bank Account value highlighted (2) and the Teach AI by Field button highlighted (3)](/static/img/scale-xtract/memory/teach-panel.webp)
3. Open **Teach AI by Field** and select the corrected fields the AI should learn from.
4. For each selected field, fill **How Should AI Read This Field Next Time?**, describing how to find the right value (for example "use the total payable after VAT, not the subtotal").  ![Teach AI by Field dialog with Bank Account selected, showing the AI value and your correction, the How Should AI Read This Field Next Time? box highlighted (4) and Done highlighted (5)](/static/img/scale-xtract/memory/teach-dialog.webp)
5. Click **Done**.
6. Click **Confirm**. The guidance is saved only now.

Saved guidance is listed in the pipeline's **Memory Groups** tab.

## Result

- [Document is confirmed](../documents/review.md#result) — The document's extracted data has been approved and its status is Confirmed.

## How correction memory works

When a pipeline has Learn from Reviewed Corrections turned on, reviewers can attach guidance to corrected fields ("Teach AI by Field"). The guidance is saved when the document is confirmed and is used for later extractions on that pipeline.

- Viewing the Memory Groups tab needs pipeline.memory.view. Teaching, editing, disabling and deleting entries need pipeline.memory.manage.
- Clone and import copy a pipeline's configuration but not its memory entries.
- Deleting a document also deletes the memory entries created from it.

## Correction memory limits

- Select at most 50 fields to remember when confirming one document.
- Each guidance text can be up to 1,500 characters. Describe how to find the right value, not a fixed value to copy.
- Memory is saved only when you click Confirm and at least one field was actually corrected.
- Very large amounts of guidance per document type are trimmed for each job: the oldest entries are dropped first.
- Disabling or deleting guidance affects new jobs only. Jobs already sent to the AI keep their snapshot.

## Check: Learn from Reviewed Corrections is on

**Check:** Open the pipeline's Pipeline Setting tab and check that Learn from Reviewed Corrections (Extraction Mappings step) is on in the published version.

It is on by default for new pipelines.
