---
title: "Create a credential connection"
description: "Link a specific account (for example Google) based on a credential, and authorize it if it uses OAuth."
id: create-connection
sidebar_label: "Create a credential connection"
sidebar_position: 2
displayed_sidebar: aiAgentPlatformSidebar
---

# Create a credential connection

Link a specific account (for example Google) based on a credential, and authorize it if it uses OAuth.

**Required permissions:** IT Operator

## Steps

1. In Control Room, open **Credential Connections** and click **Create**.

   ![Credential Connections page: table of Name, Description, Credentials, Type, Status; Refresh and Create buttons](/static/img/ai-agent-platform/control-room/connections.webp)
2. In the **Create New Connection** dialog, enter the **Name**.
3. Choose the **Credentials**. If none exists, click **Create new credential** to open Studio in a new tab ([create a credential](../credential/create.md)).
4. Optional: enter a **Description**.
5. Click **Create**. The system shows "Connection created successfully".
6. For an OAuth account (for example Google): click the eye icon on the connection's row, then click **Authorize** and sign in to the account. When done, the button shows "Authorized".

## Failure handling

- "Name must be less than 255 characters", "Description must be less than 500 characters", "Credential is required": fix the field.
- Authorization fails: try again; check the OAuth credential in Studio.

## Result

- [A Google Drive account is linked and authorized](../../troubleshooting/knowledge/google-drive-connected.md) — A Credential Connection that uses a Google credential exists and is authorized, for use as a Google Drive source.

## Features used

- [Control Room – operate agents](../access/features/control-room.md) — The Control Room application for deploying, configuring, granting access to and monitoring agents, along with data, integrations and users. For IT Operators.

## Used in these guides

- [Use a Google Drive folder as the source](../knowledge/source-google-drive.md) — Configure a Google Drive source with a linked Google account and the folder to sync.
- [A Google Drive account is linked and authorized](../../troubleshooting/knowledge/google-drive-connected.md) — A Credential Connection that uses a Google credential exists and is authorized, for use as a Google Drive source.
