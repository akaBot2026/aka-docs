---
title: "Delete a document or job"
description: "Permanently remove a document together with its job and stored file."
id: delete
sidebar_label: "Delete a document or job"
sidebar_position: 2
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Delete a document or job

**When to use:**

- User uploaded the wrong file
- User wants a document's data removed before the retention period ends

Deleting a document deletes its job and file, and deleting a job deletes its document and file. This cannot be undone.

## Ways to do this

- [Delete a document](how-to/delete.md) — Permanently delete a document together with its job and stored file.
- [Delete a job](../jobs/how-to/delete.md) — Permanently delete a job together with its document and stored file from the Jobs list.

## Steps

### [Delete a document](how-to/delete.md)

[Delete a document](how-to/delete.md)

1. Open **Documents** and find the document.
2. Open its row menu (…) and choose **Delete**.
3. In **Delete Document?**, click **Delete**. Its linked job and stored file are also permanently deleted, together with any correction memory created from it.

   ![Delete Document? dialog warning that the linked job and stored file are also deleted, with Delete highlighted (3)](/static/img/scale-xtract/documents/delete-dialog.webp)

### [Delete a job](../jobs/how-to/delete.md)

1. [Find a job and its status](../jobs/how-to/find-job.md)
   1. Open **Monitoring → Jobs**.
   2. Type a job ID or document name in **Search by Job ID or Document name...**.

      ![Jobs page: (2) Search by Job ID or Document name box, (3) Pipeline and Status filters, above the jobs table](/static/img/scale-xtract/jobs/jobs-filters.webp)

   3. Narrow the list with **Pipeline**, **Version** and **Status**. **Clear Filters** removes them.
   4. Read the row: **Status**, **Error Message** (click **Expand Error Message** for long errors), **Retries**, **Created** and **Completed**.
   5. Click **Refresh** to update statuses.

   Statuses: Uploading, Upload Failed, Processing, Running, Waiting for External Service, Waiting for Review, Completed, Failed, Timed Out, Cancelled.
2. [Delete a job](../jobs/how-to/delete.md)
   1. Click the row's actions button (⋯) and choose **Delete**.
   2. In **Delete Job?**, click **Delete**. The linked document and stored file are permanently deleted.

      ![Delete Job? dialog warning that the linked document and stored file are also deleted, with Delete highlighted (2)](/static/img/scale-xtract/jobs/delete-dialog.webp)

## Notes

- **[Review claim and decision rules](../../reference/documents/review-rules.md)**\
  Only one reviewer can hold a document at a time, the claim expires after about 2 minutes of inactivity, and only documents To Review can be confirmed.
