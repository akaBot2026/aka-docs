---
title: "Review and confirm extracted data"
description: "Open a document waiting for review, correct the extracted fields, and confirm or reject it."
sidebar_position: 203
---

:::note Required permissions

`jobs.review`

:::

## Before You Start

- [Document is waiting for review](./state-to-review.md)

## Steps

1. Open **Documents**, find a document with status To Review, open its row menu (…) and choose **Review**.

   ![Documents list with a row Actions menu open: Review is highlighted above Delete](/static/img/scale-xtract/documents/row-menu.webp)

2. Compare the document preview with the extracted fields. Check low-confidence fields and validation messages, including warnings on individual table cells.
3. Edit wrong values. For tables, use **Open Table**, **Add Row** and **Remove Row**.
4. Click **Confirm** to approve the data, or **Reject** if the document cannot be used.

   ![Document Review page: document groups and extracted fields on the left, document preview on the right, with the Reject and Confirm buttons highlighted at the bottom](/static/img/scale-xtract/documents/review-page.webp)

5. If **Confirm with Validation Warnings?** appears, go back and correct the flagged values. Choose **Confirm Anyway** only if you have reviewed the warnings and intend to accept the remaining values.

   ![Confirm with Validation Warnings dialog showing one value that does not match document type validation, with Cancel and Confirm Anyway](/static/img/scale-xtract/documents/validation-warnings.webp)

To also teach the AI from your corrections, follow [Teach the AI while reviewing](../memory/procedure-teach-during-review.md) before confirming. Use **Download** to get the original file.

## Failure handling

- "Currently being reviewed by NAME.": wait until the other reviewer is done. See [Review claim and decision rules](./constraint-review-rules.md).
- Confirm is disabled: complete or uncheck the fields selected in Teach AI by Field.

## Related

**Uses**

- [Human review](./capability-human-review.md)

**Rules**

- [Review claim and decision rules](./constraint-review-rules.md)

**Result**

- [Document is confirmed](./state-confirmed.md)
