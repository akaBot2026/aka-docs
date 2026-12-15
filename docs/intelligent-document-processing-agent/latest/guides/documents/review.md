---
title: "Review and correct extraction results"
description: "Check the extracted fields of a document, fix mistakes, and confirm or reject it."
id: review
sidebar_label: "Review and correct extraction results"
sidebar_position: 6
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Review and correct extraction results

**When to use:**

- User sees documents with status To Review
- User wants to fix wrong extracted values before results are delivered

Documents that are not auto-approved wait for a reviewer. Confirming approves the data and triggers webhook delivery.

## Ways to do this

- [Review and confirm extracted data](how-to/review.md) — Open a document waiting for review, correct the extracted fields, and confirm or reject it.

## Used in these guides

- [Intelligent Document Processing Agent](../../overview.md) — AI document extraction: build pipelines that classify documents and extract structured data, review results, and deliver them to your systems by API or webhook.

## Steps

1. Check that [Document is waiting for review](../../troubleshooting/documents/to-review.md).
   Open Documents (or the pipeline's documents) and check that the document's status is To Review.
   If this requirement is not met: follow [Upload a document for extraction](how-to/upload.md).
2. [Review and confirm extracted data](how-to/review.md)
   1. Open **Documents**, find a document with status To Review, open its row menu (…) and choose **Review**.

      ![Documents list with a row Actions menu open: Review is highlighted above Delete](/static/img/scale-xtract/documents/row-menu.webp)

   2. Compare the document preview with the extracted fields. Check low-confidence fields and validation messages, including warnings on individual table cells.
   3. Edit wrong values. For tables, use **Open Table**, **Add Row** and **Remove Row**.
   4. Click **Confirm** to approve the data, or **Reject** if the document cannot be used.

      ![Document Review page: document groups and extracted fields on the left, document preview on the right, with the Reject and Confirm buttons highlighted at the bottom](/static/img/scale-xtract/documents/review-page.webp)

   5. If **Confirm with Validation Warnings?** appears, go back and correct the flagged values. Choose **Confirm Anyway** only if you have reviewed the warnings and intend to accept the remaining values.

      ![Confirm with Validation Warnings dialog showing one value that does not match document type validation, with Cancel and Confirm Anyway](/static/img/scale-xtract/documents/validation-warnings.webp)

   To also teach the AI from your corrections, follow [Teach the AI while reviewing](../memory/how-to/teach-during-review.md) before confirming. Use **Download** to get the original file.

## Notes

- **[Review claim and decision rules](../../reference/documents/review-rules.md)**\
  Only one reviewer can hold a document at a time, the claim expires after about 2 minutes of inactivity, and only documents To Review can be confirmed.

## Troubleshooting

### [Review and confirm extracted data](how-to/review.md)

- "Currently being reviewed by NAME.": wait until the other reviewer is done. See [Review claim and decision rules](../../reference/documents/review-rules.md).
- Confirm is disabled: complete or uncheck the fields selected in Teach AI by Field.
