---
title: "Make the AI learn from my corrections"
description: "Save guidance from reviewed corrections so the pipeline extracts those fields correctly next time."
id: teach-ai
sidebar_label: "Make the AI learn from my corrections"
sidebar_position: 3
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Make the AI learn from my corrections

**When to use:**

- User keeps correcting the same field in review
- User wants extraction accuracy to improve over time

Correction memory turns a reviewer's field-level guidance into instructions for future extractions on the same pipeline.

## Ways to do this

- [Teach the AI while reviewing](how-to/teach-during-review.md) — Save per-field guidance from your corrections so future extractions in the pipeline get those fields right.

## Steps

1. Check that [Learn from Reviewed Corrections is on](../../troubleshooting/pipeline/memory-learning-enabled.md).
   Open the pipeline's Pipeline Setting tab and check that Learn from Reviewed Corrections (Extraction Mappings step) is on in the published version.
   If this requirement is not met: follow [Create, edit and publish a new version](../pipeline/how-to/update-version.md).
2. Check that [Document is waiting for review](../../troubleshooting/documents/to-review.md).
   Open Documents (or the pipeline's documents) and check that the document's status is To Review.
   If this requirement is not met: follow [Upload a document for extraction](../documents/how-to/upload.md).
3. [Teach the AI while reviewing](how-to/teach-during-review.md)
   1. Open the document for review (**Documents** → row menu … → **Review**).
   2. Correct the wrong field values.

      ![Review panel with a corrected Bank Account value highlighted (2) and the Teach AI by Field button highlighted (3)](/static/img/scale-xtract/memory/teach-panel.webp)

   3. Open **Teach AI by Field** and select the corrected fields the AI should learn from.
   4. For each selected field, fill **How Should AI Read This Field Next Time?**, describing how to find the right value (for example "use the total payable after VAT, not the subtotal").

      ![Teach AI by Field dialog with Bank Account selected, showing the AI value and your correction, the How Should AI Read This Field Next Time? box highlighted (4) and Done highlighted (5)](/static/img/scale-xtract/memory/teach-dialog.webp)

   5. Click **Done**.
   6. Click **Confirm**. The guidance is saved only now.

   Saved guidance is listed in the pipeline's **Memory Groups** tab.

## Notes

- **[Correction memory limits](../../reference/memory/limits.md)**\
  Up to 50 fields can be taught per confirmation and each guidance text is limited to 1,500 characters.
