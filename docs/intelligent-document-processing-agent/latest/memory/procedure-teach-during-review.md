---
title: "Teach the AI while reviewing"
description: "Save per-field guidance from your corrections so future extractions in the pipeline get those fields right."
sidebar_position: 201
---

:::note Required permissions

`jobs.review`, `pipeline.memory.view`, `pipeline.memory.manage`

:::

## Before You Start

- [Learn from Reviewed Corrections is on](../pipeline/state-memory-learning-enabled.md)
- [Document is waiting for review](../documents/state-to-review.md)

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

## Related

**Uses**

- [Correction memory](../pipeline/capability-correction-memory.md)

**Rules**

- [Correction memory limits](./constraint-limits.md)

**Result**

- [Document is confirmed](../documents/state-confirmed.md)
