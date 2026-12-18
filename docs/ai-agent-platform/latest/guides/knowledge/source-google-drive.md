---
title: "Use a Google Drive folder as the source"
description: "Configure a Google Drive source with a linked Google account and the folder to sync."
id: source-google-drive
sidebar_label: "Use a Google Drive folder as the source"
sidebar_position: 5
displayed_sidebar: aiAgentPlatformSidebar
---

# Use a Google Drive folder as the source

Configure a Google Drive source with a linked Google account and the folder to sync.

## Steps

1. For the source type, choose **Google Drive**.

   ![Create source dialog with type Google Drive: Name, Google Drive Account, Google Drive Folder with a Browse button; Cancel and Create buttons](/static/img/ai-agent-platform/control-room/knowledge-source-drive.webp)
2. Under **Google Drive Account**, choose the linked Google account.
3. Under **Google Drive Folder**, click **Browse**. In the Google Drive window that opens, choose the folder to sync and
   confirm; the folder path appears in the **Google Drive Folder** field.

## Failure handling

- "No Google Drive accounts found…": there is no linked Google account;
  [link an account](../integration/create-connection.md) first.
- **Browse** is disabled: no account is selected under **Google Drive Account**.
- "Google Drive integration is not configured. Please contact your administrator.": the Google Drive integration is not
  enabled in the system; contact the system administrator.

## Prerequisite checks

- [A Google Drive account is linked and authorized](../../troubleshooting/knowledge/google-drive-connected.md) — A Credential Connection that uses a Google credential exists and is authorized, for use as a Google Drive source.

## Used in these guides

- [Add a data source to a knowledge base](add-source.md) — Add a self-syncing source to a knowledge base, such as a Google Drive folder or web pages to crawl.
