---
title: "Teach the AI while reviewing"
description: "Save per-field guidance from your corrections so future extractions in the pipeline get those fields right."
id: teach-during-review
sidebar_label: "Teach the AI while reviewing"
sidebar_position: 3
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Teach the AI while reviewing

**Required permissions:** `jobs.review`, `pipeline.memory.view`, `pipeline.memory.manage`

## Before you start

- **[Correction memory limits](../../../reference/memory/limits.md)**\
  Up to 50 fields can be taught per confirmation and each guidance text is limited to 1,500 characters.

## Steps

1. Open the document for review (**Documents** → row menu … → **Review**).
2. Correct the wrong field values.

   ![Review panel with a corrected Bank Account value highlighted (2) and the Teach AI by Field button highlighted (3)](/static/img/scale-xtract/memory/teach-panel.webp)

3. Open **Teach AI by Field** and select the corrected fields the AI should learn from.
4. For each selected field, fill **How Should AI Read This Field Next Time?**, describing how to find the right value (for example "use the total payable after VAT, not the subtotal").

   ![Teach AI by Field dialog with Bank Account selected, showing the AI value and your correction, the How Should AI Read This Field Next Time? box highlighted (4) and Done highlighted (5)](/static/img/scale-xtract/memory/teach-dialog.webp)

5. Click **Done**.
6. Click **Confirm**. The guidance is saved only now.

Saved guidance is listed in the pipeline's **Memory Groups** tab.

## Prerequisites to check

- [Learn from Reviewed Corrections is on](../../../troubleshooting/pipeline/memory-learning-enabled.md) — The pipeline's published version has Learn from Reviewed Corrections turned on.
- [Document is waiting for review](../../../troubleshooting/documents/to-review.md) — Extraction finished and the document has status To Review.

## Features used

- [Correction memory](../../pipeline/features/correction-memory.md) — Saves reviewer guidance per field so future extractions on the same pipeline follow the corrections.

## Result

- [Document is confirmed](../../../troubleshooting/documents/confirmed.md) — The document's extracted data has been approved and its status is Confirmed.

## Used in these guides

- [Make the AI learn from my corrections](../teach-ai.md) — Save guidance from reviewed corrections so the pipeline extracts those fields correctly next time.
- [Review and confirm extracted data](../../documents/how-to/review.md) — Open a document waiting for review, correct the extracted fields, and confirm or reject it.
