---
title: "Upload a document for extraction"
description: "Upload a file to a published pipeline in the web app to start an extraction job."
sidebar_position: 204
---

:::note Required permissions

`jobs.submit`

:::

## Before You Start

- [Pipeline has a published version](../pipeline/state-published.md)
- [Quota is active](../quota/state-active.md)

## Steps

1. Open **Documents** in the sidebar (**All Pipelines**, or a pipeline under **Pipeline**).
2. Click **Upload Document**.
3. If you started from All Pipelines, choose the **Pipeline**. Only published pipelines are listed.

   ![Upload Document dialog: (3) Pipeline selector, (4) Document File upload area, (5) Upload Document button](/static/img/scale-xtract/documents/upload-dialog.webp)

4. Under **Document File**, click **Click to Select a Document...** and choose the file.
5. Click **Upload Document**. The toast "Document uploaded." appears and the document shows Processing.
6. Wait until the status changes to To Review (or Confirmed if auto-approved). Follow progress in **Monitoring → Jobs**.

## Failure handling

- Button disabled with "Publish this Pipeline before uploading Documents.": publish the pipeline first.
- Quota shortfall message: see [Extraction quota](../quota/constraint-extraction-quota.md).
- Status Failed or Upload Failed: check the error in [Find a job and its status](../jobs/procedure-find-job.md) and [Retry a failed job](../jobs/procedure-retry.md).

## Related

**Rules**

- [Document upload rules](./constraint-upload-rules.md)
- [Extraction quota](../quota/constraint-extraction-quota.md)

**Result**

- [Document is waiting for review](./state-to-review.md)
