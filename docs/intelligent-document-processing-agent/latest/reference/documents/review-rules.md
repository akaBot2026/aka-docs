---
title: "Review claim and decision rules"
description: "Only one reviewer can hold a document at a time, the claim expires after about 2 minutes of inactivity, and only documents To Review can be confirmed."
id: review-rules
sidebar_label: "Review claim and decision rules"
sidebar_position: 3
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Review claim and decision rules

**Requirement level:** Note

- Opening a document for review claims it for you and sets it to Reviewing. Others see "Currently being reviewed by NAME."
- The claim expires after about 2 minutes without activity (for example if you close the tab). If someone else takes over, you see "Another user has taken over reviewing this document. Your changes can no longer be saved."
- Confirm and Reject work only while the document is waiting for review and you hold the claim.
- Values that do not match the Document Type validation are flagged during review. If issues remain, **Confirm** opens **Confirm with Validation Warnings?** rather than approving immediately.
- Reopen for Review works only on Confirmed or Rejected documents.
- A document that is being reviewed cannot be deleted from the list ("Cannot delete while this document is being reviewed.").

## Used in these guides

- [Delete a document](../../guides/documents/how-to/delete.md) — Permanently delete a document together with its job and stored file.
- [Reopen a document for review](../../guides/documents/how-to/reopen.md) — Send a confirmed or rejected document back to review to change the decision or the data.
- [Review and confirm extracted data](../../guides/documents/how-to/review.md) — Open a document waiting for review, correct the extracted fields, and confirm or reject it.
