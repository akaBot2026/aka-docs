---
title: "Review results"
description: "Documents that are not auto-approved wait for a reviewer. Confirming approves the data and triggers webhook delivery."
id: review
sidebar_label: "Review results"
sidebar_position: 3
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Review results

Documents that are not auto-approved wait for a reviewer. Confirming approves the data and triggers webhook delivery.

**When to use:**

- User sees documents with status To Review
- User wants to fix wrong extracted values before results are delivered

## Before you start

- **[Document is waiting for review](./extract.md#result)** — Extraction finished and the document has status To Review.

## Steps

1. Open **Documents**, find a document with status To Review, open its row menu (…) and choose **Review**.  ![Documents list with a row Actions menu open: Review is highlighted above Delete](/static/img/scale-xtract/documents/row-menu.webp)
2. Compare the document preview with the extracted fields. Check low-confidence fields and validation messages, including warnings on individual table cells.
3. Edit wrong values. For tables, use **Open Table**, **Add Row** and **Remove Row**.
4. Click **Confirm** to approve the data, or **Reject** if the document cannot be used.  ![Document Review page: document groups and extracted fields on the left, document preview on the right, with the Reject and Confirm buttons highlighted at the bottom](/static/img/scale-xtract/documents/review-page.webp)
5. If **Confirm with Validation Warnings?** appears, go back and correct the flagged values. Choose **Confirm Anyway** only if you have reviewed the warnings and intend to accept the remaining values.  ![Confirm with Validation Warnings dialog showing one value that does not match document type validation, with Cancel and Confirm Anyway](/static/img/scale-xtract/documents/validation-warnings.webp)

To also teach the AI from your corrections, follow [Teach the AI while reviewing](../memory/teach-ai.md) before confirming. Use **Download** to get the original file.

## Result

**Document is confirmed** — **Check:** In Documents, the document's status badge is Confirmed (green).

![Documents table with the Confirmed badge highlighted for api-invoice.txt](/static/img/scale-xtract/documents/confirmed-status.webp)

Auto-approved documents are also Confirmed.

## Troubleshooting

- "Currently being reviewed by NAME.": wait until the other reviewer is done. See [Review claim and decision rules](#review-rules).
- Confirm is disabled: complete or uncheck the fields selected in Teach AI by Field.

## Review rules

- Opening a document for review claims it for you and sets it to Reviewing. Others see "Currently being reviewed by NAME."
- The claim expires after about 2 minutes without activity (for example if you close the tab). If someone else takes over, you see "Another user has taken over reviewing this document. Your changes can no longer be saved."
- Confirm and Reject work only while the document is waiting for review and you hold the claim.
- Values that do not match the Document Type validation are flagged during review. If issues remain, **Confirm** opens **Confirm with Validation Warnings?** rather than approving immediately.
- Reopen for Review works only on Confirmed or Rejected documents.
- A document that is being reviewed cannot be deleted from the list ("Cannot delete while this document is being reviewed.").

## Human review

Documents that are not auto-approved wait in status To Review. A reviewer opens the Document Review page, sees the original document next to the extracted fields (with confidence scores and low-confidence warnings), edits values, and confirms or rejects the document.

A successful result is delivered to the pipeline webhook only after automatic approval or a Confirm in review. Rejected documents are not delivered.
