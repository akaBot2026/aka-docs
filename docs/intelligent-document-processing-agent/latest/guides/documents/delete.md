---
title: "Delete documents and jobs"
description: "Deleting a document deletes its job and file, and deleting a job deletes its document and file. This cannot be undone."
id: delete
sidebar_label: "Delete documents and jobs"
sidebar_position: 6
displayed_sidebar: intelligentDocumentProcessingAgentSidebar
---

# Delete documents and jobs

Deleting a document deletes its job and file, and deleting a job deletes its document and file. This cannot be undone.

**When to use:**

- User uploaded the wrong file
- User wants a document's data removed before the retention period ends

**On this page:**

- [Delete documents](#delete-documents)
- [Delete jobs](#delete-jobs)

## Delete documents

**Required permissions:** `jobs.cancel`

### Before you start

- **[Review claim and decision rules](./review.md#review-rules)** — Only one reviewer can hold a document at a time, the claim expires after about 2 minutes of inactivity, and only documents To Review can be confirmed.

### Steps

1. Open **Documents** and find the document.
2. Open its row menu (…) and choose **Delete**.
3. In **Delete Document?**, click **Delete**. Its linked job and stored file are also permanently deleted, together with any correction memory created from it.  ![Delete Document? dialog warning that the linked job and stored file are also deleted, with Delete highlighted (3)](/static/img/scale-xtract/documents/delete-dialog.webp)

## Delete jobs

### Before you start

- **[Find a job and its status](../jobs/track.md)** — Search the Jobs list by job ID or document name and filter by pipeline, version and status.

### Steps

1. Click the row's actions button (⋯) and choose **Delete**.
2. In **Delete Job?**, click **Delete**. The linked document and stored file are permanently deleted.  ![Delete Job? dialog warning that the linked document and stored file are also deleted, with Delete highlighted (2)](/static/img/scale-xtract/jobs/delete-dialog.webp)
