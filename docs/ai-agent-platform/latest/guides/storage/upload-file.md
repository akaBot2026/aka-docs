---
title: "Upload a file to Storage"
description: "Upload a file to Storage and set its expiration."
id: upload-file
sidebar_label: "Upload a file to Storage"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Upload a file to Storage

Upload a file to Storage and set its expiration.

**Required permissions:** IT Operator

## Steps

1. In Control Room, open **Storage**. On the **Files** tab, click **Upload**.

   ![Storage page, Files tab: table of files with Uploaded By, Handled By, Created Date, Expires At; the Upload button is highlighted](/static/img/ai-agent-platform/control-room/storage.webp)
2. In the **Upload a File** dialog, choose a file or drag it into the box. One file per upload.

   ![Upload a File dialog: file picker or drop zone, Expiration with Never expire, Expires after creation, Expires after last activity; Cancel and Upload buttons](/static/img/ai-agent-platform/control-room/storage-upload.webp)
3. Choose the **Expiration**. If it expires, enter a number and choose **Hours** or **Days**.
4. Click **Upload**. The message "File uploaded successfully" appears.

## Failure handling

- "Please select a file to upload": choose a file before clicking **Upload**.
- "Failed to upload file": check the network connection and try again.

## Good to know

- **[Expiration of files and vector stores](../../reference/storage/expiration.md)**\
  Files and vector stores can expire automatically after a number of hours or days, counted from creation or from the last activity.

## Features used

- [Control Room – operate agents](../access/features/control-room.md) — The Control Room application for deploying, configuring, granting access to and monitoring agents, along with data, integrations and users. For IT Operators.

## Used in these guides

- [Manage files in Storage](overview.md) — Upload files, find and download files created by users or agents, and delete files you no longer need.
